# blood-js Roadmap

`blood-js` is a standalone pure-Blood (**zero `unsafe`**, pure `caps: []` core packages) JavaScript engine, opt-in Tier-2 AOT compiler, and WebAssembly runtime extracted from `adonm/blood-web` (`v0.14.0`).

Our twin north stars:
1. **Standards Conformance:** 100% TC39 Test262 across ES2025 Core, ES Modules + TLA + Import Attributes, TC39 Temporal, ECMA-402 Intl (including Intl↔Temporal), ShadowRealm, Atomics/SAB, Hashbang, and Annex B; plus W3C WebAssembly 1.0 + modern proposals + JS API.
2. **Pure-Blood Engineering & Performance:** Strictly `caps: []`, zero `unsafe`, zero FFI across `pkg/web_js`, `pkg/js_aot_core`, `pkg/wasm`, and `pkg/wasm_js`; isolated `dlopen` FFI leaf (`pkg/js_aot_dl`); never trap on untrusted JS/Wasm input; zero-copy `std.mem.replace` ownership lending across boundaries; competitive Tier-0 VM + opt-in Tier-2 LLVM `-O3` AOT (`pkg/js_blood_aot`).

---

## Completed Milestones (Waves 1–3)

### Wave 1 — Foundation & Core Specs (Merged to `main`)
- **`pkg/web_js` Core Extraction:** Pure `caps: []` ES2025 compiler + NaN-boxed Register VM + 21-hook `HostBridge` service, hitting **40,839 / 40,839 (100%)** on `conformance/es2025-core.txt`.
- **Annex B Built-ins, Atomics/SAB, ShadowRealm & Intl v1:** Initial `es_annex_b.blood`, `Atomics`/`SharedArrayBuffer` (`511/511`), `ShadowRealm`, and `Intl` namespace.
- **W3C WebAssembly JS API & `pkg/wasm_js` Bridge:** Pure `caps: []` `WasmBridge` service in `pkg/web_js` + `LiveWasmBridge` in `pkg/wasm_js` + reference types (`funcref`/`externref`, `table.*`) in `pkg/wasm`.
- **`tools/js-cli` & `tools/test262`:** Standalone script + ES module CLI runner and parallel Test262 runner with manifest support.

### Wave 2 — Hashbang Grammar, Module Runner & AOT Hardening (Merged to `main`)
- **Hashbang Grammar (`29/29` Test262)**, **Test262 ES module loader**, and **Tier-2 AOT hardening**.

### Wave 3 — Full Spec Surge & Tooling Expansion (Merged at `b6e3508`, 317/317 workspace tests)
- **TC39 Temporal (`feat/wave3-temporal`):** **4,628 / 4,628 (100%)** `test/built-ins/Temporal/` conformance (`Instant`, `PlainDate`, `PlainTime`, `PlainDateTime`, `PlainYearMonth`, `PlainMonthDay`, `ZonedDateTime`, `Duration`, `Now`).
- **ECMA-402 Intl (`feat/wave3-intl402-conformance`):** **1,296 / 1,296 (100%)** non-Temporal `test/intl402/` conformance (`Locale`, `NumberFormat`, `DateTimeFormat`, `Collator`, `PluralRules`, `ListFormat`, `RelativeTimeFormat`, `Segmenter`, `DisplayNames`, `DurationFormat`, 595-entry IANA tzdb, lunisolar calendars, multi-realm setup).
- **ES Modules, TLA & Import Attributes (`feat/wave3-modules-tla`):** **1,005 / 1,005 (100%)** `dynamic-import`, **154 / 154 (100%)** `import` + `export` + `import.meta`, **598 / 601 (99.5%)** `module-code` (TLA, JSON modules, `import defer`, cyclic graphs).
- **ShadowRealm 100% (`feat/wave3-shadow-realm-100`):** **64 / 64 (100%)** `test/built-ins/ShadowRealm/`.
- **Annex B RegExp (`feat/wave3-annex-b-regexp`):** Legacy `RegExp.$1..$9`/static accessors and Annex B pattern syntax (**748 / 1,074** full `test/annexB/`, **151 / 151** `annex-b-builtins`).
- **WebAssembly Proposals (`feat/wave3-wasm-proposals`):** Tail calls (`return_call`, `return_call_indirect`), extended constant expressions, and multi-memory across `decode`, `validate`, `exec`, and `emit_blood`.
- **Live `js-cli` Wasm & Error Formatting (`feat/wave3-js-cli-wasm`):** Live `wasm_js` runtime, Wasm↔JS re-entrancy, `--time`, and formatted JS error reporting.
- **Tier-2 AOT Expansion (`feat/wave3-aot-expand`):** Expanded CFG-SSA lowering, `Math.*` builtins, abstract-value (AV) passes, and string transforms (`49/49` native tests).
- **Test262 Harness (`feat/wave3-test262-harness`):** `CanBlock` flags, `$262.agent`, `--path` filtering, and expanded conformance manifests (`smoke`, `shadow-realm`, `hashbang`, `annex-b-builtins`, `atomics-sab`, `intl402-smoke`, `modules-smoke`).

---

## Wave 4 — Hemoglobin-Informed Engine Excellence & Spec Closure (In Progress)

Informed by clean-room pure-Blood browser engineering patterns (zero-copy ownership lending, lazy non-reentrant stack capture, zero-park host boundaries, and strict never-trap-on-input safety):

- [ ] **4A — Intl↔Temporal Integration (`feat/wave4-intl-temporal`):**
  - Close the remaining **1,801 / 3,436** `test/intl402/` failures (`1,741` `test/intl402/Temporal/`, `58` `DateTimeFormat`, `2` `DurationFormat`).
  - Wire `Temporal` types (`Instant`, `PlainDate`, `PlainTime`, `PlainDateTime`, `PlainYearMonth`, `PlainMonthDay`, `ZonedDateTime`, `Duration`) into `Intl.DateTimeFormat` (`format`, `formatToParts`, `formatRange`, `formatRangeToParts`, `toLocaleString`), `Intl.DurationFormat`, non-ISO calendars (`gregory`, `hebrew`, `islamic-*`, `japanese`, `roc`, `buddhist`, `persian`, `indian`, `ethiopic`, `coptic`, `chinese`, `dangi`), and IANA time zones.
- [ ] **4B — Real `.stack` Traces, `Error.captureStackTrace` & `Error.prepareStackTrace` (`feat/wave4-error-stack-traces`):**
  - Capture real JS call frames (function/method name, script/module source name, line/column offsets) from `RegVM` and `StackVM` onto `Error` instances at construction time without eager string building.
  - Format `.stack` lazily on first read (preserving post-`super()` `name`/`message` mutations), implement `Error.stackTraceLimit` (default `10`), `Error.captureStackTrace(target, constructorOpt)`, and V8-compatible `Error.prepareStackTrace(error, structuredStackTrace)` with `CallSite` objects (`getFunctionName`, `getFileName`, `getLineNumber`, `getColumnNumber`, `getTypeName`, `getMethodName`, `isNative`, `isConstructor`, `isToplevel`, `isEval`, `isAsync`, `toString`).
  - Enforce a re-entrancy guard (`preparing_stack`) and provide a pure non-script-executing `format_error_stack_host` path so console/host/debugger formatting never triggers user `prepareStackTrace` hooks.
- [ ] **4C — Zero-Copy Wasm Linear Memory Lending (`feat/wave4-wasm-zero-copy-lend`):**
  - Replace O(N) `copy_from_slice` full-memory copies across JS↔Wasm calls in `pkg/wasm_js/wasm_js.blood` with O(1) `std.mem.replace` lending of the backing `Vec<u8>` between `vm.heap.array_buffers[bidx].bytes` and `store.memories[midx].data`.
  - Handle re-entrant Wasm→JS→Wasm host calls cleanly (hand memory back before invoking imported JS functions, reclaim on return) and ensure `WebAssembly.Memory.prototype.grow` detaches old `ArrayBuffer` views and updates backing storage without stale copies.
- [ ] **4D — `HostBridge` GC Roots & Zero-Park Ergonomics (`feat/wave4-hostbridge-gc-zeropark`):**
  - Ensure `host_collect_gc_roots` reliably traces both host-owned handles and `wasm_js` JS callback/buffer roots across minor nursery and full GC (`vm.blood` + `regvm.blood` + `WasmHostBridge`), even when `WasmHostBridge` wraps `HostBridge.None` or an outer host layer.
  - Add zero-park primitive coercion fast paths (`to_string_fast`, `to_number_fast`, `to_bool_fast`) and a lightweight `HostRootTable` / host-slot helper on `Vm` so embedders (`blood-web`, `js-cli`, `wasm_js`) avoid dummy state allocations or `Vm` parking swaps on hot host/DOM calls.
- [ ] **4E — Annex B Language/Built-ins & Source-Phase Imports (`feat/wave4-annexb-and-source-phase`):**
  - Close the remaining **3 / 601** `test/language/module-code/` failures (`source-phase-import` re-export bindings & ambiguous export checks → **601 / 601 = 100%**).
  - Drive `test/annexB/` from **748 / 1,074 (69.6%)** toward **100%**: Annex B.3.3 block-level function declaration hoisting (`eval-code`, `function-code`, `global-code`), HTML comments (`<!--`, `-->`) in script & `Function` bodies, `for-in` initializers, labelled function declarations, and Annex B built-ins edge cases.

---

## Wave 5 — High-Leverage Acceleration, Snapshots, `wasm32` & `blood-web` Cutover

- [ ] **5A — Tier-0 Mutator, Shapes & Strings Surge:**
  - O(1) ring-buffer microtask queue (replacing O(n²) `try_remove(0)`), immutable shared closure templates on `Chunk` (eliminating per-closure `params`/`source_text` clones), dictionary-mode objects (~24 keys / 4 deletes), `StrId → AtomId` memo, `Float64Array` `load_u64_le`/`store_u64_le`, inline 6-byte immediate ASCII strings + zero-copy `SlicedString`, and unified 4-way `ChainIc` + `EnumCache`.
- [ ] **5B — Watermark Bump Nursery & Linear Ephemerons:**
  - Uniform young-generation flags & write barriers across objects/arrays/promises/maps/sets, O(1) nursery reset, inline first-reaction `Promise` arena, Hayes/sfink linear ephemeron table for `WeakMap`/`WeakSet`, and budgeted incremental `gc_step`.
- [ ] **5C — `BJSS` v1 Snapshots, Lazy PreParser & `fdlibm`:**
  - Versioned checksummed (`CRC32C`) startup/quiescent snapshot container for ≥10× faster `Vm.new()` startup with forward-compatible format evolution tests; conservative PreParser lazy compilation; pure-Blood `fdlibm` cross-arch `Math.*`.
- [ ] **5D — Tier-2 AOT Generalization & Off-Thread OSR (`pkg/js_blood_aot`):**
  - Immutable Tier-0 IC feedback snapshot → CFG-SSA `T2IR` with `deopt_id` frame states, widening/narrowing `AV` range analysis, Partial Escape Analysis (PEA) scalar replacement, loop/SLP `std.simd` vectorization, and canonical-header OSR.
- [ ] **5E — `SandboxHost`, `wasm32` Target & `blood-web` Cutover:**
  - `SandboxHost` (`maxSteps`, `maxMemoryBytes`, `deadline_ms`, virtual clock/PRNG, structured `SandboxTrap`), split wasm-safe `aot_core` from `c/dl_loader.c`, ship zero-import `wasm32-unknown-unknown` `cdylib`, and cut `adonm/blood-web` over to consume `adonm/blood-js` (`pkg/web_js`, `pkg/wasm`, `pkg/wasm_js`, `pkg/js_blood_aot`) directly.