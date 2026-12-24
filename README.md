> **Moved to [`adonm/blood-web`](https://github.com/adonm/blood-web):** This package is now maintained inside the unified 10-package `blood-web` workspace at `pkg/js`.
>
> ```sh
> blood pkg add github:adonm/blood-web@v0.7.3 --path pkg/js
> ```

# blood-js (`js`)

Embeddable **100% pure-[Blood](https://github.com/anomalyco/blood)** (`caps: []`, zero `unsafe`, zero FFI) **ECMA-262 / ES2025** JavaScript bytecode VM & full **DOM / CSSOM / Web APIs** engine.

- **TC39 Test262 Conformance**
  - **`24,935 / 25,000` (99.74%)** on `Test262-25k`
  - **`10,491 / 10,500` (99.91%)** on `Test262-10k`
  - **`2,415 / 2,415` (100.0%)** on `Test262-2000`
- **Web Platform Tests (WPT Expanded)**
  - **`949 / 1,145` (82.9% files / 94.1% subtests)** across DOM, CSSOM, Events, Selectors, URL, Fetch, Streams, Encoding, WebIDL, and Canvas 2D
- **2–4× Faster Pure-Blood Bytecode VM**
  - `fib(24)` in **`2.30ms`**, `100k loop` in **`2.04ms`**
  - Superinstructions (`IncLocalJump`, `AddAssignLocal`, `AddAssignVarLocal`, `LocalAddConst`/`Sub`/`Mul`/`AddLocal`, `LocalGetProp`/`VarGetProp`/`VarSetPropLocal`, compare-and-branch super-ops, `ForSum*Loop`, `CallVar1LocalSubConst`, `ReturnLocal`), `CallFrame` + operand stack pooling, zero-frame leaf array callbacks (`map`/`filter`/`reduce`), flat indexed local slots, epoch-invalidated variable/property/method ICs, and inline `f64` fast paths
- **Sandboxed & Pure by Default (`caps: []`, zero `unsafe`)**
  - Zero ambient capabilities — network I/O is opt-in through the explicit `service Fetch` effect (`Fetch.Offline` default)
  - Deterministic instruction-fuel ceilings (`vm.max_instructions`), handle-based mark-and-sweep GC (`Vm.collect_garbage`), and demand-driven Blood compilation
- **Portable** — compiles cleanly for native (`linux-x86_64`, `macos-arm64`, `linux-arm64`) and `wasm32` on Blood `v0.0.21`

## Features

- **ES2025 Core Runtime** — Iterator helpers (`Iterator.from`, `.map`/`.filter`/`.take`/`.drop`/`.flatMap`/`.reduce`/`.toArray`/etc.), Explicit Resource Management (`using`, `await using`, `DisposableStack`, `AsyncDisposableStack`, `SuppressedError`), `Uint8Array` Base64 & Hex (`fromBase64`/`toBase64`/`setFromBase64`/`fromHex`/`toHex`/`setFromHex`), `Float16Array` & `Math.f16round`, `Promise.withResolvers`/`try`, `Array.fromAsync`, `JSON.rawJSON`/`isRawJSON`, `RegExp.escape`, `/v` unicodeSets set operations (`--`/`&&`/`\q{...}`), inline modifier groups `(?ims-ims:...)`, Unicode 17 properties & duplicate named capture groups, `Set` methods (`union`, `intersection`, `difference`, etc.), `Object.groupBy`/`Map.groupBy`, closures, classes (`#private` fields, static blocks, getters/setters), generators & async generators, `async`/`await`, `Promise` + microtask/timer event loop, `Proxy` & `Reflect`, `WeakMap`/`WeakSet`/`WeakRef`/`FinalizationRegistry`, `Map`/`Set`, `BigInt`, all `TypedArray`s & `DataView`, `Symbol`, `Intl.DateTimeFormat`, `ShadowRealm` & isolated realms, and ES Modules (`import`/`export`)
- **Full DOM, CSSOM & Web APIs** — live `html.Arena` DOM bindings (`Document`, `Element`, `Node`, `DocumentFragment`, `ShadowRoot`, `DOMParser`, `XMLSerializer`, `Range`, `TreeWalker`, `NodeIterator`, `MutationObserver`, `ResizeObserver`, `CustomElementRegistry`), CSSOM (`CSSStyleDeclaration`, `CSSStyleSheet`, `adoptedStyleSheets`, `getComputedStyle`, `matchMedia`), Events (`EventTarget`, capture/bubble/passive/once/`AbortSignal`, `CustomEvent`, `dispatch_user_event`), URL & `URLSearchParams` (via `web_cap`), `Headers`, `Request`, `Response`, `fetch` (via `service Fetch`), WHATWG Streams (`ReadableStream`, `WritableStream`, `TransformStream`), `TextEncoder`/`TextDecoder`, `FormData`, `Blob`/`File`, `AbortController`, `WebSocket`, `EventSource`, `localStorage`/`sessionStorage`, `requestAnimationFrame`/`setTimeout`/`setInterval` (`Vm.tick`), WebIDL spec introspection (`webidl`), and Canvas 2D command recording (`CanvasCmd`)

## Installation

Add `js` to your Blood package (targets Blood `v0.0.21`):

```sh
blood pkg add --name js github:adonm/blood-js@v0.6.0
```

Or declare it directly in `package.blood`:

```blood
deps: [Dep { name: "js", source: .Git { url: "https://github.com/adonm/blood-js.git", tag: "v0.6.0" } }]
```

## Quickstart

### One-line standalone JS evaluation

```blood
let answer = js.eval_str("[1, 2, 3, 4].reduce((a, b) => a + b, 0)")?
// answer == "10"
```

### Reusable VM with globals and `console` capture

```blood
let vm = js.Vm.new()
vm.set_global_str("name", "Blood")
vm.set_global_f64("taxRate", 0.08)

let total = vm.eval_str("""
    const subtotal = [10, 20, 30].reduce((a, b) => a + b, 0);
    console.log("hello", name, subtotal);
    subtotal * (1 + taxRate);
""")?

let logs = vm.take_console() // ["hello Blood 60"]
```

### Live DOM & `<script>` execution against `html.Arena`

```blood
let dom = html.parse("<html><body><div id='app'></div><script>document.getElementById('app').textContent = 'Ready';</script></body></html>")
let vm = js.Vm.new()
let report = vm.run_document_scripts(mut dom)
// report.errors.is_empty() == true
```

### Live `fetch()` via `service Fetch`

```blood
pub layer MockFetch: js.Fetch {
    fn fetch(url: str, method: str, body: str) -> js.FetchReply fails { js.Error } {
        let _ = (method, body)
        js.FetchReply {
            status: 200
            status_text: "OK"
            url
            body: "{\"ok\":true}"
        }
    }
}

let dom = html.Arena.new()
let vm = js.Vm.new()
provide { MockFetch } {
    let val = vm.eval_with_fetch("fetch('https://example.test/api').then(r => r.json()).then(d => d.ok)", mut dom)?
    // vm.display(val) == "true"
}
```

## Public API (`namespace js`)

| Symbol | Signature | Description |
|---|---|---|
| `eval` / `eval_str` | `(source: str) -> Value / str fails { Error }` | One-shot standalone JS evaluation |
| `Vm` | `pub struct Vm` | Self-contained bytecode JS VM (`heap`, `max_instructions`, `console_logs`, `canvas_cmds`, etc.) |
| `Value` | `@derive(Copy) pub enum Value` | Zero-`unsafe` handle-based JS value |
| `Error` | `@derive(Eq, Show) pub enum Error` | `Syntax(str)`, `Runtime(str)`, `FuelExhausted` |
| `Fetch` / `FetchReply` | `pub service Fetch` / `pub struct FetchReply` | Capability-gated network hook (`Fetch.Offline` default) |
| `CanvasCmd` | `pub enum CanvasCmd` | Recorded 2D Canvas drawing commands |
| `Report` / `TickReport` / `EventReport` | `pub struct` | Structured execution, timer/rAF tick, and event dispatch summaries |
| `Vm.new` | `() -> Vm` | Create a fresh VM with full ES2025 + Web API intrinsics |
| `Vm.eval_standalone` / `Vm.eval_str` / `Vm.eval_to_string` | `(mut vm: Vm, source: str) -> Value / str fails { Error }` | Evaluate standalone JS without a DOM |
| `Vm.eval` / `Vm.eval_with_fetch` | `(mut vm: Vm, source: str, mut dom: html.Arena) -> Value ...` | Evaluate JS against a live `html.Arena` (offline or with `Fetch`) |
| `Vm.run_scripts` / `Vm.run_document_scripts` | `(mut vm: Vm, ..., mut dom: html.Arena) -> Report` | Run script batches or inline `<script>` / `<script type="module">` tags |
| `Vm.register_module` / `Vm.eval_module` | `(mut vm: Vm, specifier: str, source: str, ...)` | Register and evaluate ES Modules |
| `Vm.dispatch_user_event` / `_with_fetch` | `(mut vm: Vm, mut dom: html.Arena, ...)` | Dispatch DOM user events (`click`, `input`, `keydown`, etc.) |
| `Vm.tick` / `Vm.tick_with_fetch` / `Vm.has_pending_work` | `(mut vm: Vm, mut dom: html.Arena, now_ms: u64) -> TickReport` | Advance `setTimeout`, `setInterval`, and `requestAnimationFrame` |
| `Vm.set_location` / `Vm.set_user_agent` / `Vm.set_timezone` | `(mut vm: Vm, ...)` | Configure `window.location`, `navigator.userAgent`, and host timezone |
| `Vm.set_global_str` / `_f64` / `_bool` / `_val` / `Vm.get_global` | `(mut vm: Vm, name: str, ...)` | Read and write globals on `globalThis` |
| `Vm.take_console` / `Vm.display` | `(mut vm: Vm) -> Vec<str>` / `(vm: Vm, val: Value) -> str` | Drain `console` output and format JS values |
| `Vm.ws_open` / `Vm.ws_deliver_message` / `Vm.ws_take_outgoing` / `Vm.sse_deliver_event` | `(mut vm: Vm, ...)` | Host bridges for `WebSocket` and `EventSource` |
| `Vm.collect_garbage` / `Vm.create_realm` / `Vm.drain_microtasks` | `(mut vm: Vm, ...)` | Mark-and-sweep GC, isolated realms, and microtask draining |

## Development

```sh
blood pkg lock
blood check --all-errors
blood lint js
BLOOD_JOBS=2 blood test
```

## License

Apache-2.0 — see [LICENSE](LICENSE).
