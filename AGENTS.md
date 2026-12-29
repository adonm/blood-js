# blood-js

A standalone pure-Blood JavaScript engine (`pkg/web_js`), strictly-layered opt-in Tier-2 LLVM AOT compiler (`pkg/js_aot_core`, `pkg/js_aot_dl`, `pkg/js_blood_aot`), WebAssembly runtime (`pkg/wasm`), and pure W3C WebAssembly↔JS bridge (`pkg/wasm_js`).

## Rules

- **Clean-room from standards.** Implement from ECMA-262, ECMA-402, TC39 proposals, and W3C WebAssembly specs. Do not copy, translate, or link code from V8, SpiderMonkey, JavaScriptCore, QuickJS, Wasmtime, or other engines. Blood's `std` and workspace packages are fine.
- **Pure core stays `caps: []` and zero `unsafe`.** `pkg/web_js`, `pkg/wasm`, `pkg/wasm_js`, and `pkg/js_aot_core` must declare `caps: []`, contain zero `unsafe`, zero `extern`, and zero `ffi`. Only the isolated `pkg/js_aot_dl` leaf crosses FFI (via `c/dl_loader.c` + `loader.blood`); `pkg/js_blood_aot` has zero FFI and stays strictly opt-in.
- **Never trap on untrusted input.** Malformed JS, RegExp patterns, JSON, Intl tags, Temporal strings, and Wasm binaries are normal input — never panic or abort the process. Bound recursion, instruction fuel, and allocation sizes, and use checked access whenever input controls an index.
- **Zero-copy ownership across boundaries.** Prefer `std.mem.replace` to lend `Vec<u8>` / stores / buffers in O(1) across `web_js` ↔ `wasm_js` ↔ host layers rather than cloning or copying linear memory.
- **Keep `HostBridge` DOM-free and zero-park.** `pkg/web_js` must never import or name DOM/CSSOM/HTML/browser concepts. Host values remain opaque `Value.Host(HostKind, HostId)` and microtask kinds remain opaque `u32`. Hot host coercion and GC root collection paths must avoid allocating dummy host states or parking/swapping `Vm`.
- **Small, surgical changes.** Write the shortest clear code that passes the spec and tests. Avoid speculative abstractions. Mark any intentional bounded shortcut with `// shortcut: <limit>, <when to upgrade>`.
- **No teammate names** in tests, fixtures, or comments.

## Layout

| Path | Namespace | Caps | Purpose |
|---|---|---|---|
| `pkg/web_js/` | `web_js` | `[]` | ES2025+ lexer/parser/bytecode compiler, NaN-boxed Register & Stack VM, GC, builtins, Modules/TLA, Temporal, Intl (ECMA-402), ShadowRealm, Atomics/SAB, Annex B, `HostBridge`, `WasmBridge` |
| `pkg/wasm/` | `wasm` | `[]` | WebAssembly 1.0 + SIMD128 + ref types + tail calls + extended-const + multi-memory decoder, validator, interpreter, and pure-Blood AOT emitter (`emit_blood`) |
| `pkg/wasm_js/` | `wasm_js` | `[]` | Pure-Blood `LiveWasmBridge` connecting `web_js.WasmBridge` to `pkg/wasm` |
| `pkg/js_aot_core/` | `js_aot_core` | `[]` | Pure `caps: []` Tier-2 JS/RegIR → SSA → AV/PEA/SIMD → safe Blood emitter (zero FFI, `wasm32`-ready, VM-testable) |
| `pkg/js_aot_dl/` | `js_aot_dl` | `[]` | Minimal isolated `dlopen`/`dlsym`/`dlclose` FFI leaf (`loader.blood` + `c/dl_loader.c`, zero workspace deps) |
| `pkg/js_blood_aot/` | `js_blood_aot` | `[.Env, .Fs, .Process]` | Opt-in Tier-2 disk-cached `cdylib` driver & live `Tier2Engine` connecting `web_js`, `js_aot_core`, and `js_aot_dl` (zero FFI) |
| `tools/js-cli/` | `js_cli` | `[.Env, .Fs, .Stdio]` | Standalone JS Script & ES Module CLI evaluator with live WebAssembly |
| `tools/test262/` | `test262_runner` | `[.Env, .Fs, .Process, .Stdio]` | Parallel TC39 Test262 runner (`--manifest`, `--path`, `--jobs`, `--json`) |
| `tools/js-bench/` | `js_bench` | `[.Env, .Fs, .Process, .Stdio]` | Pure-JS core & real-world benchmarks, Tier-0/Tier-2 differential fuzzer |
| `tools/dev/` | `dev` | `[.Env, .Fs, .Process, .Stdio, .Clock]` | Workspace dev CLI (`check`, `lint`, `test*`, `audit-safety`, `quality`, `test262`) |
| `conformance/` | — | — | Pinned Test262 manifests (`es2025-core.txt`, `smoke.txt`, `atomics-sab.txt`, `annex-b-builtins.txt`, `shadow-realm.txt`, `hashbang.txt`, `intl402-smoke.txt`, `modules-smoke.txt`) |

## Commands

- **Inner loop (fast VM lane for pure packages):**
  - `BLOOD_TEST_VM=1 ~/.blood/bin/blood --frozen test --skip-tag slow-aot --skip-tag budget pkg/web_js/`
  - `BLOOD_TEST_VM=1 ~/.blood/bin/blood --frozen test --skip-tag slow-aot pkg/wasm/ pkg/wasm_js/ pkg/js_aot_core/`
  - `~/.blood/bin/blood --frozen test --skip-tag slow-aot tools/`
  - Single file or filter: `BLOOD_TEST_VM=1 ~/.blood/bin/blood --frozen test pkg/web_js/es_intl_tests.blood`
- **Native lanes (allocation/copy budgets & AOT):**
  - `~/.blood/bin/blood --frozen test --engine native --tag budget pkg/web_js/` (enforces `@budget(max_heap_allocs, max_buffer_copies)` via `std.rt`)
  - `~/.blood/bin/blood --frozen test pkg/js_aot_dl/ pkg/js_blood_aot/`
  - `~/.blood/bin/blood --frozen test --tag slow-aot pkg/wasm/ tools/js-bench/`
- **Finish gate (run once before committing):**
  - `~/.blood/bin/blood --frozen check`
  - `~/.blood/bin/blood --frozen lint`
  - `bandage audit` (0 new errors; keep dead code, unused fields, and duplication clean)
- **Test262 conformance (build release binary once, keep separate from dev builds):**
  - `~/.blood/bin/blood --frozen build --release -o /tmp/opencode/blood-js-test262 tools/test262/`
  - `/tmp/opencode/blood-js-test262 --corpus /tmp/opencode/js-engine-eval/test262 --manifest conformance/es2025-core.txt --jobs 12`
  - `/tmp/opencode/blood-js-test262 --corpus /tmp/opencode/js-engine-eval/test262 --path test/intl402/ --jobs 12` (trailing `/` required for directories)

## Blood Idioms & Gotchas

- **Enum payloads cannot be mutated in place.** Store mutable state in struct fields or an indexed pool addressed by a `Copy` handle (`ObjId`, `ArrId`, `FnId`, `StrId`).
- **`match` and `is` bind views.** Clone or copy values out of a `view` before mutating the owning container (`s.clone()`, `.to_owned()`).
- **Zero-copy moves.** Use `std.mem.replace(mut slot, empty)` to move vectors/buffers out of structs or `Mutex` state without cloning.
- **Avoid `needless_clone` and `swappable_str_params` lints.** Pass borrowed `str` directly to read-only parameters; group 4+ related string arguments into a small named struct.
- **Fake test layers & linear temp dirs.** Prefer fake test layers (`std.sys.MemFs()`, `std.sys.Env.Test`, `std.sys.Clock.Test`, `std.sys.Stdio.Capture`) for unit tests; when a test needs real OS files or subprocesses, use `std.r#test.TempDir.with_prefix(...)` + `defer std.r#test.TempDir.close_quiet(move temp)` so tests never leak under `/tmp`.
- **Typed `NativeFn` & legacy `NAT_*` IDs.** Prefer adding typed variants to `NativeFn` in `pkg/web_js/native_ids.blood` (`Host`, `Module`, `ShadowRealm`, `Atomics`, and future migrated domains). Check `pkg/web_js/native_ids.blood` before touching legacy `NAT_*` ranges (e.g., `NAT_TEMPORAL` occupies `286..=299`).
