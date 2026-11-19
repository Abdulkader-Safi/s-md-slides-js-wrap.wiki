```sh
npm install s-md-slides
# or
bun add s-md-slides
```

The package is ESM with TypeScript types included. It needs Node 18 or later, or Bun. `require("s-md-slides")` works on Node 22 and later.

## Pick an entry point

| Import | Use it in | Setup |
| --- | --- | --- |
| `s-md-slides` | Node.js and Bun, run directly | None. It loads the WASM from disk on import |
| `s-md-slides/core` | Anything bundled, browsers, Electron renderers, workers | Call `init(wasmBytes)` once before using it |
| `s-md-slides/wasm` | With `core` | The raw `.wasm` file, for a bundler to inline or copy |

Both entries export the same `Deck` class and types. The default entry adds `fileResolver` and the `FORMAT_VERSION` constant, which need Node. `core` has `formatVersion()` instead.

## Node.js and Bun

```ts
import { readFileSync, writeFileSync } from "node:fs";
import { Deck } from "s-md-slides";

const deck = new Deck(readFileSync("deck.md", "utf8"));
deck.apply({ op: "set_geometry", id: "t1", x: 240 });
writeFileSync("deck.md", deck.text);
```

## Bundled code and browsers

The default entry finds its `.wasm` file with `import.meta.url` and reads it with `node:fs`. Neither works once a bundler packs the code into one file, and `node:fs` doesn't exist in a browser. Use `core` and hand it the bytes.

With esbuild, inline the WASM as bytes:

```ts
// build: esbuild main.ts --bundle --loader:.wasm=binary
import wasm from "s-md-slides/wasm";
import { init, Deck } from "s-md-slides/core";

await init(wasm);
const deck = new Deck(text);
```

`s-md-slides/wasm` has a type declaration (a default export of `Uint8Array`), so TypeScript accepts this import with no extra setup. The WASM is about 1 MB, so the bundle grows by about 1.3 MB.

Any other way of getting the bytes works too, such as fetching the file:

```ts
import { init, Deck } from "s-md-slides/core";

const bytes = await (await fetch("/s_md_slides_bg.wasm")).arrayBuffer();
await init(bytes);
```

Notes:

- Call `init` once at startup. Calling it again does nothing, and `isReady()` tells you whether it has run.
- Using `Deck` before `init` throws `s-md-slides: call init(wasmBytes) before using the engine`.
- `initSync(bytes)` also exists. It's fine outside a browser's main thread. On a browser's main thread, prefer `await init(...)`, because Chromium can refuse to compile a large WASM module synchronously there.
- `fileResolver` is not in `core`. Write a resolver that reads from your own storage (see [[Exporting]]).

## TypeScript

Types ship in the package. The API types are in `js/index.d.ts` and `js/core.d.ts`. The model types (`Op`, `Slide`, `Element` and the rest) are generated from the Rust source by ts-rs. Import them from either entry:

```ts
import type { Op, Slide, Element, Diagnostic } from "s-md-slides";
```

Both `moduleResolution: "nodenext"` and `"bundler"` work.
