`s-md-slides` is the npm package for [s-md-slides](https://github.com/Abdulkader-Safi/s-md-slides), a slide deck format that keeps a whole free-canvas deck in one markdown file. The package is the Rust engine compiled to WebAssembly, so a deck parsed, edited or exported here gives the same bytes as the Rust library and the `s-md-slides` command. It passes all 51 of the engine's conformance cases.

```ts
import { Deck } from "s-md-slides";

const deck = new Deck("<!-- text id=t1 x=100 y=100 w=800 h=200 -->\n# Hello\n");
const undo = deck.apply({ op: "set_geometry", id: "t1", x: 240 });
deck.text; // "<!-- text id=t1 x=240 y=100 w=800 h=200 -->\n# Hello\n"
deck.apply(undo); // back to the original bytes
```

## How the library thinks

Text goes in and text comes out. You hand the engine the file's text and read back `deck.text`; it never touches the file system. Images and theme files reach it through a resolver function you write.

The text is the source of truth. `deck.model` is a read-only snapshot for drawing and inspecting, and nothing you do to it changes the deck.

Every edit is an op: a small JSON object such as `{ op: "set_body", id: "t1", text: "New" }`. An op changes only the lines it targets. It refuses to run if it would break the deck, and it returns the op that undoes it.

Parsing never throws. A broken deck still loads, with diagnostics that carry a code, a line and a column.

## Pages

1. [[Installation and entry points|Installation-and-entry-points]]: which import to use where
2. [[The deck format|Deck-format]]: what a deck file looks like
3. [[Reading decks|Reading-decks]]: the model and its diagnostics
4. [[Editing with ops|Editing-with-ops]]: undo and redo, batches, errors
5. [[Ops reference|Ops-reference]]: every op and error code
6. [[Queries]]: search, hit testing, styles, assets
7. [[Animation]]: timelines and element state over time
8. [[Exporting]]: presentation HTML, slide HTML and SVG, assets
9. [[API reference|API-reference]]: every export and signature
10. [[Rules and pitfalls|Rules-and-pitfalls]]: read this before building on the library

Version notes: `s-md-slides/core`, `s-md-slides/wasm` and `SLIDE_CSS` arrived in 0.2.0. Everything else is in 0.1.0.
