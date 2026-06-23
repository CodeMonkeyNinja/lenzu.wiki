# HUD Effect-TS Migration Scope

> Reference implementation: [sudoku-TS effect-ts patterns catalog](https://github.com/HidekiAI/sudoku-TS/blob/trunk/docs/effect-ts-patterns.md)
>
> The patterns catalog documents every Effect-TS feature used in sudoku-TS with
> worked examples, Rust analogues, and the rationale for choosing Effect over
> plain TypeScript. Each section below links directly to the relevant catalog entry.

This document scopes a migration of `lenzu_server` (the Electron HUD overlay) to
the Effect-TS architectural style established in sudoku-TS. It maps every current
pain point to the specific pattern that addresses it, proposes service boundaries,
and outlines a phased migration strategy.

---

## Current pain points → Effect-TS patterns that fix them

### 1. UDP message payload has no validated type (`main.ts:96–122`)

**Current:**
```typescript
try {
  const cmd = JSON.parse(text);
  if (cmd.type === 'shutdown') { ... }
  if (cmd.type === 'position') { ... }
  if (cmd.type === 'message' && typeof cmd.text === 'string') { ... }
} catch {
  // Not JSON — treat as plain text (backward compat)
}
```
This is duck typing. `cmd.type` is `any`. A missing `text` field on a `message`
command silently passes `undefined` to `webContents.send()`. A new command type
is added → every `if` chain must be updated by hand with no compile-time
exhaustiveness check.

**Fix: `Schema` + tagged union**

> **sudoku-TS refs:**
> - [Schema — Single-Declaration Validation + Type Inference](https://github.com/HidekiAI/sudoku-TS/blob/trunk/docs/effect-ts-patterns.md#schema--single-declaration-validation--type-inference-packagesshardsrcschemas) — `Schema.decodeUnknown` as the typed boundary; `CellValueSchema`, `CoordSchema`
> - [Discriminated Unions with Schema.TaggedUnion](https://github.com/HidekiAI/sudoku-TS/blob/trunk/docs/effect-ts-patterns.md#discriminated-unions-with-schematagged-union) — exact pattern for `MoveSchema` (`PlaceNumber | Erase | Quit`); `UdpMessage` mirrors this with `message | shutdown | position`
> - [Compile-Time Guarantees](https://github.com/HidekiAI/sudoku-TS/blob/trunk/docs/effect-ts-patterns.md#compile-time-guarantees) — the guarantee table: "Missing a case in a switch → Tagged union, exhaustive matching"

Exact analog of `KeyEvent` / `MoveSchema` from sudoku-TS:

```typescript
const UdpMessageSchema = Schema.Union(
  Schema.Struct({ type: Schema.Literal("message"), text: Schema.String }),
  Schema.Struct({ type: Schema.Literal("shutdown") }),
  Schema.Struct({ type: Schema.Literal("position"),
                  pos: Schema.Union(Schema.Literal("top"), Schema.Literal("bottom")) }),
)
type UdpMessage = Schema.Schema.Type<typeof UdpMessageSchema>

// In dispatch — exhaustive by construction, no instanceof/duck-typing:
switch (msg.type) {
  case "message":  yield* sendToRenderer(msg.text); break
  case "shutdown": yield* shutdown();               break
  case "position": yield* moveWindow(msg.pos);      break
}
```

Plain-text backward compat is modeled as a fifth union arm:
`Schema.Struct({ type: Schema.Literal("plaintext"), text: Schema.String })`
injected before `decodeUnknown` is called (wrap raw non-JSON in that shape).

---

### 2. UDP socket events push directly into `webContents.send()` (`main.ts:100–114`)

**Current:**
```typescript
socket.on('message', (msg) => {
  const text = msg.toString('utf-8').trim();
  // ... parse, dispatch ...
  mainWindow.webContents.send('hud-text-changed', cmd.text);
});
```
The callback is push-based and fires synchronously inside the socket event loop.
`mainWindow` is checked for null here, but there is no backpressure — if the
renderer is busy or the window is not yet ready, messages are silently dropped.

**Fix: `Queue` as push→pull bridge**

> **sudoku-TS ref:**
> - [Queue + Raw Stdin](https://github.com/HidekiAI/sudoku-TS/blob/trunk/docs/effect-ts-patterns.md#queue--raw-stdin-packagesclientsrcuiinputts) — `makeReadKey()`: `process.stdin.on('data', ...)` writes to `Queue.unbounded<KeyEvent>` via `Queue.unsafeOffer`; `Queue.take` is the pull side. UDP socket replacing stdin is a structural 1:1 swap.
> - [How `yield*` Works](https://github.com/HidekiAI/sudoku-TS/blob/trunk/docs/effect-ts-patterns.md#how-yield-works-the-key-to-effect-ts) — why `Queue.take` suspends the generator instead of blocking the thread: the runtime calls `.next()` only when the queue has an item.

Exact analog of the `stdin onData → Queue.unbounded → readKey` pattern from
sudoku-TS input.ts:

```typescript
// Setup (once):
const queue = yield* Queue.unbounded<UdpMessage>()

socket.on('message', (raw) => {
  const msg = decodeOrPlaintext(raw)   // pure, synchronous
  Queue.unsafeOffer(queue, msg)        // non-blocking, no await
})

// Processing loop (pull side):
const processLoop: Effect.Effect<never, never, HudWindow | HudConfig> =
  Effect.forever(Effect.gen(function* () {
    const msg = yield* Queue.take(queue)   // suspends when empty
    yield* dispatch(msg)
  }))
```

Benefits:
- `socket.on` callback stays thin — no `mainWindow` null-check, no IPC call
- Backpressure is built in — `Queue.take` naturally buffers
- The dispatch loop is testable: provide a pre-populated `Queue` in tests without a real UDP socket

---

### 3. `HudConfig` loading silently swallows all errors (`config.ts:25–31`)

**Current:**
```typescript
export function loadConfig(configPath: string): HudConfig {
  try {
    const raw = fs.readFileSync(configPath, 'utf-8');
    return { ...DEFAULT_CONFIG, ...JSON.parse(raw) };
  } catch {
    return { ...DEFAULT_CONFIG };   // ← file not found AND malformed JSON → same fallback
  }
}
```
A typo in `hud_config.json` is indistinguishable from a missing file. The spread
`{ ...DEFAULT_CONFIG, ...parsed }` is also unchecked — a misspelled key in the
JSON file creates a ghost property rather than a validation error.

**Fix: `Schema` + `Effect` config loader**

> **sudoku-TS refs:**
> - [Schema — Single-Declaration Validation](https://github.com/HidekiAI/sudoku-TS/blob/trunk/docs/effect-ts-patterns.md#schema--single-declaration-validation--type-inference-packagesshardsrcschemas) — `Schema.Struct` with piped refinements (`Schema.between`, `Schema.positive`) for constrained numeric fields
> - [Effect.catchTag / Effect.catchAll](https://github.com/HidekiAI/sudoku-TS/blob/trunk/docs/effect-ts-patterns.md#effectcatchtag--effectcatchall-packageserversrcroutes) — `Effect.catchTag("ParseError", ...)` vs `Effect.catchAll` at the call site; same two-tier pattern used in game-routes.ts for 400 vs 500 separation
> - [Error Handling Philosophy](https://github.com/HidekiAI/sudoku-TS/blob/trunk/docs/effect-ts-patterns.md#error-handling-philosophy--like-rust-resultt-e-never-throw) — "Error handlers sit at the top, never in the middle": `FileNotFound` is caught at the call site; `ParseError` propagates up

```typescript
const HudConfigSchema = Schema.Struct({
  height:             Schema.Number.pipe(Schema.positive()),
  background_opacity: Schema.Number.pipe(Schema.between(0, 1)),
  text_color:         Schema.String,
  font_size_pt:       Schema.Number.pipe(Schema.positive()),
  min_font_size_pt:   Schema.Number,
  bottom_margin:      Schema.Number,
  udp_port:           Schema.Number.pipe(Schema.between(1, 65535)),
  default_text:       Schema.String,
}).pipe(Schema.partial())   // every field optional — missing keys default

const loadConfig = (configPath: string): Effect.Effect<HudConfig, ConfigError> =>
  Effect.gen(function* () {
    const raw = yield* Effect.tryPromise({
      try: () => fs.promises.readFile(configPath, 'utf-8'),
      catch: (e) => new ConfigError({ tag: "FileNotFound", path: configPath, cause: e }),
    })
    const partial = yield* Schema.decodeUnknown(HudConfigSchema)(JSON.parse(raw)).pipe(
      Effect.mapError((e) => new ConfigError({ tag: "ParseError", cause: e }))
    )
    return { ...DEFAULT_CONFIG, ...partial }   // Struct.evolve alternative for merging
  })
```

Two distinct error tags: `FileNotFound` (expected, fall back to defaults) vs
`ParseError` (unexpected, log a warning so the user knows their JSON is wrong).
At the call site:

```typescript
yield* loadConfig(configPath).pipe(
  Effect.catchTag("FileNotFound", () => Effect.succeed(DEFAULT_CONFIG)),
  // ParseError propagates — user sees a console warning
)
```

---

### 4. Mutable module-level state (`main.ts`, `renderer/app.ts`)

**Current:**
```typescript
// main.ts
let mainWindow: BrowserWindow | null = null;
let config: HudConfig = DEFAULT_CONFIG;
let socketClosed = false;

// renderer/app.ts
let cfg: HudConfig = { ... };
let posIndex = 2;
```

These are raw `let` bindings — mutation is untracked, concurrent access is
unsafe, and state transitions are invisible to the type system.

**Fix: `Ref` / `SynchronizedRef`**

> **sudoku-TS refs:**
> - [SynchronizedRef / HashMap](https://github.com/HidekiAI/sudoku-TS/blob/trunk/docs/effect-ts-patterns.md#synchronizedref--hashmap-packageserversrcservicesgame-storets) — `SynchronizedRef.make`, `.get`, `.update` with an atomic callback; the TOCTOU warning in the Error Handling section applies directly to `mainWindow` null-checks interleaved with IPC sends
> - [Immutability](https://github.com/HidekiAI/sudoku-TS/blob/trunk/docs/effect-ts-patterns.md#immutability-the-bedrock-fp-pattern) — every field `readonly`, every transition returns a new object; `RendererState` follows the same `ClientState` pattern from state.ts

```typescript
// main.ts services
interface HudWindowService {
  readonly get: Effect.Effect<BrowserWindow | null>
  readonly set: (w: BrowserWindow | null) => Effect.Effect<void>
}

// renderer/app.ts
interface RendererState {
  readonly cfg: HudConfig
  readonly posIndex: 0 | 1 | 2
}
const state = yield* SynchronizedRef.make<RendererState>({
  cfg: DEFAULT_CONFIG,
  posIndex: 2,
})

// All transitions via Struct.evolve — typos caught at compile time:
yield* SynchronizedRef.update(state, (s) =>
  Struct.evolve(s, { posIndex: () => ((s.posIndex + 1) % 3) as 0 | 1 | 2 })
)
```

---

### 5. Unhandled promise rejection in renderer (`renderer/app.ts:67`)

**Current:**
```typescript
init().catch(console.error);   // ← rejection swallowed silently
```
And in the compiled renderer.js:
```javascript
window.hudAPI.getConfig().then((initialCfg) => {
  applyConfig(initialCfg);
});
// No .catch() at all
```

**Fix: `Effect.runPromise` at the single program edge**

> **sudoku-TS ref:**
> - [Error Handling Philosophy](https://github.com/HidekiAI/sudoku-TS/blob/trunk/docs/effect-ts-patterns.md#error-handling-philosophy--like-rust-resultt-e-never-throw) — Rule 2: "Error handlers sit at the top, never in the middle." `init().catch(console.error)` is a middle-layer catch masquerading as a top-level one. The single `Effect.runPromise` at `main.ts` bottom is the correct boundary — see main.ts composition in sudoku-TS.

```typescript
// renderer/app.ts — single entry point, all errors surface here
Effect.runPromise(
  program.pipe(
    Effect.catchAll((e) => Effect.sync(() => console.error('[HUD] fatal:', e)))
  )
)
```

One `catch` at the top, all internal paths use typed `Effect` error channels.

---

### 6. `{ ...spread }` for config and state updates

**Current:**
```typescript
return { ...DEFAULT_CONFIG, ...JSON.parse(raw) };      // config.ts
return { ...state, posIndex: newPos };                  // hypothetical
```

Typo on a spread key introduces a ghost property — no compile error.

**Fix: `Struct.evolve`** — exact same motivation as sudoku-TS state.ts:

> **sudoku-TS refs:**
> - [Struct.update / Struct.evolve](https://github.com/HidekiAI/sudoku-TS/blob/trunk/docs/effect-ts-patterns.md#structupdate--structevolve) — the `messsage` typo example is the canonical illustration; `RendererState` spread updates are the same bug class
> - [Migration: what we changed from](https://github.com/HidekiAI/sudoku-TS/blob/trunk/docs/effect-ts-patterns.md#migration-what-we-changed-from-and-why-its-tempting-not-to) — the "10:1 signal-to-noise" argument for why spread is tempting and why `Struct.evolve` is still worth it

```typescript
return Struct.evolve(state, { posIndex: () => newPos })
// Struct.evolve(state, { posIndx: () => newPos })
//   ^^ Error: '"posIndx"' is not a key of RendererState
```

---

## What stays as plain TypeScript (no Effect-TS)

**DOM manipulation in the renderer** (`renderer/app.ts:34–41`):
```typescript
subtitleText.textContent = text;
subtitleText.style.color = cfg.text_color;
subtitleBox.style.background = text ? `rgba(...)` : "transparent";
```
Pure expression — no side effects that need tracking, no error surface, no
concurrency. Native JS is the right tool here.

> **sudoku-TS ref:**
> - [When Native JS Is More Elegant Than effect-ts](https://github.com/HidekiAI/sudoku-TS/blob/trunk/docs/effect-ts-patterns.md#when-native-js-is-more-elegant-than-effect-ts) — the `hasNoConflicts` example and the decision table ("Use native JS" vs "Use effect-ts"). DOM `textContent` and `style` assignments are pure synchronous expressions with no error surface — they sit firmly in the "native wins" column.

**CSS animations** — `slideIn` / `fadeOut` keyframes. No Effect involved.

**`computePosition()`** (`window-position.ts`) — already a pure function
with tests. No change needed.

---

## Proposed service boundaries

> **sudoku-TS ref:**
> - [Layer / Tag DI](https://github.com/HidekiAI/sudoku-TS/blob/trunk/docs/effect-ts-patterns.md#layer--tag-di-packageserversrcservices) — `GameStore` Tag + `GameStoreLive` Layer is the template; `HudWindow` and `UdpSocket` follow the same `Context.GenericTag → Layer.fromEffect` pattern. "Swapping implementations for tests is one line — replace the Live Layer with a Test Layer."
> - [Effect.gen](https://github.com/HidekiAI/sudoku-TS/blob/trunk/docs/effect-ts-patterns.md#effectgen-all-packages) — `MessageDispatch` is written as `Effect.gen(function* () { ... })`, the same style as `createGame` in game-service.ts

```
main.ts (program edge)
├── HudConfig       Tag — loaded once, read-only after init
│     Layer: loadConfig(path) | testLayer(DEFAULT_CONFIG)
│
├── UdpSocket       Tag — dgram socket lifecycle
│     Layer: acquireRelease(dgram.createSocket, socket.close)
│     Queue.unbounded<UdpMessage> wired here
│
├── HudWindow       Tag — BrowserWindow ref + IPC send
│     Layer: acquireRelease(createWindow, window.close)
│     Methods: sendText(t), moveWindow(pos), isReady()
│
└── MessageDispatch — pure Effect that reads Queue, calls HudWindow methods
      Requires: UdpSocket.queue, HudWindow, HudConfig
      Testable: provide a pre-filled Queue + mock HudWindow Layer

renderer/app.ts (Chromium context — lighter Effect usage)
├── SynchronizedRef<RendererState>   — cfg + posIndex
├── Queue.unbounded<string>          — text messages from IPC
└── renderLoop                       — pure DOM updates driven by Queue.take
```

---

## Migration phases

### Phase 1 — Schema at the boundary (low risk, high value)
- Add `UdpMessageSchema` (tagged union) in `main.ts`
- Add `HudConfigSchema` in `config.ts` with partial decode + two-error-tag loading
- Replace duck-typed `if (cmd.type === ...)` with exhaustive `switch` on decoded type
- No architectural change — same `socket.on('message', ...)` callback structure

Deliverable: compile-time exhaustiveness on UDP commands, `ParseError` vs
`FileNotFound` distinction on config load. Zero runtime behavior change.

### Phase 2 — Queue bridge in main process
- Install `effect` package
- Replace `socket.on('message', () => webContents.send(...))` with `Queue.unsafeOffer`
- Add `Effect.forever(Queue.take → dispatch)` loop in `app.whenReady`
- Wrap `app.whenReady` + socket lifecycle in `Effect.runPromise` at `main.ts` bottom

Deliverable: push→pull decoupling. `mainWindow` null-check moves out of the
socket callback and into the dispatch loop where it can be typed.

### Phase 3 — Layer/Tag DI + Ref state
- Introduce `HudConfig`, `HudWindow`, `UdpSocket` Tags
- Replace `let mainWindow`, `let config`, `let socketClosed` with managed `Ref`s
- Compose Layers in `main.ts` at the program edge
- Add test Layers (mock window, pre-populated queue, fixed config)

Deliverable: every dependency is visible at the composition boundary. Tests
can run the full dispatch loop without a real Electron window or UDP socket.

### Phase 4 — Renderer (optional / lower priority)
- Add `SynchronizedRef<RendererState>` for `cfg` + `posIndex`
- Replace `{ ...spread }` state updates with `Struct.evolve`
- Wrap `init().catch(console.error)` with `Effect.runPromise` at the single edge
- Wire renderer IPC listener to `Queue.unbounded<string>` for text updates

Renderer runs in Chromium — Effect-TS bundle adds ~300 KB to the renderer
script. Worth doing if Phase 3 test coverage motivates it; not required for
correctness.

---

## What this migration does NOT do

- Does not change the UDP wire protocol or IPC channel names
- Does not change `hud_config.json` file format
- Does not require a version bump on its own (internal refactor only)
- Does not affect the AppImage build — `lenzu_server` bundles the same way
- Does not introduce React/Vue/any UI framework — renderer stays vanilla DOM

---

## Open questions before starting Phase 1

1. **Effect bundle size in renderer**: the full `effect` package is ~300 KB
   minified. Phase 1–3 are main-process only (Node context), so bundle size
   is not a concern there. Phase 4 (renderer) needs a measurement.
2. **Plain-text backward compat**: the `catch {}` fallback that treats
   non-JSON UDP bytes as raw text is the only `lenzu` client compatibility
   concern. The `Schema.Union` approach preserves it by wrapping the raw
   string in a synthetic `{ type: "plaintext", text: raw }` shape before
   decode — verify this covers all current `lenzu` send paths.
3. **`hud_config.json` unknown keys**: the current spread silently accepts
   unknown keys from the JSON file. `Schema.Struct` rejects them by default.
   Use `Schema.Struct(...).pipe(Schema.extend(Schema.Record(...)))` or
   `Schema.partial()` on unknown keys, or strip unknowns with
   `Schema.decodeUnknown(S, { onExcessProperty: "ignore" })`.
