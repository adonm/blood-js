# blood-js

Standalone pure-Blood JavaScript engine, opt-in Tier-2 AOT compiler, and WebAssembly runtime extracted from `adonm/blood-web` v0.14.0.

**Status:** unreleased.

- **`pkg/web_js`** — ES2025 bytecode compiler, NaN-boxed register VM (Tier 0/0.5), and generic `HostBridge` boundary. Pure Blood: `caps: []`, zero `unsafe`, zero `extern`/`ffi`, no DOM/CSSOM/browser dependencies.
- **`pkg/js_aot_core`** — pure Tier-2 JS/RegIR → CFG-SSA → AV/PEA/SIMD → safe Blood compiler pipeline. `caps: []`, zero `unsafe`, zero FFI, `wasm32`-ready, VM-testable.
- **`pkg/js_aot_dl`** — minimal isolated FFI leaf (`loader.blood` + `c/dl_loader.c`: `dlopen`/`dlsym`/`dlclose`, no W^X `mprotect`), `caps: []`, zero workspace deps.
- **`pkg/js_blood_aot`** — opt-in Tier-2 LLVM `-O3` disk-cached `cdylib` driver, static AOT builder, and live `Tier2Engine` connecting `web_js`, `js_aot_core`, and `js_aot_dl`. Zero `unsafe`, zero `ffi` block.
- **`pkg/wasm`** — self-contained pure-Blood WebAssembly runtime (interpreter + Blood emission), `caps: []`, zero `unsafe`, zero FFI.
- **`pkg/wasm_js`** — pure W3C WebAssembly ↔ JS API bridge (`caps: []`, zero `unsafe`, zero FFI).

## Packages

| Directory | Package | Version | `caps` | `test_caps` | Dependencies | Notes |
|---|---|---|---|---|---|---|
| `pkg/web_js` | `web_js` | `0.1.0` | `[]` | — | `regex`, `cache` (`.Blood`); `verify` (`test_deps`) | ES2025 compiler + VM (`tier 0`/`0.5`), generic `HostBridge`; pure Blood, zero `unsafe`, zero FFI. |
| `pkg/js_aot_core` | `js_aot_core` | `0.1.0` | `[]` | — | `web_js`; `verify` (`test_deps`) | Pure Tier-2 AOT pipeline: SSA IR, verifier, AV/PEA/SIMD passes, safe Blood emitter; zero `unsafe`, zero FFI, `wasm32`-ready. |
| `pkg/js_aot_dl` | `js_aot_dl` | `0.1.0` | `[]` | `[.Env, .Fs]` | `[]` | Minimal isolated `dlopen`/`dlsym`/`dlclose` FFI leaf: single `extern service Tier2Loader` in `loader.blood`, `c/dl_loader.c` plus `libdl` on Linux. |
| `pkg/js_blood_aot` | `js_blood_aot` | `0.1.0` | `[.Env, .Fs, .Process]` | `[.Stdio]` | `web_js`, `js_aot_core`, `js_aot_dl` | Opt-in Tier-2 AOT driver: LLVM `-O3` content-addressed disk cache, live `Tier2Engine`/deopt, static AOT build; zero `unsafe`, zero `ffi`. |
| `pkg/wasm` | `wasm` | `0.1.0` | `[]` | `[.Fs, .Process, .Env, .Stdio]` | `[]` | WebAssembly 1.0 + sign-extension + non-trapping float-to-int + bulk-memory + multi-value + SIMD128; interpreter and Blood emission; zero FFI. |
| `pkg/wasm_js` | `wasm_js` | `0.1.0` | `[]` | — | `web_js`, `wasm` | Pure W3C WebAssembly JS API bridge; zero `unsafe`, zero FFI. |

Pure packages (`web_js`, `js_aot_core`, `wasm`, `wasm_js`) declare `caps: []`, contain zero `unsafe`, zero `extern`, and no `ffi`. Only the isolated `js_aot_dl` leaf crosses FFI, and `js_blood_aot` stays strictly opt-in (never linked into pure consumers). The workspace security auditor enforces these invariants.

## Tools

| Directory | Package | Entry | Caps | Purpose |
|---|---|---|---|---|
| `tools/dev` | `dev` | `dev.main` | `[.Env, .Fs, .Process, .Stdio, .Clock]` | Workspace CLI: `fetch`, `check`, `lint`, `test-fast`/`test-budget`/`test-native`/`test`, `test-aot`/`test-all`, `audit-safety`, `quality`/`quality-baseline`, `bench-build`/`bench`/`bench-all`, `verify`, `test262`. |
| `tools/js-cli` | `js_cli` | `js_cli.main` | `[.Env, .Fs, .Stdio]` | Standalone `web_js.Vm` Script evaluator: `--js-file <paths...>`, `--js-prelude <path\|str>`, `--prelude-str`, `--eval`, `--max-instructions`, `--console`, `--print-result`, `--version`. |
| `tools/js-bench` | `js_bench` | `js_bench.main` | `[.Env, .Fs, .Process, .Stdio]` | 12 pure-JS core workloads, 8 real-world workloads, differential fuzzer (Tier-0 vs Tier-2 vs optional Node), comparative harness (Node/Bun/Deno/QJS), Tier-2 AOT driver. |
| `tools/test262` | `test262_runner` | `test262_runner.main` | `[.Env, .Fs, .Process, .Stdio]` | Test262 Script runner with a pinned [ES2025-core selection and smoke suite](conformance/README.md). |

```sh
blood pkg fetch
blood --frozen build --dev js_cli.main -o .tmp/js-cli
./.tmp/js-cli --prelude-str 'let x = 40' --eval 'x + 2' --print-result
```

Preludes run before the other scripts in one VM. Within each group, inputs run in argument order, with a separate instruction budget for each Script. A file read, parse, or execution error returns a nonzero exit.

## HostBridge and generic host values

`pkg/web_js/host.blood` defines the open service `HostBridge` (default layer `HostBridge.None`) with 21 hooks:

- **Callable/native boundary:** `call_host_native`, `host_on_missing_global`, `host_lookup_global_fallback`.
- **Exotic object protocol:** `host_get_member`, `host_set_member`, `host_delete_prop`, `host_has_prop`, `host_enum_keys`, `host_get_own_prop_desc`, `host_define_prop`, `host_get_proto`, `host_set_proto`, `host_to_string_tag`, `host_iter_values`.
- **Engine/host events:** `host_on_array_mutated`, `host_load_module`, `host_run_microtask`, `host_post_microtask_checkpoint`, `host_report_uncaught_error`, `host_drain_event_loop`, `host_collect_gc_roots`.

Hooks use numeric phases/modes (documented in `host.blood`); core attaches no DOM-specific constants or variants. Host objects are opaque `Value.Host(HostKind, HostId)` pairs: `HostKind { raw: u8 }` is assigned by the host runtime (`0..7`), `HostId { raw: u32 }` is an opaque host handle, and NaN-box tags `0xFFF8_0005..000C` encode host kinds `0..7`. `vm.host_extra_props` keys expando properties by both kind and handle. Host runtimes supply their layer via `provide { ... }`; standalone execution uses `HostBridge.None`.

Vixen's `pkg/web_runtime` owns DOM/CSSOM compatibility. On cutover to this engine its `WebHostLayer` will map host kinds `node=0, class_list=1, style=2, dataset=3` and supply the microtask kind constants.

## Consuming via Git

Tags `v0.1.0` through `v0.6.0` still refer to the original standalone `js` package. Until the extracted workspace is released, pin an extraction commit. For example, add `web_js` to `package.blood`:

```blood
Package {
    name: "app"
    deps: [
        Dep {
            name: "web_js"
            source: .Git {
                url: "https://github.com/adonm/blood-js.git"
                rev: "b9505afc81a4ef08c178936328e900c71e83f3c2"
                path: "pkg/web_js"
            }
        }
    ]
}
```

Or with the CLI:

```sh
rev=b9505afc81a4ef08c178936328e900c71e83f3c2
blood pkg add github:adonm/blood-js --rev "$rev" --path pkg/web_js
# Pure Tier-2 IR/optimizer/Blood-emitter (caps: [], zero FFI, wasm32-ready):
blood pkg add github:adonm/blood-js --rev "$rev" --path pkg/js_aot_core
# Live Tier-2 AOT is opt-in (FFI isolated in js_aot_dl; Blood requires --allow-ffi on edges leading to FFI):
blood pkg add github:adonm/blood-js --rev "$rev" --path pkg/js_aot_dl --allow-ffi
blood pkg add github:adonm/blood-js --rev "$rev" --path pkg/js_blood_aot --caps .Env --caps .Fs --caps .Process --allow-ffi
```

Minimal API:

```blood
let vm = web_js.Vm.new()
let value = vm.eval_standalone("1 + 2")?
```

`js_blood_aot` has zero `ffi` block of its own and requires `caps: [.Env, .Fs, .Process]` plus `allow_ffi: true` on the dependency edge (Blood requires `allow_ffi: true` on every `Dep` leading to an FFI leaf); `js_aot_dl` isolates the actual `dlopen` FFI boundary (`js_aot_dl.Tier2Loader`). Clang/LLVM must be on `PATH` at runtime to compile cached `cdylib` artifacts. `pkg/wasm` and `pkg/js_aot_dl` have zero workspace dependencies.

## Verification

Use Blood v0.0.26, Clang 16+, and bandage v0.2.1 on `PATH`.

```sh
export BLOOD_JOBS=2 BLOOD_THREADS=2
blood pkg fetch
blood --frozen build --dev dev.main -o .tmp/blood-js-dev
./.tmp/blood-js-dev verify
```

`dev verify` prints the compiler version and fetches locked dependencies, runs frozen workspace check/lint, audits all six workspace packages, checks the bandage baseline, runs the pure VM-lane tests (`web_js`, `wasm`, `wasm_js`, `js_aot_core`, skipping `slow-aot` and `budget`), runs the `@tag("budget")` allocation/buffer-copy gates natively (`--engine native`), runs workspace tool tests (skipping `slow-aot`), and builds and smoke-tests `js_cli`. CI runs the AOT tests and benchmarks separately.

Additional commands:

```sh
./.tmp/blood-js-dev test-budget         # @tag("budget") hot-path alloc/copy gates natively (--engine native)
./.tmp/blood-js-dev test-aot            # pkg/js_aot_dl + pkg/js_blood_aot + slow-aot wasm/js-bench tests (needs Clang)
./.tmp/blood-js-dev test-all            # fast + budget + native + AOT lanes
./.tmp/blood-js-dev bench-build --release
./.tmp/blood-js-dev bench --suite
./.tmp/blood-js-dev bench --realworld
./.tmp/blood-js-dev bench-all --tier2   # core + realworld suites with AOT
./.tmp/blood-js-dev bench --compare --engines blood-release,node --rounds 1 --iters 1 --warmup 0
```

Platform support: Linux and macOS for the pure packages and AOT (macOS uses libSystem `dlopen`); Windows is deferred for AOT (no Windows link block or `#ifdef _WIN32`). `wasm` and `web_js` are portable Blood.

## Provenance

Seeded from `adonm/blood-web` tag `v0.14.0` (`a366c3ea352b6d8554cdfc55ffdf3eea86898127`), Apache-2.0. Sources were extracted with package/namespace renames (`js` → `web_js`, `pkg/js-blood-aot` → `pkg/js_blood_aot`), genericization of the HostBridge core from four DOM-named value variants to `Value.Host(HostKind, HostId)`, and removal of DOM-coupled benchmark workloads. See `LICENSE`, `THIRD_PARTY.md`, and `ARCHITECTURE.md`.
