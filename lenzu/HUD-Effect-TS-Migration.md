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

---

## LLM handoff: step-by-step implementation guide

> This section is written for an LLM assistant (or any developer) picking up this
> task cold. Every file, every line range, every shell command, and every
> acceptance criterion is spelled out explicitly. No context from prior
> conversations is required.

### Repository layout (as of v0.2.0)

```
lenzu/
└── lenzu_server/
    ├── src/
    │   ├── main.ts          ← Electron main process; UDP socket; IPC
    │   ├── config.ts        ← HudConfig interface + loadConfig()
    │   ├── preload.ts       ← contextBridge — exposes window.electronHUD
    │   ├── window-position.ts  ← pure utility: computePosition()
    │   └── renderer/
    │       ├── app.ts       ← renderer-side UI + IPC listener
    │       ├── index.html
    │       └── styles.css
    ├── src/__tests__/
    │   ├── config.test.ts
    │   └── window-position.test.ts
    ├── package.json
    ├── pnpm.json            ← onlyBuiltDependencies, overrides
    ├── pnpm-lock.yaml
    ├── build.mjs            ← esbuild build script
    ├── hud_config.json      ← runtime config (not committed — user-local)
    ├── tsconfig.json
    └── vitest.config.ts
```

Build output goes to `lenzu_server/dist/` via `pnpm run build` (esbuild).
Tests run with `pnpm test` (vitest).
The main repo root for git operations is
`~/projects/remote/github/mine/codemonkeyninja/lenzu`.

### Prerequisites before any phase

```bash
# From lenzu_server/ directory
pnpm install           # ensure node_modules is up to date
pnpm test              # all tests green before touching anything
pnpm run build         # dist/ compiles cleanly
```

---

### Phase 1 — Schema at the boundary

**Goal:** replace duck-typed `if (cmd.type === ...)` with a validated tagged
union and distinguish `FileNotFound` from `ParseError` on config load.
No `effect` package install required — `@effect/schema` is a standalone peer.

**Install:**
```bash
cd lenzu_server
pnpm add effect          # effect ships Schema, Struct, Option, etc. as one package
```

**Step 1a — `src/config.ts`: add `HudConfigSchema`**

Current file (`config.ts`) — full text for reference:
```typescript
import * as fs from 'fs'
import * as path from 'path'

export interface HudConfig {
  height: number
  background_opacity: number
  text_color: string
  font_size_pt: number
  min_font_size_pt: number
  bottom_margin: number
  udp_port: number
  default_text: string
}

export const DEFAULT_CONFIG: HudConfig = {
  height: 200,
  background_opacity: 0.72,
  text_color: '#f5e642',
  font_size_pt: 24,
  min_font_size_pt: 0,
  bottom_margin: 50,
  udp_port: 7331,
  default_text: 'Hello world, Hello Shiroe!',
}

export function loadConfig(configPath: string): HudConfig {
  try {
    const raw = fs.readFileSync(configPath, 'utf-8')
    return { ...DEFAULT_CONFIG, ...JSON.parse(raw) }
  } catch {
    return { ...DEFAULT_CONFIG }
  }
}
```

Target `config.ts`:
```typescript
import * as fs from 'fs'
import { Schema, Effect, Data } from 'effect'

export interface HudConfig {
  height: number
  background_opacity: number
  text_color: string
  font_size_pt: number
  min_font_size_pt: number
  bottom_margin: number
  udp_port: number
  default_text: string
}

export const DEFAULT_CONFIG: HudConfig = {
  height: 200,
  background_opacity: 0.72,
  text_color: '#f5e642',
  font_size_pt: 24,
  min_font_size_pt: 0,
  bottom_margin: 50,
  udp_port: 7331,
  default_text: 'Hello world, Hello Shiroe!',
}

// Partial schema — every field optional so missing keys fall back to DEFAULT_CONFIG
const HudConfigSchema = Schema.partial(Schema.Struct({
  height:             Schema.Number,
  background_opacity: Schema.Number.pipe(Schema.between(0, 1)),
  text_color:         Schema.String,
  font_size_pt:       Schema.Number,
  min_font_size_pt:   Schema.Number,
  bottom_margin:      Schema.Number,
  udp_port:           Schema.Number.pipe(Schema.between(1, 65535)),
  default_text:       Schema.String,
}))

// Two distinct error tags — caller can catch them separately
export class ConfigFileNotFound extends Data.TaggedError('ConfigFileNotFound')<{
  path: string; cause: unknown
}> {}
export class ConfigParseError extends Data.TaggedError('ConfigParseError')<{
  cause: unknown
}> {}

export const loadConfig = (
  configPath: string,
): Effect.Effect<HudConfig, ConfigFileNotFound | ConfigParseError> =>
  Effect.gen(function* () {
    const raw = yield* Effect.try({
      try:   () => fs.readFileSync(configPath, 'utf-8'),
      catch: (e) => new ConfigFileNotFound({ path: configPath, cause: e }),
    })
    const partial = yield* Schema.decodeUnknown(HudConfigSchema, { onExcessProperty: 'ignore' })(
      JSON.parse(raw),
    ).pipe(Effect.mapError((e) => new ConfigParseError({ cause: e })))
    return { ...DEFAULT_CONFIG, ...partial }
  })

// Legacy synchronous wrapper — used by existing main.ts until Phase 2
// Logs a warning on ParseError; silently defaults on FileNotFound.
export function loadConfigSync(configPath: string): HudConfig {
  return Effect.runSync(
    loadConfig(configPath).pipe(
      Effect.catchTag('ConfigFileNotFound', () => Effect.succeed(DEFAULT_CONFIG)),
      Effect.catchTag('ConfigParseError', (e) =>
        Effect.sync(() => {
          console.warn('[HUD] hud_config.json parse error — using defaults:', e.cause)
          return DEFAULT_CONFIG
        }),
      ),
    ),
  )
}
```

Update `main.ts` line ~30 to call `loadConfigSync` instead of `loadConfig`:
```typescript
// Before:
config = loadConfig(path.join(app.getAppPath(), 'hud_config.json'))
// After:
config = loadConfigSync(path.join(app.getAppPath(), 'hud_config.json'))
```

**Step 1b — `src/main.ts`: add `UdpMessageSchema` and replace if-chain**

Locate the `socket.on('message', ...)` handler at approximately line 92–123.
Current code (abridged):
```typescript
socket.on('message', (msg) => {
  const text = msg.toString('utf-8').trim()
  try {
    const cmd = JSON.parse(text)
    if (cmd.type === 'shutdown') { ... }
    if (cmd.type === 'position' && ...) { ... }
    if (cmd.type === 'message' && typeof cmd.text === 'string') {
      mainWindow?.webContents.send('hud-text-changed', cmd.text)
      return
    }
  } catch { }
  mainWindow?.webContents.send('hud-text-changed', text)
})
```

Add schema at top of file (after imports):
```typescript
import { Schema, Effect } from 'effect'

const UdpMessageSchema = Schema.Union(
  Schema.Struct({ type: Schema.Literal('message'),  text: Schema.String }),
  Schema.Struct({ type: Schema.Literal('shutdown') }),
  Schema.Struct({ type: Schema.Literal('position'),
                  pos:  Schema.Union(Schema.Literal('top'), Schema.Literal('bottom')) }),
  Schema.Struct({ type: Schema.Literal('plaintext'), text: Schema.String }),
)
type UdpMessage = Schema.Schema.Type<typeof UdpMessageSchema>

function decodeUdpMessage(raw: string): UdpMessage {
  try {
    const parsed = JSON.parse(raw)
    const result = Schema.decodeUnknownSync(UdpMessageSchema, { onExcessProperty: 'ignore' })(parsed)
    return result
  } catch {
    // Not JSON or unrecognised shape — treat as plain text (backward compat)
    return { type: 'plaintext', text: raw }
  }
}
```

Replace the `socket.on('message', ...)` handler body:
```typescript
socket.on('message', (msg) => {
  const raw  = msg.toString('utf-8').trim()
  const cmd  = decodeUdpMessage(raw)
  switch (cmd.type) {
    case 'message':
    case 'plaintext':
      mainWindow?.webContents.send('hud-text-changed', cmd.text)
      break
    case 'position':
      // reposition logic (currently handled via ipcMain 'move-window')
      mainWindow?.webContents.send('hud-position-changed', cmd.pos)
      break
    case 'shutdown':
      closeSocket()
      app.quit()
      break
  }
})
```

The `switch` is exhaustive — TypeScript will error if a new union arm is added
without a corresponding `case`.

**Phase 1 acceptance criteria:**
- `pnpm run build` — no TypeScript errors
- `pnpm test` — all existing tests still pass
- Manual: run `lenzu-0.2.0`, send `{"type":"garbage"}` via UDP → fallback to
  plaintext, no crash
- Manual: corrupt `hud_config.json` with a bad value
  (e.g. `"background_opacity": "not-a-number"`) → console warning printed,
  defaults used, app starts normally

---

### Phase 2 — Queue bridge in main process

**Goal:** decouple the UDP socket callback from `webContents.send()` using
`Queue.unbounded`. The socket callback becomes a thin `Queue.unsafeOffer` call;
all dispatch logic moves into an `Effect.forever` loop.

**Step 2a — restructure `main.ts` around `Effect.gen`**

The `app.whenReady()` block becomes an `Effect.gen` program run via
`Effect.runPromise` at the bottom of the file.

Skeleton target structure for `main.ts`:
```typescript
import { Effect, Queue } from 'effect'
// ... existing imports ...

// ─── program ────────────────────────────────────────────────────────────────

const program = Effect.gen(function* () {
  // 1. Load config
  const config = yield* loadConfig(path.join(app.getAppPath(), 'hud_config.json')).pipe(
    Effect.catchTag('ConfigFileNotFound', () => Effect.succeed(DEFAULT_CONFIG)),
    Effect.catchTag('ConfigParseError', (e) =>
      Effect.sync(() => { console.warn('[HUD] config parse error:', e.cause); return DEFAULT_CONFIG })
    ),
  )

  // 2. Wait for Electron ready
  yield* Effect.promise(() => app.whenReady())

  // 3. Create window (existing createWindow logic, extracted into a function)
  const win = yield* Effect.sync(() => createWindow(config))

  // 4. Create UDP message queue
  const queue = yield* Queue.unbounded<UdpMessage>()

  // 5. Bind UDP socket — callback only does Queue.unsafeOffer
  const socket = dgram.createSocket('udp4')
  socket.on('message', (msg) => {
    Queue.unsafeOffer(queue, decodeUdpMessage(msg.toString('utf-8').trim()))
  })
  socket.on('error', (err) => { console.error('UDP error:', err); socket.close() })
  yield* Effect.async<void>((resume) => {
    socket.bind(config.udp_port, '127.0.0.1', () => resume(Effect.void))
  })

  // 6. Register IPC handlers
  ipcMain.handle('get-config', () => config)
  ipcMain.on('move-window', (_e, pos: string) => {
    const bounds = screen.getPrimaryDisplay().workAreaSize
    const { x, y } = computePosition(pos as WindowPosition, bounds, config.bottom_margin)
    win.setPosition(x, y)
  })

  // 7. Dispatch loop — runs forever, one message at a time
  yield* Effect.forever(
    Effect.gen(function* () {
      const cmd = yield* Queue.take(queue)
      switch (cmd.type) {
        case 'message':
        case 'plaintext':
          win.webContents.send('hud-text-changed', cmd.text)
          break
        case 'position':
          win.webContents.send('hud-position-changed', cmd.pos)
          break
        case 'shutdown':
          socket.close()
          app.quit()
          break
      }
    })
  )
})

// ─── entry point ────────────────────────────────────────────────────────────

app.on('before-quit', () => { /* closeSocket() — handled via shutdown cmd or quit event */ })

Effect.runPromise(program).catch((e) => {
  console.error('[HUD] fatal error:', e)
  process.exit(1)
})
```

**Phase 2 acceptance criteria:**
- `pnpm run build` — no errors
- Run `lenzu-0.2.0` — HUD appears, OCR results display as before
- Send 20 UDP messages in rapid succession — all are displayed (queue buffers, none dropped)
- Send `{"type":"shutdown"}` via UDP — app exits cleanly

---

### Phase 3 — Layer/Tag DI + Ref state

**Goal:** extract `HudConfig`, `HudWindow`, `UdpSocket` as Effect services with
`Tag` + `Layer`. All mutable state moved into `Ref` / `SynchronizedRef`.
Main process becomes purely declarative composition at the edge.

> **sudoku-TS ref:** [Layer / Tag DI](https://github.com/HidekiAI/sudoku-TS/blob/trunk/docs/effect-ts-patterns.md#layer--tag-di-packageserversrcservices) — follow exactly the `GameStore → GameStoreLive` pattern.

**Step 3a — create `src/services/hud-config.ts`**
```typescript
import { Context, Layer, Effect } from 'effect'
import { HudConfig, DEFAULT_CONFIG, loadConfig } from '../config.js'
import * as path from 'path'

// Tag
export class HudConfigService extends Context.Tag('HudConfigService')<
  HudConfigService,
  HudConfig
>() {}

// Live layer — reads hud_config.json relative to app root
export const HudConfigLive = (appPath: string) =>
  Layer.effect(
    HudConfigService,
    loadConfig(path.join(appPath, 'hud_config.json')).pipe(
      Effect.catchTag('ConfigFileNotFound', () => Effect.succeed(DEFAULT_CONFIG)),
      Effect.catchTag('ConfigParseError', (e) =>
        Effect.sync(() => { console.warn('[HUD] config parse error:', e.cause); return DEFAULT_CONFIG })
      ),
    ),
  )

// Test layer — injects a fixed config without touching the filesystem
export const HudConfigTest = (cfg: Partial<HudConfig> = {}) =>
  Layer.succeed(HudConfigService, { ...DEFAULT_CONFIG, ...cfg })
```

**Step 3b — create `src/services/hud-window.ts`**
```typescript
import { Context, Layer, Effect } from 'effect'
import { BrowserWindow } from 'electron'

export interface HudWindowService {
  readonly sendText:    (text: string)     => Effect.Effect<void>
  readonly sendPosition:(pos: string)      => Effect.Effect<void>
  readonly close:       ()                 => Effect.Effect<void>
}

export class HudWindowTag extends Context.Tag('HudWindow')<
  HudWindowTag,
  HudWindowService
>() {}

export const HudWindowLive = (win: BrowserWindow) =>
  Layer.succeed(HudWindowTag, {
    sendText:     (t)   => Effect.sync(() => win.webContents.send('hud-text-changed', t)),
    sendPosition: (pos) => Effect.sync(() => win.webContents.send('hud-position-changed', pos)),
    close:        ()    => Effect.sync(() => win.close()),
  })

// Test layer — collects sent messages for assertion in tests
export const HudWindowTest = () => {
  const sent: string[] = []
  return {
    layer: Layer.succeed(HudWindowTag, {
      sendText:     (t)   => Effect.sync(() => { sent.push(t) }),
      sendPosition: (pos) => Effect.sync(() => { sent.push(`position:${pos}`) }),
      close:        ()    => Effect.void,
    }),
    sent,
  }
}
```

**Step 3c — update `main.ts` composition**
```typescript
import { Effect, Layer } from 'effect'
import { HudConfigLive, HudConfigService } from './services/hud-config.js'
import { HudWindowLive, HudWindowTag }      from './services/hud-window.js'

const mainProgram = Effect.gen(function* () {
  const config = yield* HudConfigService
  // ... create window, bind socket, run dispatch loop using HudWindowTag ...
})

const AppLayer = Layer.merge(
  HudConfigLive(app.getAppPath()),
  // HudWindowLive is provided after createWindow() resolves — compose inline
)

Effect.runPromise(
  Effect.provide(mainProgram, AppLayer)
).catch((e) => { console.error('[HUD] fatal:', e); process.exit(1) })
```

**Phase 3 acceptance criteria:**
- All existing functionality unchanged
- New test: `src/__tests__/dispatch.test.ts` — pre-populate a `Queue` with
  `[{type:'message', text:'hello'}]`, provide `HudWindowTest` layer, run the
  dispatch loop for one iteration, assert `sent === ['hello']`
- `pnpm test` — all tests pass including the new dispatch test

---

### Phase 4 — Renderer (optional)

**Goal:** apply `SynchronizedRef<RendererState>`, `Struct.evolve`, and
`Effect.runPromise` at the single renderer entry point.

> **sudoku-TS ref:** [Recursive Game Loop](https://github.com/HidekiAI/sudoku-TS/blob/trunk/docs/effect-ts-patterns.md#recursive-game-loop-packagesclientsrcmaints) — the renderer's IPC-driven update cycle is structurally identical to the sudoku client game loop: wait for an event (`Queue.take`), update state (`SynchronizedRef.update` with `Struct.evolve`), render (`Effect.sync` DOM update), repeat.

**Current renderer state (`renderer/app.ts`):**
```typescript
let cfg: HudConfig = { ... }    // line ~4
let posIndex = 2                 // line ~5
```

**Target:**
```typescript
import { SynchronizedRef, Struct, Queue, Effect } from 'effect'

interface RendererState {
  readonly cfg:      HudConfig
  readonly posIndex: 0 | 1 | 2
}

const init = Effect.gen(function* () {
  const state = yield* SynchronizedRef.make<RendererState>({
    cfg:      DEFAULT_CONFIG,
    posIndex: 2,
  })

  const cfg = yield* Effect.promise(() => window.electronHUD.getConfig())
  yield* SynchronizedRef.update(state, (s) => Struct.evolve(s, { cfg: () => cfg }))

  // IPC text listener — push into Queue, pull in render loop
  const textQueue = yield* Queue.unbounded<string>()
  window.electronHUD.onTextChanged((text) => Queue.unsafeOffer(textQueue, text))

  // Arrow key position cycling
  document.addEventListener('keydown', (e) => {
    if (e.key === 'ArrowUp' || e.key === 'ArrowDown') {
      SynchronizedRef.update(state, (s) =>
        Struct.evolve(s, {
          posIndex: (i) => {
            const next = e.key === 'ArrowUp' ? ((i + 2) % 3) : ((i + 1) % 3)
            window.electronHUD.moveWindow(['top','center','bottom'][next])
            return next as 0 | 1 | 2
          },
        })
      )
    }
  })

  // Render loop
  yield* Effect.forever(
    Effect.gen(function* () {
      const text = yield* Queue.take(textQueue)
      const { cfg: currentCfg } = yield* SynchronizedRef.get(state)
      renderText(text, currentCfg)    // pure DOM update — stays as native JS
    })
  )
})

// Single program edge — one catch, all errors surface here
Effect.runPromise(init).catch((e) => console.error('[HUD renderer] fatal:', e))
```

**Phase 4 acceptance criteria:**
- Bundle size measurement: `pnpm run build && ls -lh dist/renderer/app.js`
  Compare before/after. If > 500 KB, evaluate tree-shaking options.
- All manual smoke tests from Phase 2 pass
- Arrow key position cycling still works

---

### Shared conventions (apply across all phases)

1. **No `throw` inside Effect code.** Use `Effect.try` / `Effect.tryPromise` at
   every I/O boundary. See [Error Handling Philosophy](https://github.com/HidekiAI/sudoku-TS/blob/trunk/docs/effect-ts-patterns.md#error-handling-philosophy--like-rust-resultt-e-never-throw).

2. **Every `??` default needs a `// Safety:` comment** explaining why the
   fallback is provably a no-op. See [Fallback Safety](https://github.com/HidekiAI/sudoku-TS/blob/trunk/docs/effect-ts-patterns.md#fallback-safety--when-to---unwrap_or-vs-when-to-fail).

3. **No `!` non-null assertions in new code.** Replace with `Option` or a
   nullable-safe accessor.

4. **State transitions via `Struct.evolve`, not `{ ...spread }`.**
   See [Struct.update / Struct.evolve](https://github.com/HidekiAI/sudoku-TS/blob/trunk/docs/effect-ts-patterns.md#structupdate--structevolve).

5. **Tests live in `src/__tests__/`** (vitest). Each new service gets its own
   test file. Use `HudConfigTest` / `HudWindowTest` layers — never mock the
   filesystem or the Electron API in tests.

6. **Build command:** `pnpm run build` from `lenzu_server/`.
   **Test command:** `pnpm test` from `lenzu_server/`.
   **Run:** `~/.local/bin/lenzu` (AppImage, daily driver) or
   `./target/release/lenzu` after `cargo build --release -p lenzu`.

7. **Do not version-bump** for this refactor. It is an internal architectural
   change. The next version bump happens when a user-visible feature ships.
