# blood-js (`js`)

Embeddable **100% pure-[Blood](https://github.com/anomalyco/blood)** (`caps: []`, zero `unsafe`, zero FFI) **ECMA-262 / ES2025** JavaScript bytecode VM engine.

- **96.03% (`10,083 / 10,500`)** pass rate on official `tc39/test262` (`test262_10k`) and **100.0% (`2,415 / 2,415`)** on `test262_2000`
- **Zero browser/DOM coupling** — pure ECMA-262 core with only Blood's first-party `regex` (`caps: []`) dependency
- **Portable** — compiles cleanly for native (`linux-x86_64`, `macos-arm64`, `linux-arm64`) and `wasm32`
- **Sandboxed by default** — zero ambient capabilities (`caps: []`), deterministic instruction-fuel ceiling (`vm.max_instructions`), handle-based mark-and-sweep GC

## Features

- **ES2025 & Modern JS** — Iterator helpers (`Iterator.from`, `.map`/`.filter`/`.take`/`.drop`/`.flatMap`/`.reduce`/`.toArray`/etc.), Explicit Resource Management (`using`, `await using`, `DisposableStack`, `AsyncDisposableStack`, `SuppressedError`), `Uint8Array` Base64 & Hex (`fromBase64`/`toBase64`/`setFromBase64`/`fromHex`/`toHex`/`setFromHex`), `Float16Array` & `Math.f16round`, `Promise.withResolvers`/`try`, `Array.fromAsync`, `JSON.rawJSON`/`isRawJSON`, `RegExp.escape` & duplicate named capture groups, `Set` methods (`union`, `intersection`, `difference`, etc.), `Object.groupBy`/`Map.groupBy`, decorators syntax
- **Core Runtime** — lexical closures, classes (inheritance, `#private` fields, static blocks, getters/setters), generators (`function*`/`yield*`), `async`/`await` & `async function*` + `for-await-of`, `Promise` & microtask/timer event loop, `Proxy` & `Reflect`, `WeakMap`/`WeakSet`/`WeakRef`/`FinalizationRegistry`, `Map`/`Set`, `BigInt`, all `TypedArray`s & `DataView`, `Symbol`, `Intl.DateTimeFormat`, `ShadowRealm` & isolated realms, ES Modules (`import`/`export`)
- **Host Interop** — typed `JsVal` values, global getters/setters (`set_global_str`/`f64`/`bool`/`val`, `get_global`), `console.log`/`warn`/`error`/`info` capture (`take_console`), host timezone hook (`set_timezone`), and an idiomatic zero-overhead Blood `service HostCall` effect for exposing Blood functions to JS

## Installation

Add `js` to your Blood package (targets Blood `v0.0.19`):

```sh
blood pkg add --name js github:adonm/blood-js@v0.1.0
```

Or declare it directly in `package.blood`:

```blood
deps: [Dep { name: "js", source: .Git { url: "https://github.com/adonm/blood-js.git", tag: "v0.1.0" } }]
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
pub layer js.HostCall.MyHost: js.HostCall {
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
provide { js.HostCall.MyHost } {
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

## Public API (`namespace js`)

| Symbol | Signature | Description |
|---|---|---|
| `Vm` | `pub struct Vm` | Self-contained bytecode JS VM (`max_instructions`, `heap`, `console_logs`) |
| `JsVal` | `@derive(Eq, Show) pub enum JsVal` | Typed host interop value (`Undefined`, `Null`, `Bool`, `Number`, `Str`, `BigInt`, `Symbol`, `Object`, `Array`, `Function`, `Other`) |
| `JsError` | `@derive(Eq, Show) pub enum JsError` | `Syntax(str)`, `Runtime(str)`, `FuelExhausted` |
| `JsError.message` | `(e: JsError) -> str` | Human-readable error message |
| `HostCall` | `pub service HostCall` | Effect service (`fn call(name: str, args: Vec<JsVal>) -> JsVal fails { JsError }`) with default `HostCall.None` |
| `Vm.new` | `() -> Vm` | Create a fresh VM with full ES2025 intrinsics |
| `Vm.eval` | `(mut vm: Vm, src: str) -> JsVal fails { JsError }` | Compile, execute, and drain event loop |
| `Vm.eval_to_string` | `(mut vm: Vm, src: str) -> str fails { JsError }` | Evaluate and coerce completion value to JS string |
| `Vm.eval_with_host` | `(mut vm: Vm, src: str) -> JsVal needs { HostCall } fails { JsError }` | Evaluate with a live `HostCall` layer |
| `Vm.eval_to_string_with_host` | `(mut vm: Vm, src: str) -> str needs { HostCall } fails { JsError }` | Evaluate with `HostCall` and format as string |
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
