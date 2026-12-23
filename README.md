# blood-js (`js`)

Embeddable **100% pure-[Blood](https://github.com/anomalyco/blood)** (`caps: []`, zero `unsafe`, zero FFI) **ECMA-262 / ES2025** JavaScript bytecode VM engine.

- **99.91% (`10,491 / 10,500`)** pass rate on official `tc39/test262` (`test262_10k`), **98.91%** on `test262_25k`, and **100.0% (`2,415 / 2,415`)** on `test262_2000`
- **Fast pure-Blood bytecode VM** — **2.2–2.5× Sprint 6 speedup** on top of the **23.6× v0.3.0 baseline** via 14 fused superinstructions (`IncLocalJump`, `AddAssignLocal`, `AddAssignVarLocal`, `LocalAddConst`/`Sub`/`Mul`/`AddLocal`, `LocalGetProp`/`VarGetProp`/`VarSetPropLocal`, compare-and-branch super-ops, `ReturnLocal`), `CallFrame` + operand stack pooling, zero-frame leaf array callback fast paths (`map`/`filter`/`reduce`), flat indexed local slots, epoch-invalidated variable/property/method ICs, and inline `f64` numeric fast paths
- **Zero browser/DOM coupling** — pure ECMA-262 core with only Blood's first-party `regex` (`caps: []`) dependency
- **Portable** — compiles cleanly for native (`linux-x86_64`, `macos-arm64`, `linux-arm64`) and `wasm32`
- **Sandboxed by default** — zero ambient capabilities (`caps: []`), deterministic instruction-fuel (`vm.max_instructions`), heap-object (`vm.max_heap_objects`), and call-depth (`vm.max_call_depth`) ceilings, cooperative `vm.abort()`, handle-based mark-and-sweep GC
- **Rich Diagnostics & Async Suspend/Resume** — structured `JsDiagnostic` (`ErrorKind`, `line`, `column`, JS `stack` frames, `format_diagnostic(src)` caret rendering) and Promise-backed suspend/resume host calls (`Vm.start`/`step`/`resume_ok`/`resume_err`)

## Features

- **ES2025 & Modern JS** — Iterator helpers (`Iterator.from`, `.map`/`.filter`/`.take`/`.drop`/`.flatMap`/`.reduce`/`.toArray`/etc.), Explicit Resource Management (`using`, `await using`, `DisposableStack`, `AsyncDisposableStack`, `SuppressedError`), `Uint8Array` Base64 & Hex (`fromBase64`/`toBase64`/`setFromBase64`/`fromHex`/`toHex`/`setFromHex`), `Float16Array` & `Math.f16round`, `Promise.withResolvers`/`try`, `Array.fromAsync`, `JSON.rawJSON`/`isRawJSON`, `RegExp.escape`, `/v` unicodeSets set operations (`--`/`&&`/`\q{...}`), inline modifier groups `(?ims-ims:...)`, Unicode 17 properties & duplicate named capture groups, `Set` methods (`union`, `intersection`, `difference`, etc.), `Object.groupBy`/`Map.groupBy`, decorators syntax
- **Core Runtime** — lexical closures, classes (inheritance, `#private` fields, static blocks, getters/setters), generators (`function*`/`yield*`), `async`/`await` & `async function*` + `for-await-of`, `Promise` & microtask/timer event loop, `Proxy` & `Reflect`, `WeakMap`/`WeakSet`/`WeakRef`/`FinalizationRegistry`, `Map`/`Set`, `BigInt`, all `TypedArray`s & `DataView`, `Symbol`, `Intl.DateTimeFormat`, `ShadowRealm` & isolated realms, ES Modules (`import`/`export`)
- **Host Interop** — typed `JsVal` values, global getters/setters (`set_global_str`/`f64`/`bool`/`val`, `get_global`), `console.log`/`warn`/`error`/`info` capture (`take_console`), host timezone hook (`set_timezone`), and an idiomatic zero-overhead Blood `service HostCall` effect for exposing Blood functions to JS

## Installation

Add `js` to your Blood package (targets Blood `v0.0.21`):

```sh
blood pkg add --name js github:adonm/blood-js@v0.5.0
```

Or declare it directly in `package.blood`:

```blood
deps: [Dep { name: "js", source: .Git { url: "https://github.com/adonm/blood-js.git", tag: "v0.5.0" } }]
```

## Quickstart

### Embed JS in 5 lines of Blood

```blood
let vm = js.Vm.new()
vm.set_global_str("name", "Blood")
let greeting = vm.eval_to_string(r"`Hello, ${name}! 2 + 3 * 14 = ${2 + 3 * 14}`")?
// greeting == "Hello, Blood! 2 + 3 * 14 = 42"
```

### Typed values, globals, and `console` capture

```blood
let vm = js.Vm.new()
vm.set_global_f64("taxRate", 0.08)
vm.set_global_bool("includeTax", true)

let total = vm.eval("""
    const subtotal = [10, 20, 30].reduce((a, b) => a + b, 0);
    console.log("subtotal:", subtotal);
    includeTax ? subtotal * (1 + taxRate) : subtotal;
""")?

let amount = total.as_f64() ?? 0.0
let logs = vm.take_console() // ["subtotal: 60"]
```

### Expose Blood functions to JS via `service HostCall`

```blood
pub layer MyHost: js.HostCall {
    fn call(name: str, args: Vec<js.JsVal>) -> js.JsVal fails { js.JsError } {
        if name == "double" {
            let n = if args.is_empty() { 0.0 } else { args[0].as_f64() ?? 0.0 }
            return .Number(n * 2.0)
        }
        fail js.JsError.Runtime("unknown host function: $name")
    }
}

let vm = js.Vm.new()
vm.register_host_fn("double")
provide { MyHost } {
    let out = vm.eval_to_string_with_host("[1, 2, 3].map(double).join(',')")?
    // out == "2,4,6"
}
```

### ES Modules

```blood
let vm = js.Vm.new()
vm.register_module("math.js", "export const square = x => x * x;")
let ns = vm.eval_module("""
    import { square } from "math.js";
    export const answer = square(7);
""")?
```

### Suspend / Resume Async Host Calls & Cooperative Abort

```blood
let vm = js.Vm.new()
vm.max_instructions = 1_000_000
vm.max_heap_objects = 10_000
vm.register_async_host_fn("fetch_item")

let status = vm.start("""
    (async () => {
        const a = await fetch_item("alpha");
        const b = await fetch_item("beta");
        return a + "+" + b;
    })()
""")

while status is .Suspended(req) {
    status = vm.resume_ok(req.id, .Str("val:${req.args[0].to_display()}"))
}
// status == .Completed(.Str("val:alpha+val:beta"))
```

### Rich Structured Diagnostics with Caret Snippets

```blood
let vm = js.Vm.new()
let src = "function boom() {\n    return null.prop;\n}\nboom();\n"
let _ = try vm.eval_named("app.js", src)
if vm.last_diagnostic() is .Some(diag) {
    let report = diag.format_diagnostic(src)
    // RuntimeError: TypeError: Cannot read properties of null (reading 'prop')
    //   --> app.js:2:17
    //   |
    // 2 |     return null.prop;
    //   |                 ^
    //   at boom (app.js:2:17)
    //   at app.js:4:1
}
```

## Public API (`namespace js`)

| Symbol | Signature | Description |
|---|---|---|
| `Vm` | `pub struct Vm` | Self-contained bytecode JS VM (`max_instructions`, `max_heap_objects`, `max_call_depth`, `heap`, `console_logs`) |
| `JsVal` | `@derive(Eq, Show) pub enum JsVal` | Typed host interop value (`Undefined`, `Null`, `Bool`, `Number`, `Str`, `BigInt`, `Symbol`, `Object`, `Array`, `Function`, `Other`) |
| `JsError` | `@derive(Eq, Show) pub enum JsError` | `Syntax(str)`, `Runtime(str)`, `FuelExhausted`, `MemoryLimit`, `Aborted(str)` |
| `JsError.message` | `(e: JsError) -> str` | Human-readable error message |
| `JsDiagnostic` | `@derive(Eq, Show) pub struct JsDiagnostic` | Structured error (`kind: ErrorKind`, `message`, `source_name`, `line`, `column`, `stack: Vec<StackFrame>`) |
| `JsDiagnostic.format_diagnostic` | `(d: JsDiagnostic, src: str) -> str` | Render error header, offending source line with `^` caret, and JS call stack |
| `HostRequest` / `RunStatus` | `pub struct` / `pub enum` | Suspend/resume state: `.Completed(JsVal)`, `.Suspended(HostRequest)`, `.Failed(JsDiagnostic)` |
| `HostCall` | `pub service HostCall` | Effect service (`fn call(name: str, args: Vec<JsVal>) -> JsVal fails { JsError }`) with default `HostCall.None` |
| `Vm.new` | `() -> Vm` | Create a fresh VM with full ES2025 intrinsics |
| `Vm.eval` / `Vm.eval_named` | `(mut vm: Vm, [name: str,] src: str) -> JsVal fails { JsError }` | Compile, execute, and drain event loop |
| `Vm.eval_to_string` | `(mut vm: Vm, src: str) -> str fails { JsError }` | Evaluate and coerce completion value to JS string |
| `Vm.eval_with_host` / `Vm.eval_named_with_host` | `(mut vm: Vm, [name: str,] src: str) -> JsVal needs { HostCall } fails { JsError }` | Evaluate with a live `HostCall` layer |
| `Vm.eval_to_string_with_host` | `(mut vm: Vm, src: str) -> str needs { HostCall } fails { JsError }` | Evaluate with `HostCall` and format as string |
| `Vm.last_diagnostic` | `(vm: Vm) -> Option<JsDiagnostic>` | Retrieve rich diagnostic from the most recent error |
| `Vm.register_async_host_fn` | `(mut vm: Vm, name: str)` | Bind a global JS function returning a host-settled Promise |
| `Vm.start` / `Vm.start_named` / `Vm.start_with_host` | `(mut vm: Vm, ...) -> RunStatus` | Start suspendable JS execution |
| `Vm.step` / `Vm.step_with_host` | `(mut vm: Vm) -> RunStatus` | Advance microtasks/timers until completed, suspended, or failed |
| `Vm.resume_ok` / `Vm.resume_err` | `(mut vm: Vm, call_id: u64, ...) -> RunStatus` | Settle a suspended `HostRequest` and step execution |
| `Vm.pending_host_requests` / `Vm.settle_ok` / `Vm.settle_err` | `(vm: Vm) -> Vec<HostRequest>` / `(mut vm: Vm, ...) -> bool` | Inspect and batch-settle concurrent `Promise.all` host calls |
| `Vm.abort` / `Vm.is_aborted` / `Vm.reset_abort` | `(mut vm: Vm, reason: str)` / `bool` / `()` | Cooperatively cancel execution (uncatchable by JS `try/catch`) |
| `Vm.script_heap_objects` | `(vm: Vm) -> u64` | Live script-allocated heap object count above VM baseline |
| `Vm.eval_module` | `(mut vm: Vm, src: str) -> JsVal fails { JsError }` | Evaluate an ES module and return its namespace object |
| `Vm.eval_module_named` | `(mut vm: Vm, specifier: str, src: str) -> JsVal fails { JsError }` | Register and evaluate an ES module under `specifier` |
| `Vm.register_module` | `(mut vm: Vm, specifier: str, source: str)` | Register ES module source for `import` resolution |
| `Vm.set_timezone` | `(mut vm: Vm, name: str, offset_minutes: i32)` | Set host timezone for `Date` and `Intl.DateTimeFormat` |
| `Vm.set_global_str` / `_f64` / `_bool` / `_val` | `(mut vm: Vm, name: str, val: ...)` | Define or update global values on `globalThis` |
| `Vm.get_global` | `(vm: Vm, name: str) -> JsVal` | Read a global value from `globalThis` |
| `Vm.register_host_fn` | `(mut vm: Vm, name: str)` | Bind a global JS function dispatching to `HostCall` |
| `Vm.take_console` | `(mut vm: Vm) -> Vec<str>` | Drain captured `console.log`/`warn`/`error`/`info` lines |
| `Vm.display` | `(vm: Vm, val: JsVal) -> str` | Format any `JsVal` (including heap objects/arrays) |
| `Vm.collect_garbage` | `(mut vm: Vm) -> GcStats` | Run mark-and-sweep GC over the VM heap |
| `Vm.create_realm` | `(mut vm: Vm) -> ObjId` | Create an isolated JS Realm global object |
| `Vm.drain_microtasks` | `(mut vm: Vm) -> () fails { JsError }` | Drain queued Promise/microtask jobs |

## Development

```sh
blood pkg fetch
blood check --all-errors
blood lint js
blood test
```

## License

Apache-2.0 — see [LICENSE](LICENSE).
