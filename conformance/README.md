# Test262

The Script runner uses a clean checkout of [TC39 Test262](https://github.com/tc39/test262)
at `3bdf15a6e251c469fea90cc613486b84272785a7`. Run these commands from the blood-js root:

```sh
git clone -c core.autocrlf=false https://github.com/tc39/test262.git /tmp/test262
git -C /tmp/test262 checkout --detach 3bdf15a6e251c469fea90cc613486b84272785a7
blood pkg fetch
blood --frozen build --dev dev.main -o .tmp/blood-js-dev
.tmp/blood-js-dev test262 --corpus /tmp/test262 --smoke
(ulimit -c 0; .tmp/blood-js-dev test262 --corpus /tmp/test262 --json .tmp/es2025-core.json)
```

The full command disables OS core dumps for worker crashes; the runner still reports their exit signals.
The smoke includes Script global declarations via `$262.evalScript`, created-realm Script evaluation,
ArrayBuffer detachment, Promise completion, strict-only and sloppy-only tests, raw
source, a CRLF file, and a typed runtime negative whose source contains a literal CR. Use `--filter`
to diagnose a test by substring and `--jobs`, `--timeout`, and `--max-instructions`
to set the execution limits. A full core run succeeds only if all selected paths
pass; a filtered or smoke run has a different selection and denominator.

Each file gets an isolated worker process. Unless Test262 specifies a single mode,
the worker runs both sloppy and strict variants in fresh VMs. It reads files
without rewriting line endings, runs the standard harness and declared includes
as separate Scripts, and requires `$DONE` completion for async tests. A parse
negative must fail compilation; a runtime negative must throw an object with the
expected error constructor. `raw` runs once without harness includes. The Script
runner reports unsupported modules, harness errors, and resource limits as blocked.
Explicit GC during a Script also reports a host limitation. The runner exits
`1` for failed or blocked paths and `2` for an invalid invocation, corpus,
manifest, or report write.

## Core selection

[`es2025-core.txt`](es2025-core.txt) records the exact 40,839 passing paths from
the historical Vixen ES2025-core report for this revision. It uses `+` and `-`
rules for exact paths or directory prefixes (trailing `/`); the most specific
rule wins, and unmatched paths are excluded. The runner enumerates tracked
`.js` test paths at the pinned revision, excludes `_FIXTURE` files, and checks
the manifest path count before applying any CLI filter. The expanded list was
compared path-for-path with every `results[].path` from the historical report.
Its digest can be reproduced with:

```sh
.tmp/blood-js-dev test262 --corpus /tmp/test262 --list | sha256sum
```

The old Vixen runner used one mode per path: strict for `onlyStrict` and sloppy
otherwise. The 40,839 paths are a historical selection; the standalone runner
reports its own results in both required modes. The historical unfiltered Vixen
baseline (43,445 passes of 53,234 executed) is informational.

## Standalone ES2025-core baseline

On Linux with Blood 0.0.25, the standalone dual-mode (`sloppy` + `strict`)
runner passes all **40,839 / 40,839** pinned core paths (`0` failed, `0`
blocked, exit `0`).

The four gaps from the initial standalone bring-up (`40,835 / 40,839`) were
closed in this branch:

| Path under `test/` | Result |
| --- | --- |
| `built-ins/String/prototype/split/checking-by-using-eval.js` | Strict: `ReferenceError: toString is not defined`. Sloppy passes. |
| `language/global-code/S10.1.7_A1_T1.js` | Strict: the compiler rejects `delete this` as deletion of an unqualified identifier. Sloppy passes. |
| `built-ins/Error/prototype/stack/setter-cross-realm.js` | Worker exited with `SIGSEGV`; no scenario verdicts returned. |
| `built-ins/Proxy/revocable/tco-fn-realm.js` | Blocked: the engine does not expose Script evaluation in an isolated realm. |
