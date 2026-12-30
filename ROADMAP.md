# blood-js Roadmap

`blood-js` is a standalone pure-Blood (**zero `unsafe`**, pure `caps: []` core packages) JavaScript engine, opt-in Tier-2 AOT compiler, and WebAssembly runtime extracted from `adonm/blood-web` (`v0.14.0`).

Our twin north stars:
1. **Standards Conformance:** 100% TC39 Test262 across ES2025 Core, ES Modules + TLA + Import Attributes, TC39 Temporal, ECMA-402 Intl (including Intl↔Temporal), ShadowRealm, Atomics/SAB, Hashbang, and Annex B; plus W3C WebAssembly 1.0 + modern proposals + JS API.
2. **Pure-Blood Engineering & Performance:** Strictly `caps: []`, zero `unsafe`, zero FFI across `pkg/web_js`, `pkg/js_aot_core`, `pkg/wasm`, `pkg/wasm_js`, and `pkg/web_js_wasm32` (5/7 packages); isolated `dlopen` FFI leaf (`pkg/js_aot_dl`); never trap on untrusted JS/Wasm input; zero-copy `std.mem.replace` ownership lending across boundaries; competitive Tier-0 VM + opt-in off-thread Tier-2 LLVM `-O3` AOT (`pkg/js_blood_aot`).

---

## Verified 100% Test262 Conformance Matrix

| Suite / Manifest | Pass / Total | Pass Rate |
|---|---|---|
| `es2025-core` (`conformance/es2025-core.txt`) | 40,839 / 40,839 | **100%** |
| `Temporal` (`test/built-ins/Temporal/`) | 4,628 / 4,628 | **100%** |
| `intl402` (`test/intl402/`) | 3,436 / 3,436 | **100%** |
| `annexB` (`test/annexB/`) | 1,074 / 1,074 | **100%** |
| `module-code` (`test/language/module-code/`) | 601 / 601 | **100%** |
| `atomics-sab` (`conformance/atomics-sab.txt`) | 511 / 511 | **100%** |
| `annex-b-builtins` (`conformance/annex-b-builtins.txt`) | 151 / 151 | **100%** |
| `shadow-realm` (`conformance/shadow-realm.txt`) | 61 / 61 | **100%** |
| `hashbang` (`conformance/hashbang.txt`) | 29 / 29 | **100%** |
| `intl402-smoke` (`conformance/intl402-smoke.txt`) | 24 / 24 | **100%** |
| `smoke` (`conformance/smoke.txt`) | 12 / 12 | **100%** |
| `modules-smoke` (`conformance/modules-smoke.txt`) | 12 / 12 | **100%** |

---

## Completed Spec Milestones (Waves 1–4)

### Wave 1 — Foundation & Core Specs (Merged to `main`)
- **`pkg/web_js` Core Extraction:** Pure `caps: []` ES2025 compiler + NaN-boxed Register VM + 21-hook `HostBridge` service, hitting **40,839 / 40,839 (100%)** on `conformance/es2025-core.txt`.
- **Annex B Built-ins, Atomics/SAB, ShadowRealm & Intl v1:** Initial `es_annex_b.blood`, `Atomics`/`SharedArrayBuffer` (**511 / 511**), `ShadowRealm`, and `Intl` namespace.
- **W3C WebAssembly JS API & `pkg/wasm_js` Bridge:** Pure `caps: []` `WasmBridge` service in `pkg/web_js` + `LiveWasmBridge` in `pkg/wasm_js` + reference types (`funcref`/`externref`, `table.*`) in `pkg/wasm`.
- **`tools/js-cli` & `tools/test262`:** Standalone script + ES module CLI runner and parallel Test262 runner with manifest support.

### Wave 2 — Hashbang Grammar, Module Runner & AOT Hardening (Merged to `main`)
- **Hashbang Grammar (`29 / 29` Test262)**, **Test262 ES module loader**, and **Tier-2 AOT hardening**.

### Wave 3 — Full Spec Surge & Tooling Expansion (Merged to `main`)
- **TC39 Temporal (`feat/wave3-temporal`):** **4,628 / 4,628 (100%)** `test/built-ins/Temporal/` conformance (`Instant`, `PlainDate`, `PlainTime`, `PlainDateTime`, `PlainYearMonth`, `PlainMonthDay`, `ZonedDateTime`, `Duration`, `Now`).
- **ECMA-402 Intl (`feat/wave3-intl402-conformance`):** Full ECMA-402 core (`Locale`, `NumberFormat`, `DateTimeFormat`, `Collator`, `PluralRules`, `ListFormat`, `RelativeTimeFormat`, `Segmenter`, `DisplayNames`, `DurationFormat`, 595-entry IANA tzdb, lunisolar calendars, multi-realm setup).
- **ES Modules, TLA & Import Attributes (`feat/wave3-modules-tla`):** `dynamic-import`, `import`/`export`/`import.meta`, TLA, JSON modules, `import defer`, and cyclic module graphs.
- **ShadowRealm 100% (`feat/wave3-shadow-realm-100`):** **61 / 61 (100%)** `conformance/shadow-realm.txt`.
- **Annex B RegExp (`feat/wave3-annex-b-regexp`):** Legacy `RegExp.$1..$9`/static accessors, Annex B pattern syntax, and **151 / 151 (100%)** `conformance/annex-b-builtins.txt`.
- **WebAssembly Proposals (`feat/wave3-wasm-proposals`):** Tail calls (`return_call`, `return_call_indirect`), extended constant expressions, and multi-memory across `decode`, `validate`, `exec`, and `emit_blood`.
- **Live `js-cli` Wasm & Error Formatting (`feat/wave3-js-cli-wasm`):** Live `wasm_js` runtime, Wasm↔JS re-entrancy, `--time`, and formatted JS error reporting.
- **Tier-2 AOT Expansion (`feat/wave3-aot-expand`):** Expanded CFG-SSA lowering, `Math.*` builtins, abstract-value (AV) passes, and string transforms.
- **Test262 Harness (`feat/wave3-test262-harness`):** `CanBlock` flags, `$262.agent`, `--path` filtering, and expanded conformance manifests (`smoke`, `shadow-realm`, `hashbang`, `annex-b-builtins`, `atomics-sab`, `intl402-smoke`, `modules-smoke`).

### Wave 4 — Hemoglobin-Informed Engine Excellence & 100% Spec Closure (Merged to `main`)
- [x] **4A — Intl↔Temporal Integration (`feat/wave4-intl-temporal`):** Wired all `Temporal` types (`Instant`, `PlainDate`, `PlainTime`, `PlainDateTime`, `PlainYearMonth`, `PlainMonthDay`, `ZonedDateTime`, `Duration`) into `Intl.DateTimeFormat`, `Intl.DurationFormat`, non-ISO calendars, and IANA time zones — driving `test/intl402/` to **3,436 / 3,436 (100%)**.
- [x] **4B — Real `.stack` Traces, `Error.captureStackTrace` & `Error.prepareStackTrace` (`feat/wave4-error-stack-traces`):** Implemented lazy non-reentrant JS stack capture (`es_error_stack.blood`) across RegVM and StackVM, `Error.stackTraceLimit`, `Error.captureStackTrace`, V8-compatible `Error.prepareStackTrace` + `CallSite`, and pure host formatting (`format_error_stack_host`).
- [x] **4C — Zero-Copy Wasm Linear Memory Lending (`feat/wave4-wasm-zero-copy-lend`):** Replaced O(N) `copy_from_slice` copies in `pkg/wasm_js/wasm_js.blood` with O(1) `std.mem.replace` lending guarded by `WasmMemLendGuard` and `WasmHostPauseGuard`, supporting re-entrant Wasm→JS→Wasm host calls and `Memory.prototype.grow` detachment.
- [x] **4D — `HostBridge` GC Roots & Zero-Park Ergonomics (`feat/wave4-hostbridge-gc-zeropark`):** Hardened `host_collect_gc_roots` across minor nursery and full GC (including layered `WasmHostBridge`) and added zero-park primitive coercion fast paths and host-root helpers.
- [x] **4E — Annex B Language/Built-ins & Source-Phase Imports (`feat/wave4-annexb-and-source-phase`):** Closed remaining `source-phase-import` checks (**601 / 601 = 100%** `test/language/module-code/`) and Annex B.3.3 hoisting, HTML comments, `for-in` initializers, labelled function declarations, and built-ins (**1,074 / 1,074 = 100%** `test/annexB/`).

---

## Completed Blood-Idiomatic Redesign Milestones (Waves 1–4)

- [x] **Redesign Wave 1 — Layered Purity, Linear RAII & Typed Internals:**
  - Split Tier-2 AOT into `pkg/js_aot_core` (`caps: []`, zero FFI, `wasm32`-ready), `pkg/js_aot_dl` (isolated `dlopen` FFI leaf, `deps: []`), and `pkg/js_blood_aot` (opt-in disk cache & live driver, zero `ffi` block).
  - Introduced compile-time-checked Blood `linear struct` RAII guards across VM state/pools (`pkg/web_js/vm_guards.blood`), live Tier-2 register sessions (`RegSession` in `pkg/web_js/regvm.blood`), and Wasm zero-copy linear memory lending (`WasmMemLendGuard` / `WasmHostPauseGuard` in `pkg/wasm_js/wasm_js.blood`).
  - Migrated native dispatch to the two-level exhaustive `NativeFn` enum (`pkg/web_js/native_ids.blood`) and unified internal object storage into typed `ObjSlot` (`pkg/web_js/heap.blood`, `heap_obj.blood`, `heap_gc.blood`).
  - Parameterized the Wasm interpreter over zero-cost `FuelPolicy` (`Unfueled` vs `Fueled`) and factored pure/cold opcodes into `pkg/wasm/exec_ops.blood`.
- [x] **Redesign Wave 2 — RegVM 1A+1B Parity, 4-Lane Testing & `pkg/verify` PBTs:**
  - Completed RegVM Phase 1A+1B synchronous ES2025 coverage (`try`/`catch`/`finally`, `class`/`extends`/`super`/`#private`, spread/rest, `for..of`/`for..in`, sync `using`, Annex B hoisting).
  - Established 4 explicit test lanes (`test-fast`, `test-budget`, `test-native`, `test-aot`) and `@tag("budget")` `@budget(max_heap_allocs, max_buffer_copies)` regression gates (`pkg/web_js/budget_tests.blood`).
  - Added formal `pkg/verify` & `std.Tape` property, model-checking, differential, and `verify.breaks` mutation-gate suites (`verify_gc_slots_tests.blood`, `verify_nanval_json_tests.blood`, `verify_regvm_parity_tests.blood`, `verify_wasm_fuel_tests.blood`, `aot_verify_tests.blood`).
- [x] **Redesign Wave 3 — Module Decomposition & Deduplication:**
  - Split monolithic engines into domain modules (`vm_*.blood`, `regvm_*.blood`, `heap_*.blood`, `lower_*.blood`, `es_intl*.blood`, `es_regexp*.blood`), driving baseline findings from **413 → 196** and duplication down to **0.18%**.
- [x] **Redesign Wave 4 — Zero Bandage Findings Workspace-Wide & Tier-0.5 Codegen Surge:**
  - Cleared all **196 / 196** remaining bandage findings across every package and tool (**0** errors, **0** warnings, **0** functions > 35 cognitive complexity, **0** code-duplication findings at **0.085%** duplication, zero new suppressions) across 9 disjoint tracks (`pkg/wasm`, `pkg/js_aot_core`, `tools/`, `bc_*`, core built-ins, arrays/buffers/ERM/iterators, RegExp/Proxy, Intl/Calendars/Temporal, and `tier05_*`).
  - Ratcheted `bandage-baseline.json` to **0 findings**, tightened `bandage.toml` duplication threshold to **1.0%**, and promoted `dev verify` + CI bandage checks to `--fail-on warn`.
  - Outlined cold Tier-0.5 numeric slow paths with `@cold` (`num_loop_exec_mixed` code size 13.9 KB → 4.7 KB), winning **-2.09%** cycles on `js-bench --suite` and **-3.44%** cycles on `js-bench --realworld` with 100% Test262 parity.

---

## Wave 5 — High-Leverage Acceleration, Snapshots, Off-Thread OSR & `wasm32` (Shipped in `blood-js`)

- [x] **5A — 4-Way `ChainIc`, O(1) `MicrotaskRing` & `heap_shape` Tuning:**
  - Upgraded Tier-0.5 self-validating `ChainIc` to 4-way associative (inline `w0` hit path + out-of-line `w1..w3` probe, `-27.95%` and `-99.64%` IC misses on 4-shape polymorphic proto churn), replaced `Vm.microtasks` with O(1) power-of-2 `MicrotaskRing` (`pkg/web_js/vm_microtask_ring.blood`), and tuned `heap_shape.blood` (hoisted dict-conversion meta lookup, in-place tombstone compaction, immutable plain-shape `EnumCache` fast paths) — winning `-2.71%` min / `-2.89%` med on `js-bench --suite` and `-2.76%` min / `-4.43%` med on `js-bench --realworld`.
- [x] **5B — Extended Watermark Bump Nursery & Budgeted Incremental Tri-Color GC:**
  - Extended watermark bump nursery + O(1) tail truncation to `Promise`, `Map`, `Set`, and `RegExp` arenas alongside `Object`/`Array`; added budgeted incremental tri-color mark-sweep (`pkg/web_js/heap_gc_inc.blood`: `gc_start_incremental`, `gc_step`, `gc_finish_incremental`) with Dijkstra insertion write barriers, allocate-black protection, and linear-time ephemeron fixpoint; verified with formal `pkg/verify` state-machine exploration, STW bit-exact parity, and `verify.breaks` mutation gates (`verify_gc_inc_tests.blood`).
- [x] **5C — Pure-Blood `fdlibm`, `BJSS` v1 Checksummed Snapshots & Conservative Lazy PreParser:**
  - **5C-1 (`es_fdlibm.blood`):** Pure-Blood IEEE-754 transcendental `Math.*` + `js_pow` (incl. 1280-bit Payne-Hanek trig reduction, ≤1 ULP, **327/327 = 100%** Test262 `test/built-ins/Math/`, zero libm FFI).
  - **5C-2 (`snapshot.blood`):** Versioned `BJSS` v1 binary VM snapshot container with 4-way Slicing-by-8 Castagnoli `CRC32C`, full quiescent `Vm`/`Heap`/`LazyFnDesc` serialization, bounds-checked untrusted-input validation + 300-trial `pkg/verify` fuzzing (**1.53×** faster startup over cold `Vm.new()`, **2.34×** faster pre-warmed bundle restore).
  - **5C-3 (`bc_preparser.blood`):** Conservative zero-AST lazy PreParser with up-front early-error validation and on-demand `Chunk` materialization (**2.42×** faster `parse_ms` on `--realworld`, **1.55×** on `--suite`, **40,839/40,839** Test262 `es2025-core` & **1,074/1,074** `annexB`).
- [x] **5D — Immutable IC Feedback Snapshots, Multi-Exit OSR, PEA, OSR SIMD & Off-Thread Async Tier-2 (`pkg/js_aot_core`, `pkg/js_blood_aot`):**
  - Added immutable `Portable` `IcFeedbackSnapshot` / `ChunkCompileSnapshot` with BLAKE3-256 hashing and canonical multi-backedge OSR loop discovery (`pkg/js_aot_core/feedback.blood`), multi-exit `OsrExit` deopt maps, local-object PEA scalarization + `t2_fold_unbox_box`, and OSR-aware `std.simd.f64x4` vectorization.
  - Added structured-concurrency off-thread Tier-2 compiler (`pkg/js_blood_aot/async_compiler.blood`) over `std.tasks` + `std.sync.Channel` + `std.sys.Env.Fixed` with per-worker isolated DB cache slots, mutator-only `dlopen`, non-blocking OSR promotion, and deadlock-free `Tasks.Deterministic`/`wasm32` inline fallback.
- [x] **5E — `SandboxHost` & Zero-Import `wasm32-unknown-unknown` `cdylib` (`pkg/web_js/sandbox.blood`, `pkg/web_js_wasm32`):**
  - Shipped pure `caps: []` `SandboxHost` (`max_steps`, `max_memory_bytes`, `deadline_ms`, virtual `clock_ms`, deterministic SplitMix64 PRNG, console capture, structured `SandboxTrap`, and `pkg/verify` determinism/isolation tests).
  - Shipped zero-import `pkg/web_js_wasm32` `cdylib` (`caps: []`, `0` imports, `16` exports, `6.28 MB` `--opt-z`, verified self-hosted inside `pkg/wasm`, `dev wasm32-build`, CI `slow-aot` lane).
- [ ] **External Downstream Cutover (`adonm/blood-web`):**
  - Cut `adonm/blood-web` over to consume `adonm/blood-js` (`pkg/web_js`, `pkg/wasm`, `pkg/wasm_js`, `pkg/js_blood_aot`) directly via git dependency.