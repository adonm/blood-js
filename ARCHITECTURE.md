# Architecture

## Repository boundaries

Top-down layer order (enforced by `bandage.toml`; each namespace may use only namespaces after it):

1. `dev`, `js_cli`, `js_bench`, `test262_runner` — leaf tools.
2. `js_blood_aot` — opt-in Tier-2 AOT disk-cache & live driver; may use only `web_js`, `js_aot_core`, and `js_aot_dl`.
3. `js_aot_core` (pure Tier-2 compiler pipeline; may use only `web_js`) and `js_aot_dl` (isolated `dlopen` FFI leaf; zero workspace deps).
4. `wasm_js` — pure W3C WebAssembly ↔ JS bridge; may use only `web_js` and `wasm`.
5. `wasm` — self-contained WebAssembly runtime; may not use any other workspace package.
6. `web_js` — pure ES2025 engine; may not use any other workspace package.

`pkg/web_js`, `pkg/js_aot_core`, `pkg/wasm`, and `pkg/wasm_js` are `caps: []`, zero `unsafe`, zero `extern`/`ffi`. Only the isolated `pkg/js_aot_dl` leaf (`caps: []`, `deps: []`) crosses FFI: `loader.blood` declares the single `extern service Tier2Loader`, and `c/dl_loader.c` is the sole `c_sources` entry (`dlopen(RTLD_NOW|RTLD_LOCAL)`, `dlsym`, `dlclose`, and a thread-local error buffer; no `mmap`/`mprotect` / no W^X). Linux links `dl`; macOS resolves through libSystem; Windows AOT is deferred. `pkg/js_blood_aot` is `caps: [.Env, .Fs, .Process]` with `test_caps: [.Stdio]`, zero `unsafe`, and zero `ffi` block.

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

## Tier 2: opt-in AOT compiler (`js_aot_core`, `js_aot_dl`, `js_blood_aot`)

Tier 2 is strictly split into three layered packages so pure/VM/`wasm32` consumers never touch FFI or filesystem/process capabilities:

- **Pure compiler pipeline (`pkg/js_aot_core`, `caps: []`, zero FFI):**
  1. **Front-end / lowering:** `lower.blood` snapshots chunks and inline caches (including polymorphic shape arms) into `FnSpec`/`ModuleSpec`; `ir.blood` holds NaN-boxing constants and IR types.
  2. **Typed CFG-SSA IR:** `ssa.blood` defines `T2IR` with explicit phis and `deopt_id` frame states; `verify.blood` validates it.
  3. **Analyses/optimizations:** `av.blood` (fixed-point abstract values/ranges with widening/narrowing and bounds), `pea.blood` (partial escape analysis and scalar replacement with materialization recipes on deopt frames), `vec_plan.blood` (SIMD loop/SLP vectorization with alias guards and scalar fallback), plus optimization stats in `emit_blood.blood`.
  4. **Blood emitter:** emits a standalone pure Blood module (`caps: []`, zero `unsafe`, zero `extern`) exporting `js_entry`, `js_mod_call`, `js_entry_bytes`. Eligibility and guard/deopt checks preserve JS semantics; ineligible or deoptimized executions fall back to Tier 0.
- **Minimal FFI loader (`pkg/js_aot_dl`, `caps: []`, `deps: []`):**
  - `loader.blood` declares the single `extern service Tier2Loader` and typed `LoadedModule`/`CallOutcome`/`LoadError` wrappers over `c/dl_loader.c` (`dlopen`/`dlsym`/`dlclose`).
- **Disk cache & live driver (`pkg/js_blood_aot`, `caps: [.Env, .Fs, .Process]`, zero FFI):**
  - `cache.blood` content-addresses artifacts by compiler version (`TIER2_CACHE_VERSION`), source/IR hash, target, and optimization tier; reuses a persistent pre-warmed workspace when available; writes `.so`/`.dylib`/static artifacts.
  - `engine.blood` implements `Tier2Engine` bridging the live register VM to compiled functions through `js_aot_dl.Tier2Loader`, tracking `tier2_hits`, `tier2_compiles`, and deopts. `OptTier` selects `Peak`/`Fast`/`Dev` build profiles.

The FFI boundary is opt-in and isolated: live AOT consumers declare `Dep { name: "js_aot_dl", allow_ffi: true }` and `Dep { name: "js_blood_aot", caps: [.Env, .Fs, .Process], allow_ffi: true }` (Blood requires `allow_ffi: true` on every `Dep` edge leading to an FFI leaf); pure consumers (and `js_aot_core`) never link `js_aot_dl` or `libdl`.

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

- **Fast/VM lane (`dev test-fast`):** `BLOOD_TEST_VM=1 blood --frozen test --all-reaching --skip-tag slow-aot --skip-tag budget pkg/web_js pkg/wasm pkg/wasm_js pkg/js_aot_core` runs all four pure packages on Blood's VM lane.
- **Budget lane (`dev test-budget`):** `blood --frozen test --engine native --all-reaching --tag budget pkg/web_js` runs the 15 `@budget(max_heap_allocs, max_buffer_copies)` gates natively so `std.rt` enforces both allocation and buffer-copy budgets.
- **Native/tools lane (`dev test-native`):** `blood --frozen test --all-reaching --skip-tag slow-aot tools` runs `tools/dev`, `tools/js-cli`, `tools/js-bench`, and `tools/test262` (using fake `MemFs`/`Env.Test`/`Clock.Test`/`Stdio.Capture` layers where OS/subprocess I/O is not required), skipping the `slow-aot` live differential fuzzer.
- **AOT lane (`dev test-aot`):** `pkg/js_aot_dl` (3 loader tests) + `pkg/js_blood_aot` (27 live cdylib/cache/benchmark/parity tests; 26 tagged `slow-aot`) + `@tag("slow-aot")` tests in `pkg/wasm` (2 live emission tests) and `tools/js-bench` (1 live differential fuzzer) require `blood` and Clang/LLVM on `PATH`; run with `dev test-aot` or the CI `aot` job.
- **Bench/fuzz:** `js_bench` covers 12 core JS workloads, 8 real-world workloads, differential fuzzing (Tier-0 vs live Tier-2 vs optional Node), and comparative engine runs without any DOM workloads.

## Test262

`tools/test262` runs Script scenarios in fresh `web_js.Vm` instances through a Test262-only `HostBridge`. The corpus, manifest format, and commands are documented in [conformance/README.md](conformance/README.md).
