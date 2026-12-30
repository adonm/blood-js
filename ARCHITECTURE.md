# Architecture

## Repository boundaries

Top-down layer order (enforced by `bandage.toml`; each namespace may use only namespaces after it):

1. `dev`, `js_cli`, `js_bench`, `test262_runner` — leaf tools.
2. `js_blood_aot` — opt-in Tier-2 AOT disk-cache & off-thread async live driver; may use only `web_js`, `js_aot_core`, and `js_aot_dl`. `web_js_wasm32` — zero-import `wasm32-unknown-unknown` `cdylib` export surface over `web_js` and `js_aot_core`.
3. `js_aot_core` (pure Tier-2 compiler pipeline; may use only `web_js`) and `js_aot_dl` (isolated `dlopen` FFI leaf; zero workspace deps).
4. `wasm_js` — pure W3C WebAssembly ↔ JS bridge; may use only `web_js` and `wasm`.
5. `wasm` — self-contained WebAssembly runtime; may not use any other workspace package.
6. `web_js` — pure ES2025 engine; may not use any other workspace package.

`pkg/web_js`, `pkg/js_aot_core`, `pkg/wasm`, `pkg/wasm_js`, and `pkg/web_js_wasm32` (5/7 packages) are `caps: []`, zero `unsafe`, zero `extern`/`ffi` (`web_js_wasm32` declares only `@export` `wasm32` ABI symbols via `ffi.symbols`). Only the isolated `pkg/js_aot_dl` leaf (`caps: []`, `deps: []`) crosses FFI: `loader.blood` declares the single `extern service Tier2Loader`, and `c/dl_loader.c` is the sole `c_sources` entry (`dlopen(RTLD_NOW|RTLD_LOCAL)`, `dlsym`, `dlclose`, and a thread-local error buffer; no `mmap`/`mprotect` / no W^X). Linux links `dl`; macOS resolves through libSystem; Windows AOT is deferred. `pkg/js_blood_aot` is `caps: [.Env, .Fs, .Process, .Scheduler]` with `test_caps: [.Stdio]`, zero `unsafe`, and zero `ffi` block.

## Tier 0: compiler, heap, and register VM (`pkg/web_js`)

`pkg/web_js` is decomposed into focused domain modules with zero `unsafe`, zero FFI, and `caps: []`:

- **Bytecode compiler & lazy PreParser (`bc_*.blood`):** `bc_lexer.blood`, `bc_lexer_scan.blood`, `bc_regexp_validate.blood`, `bc_ast.blood`, `bc_parser_expr.blood`, `bc_parser_stmt.blood`, `bc_preparser.blood` (conservative zero-AST lazy PreParser with up-front early-error verification and on-demand `Chunk` materialization), `bc_analysis.blood`, `bc_emit_expr.blood`, `bc_emit_expr_ops.blood`, `bc_emit_stmt.blood`, and `bc_emit_stmt_ops.blood` compile ES2025 scripts and ES modules (including hashbangs, TLA, import attributes, `using`, and Annex B) into stack bytecode chunks.
- **Stack VM, runtime, snapshots & sandbox (`vm_*.blood`, `snapshot.blood`, `sandbox.blood`):**
  - `vm.blood` — `Vm`, `Report`, and public standalone/host script & module entry points.
  - `vm_init.blood` — VM and isolated realm intrinsic/prototype bootstrap.
  - `vm_exec.blood` — stack bytecode dispatch loop, exception unwinding, and inline-cache helpers.
  - `vm_ops.blood` — cold, fallible, structural, `for..in`/`in`/`with`, async-iterator, and dispose (`using`) opcode helpers.
  - `vm_props.blood` — property, index, and `#private` member access/definition.
  - `vm_call.blood` — script entry, invocation, construction, `super`, and call-frame environment setup.
  - `vm_methods.blood` — built-in method dispatch (Array, String, Map/Set, ASCII RegExp) and Unicode case/trim.
  - `vm_natives.blood` — native built-in dispatcher, leaf callback / Array HOF fast paths, and number parsing.
  - `vm_microtask_ring.blood` — O(1) power-of-2 ring-buffer microtask queue with warm buffer retention and two-segment live GC root tracing.
  - `vm_guards.blood` — linear RAII restoration guards for mutable VM state and buffer pools.
  - `snapshot.blood` — pure-Blood `BJSS` v1 checksummed (4-way Slicing-by-8 Castagnoli `CRC32C`) binary VM snapshot container (`Vm.to_snapshot`, `Vm.from_snapshot`, `build_startup_snapshot`) with bounds-checked untrusted-input validation and `LazyFnDesc` preservation.
  - `sandbox.blood` — pure `caps: []` `SandboxHost` enforcing deterministic instruction/step limits, memory limits, virtual deadline/clock, deterministic SplitMix64 PRNG, console capture, and structured `SandboxTrap`.
- **3-Address Register VM (`regvm_*.blood`):** Complete synchronous ES2025 coverage (Phase 1A+1B: `try`/`catch`/`finally`, `class`/`extends`/`super`/`#private`, spread/rest, `for..of`/`for..in`, sync `using`, Annex B hoisting):
  - `regvm.blood` — `ensure_reg_chunk`, entry points, and the pure `caps: []` Tier-2 `RegSession` bridge.
  - `regvm_ir.blood` — explicit-frame 3-address `RegOp` / `RegChunk` IR.
  - `regvm_compile.blood` — stack-bytecode → 3-address register compiler and peephole/hoist optimizer.
  - `regvm_leaf.blood` — Tier-0.5 leaf detectors and zero-frame numeric/read-only inline evaluators.
  - `regvm_lite.blood` — Zipp-style `@overflow(wrap)` hot register loop (`exec_reg_lite`).
  - `regvm_slow.blood` — slow/fallback paths, stack-trace/unwind/GC helpers, and cold ops.
- **Heap, shapes & typed `ObjSlot` (`heap_*.blood`):**
  - `heap.blood` — core `Heap`, typed IDs (`StrId`, `ObjId`, `HostId`, `HostKind`), and `ObjSlot`.
  - `heap_arenas.blood` — inline-first `Promise` reactions, Map/Set, TypedArray/ArrayBuffer, and Generator arenas.
  - `heap_gc.blood` & `heap_gc_inc.blood` — generational watermark bump nursery (objects, arrays, promises, maps, sets, regexps with O(1) tail truncation), full mark-sweep GC, budgeted incremental tri-color mark-sweep (`Heap.gc_start_incremental`, `Heap.gc_step`, `Heap.gc_finish_incremental`) with Dijkstra insertion write barriers and linear-time ephemeron fixpoint (`WeakMap`/`WeakSet`), `Heap.set_obj_slot`, and freelist reclamation.
  - `heap_obj.blood` — object flags, exotic hooks, and typed internal slot accessors.
  - `heap_shape.blood` — hidden-class `Shape` transitions, plain-shape `EnumCache` fast paths, inline caches, and in-place compacting dictionary-mode objects.
  - `heap_str.blood` — interned strings, ropes, and zero-copy slices.
- **ECMAScript built-ins, Intl, Temporal, RegExp & Error stacks:**
  - Core built-ins: dispatchers `es_builtins.blood` & `es_builtins_ext.blood` backed by `es_builtins_object.blood`, `es_builtins_prim_err.blood`, `es_builtins_collections.blood`, `es_builtins_math.blood`, `es_fdlibm.blood` (pure-Blood IEEE-754 transcendental math including 1280-bit Payne-Hanek trig reduction, zero libm FFI), `es_builtins_regexp.blood`, `es_builtins_uri.blood`, `es_date_core.blood`, plus `es_objects.blood`, `es_ops.blood`, `es_stdlib.blood`, `es_array_string.blood`, `es_array_proto.blood`, `es_string_proto.blood`, `es_iterators.blood`, `es_promises.blood`, `es_proxy_meta.blood`, `es_proxy_define.blood`, `es_buffers.blood`, `es_buffers_natives.blood`, `es_buffers_ta_proto.blood`, `es_json.blood`, `es_erm_wave4.blood`, `es_atomics.blood`, `es_shadow_realm.blood`, `es_annex_b.blood`, `es_wasm.blood`.
  - Lazy error stacks: `es_error_stack.blood` captures JS call frames at construction time, formats `.stack` lazily with `Error.stackTraceLimit`, `Error.captureStackTrace`, `Error.prepareStackTrace`/`CallSite`, and exposes pure non-reentrant `format_error_stack_host`.
  - TC39 Temporal: `es_temporal.blood`, `es_calendars.blood`, `es_tzdb.blood`.
  - ECMA-402 Intl (`es_intl*.blood`): `es_intl.blood` (registry, `Locale`, canonicalization), `es_intl_collator_seg.blood` (`Collator`, `Segmenter`), `es_intl_dtf.blood` (`DateTimeFormat` + Temporal integration), `es_intl_fmt.blood` (`ListFormat`, `RelativeTimeFormat`, `DisplayNames`, `DurationFormat`), and `es_intl_num_plural.blood` (`NumberFormat`, `PluralRules`).
  - RegExp (`es_regexp*.blood`): `es_regexp.blood` (compilation, SIMD ASCII fast matcher, exec/substitution), `es_regexp_bt.blood` (backtracker parser & VM), `es_regexp_translate.blood` (JS pattern translator & `v`-mode Unicode-sets rewriter), and `es_regexp_unicode.blood` (Unicode normalization & canonical decomposition).

### Value representation, typed `ObjSlot`, and two-level `NativeFn`

- **NaN-boxing (`nanval.blood`):** IEEE-754 doubles are stored raw; tagged non-doubles occupy the negative quiet-NaN space (`0xFFF9...` and up), including a dedicated host-value tag window `0xFFF8_0005..0xFFF8_000C` for host kinds `0..7`.
- **Typed internal object slots (`ObjSlot` in `heap.blood` / `heap_obj.blood` / `heap_gc.blood`):** `@derive(Copy, Eq) pub enum ObjSlot` (`Plain`, `Date(f64)`, `UrlParams(UrlParamsId)`, `Headers(HeadersId)`, `DataView(DataViewId)`, `AnnexBRegExpState(AnnexBReId)`, `Temporal(TemporalId)`, `Wasm(WasmObjId)`) replaces ad-hoc `Object` fields and `"\0..."` hidden keys. `Heap.set_obj_slot` maintains nursery side-meta flags, old→young write barriers, and deterministic freelist reclamation on GC sweep.
- **Two-level typed `NativeFn` (`native_ids.blood`):** `@derive(Copy, Eq) pub enum NativeFn` separates migrated compiler-checked domains (`ShadowRealm(ShadowRealmFn)`, `Module(ModuleFn)`, `Atomics(AtomicsFn)`) and host callbacks (`Host(u32)` → `HostBridge.call_host_native`) from unmigrated pure-ES builtins (`Legacy(u32)` strictly `< HOST_NATIVE_BASE = 900`, with reserved disjoint feature ranges for Annex B `95..=129`, WebAssembly `248..=284`, Temporal `286..=299`, and Intl `650..=699`).

### Linear RAII guards

Blood `linear struct` tokens must be consumed exactly once along every control-flow path (normal return, early return, `fail` / `?`, or unwind), making state/pool leaks a compile-time error with zero heap allocation:

- **VM state & buffer-pool guards (`pkg/web_js/vm_guards.blood`):** `CallDepthGuard`, `PrivEnvGuard`, `SpreadBufGuard`, `InitStackPoolGuard`, `RunPoolsGuard`, `RegBufLease`, `MicrotaskCheckpointGuard`, `RealmGlobalGuard`, `GcRootScope`, and `TraceFramesGuard`, each paired with `@inline(always)` `defer` leave/restore functions.
- **Tier-2 RegVM session guard (`pkg/web_js/regvm.blood`):** `pub linear struct RegSession` owns live register/frame pool leases (`cd_guard`, `sb_guard`, `regs`, `frames`) across `Vm.step_reg_session` and Tier-2 OSR/call handoffs, and must be returned via `Vm.finish_reg_session(move sess)`.
- **Wasm zero-copy lend guards (`pkg/wasm_js/wasm_js.blood`):** `WasmMemLendGuard` proves every JS `ArrayBuffer` lent in O(1) via `std.mem.replace` to `wasm.Store` is returned on every exit path (normal return, Wasm trap, JS throw, or `?` error), while `WasmHostPauseGuard` hands lent memories back to JS and parks `store`/stacks across re-entrant Wasm→JS→Wasm host callbacks.

### HostBridge contract and microtasks

The engine is host-agnostic. Values crossing the host boundary are `Value.Host(HostKind, HostId)` (`HostKind { raw: u8 }` in `0..7`, opaque `HostId { raw: u32 }`). Strict equality compares kind and id; GC treats host values as non-traced handles; `vm.host_extra_props` maps `HostKey { kind, id } -> ObjId` for expando properties.

`pkg/web_js/host.blood` exports `service HostBridge default HostBridge.None` with 21 hooks:

- **Callables / globals:** `call_host_native`, `host_on_missing_global`, `host_lookup_global_fallback`.
- **Exotic object operations:** `host_get_member` (phases 0/1/2), `host_set_member` (phases 0/1/2), `host_delete_prop`, `host_has_prop` (phases 0/1), `host_enum_keys` (modes 0..4), `host_get_own_prop_desc`, `host_define_prop` (phases 0/1), `host_get_proto`, `host_set_proto`, `host_to_string_tag`, `host_iter_values`.
- **Engine events and lifetime:** `host_on_array_mutated`, `host_load_module`, `host_run_microtask(kind, payload)`, `host_post_microtask_checkpoint`, `host_report_uncaught_error`, `host_drain_event_loop`, `host_collect_gc_roots`.

`HostBridge.None` supplies no-op defaults for standalone ES execution. VM flags `has_host`, `has_lazy_globals`, and `has_exotic_arrays` enable generic fast-path guards without encoding DOM semantics. `host_collect_gc_roots` traces host-owned handles and `wasm_js` JS callback/buffer roots across both minor nursery and full GC.

The VM owns a FIFO microtask queue (`enqueue_microtask`, promise jobs, `queueMicrotask`). Standalone `eval_standalone`/drain paths use `HostBridge.None`; host-attached execution (`eval_with_host`, `eval_module_with_host`) dispatches host microtasks through `host_run_microtask(vm, kind, payload)`, posts checkpoints via `host_post_microtask_checkpoint`, and drains the host loop via `host_drain_event_loop`.

## Tier 0.5 fast paths (`pkg/web_js`)

`tier05_cbfast.blood`, `tier05_chainic.blood` (4-way self-validating polymorphic prototype/method/`CHAIN_F_MISSING` `ChainIc` with inline `w0` fast path and out-of-line `w1..w3` probe), `tier05_numloop.blood`, `tier05_numloop_compile.blood`, `tier05_numloop_simd.blood`, `tier05_recleaf.blood`, and `tier05_strloop.blood` add specialized inline caches and loop/arithmetic fast paths (numeric/SIMD loops with `@cold` slow-path outlining, string loops, callback/Powersort shortcuts, record-leaf access) on top of Tier 0. They respect host flags (such as `has_exotic_arrays`) so exotic host arrays fall back to generic paths.

## Tier 2: opt-in AOT compiler & off-thread OSR (`pkg/js_aot_core`, `pkg/js_aot_dl`, `pkg/js_blood_aot`)

Tier 2 is strictly split into three layered packages so pure/VM/`wasm32` consumers never touch FFI or filesystem/process capabilities:

- **Pure compiler pipeline (`pkg/js_aot_core`, `caps: []`, zero FFI):**
  1. **Immutable feedback & lowering (`feedback.blood`, `lower_*.blood`):** `feedback.blood` captures immutable `Portable` `IcFeedbackSnapshot` / `ChunkCompileSnapshot` (canonical BLAKE3-256 hashing + canonical multi-backedge OSR loop discovery) for pure off-thread lowering; `lower.blood` snapshots chunks and polymorphic inline caches into `FnSpec`/`ModuleSpec`; `lower_live_fn.blood` lowers live JS functions/methods; `lower_loops.blood` handles OSR loop discovery/dispatch and core SSA/register/dense-array loops; `lower_loops_collections.blood` lowers flat open-addressed Map/Set loops; `lower_loops_simd.blood` lowers TypedArray / explicit `std.simd.f64x4` loops; `lower_loops_strings.blood` lowers string loops. `ir.blood` holds NaN-boxing constants and IR types.
  2. **Typed CFG-SSA IR (`ssa*.blood`):** `ssa.blood` defines `T2IR` with explicit phis and `deopt_id` frame states; `ssa_opt.blood` optimizes it (including `t2_fold_unbox_box`); `ssa_lower.blood` & `ssa_reg_lower.blood` lift/lower between `RegChunk`/`FnSpec` and `T2IR` (including multi-exit `OsrExit` deopt maps and local-object PEA lowering); `verify.blood` validates it.
  3. **Analyses/optimizations:** `av.blood` (fixed-point abstract values/ranges with widening/narrowing and bounds), `pea.blood` (partial escape analysis and scalar replacement with materialization recipes on deopt frames), `vec_plan.blood` (OSR-aware SIMD loop/SLP vectorization with alias guards and scalar fallback), plus `emit_opt.blood` and `emit_analysis.blood`.
  4. **Blood emitter (`emit_*.blood`):** `emit_blood.blood`, `emit_ops.blood`, and `emit_helpers.blood` emit a standalone pure Blood module (`caps: []`, zero `unsafe`, zero `extern`) exporting `js_entry`, `js_mod_call`, `js_entry_bytes`. Eligibility and guard/deopt checks preserve JS semantics; ineligible or deoptimized executions fall back to Tier 0.
- **Minimal FFI loader (`pkg/js_aot_dl`, `caps: []`, `deps: []`):**
  - `loader.blood` declares the single `extern service Tier2Loader` and typed `LoadedModule`/`CallOutcome`/`LoadError` wrappers over `c/dl_loader.c` (`dlopen`/`dlsym`/`dlclose`).
- **Disk cache & off-thread async driver (`pkg/js_blood_aot`, `caps: [.Env, .Fs, .Process, .Scheduler]`, zero FFI):**
  - `cache.blood` content-addresses artifacts by compiler version (`TIER2_CACHE_VERSION`), source/IR hash, target, and optimization tier with per-worker isolated persistent DB slots and atomic rename; writes `.so`/`.dylib`/static artifacts.
  - `async_compiler.blood` implements structured-concurrency off-thread compilation over `std.tasks` + `std.sync.Channel` + `std.sys.Env.Fixed` snapshots (with deadlock-free inline fallback for `Tasks.Deterministic`/`wasm32`), keeping `dlopen` strictly on the mutator thread.
  - `engine.blood` implements `Tier2Engine` bridging `RegSession` to synchronous and non-blocking off-thread OSR/call compilation (`eval_js_async`, `eval_chunk_async`, `call_hot_async`, `compile_snapshots_parallel`) through `js_aot_dl.Tier2Loader`, tracking `tier2_hits`, `tier2_compiles`, async counters, and deopts. `OptTier` selects `Peak`/`Fast`/`Dev` build profiles.

## Zero-import `wasm32-unknown-unknown` target (`pkg/web_js_wasm32`)

- **`pkg/web_js_wasm32`** (`caps: []`, zero `unsafe`, zero `extern`, zero C sources) compiles `pkg/web_js` + `pkg/js_aot_core` into a zero-import `wasm32-unknown-unknown` `cdylib` exposing handle-backed scalar session exports (`js_session_new/drop`, `js_input_reset/push`, `js_eval_input`, `js_aot_check_input`, `js_output_len/byte`), stateless smoke (`js_eval_add_check`), and zero-copy linear-memory slice exports (`js_eval_slice`, `js_aot_emit_slice`). Verified self-hosted inside `pkg/wasm` (`0` host imports, `16` exports) via `dev wasm32-build` and `dev test-aot`.

The FFI boundary is opt-in and isolated: live AOT consumers declare `Dep { name: "js_aot_dl", allow_ffi: true }` and `Dep { name: "js_blood_aot", caps: [.Env, .Fs, .Process, .Scheduler], allow_ffi: true }`; pure consumers (and `js_aot_core`) never link `js_aot_dl` or `libdl`.

## WebAssembly (`pkg/wasm` and `pkg/wasm_js`)

- **`pkg/wasm`** is a standalone, zero-dependency, `caps: []` WebAssembly runtime:
  - `decode.blood`, `validate.blood`, `validate_ops.blood`, and `types.blood` parse, validate, and peephole-fuse Wasm 1.0 plus sign-extension, non-trapping float-to-int, bulk memory, multi-value, reference types (`funcref`/`externref`, `table.*`), SIMD128 (`0xFD`), tail calls (`return_call`, `return_call_indirect`), extended constant expressions, and multi-memory.
  - `exec.blood` + `exec_ops.blood`: `@overflow(wrap)` flat-bytecode interpreter parameterized over the zero-cost `FuelPolicy` trait (`Unfueled` vs `Fueled` monomorphized via `exec_dispatch<F: FuelPolicy>`), with pure/cold opcode semantic helpers factored into `exec_ops.blood` to keep the hot loop small and deduplicated.
  - `emit_blood.blood`, `emit_blood_body.blood`, `emit_blood_module.blood`, and `emit_blood_runtime.blood` emit pure Blood modules for ahead-of-time compiled Wasm functions; `js_host.blood` defines the host-facing import/export boundary.
- **`pkg/wasm_js`** (`wasm_js.blood`) is a pure `caps: []` W3C WebAssembly JS API bridge implementing `web_js.WasmBridge` (`LiveWasmBridge`) over `pkg/web_js` and `pkg/wasm`, with zero-copy `WasmMemLendGuard` / `WasmHostPauseGuard` linear memory lending and GC root tracing.

## Verification, `pkg/verify` PBT suites & testing lanes

### Property-based, model-checking & differential suites (`pkg/verify` / `std.Tape`)

- `pkg/web_js/verify_gc_slots_tests.blood` — exhaustive `verify.spec` + `explore` + `conform` model checking and `verify.breaks` mutation gates over all `ObjSlot` variants, old→young write barriers, inline→overflow→delete property transitions, minor nursery GC, full GC, and freelist reuse.
- `pkg/web_js/verify_nanval_json_tests.blood` — lossless `NanVal` round-trip invariants (all 256 host kinds, `-0.0` vs `+0.0`, SMI/f64 boundaries, SVZ hash), `es_json` differential/round-trip checks, and `bc_lexer`/`bc_parser_expr` panic-freedom fuzzing.
- `pkg/web_js/verify_regvm_parity_tests.blood` — differential & `verify.breaks` mutation-gate suite verifying RegVM Phase 1A+1B parity with StackVM across `try`/`catch`/`finally`, `class`/`extends`/`super`/`#private`, spread/rest, `for..of`/`for..in`, sync `using`, and Annex B hoisting.
- `pkg/wasm/verify_wasm_fuel_tests.blood` — pure `std.Tape` differential & mutation-gate suite verifying `FuelPolicy` monomorphization (`Unfueled` vs `Fueled`), exact step/fuel accounting, and clean out-of-fuel traps across randomized multi-function modules.
- `pkg/js_aot_core/aot_verify_tests.blood` — `ir`/`ssa`/`verify` invariants, `av` abstract-value/range lattice soundness and widening termination, and `pea`/`vec_plan`/`emit_blood` determinism and purity.
- Additional property & budget suites: `pkg/web_js/pbt_tests.blood`, `pkg/wasm/pbt_tests.blood`, and `pkg/web_js/budget_tests.blood` (`@tag("budget")` `@budget(max_heap_allocs, max_buffer_copies)` gates).

### 4 Testing lanes

- **Fast/VM lane (`dev test-fast`):** `BLOOD_TEST_VM=1 blood --frozen test --all-reaching --skip-tag slow-aot --skip-tag budget pkg/web_js pkg/wasm pkg/wasm_js pkg/js_aot_core pkg/web_js_wasm32` runs all five pure packages (including `pkg/verify` PBT/model-checking suites) on Blood's VM lane.
- **Budget lane (`dev test-budget`):** `blood --frozen test --engine native --all-reaching --tag budget pkg/web_js` runs the `@budget(max_heap_allocs, max_buffer_copies)` hot-path gates natively so `std.rt` enforces both allocation and buffer-copy budgets.
- **Native/tools lane (`dev test-native`):** `blood --frozen test --all-reaching --skip-tag slow-aot tools` runs `tools/dev`, `tools/js-cli`, `tools/js-bench`, and `tools/test262` (using fake `MemFs`/`Env.Test`/`Clock.Test`/`Stdio.Capture`/Process layers where OS I/O is not required), skipping the `slow-aot` live differential fuzzer.
- **AOT lane (`dev test-aot`):** `pkg/js_aot_dl` + `pkg/js_blood_aot` (including multi-threaded `PoolTasks` off-thread AOT/OSR tests) + `@tag("slow-aot")` tests in `pkg/wasm`, `pkg/web_js_wasm32` (self-hosted zero-import `wasm32` build + execution inside `pkg/wasm`), and `tools/js-bench` require `blood` and Clang/LLVM/`lld` on `PATH`; run with `dev test-aot` or the CI `aot` job.

## Vixen DOM compatibility shim

DOM/CSSOM/browser APIs live in Vixen's `pkg/web_runtime`. The `web_js` cutover has this host adapter design:

- `WebHostLayer` will implement `web_js.HostBridge` over `WebState`/`web_html.Arena`, wiring DOM expando properties, event loops, timers, observers, and fetch.
- The planned cutover maps the former DOM value variants to `web_js.Value.Host(HostKind, HostId)` with host kinds `node=0`, `class_list=1`, `style=2`, `dataset=3`.
- At cutover the shim will own the DOM microtask kind constants (`HOST_MICROTASK_*`).

Keeping the shim in Vixen preserves its purity (`caps: []`) and keeps `web_js` independent of browser APIs. [`pkg/web_js/host_tests.blood`](pkg/web_js/host_tests.blood) shows a minimal mock host layer and exercises the same bridge.

## Test262

`tools/test262` runs Script and ES Module scenarios in fresh `web_js.Vm` instances through a Test262-only `HostBridge` (including `$262.agent` and `CanBlock`). The corpus, manifest format, and commands are documented in [conformance/README.md](conformance/README.md).