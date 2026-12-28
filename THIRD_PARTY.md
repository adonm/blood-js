# Third-Party Notices

This repository contains no vendored third-party source code. Only first-party Blood sources (extracted from `adonm/blood-web`) and the small first-party C shim `pkg/js_blood_aot/c/dl_loader.c` are present.

## Provenance

The initial sources were extracted from `adonm/blood-web` tag `v0.14.0` (`a366c3ea352b6d8554cdfc55ffdf3eea86898127`) under the Apache License 2.0; see `LICENSE`. The extraction includes package/namespace renames (`js` → `web_js`, `pkg/js-blood-aot` → `pkg/js_blood_aot`), genericization of the HostBridge host-value representation to `Value.Host(HostKind, HostId)`, and removal of DOM-coupled benchmark harnesses. `LICENSE` is the Apache License 2.0.

## Runtime and test dependencies

- **Blood standard-library `.Blood` packages** — `regex`, `cache`, and test-only `verify` — resolved at toolchain tag `v0.0.25` from `anomalyco/blood` and pinned in `package.lock`. Blood is distributed under the MIT License (Copyright (c) 2026 Anomaly); see the upstream repository for its license text. This repository does not vendor Blood or its standard library.
- **Clang/LLVM** — invoked by `js_blood_aot` at runtime (through the `blood` compiler toolchain) to compile emitted Blood programs to native `cdylib`/static artifacts. It is not distributed with this repository and is used under its own Apache-2.0 with LLVM Exceptions license.
- **`libdl` / `dlopen`** — a platform system library linked only on Linux by `pkg/js_blood_aot`'s FFI configuration (`linux: Link { libs: ["dl"] }`). On macOS, `dlopen` comes from libSystem. It is not vendored.
- **Development/CI tools** — `blood` v0.0.25 (MIT, `anomalyco/blood`) and `bandage` v0.2.1 (static analysis for Blood, `anveld-dev/bandage`) are downloaded in CI and pinned by version/checksum; they are not vendored here.
- **Test262** — not vendored and not included in this extraction commit; the upcoming conformance harness will fetch `tc39/test262` separately at a pinned commit under its BSD-style license. Reports or distributions derived from the corpus must preserve Test262's license and attribution notices.
- **Comparative benchmark engines** — `js_bench --compare` may invoke user-installed Node, Bun, Deno, or QuickJS binaries from `PATH`; none are distributed with this repository.
