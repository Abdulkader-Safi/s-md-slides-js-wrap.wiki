Read this before you build on the library. Each rule comes from how the engine works, and breaking one gives a bug that is hard to trace.

## Rules

1. **Never write the file from the model.** Save `deck.text`. The model drops formatting, comments and unknown attributes, so rebuilding markdown from it loses the user's file. The library has no "model to text" function on purpose.
2. Change the deck only through ops. Editing `deck.model` does nothing: it's a copy.
3. Read `deck.model` again after every op. An old snapshot has old positions and may be missing new elements.
4. Undo with the inverses `apply` returns. Don't build an undo by hand, such as "set x back to the old value". The inverse restores exact bytes, including attribute order and formatting.
5. Treat inverse ops as tied to the text they came from. When the text changes outside your ops (a reload from disk, a hand edit, a new `Deck`), clear the undo and redo stacks.
6. Group what the user sees as one action into one `applyBatch`, so one undo reverts it.
7. Expect `apply` to throw. Catch `EngineError`, branch on `code`, show `message`.
8. Check `deck.readOnly` before offering editing. Every op on a read-only deck throws `E-READ-ONLY`.
9. Ids are the only stable handle. Slide indexes shift when slides are added, removed or moved, so store element ids, not slide and element positions.
10. Resolvers must be synchronous and must stay inside the deck's folder. Load async assets into memory first, and never resolve absolute paths or `..` that climbs out of the folder.

## Pitfalls

Elements without an `id=` in the file (implicit text, or directives someone wrote without one) get an id on load from a per-kind counter. It is written into the file on the first edit. Until then, a hand edit that adds an element earlier in the deck can renumber it on the next load.

New element ids come from the engine. After `add_element` or `duplicate_element`, find the new id in the fresh model, or pass `attrs: { id: "..." }` yourself.

Positions are canvas units, not pixels. Convert pointer coordinates with the canvas size from `deck.canvas` and the on-screen size of your slide view.

Rotation is around the element's center. `elementsAt` accounts for it. Your own hit testing must too.

`locked` isn't enforced. The engine moves locked elements when asked, so your editor has to check `element.locked`.

`replace` ops use UTF-8 byte offsets. JavaScript strings index by UTF-16 code unit, so don't compute `at` from `string.indexOf` on text with non-ASCII characters (Arabic, emoji, accents).

`slideHtml` needs `SLIDE_CSS` on the page, and it doesn't fit itself to a box: scale the canvas-sized section with a CSS transform.

`slideSvg` puts text in `<foreignObject>`. Browsers draw it; most non-browser SVG tools don't.

An `embed` element becomes an `<iframe>` to any `https://` URL in slide HTML. With untrusted decks, add a `frame-src` policy to the host page or skip embed elements.

Diagrams and math are not drawn by the WASM exports. Render `content.source` yourself if you need them drawn.

Some model fields are left out when empty: `anim`, `style` and `implicit` on elements, `hide` and `attrs` on slides, and a few `content` fields. Use `?.` and `??`, as the types require.

The default `s-md-slides` entry needs `node:fs` and a real file layout. In bundled code or a browser, import `s-md-slides/core` and call `init` first ([[Installation and entry points|Installation-and-entry-points]]).

## Checking your work

Every deck you produce should parse back with no `E-` diagnostics:

```ts
const errors = new Deck(deck.text).diagnostics.filter((d) => d.severity === "error");
```

And an edit followed by its inverse must give back the exact starting text:

```ts
const before = deck.text;
deck.apply(deck.apply(op));
console.assert(deck.text === before);
```
