# blood-js

[![BloodPkg](https://bloodpkg.org/badge/adonm/blood-js.svg)](https://bloodpkg.org/pkg/adonm/blood-js/)

Standalone pure-Blood JavaScript engine, opt-in Tier-2 AOT compiler, and WebAssembly runtime extracted from `adonm/blood-web` v0.14.0.

**Status:** unreleased — **100% Test262 conformance** across ES2025 core, Temporal, ECMA-402 Intl, Annex B, ES Modules, Atomics/SAB, ShadowRealm, and Hashbang.

- **`pkg/web_js`** — ES2025 bytecode compiler with conservative lazy PreParser, NaN-boxed 3-address register VM (Tier 0/0.5 with 4-way `ChainIc` & O(1) `MicrotaskRing`), watermark bump nursery + budgeted incremental tri-color GC, pure-Blood IEEE-754 `fdlibm`, `BJSS` v1 checksummed VM snapshots, `SandboxHost`, typed `ObjSlot` / `NativeFn`, linear RAII guards, and generic `HostBridge`. Pure Blood: `caps: []`, zero `unsafe`, zero `extern`/`ffi`, no DOM/CSSOM/browser dependencies.
- **`pkg/web_js_wasm32`** — zero-import `wasm32-unknown-unknown` `cdylib` export surface over `web_js` + `js_aot_core` (self-hosted inside `pkg/wasm`). `caps: []`, zero `unsafe`, zero `extern`, zero C sources.
- **`pkg/js_aot_core`** — pure Tier-2 immutable IC feedback snapshots + JS/RegIR → CFG-SSA → AV/PEA/OSR-SIMD → safe Blood compiler pipeline. `caps: []`, zero `unsafe`, zero FFI, `wasm32`-ready, VM-testable.
- **`pkg/js_aot_dl`** — minimal isolated FFI leaf (`loader.blood` + `c/dl_loader.c`: `dlopen`/`dlsym`/`dlclose`, no W^X `mprotect`), `caps: []`, zero workspace deps.
- **`pkg/js_blood_aot`** — opt-in Tier-2 LLVM `-O3` disk-cached `cdylib` driver, static AOT builder, and off-thread async `Tier2Engine` connecting `web_js`, `js_aot_core`, and `js_aot_dl`. Zero `unsafe`, zero `ffi` block.
- **`pkg/wasm`** — self-contained pure-Blood WebAssembly runtime (`FuelPolicy`-monomorphized interpreter + Blood emission), `caps: []`, zero `unsafe`, zero FFI.
- **`pkg/wasm_js`** — pure W3C WebAssembly ↔ JS API bridge with zero-copy `WasmMemLendGuard` memory lending (`caps: []`, zero `unsafe`, zero FFI).

## Verified 100% Test262 Conformance

| Suite | Pass / Total | Rate |
|---|---|---|
| `es2025-core` | 40,839 / 40,839 | **100%** |
| `Temporal` | 4,628 / 4,628 | **100%** |
| `intl402` | 3,436 / 3,436 | **100%** |
| `annexB` | 1,074 / 1,074 | **100%** |
| `module-code` | 601 / 601 | **100%** |
| `atomics-sab` | 511 / 511 | **100%** |
| `annex-b-builtins` | 151 / 151 | **100%** |
| `shadow-realm` | 61 / 61 | **100%** |
| `hashbang` | 29 / 29 | **100%** |
| `intl402-smoke` | 24 / 24 | **100%** |
| `smoke` / `modules-smoke` | 12 / 12 & 12 / 12 | **100%** |

See [conformance/README.md](conformance/README.md) and [ROADMAP.md](ROADMAP.md) for manifests and runner usage.

## Packages

| Directory | Package | Version | `caps` | `test_caps` | Dependencies | Notes |
|---|---|---|---|---|---|---|
| `pkg/web_js` | `web_js` | `0.1.0` | `[]` | — | `regex`, `cache` (`.Blood`); `verify` (`test_deps`) | ES2025 compiler + RegVM/StackVM (`tier 0`/`0.5`), generic `HostBridge`; pure Blood, zero `unsafe`, zero FFI. |
| `pkg/js_aot_core` | `js_aot_core` | `0.1.0` | `[]` | — | `web_js`; `verify` (`test_deps`) | Pure Tier-2 AOT pipeline: split `lower_*.blood`, SSA IR, verifier, AV/PEA/SIMD passes, safe Blood emitter; `wasm32`-ready. |
| `pkg/js_aot_dl` | `js_aot_dl` | `0.1.0` | `[]` | `[.Env, .Fs]` | `[]` | Minimal isolated `dlopen`/`dlsym`/`dlclose` FFI leaf: single `extern service Tier2Loader` in `loader.blood`, `c/dl_loader.c` plus `libdl` on Linux. |
| `pkg/js_blood_aot` | `js_blood_aot` | `0.1.0` | `[.Env, .Fs, .Process, .Scheduler]` | `[.Stdio]` | `web_js`, `js_aot_core`, `js_aot_dl` | Opt-in Tier-2 AOT driver: LLVM `-O3` content-addressed disk cache, off-thread async `Tier2Engine`/OSR/deopt, static AOT build; zero `unsafe`, zero `ffi`. |
| `pkg/wasm` | `wasm` | `0.1.0` | `[]` | `[.Fs, .Process, .Env, .Stdio]` | `[]` | Wasm 1.0 + sign-ext + non-trapping f2i + bulk-memory + multi-value + ref types + SIMD128 + tail calls + multi-memory; `FuelPolicy` interpreter & Blood emission. |
| `pkg/wasm_js` | `wasm_js` | `0.1.0` | `[]` | — | `web_js`, `wasm` | Pure W3C WebAssembly JS API bridge with O(1) zero-copy `std.mem.replace` linear memory lending; zero `unsafe`, zero FFI. |
| `pkg/web_js_wasm32` | `web_js_wasm32` | `0.1.0` | `[]` | `[.Env, .Fs, .Process]` | `web_js`, `js_aot_core`; `wasm` (`test_deps`) | Zero-import `wasm32-unknown-unknown` `cdylib` ABI over `web_js` + `js_aot_core`; zero `unsafe`, zero `extern`, self-hosted in `pkg/wasm`. |

Pure packages (`web_js`, `js_aot_core`, `wasm`, `wasm_js`, `web_js_wasm32`) declare `caps: []`, contain zero `unsafe`, zero `extern`, and no native `ffi` imports. Only the isolated `js_aot_dl` leaf crosses FFI, and `js_blood_aot` stays strictly opt-in. `dev audit-safety` enforces these invariants.

## Tools

| Directory | Package | Entry | Caps | Purpose |
|---|---|---|---|---|
| `tools/dev` | `dev` | `dev.main` | `[.Env, .Fs, .Process, .Stdio, .Clock]` | Workspace CLI: `fetch`, `check`, `lint`, `test-fast`/`test-budget`/`test-native`/`test-aot`/`test-all`, `audit-safety`, `quality`/`quality-baseline`, `bench-build`/`bench`/`bench-all`, `verify`, `test262`. |
| `tools/js-cli` | `js_cli` | `js_cli.main` | `[.Env, .Fs, .Stdio]` | Standalone `web_js.Vm` Script & ES Module evaluator (with live `wasm_js`): `[file...]`, `--js-file`, `--js-prelude`, `--prelude-str`, `-e`/`--eval`, `--stdin`, `-m`/`--module`, `--max-instructions`, `--console`, `--print-result`, `--time`, `--version`. |
| `tools/js-bench` | `js_bench` | `js_bench.main` | `[.Env, .Fs, .Process, .Stdio]` | 12 pure-JS core workloads, 8 real-world workloads, differential fuzzer (Tier-0 vs Tier-2 vs optional Node), comparative harness (Node/Bun/Deno/QJS), Tier-2 AOT driver. |
| `tools/test262` | `test262_runner` | `test262_runner.main` | `[.Env, .Fs, .Process, .Stdio]` | Parallel Test262 Script & ES Module runner with pinned conformance manifests ([conformance/README.md](conformance/README.md)). |

```sh
blood pkg fetch
blood --frozen build --dev js_cli.main -o .tmp/js-cli
./.tmp/js-cli --prelude-str 'let x = 40' --eval 'x + 2' --print-result
```

Preludes run before the other scripts in one VM. Within each group, inputs run in argument order, with a separate instruction budget for each script. A file read, parse, or execution error returns a nonzero exit.

## HostBridge and generic host values

`pkg/web_js/host.blood` defines the open service `HostBridge` (default layer `HostBridge.None`) with 21 hooks:

- **Callable/native boundary:** `call_host_native`, `host_on_missing_global`, `host_lookup_global_fallback`.
- **Exotic object protocol:** `host_get_member`, `host_set_member`, `host_delete_prop`, `host_has_prop`, `host_enum_keys`, `host_get_own_prop_desc`, `host_define_prop`, `host_get_proto`, `host_set_proto`, `host_to_string_tag`, `host_iter_values`.
- **Engine/host events:** `host_on_array_mutated`, `host_load_module`, `host_run_microtask`, `host_post_microtask_checkpoint`, `host_report_uncaught_error`, `host_drain_event_loop`, `host_collect_gc_roots`.

Host objects are opaque `Value.Host(HostKind, HostId)` pairs (`HostKind` in `0..7`, opaque `HostId`, NaN-box tags `0xFFF8_0005..000C`), with expando properties keyed by `(HostKind, HostId)` in `vm.host_extra_props`. Standalone execution uses `HostBridge.None`; Vixen's `pkg/web_runtime` owns DOM/CSSOM compatibility via its `WebHostLayer`.

## Consuming via Git

Tags `v0.1.0` through `v0.6.0` still refer to the original standalone `js` package. Until the extracted workspace is released, pin a commit:

```sh
rev=<commit-sha>
blood pkg add github:adonm/blood-js --rev "$rev" --path pkg/web_js
# Pure Tier-2 IR/optimizer/Blood-emitter (caps: [], zero FFI, wasm32-ready):
blood pkg add github:adonm/blood-js --rev "$rev" --path pkg/js_aot_core
# Live Tier-2 AOT is opt-in (FFI isolated in js_aot_dl; Blood requires --allow-ffi on edges leading to FFI):
blood pkg add github:adonm/blood-js --rev "$rev" --path pkg/js_aot_dl --allow-ffi
blood pkg add github:adonm/blood-js --rev "$rev" --path pkg/js_blood_aot --caps .Env --caps .Fs --caps .Process --caps .Scheduler --allow-ffi
```

Minimal API:

```blood
let vm = web_js.Vm.new()
let value = vm.eval_standalone("1 + 2")?
```

`js_blood_aot` has zero `ffi` block of its own and requires `caps: [.Env, .Fs, .Process, .Scheduler]` plus `allow_ffi: true` on the dependency edge; `js_aot_dl` isolates the `dlopen` FFI boundary (`js_aot_dl.Tier2Loader`). Clang/LLVM must be on `PATH` at runtime to compile cached `cdylib` artifacts.

## Verification & 4 Test Lanes

Use Blood v0.0.26, Clang 16+, and bandage v0.2.1 on `PATH`.

```sh
blood pkg fetch
blood --frozen build --dev dev.main -o .tmp/blood-js-dev
./.tmp/blood-js-dev verify
```

| Lane | Command | Scope |
|---|---|---|
| **Fast / VM** | `dev test-fast` | `BLOOD_TEST_VM=1` across all 5 pure packages (`web_js`, `wasm`, `wasm_js`, `js_aot_core`, `web_js_wasm32`), including `pkg/verify` PBT/differential suites (skips `slow-aot` & `budget`). |
| **Budget** | `dev test-budget` | Native `--engine native --tag budget pkg/web_js` enforcing `@budget(max_heap_allocs, max_buffer_copies)` hot-path gates. |
| **Native / Tools** | `dev test-native` | `tools/dev`, `tools/js-cli`, `tools/js-bench`, `tools/test262` (skips `slow-aot`). |
| **AOT** | `dev test-aot` | `pkg/js_aot_dl` + `pkg/js_blood_aot` (incl. multi-threaded off-thread OSR) + `@tag("slow-aot")` tests in `pkg/wasm`, `pkg/web_js_wasm32` (self-hosted `wasm32` build), and `tools/js-bench` (requires Clang/LLVM/`lld`). |

Additional commands:

```sh
./.tmp/blood-js-dev test-all            # fast + budget + native + AOT lanes
./.tmp/blood-js-dev audit-safety        # package purity & FFI boundary audit
./.tmp/blood-js-dev bench-build --release
./.tmp/blood-js-dev bench --suite
./.tmp/blood-js-dev bench --realworld
./.tmp/blood-js-dev bench-all --tier2   # core + realworld suites with AOT
./.tmp/blood-js-dev bench --compare --engines blood-release,node --rounds 1 --iters 1 --warmup 0
```

Platform support: Linux and macOS for the pure packages and AOT (macOS uses libSystem `dlopen`); Windows is deferred for AOT. `wasm`, `wasm_js`, `js_aot_core`, and `web_js` are portable Blood.

## Provenance

Seeded from `adonm/blood-web` tag `v0.14.0` (`a366c3ea352b6d8554cdfc55ffdf3eea86898127`), Apache-2.0. Sources were extracted with package/namespace renames (`js` → `web_js`, `pkg/js-blood-aot` → `pkg/js_blood_aot`), genericization of `HostBridge` to `Value.Host(HostKind, HostId)`, and removal of DOM-coupled benchmark workloads. See [LICENSE](LICENSE), [THIRD_PARTY.md](THIRD_PARTY.md), and [ARCHITECTURE.md](ARCHITECTURE.md).