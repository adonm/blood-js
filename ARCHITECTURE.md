# Architecture

## Repository boundaries

Top-down layer order (enforced by `bandage.toml`; each namespace may use only namespaces after it):

1. `dev`, `js_cli`, `js_bench` (and future `test262_runner`) — leaf tools.
2. `js_blood_aot` — opt-in Tier-2 AOT compiler; may use only `web_js`.
3. `wasm` — self-contained WebAssembly runtime; may not use any other workspace package.
4. `web_js` — pure ES2025 engine; may not use any other workspace package.

`pkg/web_js` and `pkg/wasm` are `caps: []`, zero `unsafe`, zero `extern`/`ffi`. `pkg/js_blood_aot` is `caps: [.Env, .Fs, .Process]` with `test_caps: [.Stdio]`; its IR, verifier, optimizer, and Blood emitter are pure Blood, and only `loader.blood` declares `extern service Tier2Loader`. The C shim `c/dl_loader.c` is the sole `c_sources` entry: `dlopen(RTLD_NOW|RTLD_LOCAL)`, `dlsym`, `dlclose`, and a thread-local error buffer; no `mmap`/`mprotect` (no W^X). Linux links `dl`; macOS resolves through libSystem. Windows AOT is deferred.

## Tier 0: compiler and register VM (`web_js`)

`vm.blood` + `bytecode.blood` + `regvm.blood` implement a bytecode compiler and NaN-boxed register VM with explicit call frames, hidden classes/shapes (inline-cache friendly property access), generational/arena-style heap objects (`heap.blood`), ECMAScript builtins/stdlib (`es_builtins.blood`, `es_objects.blood`, `es_stdlib.blood`, `es_promises.blood`), and a regex engine backed by the `.Blood` `regex` package. `nanval.blood` defines IEEE-754 quiet-NaN boxed values: doubles are raw; tagged non-doubles occupy the negative quiet-NaN space (`0xFFF9...` and up), including a dedicated host-value tag window `0xFFF8_0005..0xFFF8_000C` for host kinds `0..7`.

The engine is host-agnostic. Core property get/set/delete/has/enum/proto/definition/iteration and call paths route exotic behavior through `HostBridge` (see below). Values crossing the host boundary are `Value.Host(HostKind, HostId)`:

- `HostKind { raw: u8 }` — host-assigned kind (`0..7`); core attaches no meaning.
- `HostId { raw: u32 }` — opaque host handle.
- Strict equality compares kind and id; GC treats host values as non-traced handles; display is generic (JS-visible strings go through `host_to_string_tag` / host hooks).
- `vm.host_extra_props` maps `HostKey { kind, id } -> ObjId` for the engine's expando table used by `Object.defineProperty`, own-descriptor, and delete paths. Different host kinds can reuse the same handle.

### HostBridge contract

`host.blood` exports `service HostBridge default HostBridge.None` with 21 hooks, grouped:

- **Callables / globals:** `call_host_native`, `host_on_missing_global`, `host_lookup_global_fallback`.
- **Exotic object operations:** `host_get_member` (phase 0 pre, 1 post, 2 proto step, returns `Option<Value>`), `host_set_member` (phases 0/1/2, returns `Option<bool>`), `host_delete_prop`, `host_has_prop` (phases 0/1), `host_enum_keys` (modes 0..4), `host_get_own_prop_desc`, `host_define_prop` (phase 0 can reject a definition before allocation; phase 1 synchronizes a completed definition), `host_get_proto`, `host_set_proto`, `host_to_string_tag`, `host_iter_values`.
- **Engine events and lifetime:** `host_on_array_mutated` (array-shape/exotic feedback), `host_load_module`, `host_run_microtask(kind, payload)`, `host_post_microtask_checkpoint`, `host_report_uncaught_error`, `host_drain_event_loop`, `host_collect_gc_roots`.

`HostBridge.None` supplies no-op defaults for standalone ES execution. VM flags `has_host`, `has_lazy_globals`, and `has_exotic_arrays` let host adapters enable generic fast-path guards; they do not encode DOM semantics.

### Microtasks

The VM owns a FIFO microtask queue (`enqueue_microtask`, promise jobs, `queueMicrotask`). Standalone `eval_standalone`/drain paths use `HostBridge.None` and drain ES microtasks directly. Host-attached execution uses `eval_with_host`/`eval_module_with_host`, dispatching host microtasks through `host_run_microtask(vm, kind, payload)`, posting checkpoints via `host_post_microtask_checkpoint`, and draining the host loop via `host_drain_event_loop`. `kind` and `payload` are opaque `u32` values owned by the host layer; core defines no observer kind constants. `host_collect_gc_roots` lets the host contribute its live root values during GC.

## Tier 0.5 fast paths (`web_js`)

`tier05_cbfast.blood`, `tier05_chainic.blood`, `tier05_numloop.blood`, `tier05_recleaf.blood`, and `tier05_strloop.blood` add specialized inline caches and loop/arithmetic fast paths (numeric loops, string loops, call/constructor shortcuts, record-leaf access) on top of Tier 0. They respect host flags (for example `has_exotic_arrays`) so exotic host arrays fall back to generic paths.

## Tier 2: opt-in AOT compiler (`js_blood_aot`)

`js_blood_aot` lowers eligible JS/Tier-0 register chunks into a typed SSA graph and compiles them to pure safe Blood, then invokes Blood + LLVM to produce native code:

1. **Front-end / lowering:** `lower.blood` snapshots chunks and inline caches (including polymorphic shape arms) into `FnSpec`/`ModuleSpec`; `ir.blood` holds NaN-boxing constants and IR types.
2. **Typed CFG-SSA IR:** `ssa.blood` defines `T2IR` with explicit phis and `deopt_id` frame states; `verify.blood` validates it.
3. **Analyses/optimizations:** `av.blood` (fixed-point abstract values/ranges with widening/narrowing and bounds), `pea.blood` (partial escape analysis and scalar replacement with materialization recipes on deopt frames), `vec_plan.blood` (SIMD loop/SLP vectorization with alias guards and scalar fallback), plus optimization stats in `emit_blood.blood`.
4. **Blood emitter:** emits a standalone pure Blood module (`caps: []`, zero `unsafe`, zero `extern`) exporting `js_entry`, `js_mod_call`, `js_entry_bytes`. Eligibility and guard/deopt checks preserve JS semantics; ineligible or deoptimized executions fall back to Tier 0.
5. **Cache and driver:** `cache.blood` content-addresses artifacts by compiler version (`TIER2_CACHE_VERSION`), source/IR hash, target, and optimization tier; reuses a persistent pre-warmed workspace/daemon when available; writes `.so`/`.dylib`/static artifacts. `engine.blood` implements `Tier2Engine` bridging the live register VM to compiled functions through the loader, tracking `tier2_hits`, `tier2_compiles`, and deopts. `Tier2Loader` (`loader.blood`) loads artifacts via `c/dl_loader.c`; `OptTier` selects `Peak`/`Fast`/`Dev` build profiles.

The FFI boundary is opt-in: consumers declare `caps: [.Env, .Fs, .Process]` and `allow_ffi: true`; pure consumers never link `js_blood_aot` or `libdl`.

## WebAssembly (`wasm`)

`pkg/wasm` is a standalone, dependency-free WebAssembly runtime:

- `decode.blood` / `validate.blood` / `types.blood` parse and validate modules (WebAssembly 1.0 plus sign-extension, non-trapping float-to-int, bulk memory, multi-value, and SIMD128 `0xFD`).
- `exec.blood` is the interpreter.
- `emit_blood.blood` / `emit_blood_runtime.blood` emit pure Blood modules for ahead-of-time compiled Wasm functions.
- `js_host.blood` documents the host-facing import/export boundary; the package has no dependency on `web_js`.

Tests use `test_caps: [.Fs, .Process, .Env, .Stdio]`; the two live emission/build tests are tagged `slow-aot` so the fast lane can skip them.

## Vixen DOM compatibility shim

DOM/CSSOM/browser APIs live in Vixen's `pkg/web_runtime`. The `web_js` cutover has this host adapter design:

- `WebHostLayer` will implement `web_js.HostBridge` over `WebState`/`web_html.Arena`, wiring DOM expando properties, event loops, timers, observers, and fetch.
- The planned cutover maps the former DOM value variants to `web_js.Value.Host(HostKind, HostId)` with host kinds `node=0`, `class_list=1`, `style=2`, `dataset=3`.
- At cutover the shim will own the DOM microtask kind constants (`HOST_MICROTASK_*`).

Keeping the shim in Vixen preserves its purity (`caps: []`) and keeps `web_js` independent of browser APIs. [`pkg/web_js/host_tests.blood`](pkg/web_js/host_tests.blood) shows a minimal mock host layer and exercises the same bridge.

## Testing lanes

- **Fast/VM lane:** `BLOOD_TEST_VM=1 blood test --all-reaching --skip-tag slow-aot pkg/web_js` opts the pure engine suite into Blood's VM test runner, with Blood's native fallback for long-running cases.
- **Native lane:** `dev verify` runs `pkg/wasm` and tool tests. Blood uses native execution by default and routes tape-backed property tests to the VM. This lane skips the `slow-aot` Wasm emission tests and live Tier-2 benchmark fuzzer.
- **AOT lane:** `pkg/js_blood_aot` (27 tests, including daemon/cache/prewarm and compiled-cdylib execution) requires `blood` and Clang/LLVM on `PATH`; run with `dev test-aot` or the CI `aot` job. The AOT job also runs the two `slow-aot` Wasm tests.
- **Bench/fuzz:** `js_bench` covers 12 core JS workloads, 8 real-world workloads, differential fuzzing (Tier-0 vs live Tier-2 vs optional Node), and comparative engine runs without any DOM workloads.

## Test262 (follow-up)

The Test262 runner (`tools/test262`) and corpus manifest (`conformance/`) are follow-ups. `dev test262` is reserved for that runner. The planned corpus revision is `3bdf15a6e251c469fea90cc613486b84272785a7`.
