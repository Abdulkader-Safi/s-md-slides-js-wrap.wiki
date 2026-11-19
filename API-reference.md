Signatures as declared in `js/core.d.ts` and `js/index.d.ts`. Model types (`Op`, `Slide`, `Element` and the rest) are covered in [[Reading decks|Reading-decks]] and live in the package's `types/` folder.

## Exports

| Export | From | Notes |
| --- | --- | --- |
| `Deck` | both entries | The class below |
| `EngineError` | both | Thrown by `apply` and `applyBatch` |
| `SLIDE_CSS: string` | both | Stylesheet for `slideHtml` output. Since 0.2.0 |
| `init(wasm): Promise<void>` | both | Loads the engine. Needed only with `core`. Since 0.2.0 |
| `initSync(wasm): void` | both | Synchronous `init`. Since 0.2.0 |
| `isReady(): boolean` | both | Since 0.2.0 |
| `formatVersion(): number` | both | Deck format version, now `1`. Since 0.2.0 |
| `FORMAT_VERSION: number` | `s-md-slides` | Same value as a constant |
| `fileResolver(deckPath): AssetResolver` | `s-md-slides` | Reads assets from disk, inside the deck's folder only |
| WASM bytes (default export) | `s-md-slides/wasm` | `Uint8Array` when a bundler inlines it. Since 0.2.0 |

`init` and `initSync` take a `BufferSource` (a `Uint8Array`, `ArrayBuffer` or Node `Buffer`) or a compiled `WebAssembly.Module`. `init` also accepts a promise of one.

## class Deck

```ts
new Deck(src: string)
Deck.parse(src: string): Deck
```

Parses deck text. Problems go to `diagnostics`; nothing throws, except using `core` before `init`.

### Properties (read-only)

| Property | Type | |
| --- | --- | --- |
| `text` | `string` | Current text. Byte for byte the input until an op runs |
| `model` | `DeckModel` | A fresh snapshot on every read |
| `diagnostics` | `Diagnostic[]` | Problems in the current text |
| `readOnly` | `boolean` | Newer format version or over a size limit |
| `canvas` | `{ width: number, height: number }` | |
| `theme` | `Theme` | Colors, fonts and background in use |

### Editing

| Method | Returns | Throws |
| --- | --- | --- |
| `apply(op: Op)` | `Op`: the inverse | `EngineError`, deck unchanged |
| `applyBatch(ops: Op[])` | `Op`: one inverse for all | `EngineError`, deck unchanged |

### Queries

| Method | Returns |
| --- | --- |
| `elementsAt(slide, x, y)` | `string[]`: ids under the point, topmost first |
| `search(query)` | `Hit[]`: `{ slide, element?, field: "body" \| "notes" }` |
| `resolvedStyle(id)` | `ResolvedStyle \| null` |
| `assets()` | `AssetRef[]`: `{ path, kind, used_by }` |
| `timeline(slide)` | `Timeline \| null` |
| `stateAt(slide, t, step?)` | `Record<string, State> \| null` |
| `loadTheme(resolver)` | `Diagnostic[]`. Loads `theme: file.json` from front matter |

### Exports

| Method | Returns |
| --- | --- |
| `presentationHtml(opts?: ExportOptions)` | `Rendered` |
| `slideHtml(slide, opts?: SlideExportOptions)` | `Rendered \| null` |
| `slideSvg(slide, opts?: SlideExportOptions)` | `Rendered \| null` |

```ts
type AssetResolver = (path: string) => Uint8Array | ArrayLike<number> | null | undefined;
type Frame = "start" | "end" | number;
interface ExportOptions { resolver?: AssetResolver; embed?: boolean }
interface SlideExportOptions extends ExportOptions { frame?: Frame } // default "end"
interface Rendered { text: string; diagnostics: Diagnostic[] }
```

### Memory

| Method | |
| --- | --- |
| `free()` | Releases the deck's WASM memory now |

A `Deck` holds its text and model in WASM memory. Garbage collection frees it eventually. If you open and close many decks (a file watcher, a batch job), call `free()` when you're done with one. Don't use a deck after `free()`.

## class EngineError extends Error

| Field | Type | |
| --- | --- | --- |
| `name` | `"EngineError"` | |
| `code` | `string` | `E-NOT-FOUND` and others. See [[Ops reference|Ops-reference]] |
| `message` | `string` | One English sentence |
| `element` | `string?` | Element id, when there is one |
| `slide` | `number?` | 0-based slide index, when there is one |

## Types you can import

From either entry: `Op`, `DeckModel`, `FrontMatter`, `Slide`, `Element`, `Master`, `Layout`, `Placeholder`, `Content`, `Style`, `Anim`, `Attr`, `Kind`, `Canvas`, `Dir`, `LineEnding`, `MasterSetting`, `Theme`, `Fonts`, `Background`, `ResolvedStyle`, `Timeline`, `Step`, `Entry`, `Phase`, `State`, `Diagnostic`, `Severity`, `EngineErrorData`, `Hit`, `HitField`, `AssetRef`, `AssetKind`, `ZTo`, `ZStep`, `JsonValue`, plus `AssetResolver`, `Frame`, `ExportOptions`, `SlideExportOptions`, `Rendered` and `WasmSource`.
