# Third-Party Notices

This repository contains no vendored third-party source code in the initial seed.

## Provenance

The initial sources were extracted from `adonm/blood-web` tag `v0.14.0` (`a366c3ea352b6d8554cdfc55ffdf3eea86898127`) under the Apache License 2.0; see `LICENSE`. The extraction includes package/namespace renames (`js` → `web_js`, `pkg/js-blood-aot` → `pkg/js_blood_aot`) and HostBridge genericization.

## Runtime and test dependencies

- **Blood standard-library `.Blood` packages** (`regex`, `cache`, and test-only `verify`) resolved at toolchain tag `v0.0.25` from `anomalyco/blood`, pinned by `package.lock`. Blood is distributed under the MIT License (Copyright (c) 2026 Anomaly); see the upstream repository for its license text.
- **Clang/LLVM** is invoked by `js_blood_aot` at runtime to compile emitted Blood programs to native `cdylib` artifacts; it is not distributed with this repository and is used under its own Apache-2.0 with LLVM Exceptions license.
- **`libdl` / `dlopen`** is a platform system library linked only on Linux by `pkg/js_blood_aot`'s FFI configuration; it is not vendored.
- **Test262** (when the conformance harness is added in a follow-up) is fetched separately from `tc39/test262` at a pinned commit under its BSD-style license. No Test262 corpus files are vendored; reports must preserve its license/attribution notices.