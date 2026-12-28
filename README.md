# blood-js

Standalone extraction of the pure-Blood JavaScript engine (`web_js`), the opt-in Tier-2 AOT compiler (`js_blood_aot`), and the pure-Blood WebAssembly runtime (`wasm`) from `adonm/blood-web`.

**Status:** seeded; tooling, Test262 harness, benchmarks, bandage baseline, CI, and full docs are a follow-up. Not yet released.

## Packages

| Directory | Package | Version | `caps` | `test_caps` | Dependencies | Notes |
|---|---|---|---|---|---|---|
| `pkg/web_js` | `web_js` | `0.1.0` | `[]` | — | `regex`, `cache` (`.Blood`); `verify` (`test_deps`) | ES2025 bytecode compiler, NaN-boxed register VM (`tier 0`/`0.5`), generic `HostBridge`; pure Blood, zero `unsafe`, zero FFI. |
| `pkg/js_blood_aot` | `js_blood_aot` | `0.1.0` | `[.Env, .Fs, .Process]` | `[.Stdio]` | `web_js` | Opt-in Tier-2 JS/RegIR → pure safe Blood (`caps: []`) → LLVM `-O3` disk-cached `cdylib`/static AOT compiler. Single `extern service Tier2Loader` in `loader.blood`; FFI is `c/dl_loader.c` plus `libdl` on Linux (`dlopen`/`dlsym`/`dlclose`, no W^X `mprotect`). |
| `pkg/wasm` | `wasm` | `0.1.0` | `[]` | `[.Fs, .Process, .Env, .Stdio]` | `[]` | Pure-Blood WebAssembly 1.0 + sign-extension + non-trapping float-to-int + bulk-memory + multi-value + SIMD128 runtime; zero FFI. |

Pure packages (`web_js`, `wasm`) declare `caps: []`, contain zero `unsafe`, zero `extern`, and no `ffi`. `js_blood_aot` is the only package crossing FFI and is intended to stay opt-in (never linked into pure consumers).

## HostBridge overview

`pkg/web_js/host.blood` defines the open service `HostBridge` (default layer `HostBridge.None`) with 21 hooks covering host natives, exotic property get/set/delete/has/enum/descriptor/define, prototypes, `Object.prototype.toString` tags, iterables, lazy globals, module loading, host microtasks, event-loop draining, and host-owned GC roots.

- Host objects are opaque `Value.Host(HostKind, HostId)` pairs. `HostKind { raw: u8 }` is assigned by the host runtime (`0..7`); `HostId { raw: u32 }` is an opaque host handle. NaN-box tags `0xFFF8_0005..000C` hold host kinds `0..7`.
- Core has no DOM/CSSOM/browser-specific variants, constants, or names. Host microtask `kind`/`payload` are opaque `u32` values owned by the host layer.
- `vm.host_extra_props` is the engine's opaque per-host-handle expando table (used by `Object.defineProperty`, own-descriptor, and delete paths); host layers may read it through `vm`.
- Host runtimes provide their own layer via `provide { ... }`; standalone execution uses `HostBridge.None`. A generic mock layer and core tests live in `pkg/web_js/host_tests.blood`.
- The DOM/CSSOM compatibility shim remains outside this repository (in vixen `pkg/web_runtime`); its planned kind mapping is `node=0`, `class_list=1`, `style=2`, `dataset=3`, with the former microtask constants moved into the shim.

## Verification

```sh
blood pkg lock
blood --frozen check --all-errors pkg
blood lint pkg
BLOOD_TEST_VM=1 blood test --all-reaching --skip-tag slow-aot pkg/web_js
BLOOD_TEST_VM=1 blood test --all-reaching --skip-tag slow-aot pkg/wasm
```

Platform support: Linux and macOS for the pure packages; AOT currently targets Linux (`dlopen`) and macOS via libSystem, with Windows deferred (no Windows link block/guards). `tools/dev`, `js-cli`, the Test262 runner, `js-bench`, bandage, and CI are follow-ups.

## Provenance

Seeded from `adonm/blood-web` tag `v0.14.0` (`a366c3ea352b6d8554cdfc55ffdf3eea86898127`), Apache-2.0. Code was extracted with package/namespace rename `js` → `web_js`, directory `pkg/js-blood-aot` → `pkg/js_blood_aot`, and the HostBridge core genericized from four DOM-named value variants to `Value.Host(HostKind, HostId)`. See `LICENSE` and `THIRD_PARTY.md`.