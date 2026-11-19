Every change to a deck is an op: a plain object with an `op` field. `deck.apply(op)` runs it and returns the op that undoes it.

```ts
import { Deck, EngineError, type Op } from "s-md-slides";

const deck = new Deck("<!-- text id=t1 x=100 y=100 w=800 h=200 -->\n# Hello\n");

const undo: Op = deck.apply({ op: "set_geometry", id: "t1", x: 240, y: 80 });
deck.text; // "<!-- text id=t1 x=240 y=80 w=800 h=200 -->\n# Hello\n"

const redo = deck.apply(undo); // applying an inverse returns the inverse of that
deck.apply(redo);
```

Save by writing `deck.text` back to wherever the deck came from. Only the lines the op touched have changed, so a git diff of one move is one line.

## What an op guarantees

- It edits only the bytes of its target. Comments, spacing, unknown attributes and the rest of the file stay exactly as they were.
- It checks itself before changing anything. If it would break the deck, it throws `EngineError` and the deck is unchanged.
- It returns its inverse. Inverses are usually `replace` ops (raw text at a byte offset) or `batch` ops. Store them as they are; don't build them yourself.

## Undo and redo

Keep two stacks of inverse ops. This is all the history an editor needs:

```ts
const undoStack: Op[] = [];
const redoStack: Op[] = [];

function run(op: Op) {
  undoStack.push(deck.apply(op));
  redoStack.length = 0;
}
function undo() {
  const op = undoStack.pop();
  if (op) redoStack.push(deck.apply(op));
}
function redo() {
  const op = redoStack.pop();
  if (op) undoStack.push(deck.apply(op));
}
```

An inverse is tied to the exact text it was made from, because `replace` ops carry byte offsets. If the text changes some other way (the user edits the file by hand, or you build a new `Deck` from fresh text), throw both stacks away. A stale inverse fails with `E-STALE` when the text at its offset no longer matches. If the text happens to match, it applies in the wrong place, so don't count on that check.

## Batches

`applyBatch(ops)` runs a list of ops as one step. Either all of them apply or none do, and you get back one inverse for the whole list. Use it for anything the user sees as one action, such as moving five selected elements or a drag that ends in a move and a resize.

```ts
const undo = deck.applyBatch([
  { op: "set_geometry", id: "a", x: 50 },
  { op: "set_geometry", id: "b", x: 50 },
]);
deck.apply(undo); // both moves undone at once
```

The same thing as a single op: `deck.apply({ op: "batch", ops: [...] })`.

## When an op fails

```ts
try {
  deck.apply({ op: "set_geometry", id: "t1", w: -5 });
} catch (e) {
  if (e instanceof EngineError) {
    e.code;    // "E-ATTR-VALUE"
    e.message; // "w must not be negative."
    e.element; // "t1"
  }
}
```

`code` is stable and safe to branch on. `message` is one English sentence you can show to a user. `element` and `slide` say where it failed, when that applies. The code `E-OP-JSON` comes from this package, not the engine: the object you passed isn't a valid op at all, such as a misspelled `op` name or a field of the wrong type.

## New ids

`add_element` and `duplicate_element` give the new element an id: its kind letter plus the next free number, such as `s1` or `t7`. To learn the id, read `deck.model` after the op and look for the new element. Or set it yourself with `attrs: { id: "my-id", ... }`.

## Things the engine doesn't police

`locked` is information for your editor. The engine still moves a locked element when asked, so check `element.locked` before you send an op from a drag.

The engine accepts positions outside the canvas and reports them as `W-OFF-CANVAS` warnings in `deck.diagnostics`.

Every op and every error code: [[Ops reference|Ops-reference]].
