Every op is a plain object with an `op` field, typed as `Op` in TypeScript. Pass one to `deck.apply(op)` or a list to `deck.applyBatch(ops)`. These are the same ops the Rust library and `s-md-slides apply` take, in the same JSON.

Slides are numbered from 0. Elements are found by `id`, on slides and on masters. Optional fields can be left out or set to `null`.

## Elements

| Op | Fields | Example |
| --- | --- | --- |
| `set_geometry` | `id`, any of `x`, `y`, `w`, `h`, `rot` | `{ op: "set_geometry", id: "t1", x: 200, rot: 15 }` |
| `set_attrs` | `id`, `set` (key to value), `remove` (keys) | `{ op: "set_attrs", id: "t1", set: { color: "accent1", size: 48 }, remove: ["locked"] }` |
| `set_body` | `id`, `text` | `{ op: "set_body", id: "t1", text: "# New title" }` |
| `add_element` | `slide`, `kind`, `attrs`, `body`, `index?` | `{ op: "add_element", slide: 0, kind: "text", attrs: { x: 120, y: 80, w: 800, h: 200 }, body: "Hello" }` |
| `add_element` | `slide`, `raw`, `index?` | `{ op: "add_element", slide: 0, raw: "<!-- shape kind=rect x=1 y=1 w=50 h=50 -->" }` |
| `remove_element` | `id` | `{ op: "remove_element", id: "t1" }` |
| `duplicate_element` | `id`, `dx?`, `dy?` | `{ op: "duplicate_element", id: "t1", dx: 20, dy: 20 }` |
| `set_z` | `id`, `to`: `"front"`, `"back"`, `"forward"`, `"backward"` or an index | `{ op: "set_z", id: "t1", to: "front" }` |
| `group` | `ids`, `id?` for the new group | `{ op: "group", ids: ["a", "b"] }` |
| `ungroup` | `id` | `{ op: "ungroup", id: "g1" }` |

In `set_attrs`, a value can be a string, a number, `true` for a bare flag such as `locked`, or an array for comma-separated values such as `padding`. `false` or `null` removes the key.

`add_element` without `index` puts the element last on the slide, which draws it on top. `index` is its place in the slide's element list. `duplicate_element` puts the copy right after the original.

Moving or resizing a group moves its members. Z-order is file order: `set_z` moves the element's lines within the slide.

## Slides

| Op | Fields | Example |
| --- | --- | --- |
| `add_slide` | `index`, `layout?` or `raw?` | `{ op: "add_slide", index: 1, layout: "title-body" }` |
| `remove_slide` | `index` | `{ op: "remove_slide", index: 2 }` |
| `duplicate_slide` | `index` | `{ op: "duplicate_slide", index: 0 }` |
| `move_slide` | `from`, `to` | `{ op: "move_slide", from: 3, to: 0 }` |
| `set_notes` | `slide`, `text` (`null` removes the notes) | `{ op: "set_notes", slide: 0, text: "Say this" }` |
| `set_slide_attrs` | `slide`, `set`, `remove` | `{ op: "set_slide_attrs", slide: 0, set: { bg: "#111", transition: "push" } }` |

`add_slide` with an `index` past the last slide appends. With a `layout`, the new slide gets one element per placeholder. With `raw`, the text goes in as the slide's source, without the `---` separator.

## The deck

| Op | Fields | Example |
| --- | --- | --- |
| `set_front_matter` | `key`, `value` (`null` removes the key) | `{ op: "set_front_matter", key: "canvas", value: "4:5" }` |
| `add_definition` | `raw`: one master or layout block | `{ op: "add_definition", raw: "<!-- master id=plain -->" }` |
| `remove_definition` | `id` | `{ op: "remove_definition", id: "plain" }` |
| `batch` | `ops`: all or nothing, one inverse | `{ op: "batch", ops: [/* ... */] }` |
| `replace` | `at`, `old`, `new`: raw text at a byte offset | Inverses come back in this form |

You will rarely write `replace` yourself. `at` is a UTF-8 byte offset, not a JavaScript string index, and the op fails unless the text at `at` is exactly `old`.

## Error codes

`apply` throws `EngineError` with one of these codes. The deck is unchanged.

| Code | Meaning |
| --- | --- |
| `E-NOT-FOUND` | No element, slide or definition with that id or index |
| `E-ATTR-VALUE` | A value of the wrong type, such as a negative width |
| `E-ATTR-KEY` | Not a valid attribute name |
| `E-ATTR-MISSING` | A new element lacks a required attribute, such as `w` |
| `E-ATTR-ID` | `set_attrs` tried to change an id. Ids never change |
| `E-DUP-ID`, `E-ID-FORMAT` | The id is taken or badly formed |
| `E-KIND` | Not an element kind |
| `E-STRUCTURE` | The edit would change the deck around its target, for example body text containing a `---` line or a directive |
| `E-RAW` | `raw` text must hold exactly one element (or one slide, for `add_slide`) |
| `E-ADD-ELEMENT`, `E-ADD-SLIDE` | Conflicting fields: `kind` with `raw`, or `layout` with `raw` |
| `E-GROUP` | A bad group: fewer than two members, members on different slides, or a group inside a group |
| `E-NOT-GROUP` | `ungroup` on something that isn't a group |
| `E-UNSUPPORTED` | The op can't do this, such as duplicating a group (duplicate the members, then group them) |
| `E-IN-USE` | `remove_definition` on a master or layout a slide still uses |
| `E-UNKNOWN-LAYOUT`, `E-UNKNOWN-MASTER` | The op names a layout or master that doesn't exist |
| `E-STALE` | A `replace` op whose text no longer matches: the deck changed since the op was made |
| `E-READ-ONLY` | The deck is from a newer format version or over a size limit |
| `E-LIMIT` | The edit would push the deck over a size limit |
| `E-OP-JSON` | From this package: the object is not a valid op (unknown `op` name, missing or mistyped field) |

Branch on the code, and show `message` to people. The messages are plain English sentences such as "A group needs at least two elements."
