```ts
import { Deck } from "s-md-slides";

const deck = new Deck(text); // or Deck.parse(text)
```

The constructor never throws on bad input. Whatever it could read is in the model, and every problem is in `deck.diagnostics`.

## Diagnostics

```ts
for (const d of deck.diagnostics) {
  console.log(`${d.severity} ${d.code} at ${d.line}:${d.column}: ${d.message}`);
}
// warning W-NO-ALT at 5:1: ...
// error E-UNKNOWN-LAYOUT at 7:1: ...
```

| Field | Meaning |
| --- | --- |
| `severity` | `"error"`, `"warning"` or `"info"` |
| `code` | Stable code. `E-` codes are errors, `W-` codes are warnings |
| `message` | One English sentence |
| `line`, `column` | 1-based. The column counts characters, not bytes |
| `element`, `slide` | The element id and 0-based slide index, when there is one |

`deck.diagnostics` always describes the current text, so it changes as you edit. Fix an image's alt text with an op and its `W-NO-ALT` disappears. The engine's [format document](https://github.com/Abdulkader-Safi/s-md-slides/blob/main/engine/docs/format.md#problems-the-engine-reports) lists the codes.

## Read-only decks

`deck.readOnly` is `true` when the file declares a newer format version (`s-md-slides: 2` or higher), or goes over a size limit: 20 MB, 5,000 slides, or 2,000 elements on one slide. Such a deck still parses and exports. Every op on it throws `EngineError` with code `E-READ-ONLY`.

## The model

`deck.model` returns a fresh plain object each time you read it. Treat it as a snapshot. Changing it does nothing to the deck, and reading it again after an op gives the new state. On a large deck, read it once per change, not inside a loop.

```ts
const { front, masters, layouts, slides, version, line_ending } = deck.model;

front.canvas;            // { width: 1920, height: 1080 }
slides[0].elements[0];   // the first element on the first slide
slides[0].notes;         // speaker notes, or undefined
```

### Slide

| Field | Type | Notes |
| --- | --- | --- |
| `index` | `number` | 0-based |
| `elements` | `Element[]` | In file order, which is also z-order: later draws on top |
| `notes` | `string?` | Speaker notes |
| `layout` | `string?` | Layout id |
| `master` | `string` | `"inherit"`, `"none"` or a master id |
| `hide` | `string[]?` | Master element ids hidden on this slide |
| `bg` | `string?` | Color, gradient or image path, as written |
| `transition`, `transition_dur` | `string?`, `number?` | |
| `attrs` | `Attr[]?` | Every attribute of the `<!-- slide -->` line, as written |

### Element

| Field | Type | Notes |
| --- | --- | --- |
| `id` | `string` | Assigned on load if the file has none |
| `kind` | `string` | `"text"`, `"image"`, `"shape"` and so on, or an unknown kind |
| `x`, `y`, `w`, `h`, `rot` | `number` | Canvas units and degrees |
| `opacity` | `number` | 0 to 1 |
| `locked` | `boolean` | Your editor should refuse to move locked elements; the engine doesn't check |
| `name`, `dir` | `string?` | |
| `body` | `string` | The raw markdown under the directive |
| `content` | `Content?` | What the engine read from the body, per kind (below). Absent for text |
| `style` | `Style?` | Style attributes as written, all strings |
| `anim` | `Anim?` | Absent when the element has no `enter` or `exit` |
| `attrs` | `Attr[]` | Every attribute in file order, as written, including unknown ones |
| `implicit` | `boolean?` | `true` for markdown before the slide's first directive. Absent otherwise |

`style` holds the raw strings from the file, such as `"accent1"` or `"48"`. For final values with theme roles turned into colors, call `deck.resolvedStyle(id)` (see [[Queries]]).

### Content

`content.type` tells you which shape you have:

| `type` | Fields |
| --- | --- |
| `"image"` | `path`, `alt`, `fit`, `crop?` |
| `"shape"` | `shape` (`rect`, `ellipse`, `line`, `arrow`), `arrow_start?`, `arrow_end?` |
| `"code"` | `lang`, `code`, `lines` (highlighted line ranges as `[from, to]` pairs) |
| `"table"` | `header` |
| `"diagram"` | `source` (Mermaid) |
| `"math"` | `source` (LaTeX) |
| `"video"` | `src`, `poster?`, `autoplay`, `loop`, `muted` |
| `"embed"` | `src`, `poster?` |
| `"group"` | `items` (member ids) |

The engine doesn't draw diagrams or math in its HTML and SVG exports. It shows their source, so a host that wants them drawn renders `content.source` with its own Mermaid or LaTeX library.

### Masters and layouts

`masters[i]` has an `id` and `elements`, drawn behind every slide that uses it. Master text can contain `{slide}`, `{total}` and `{title}`. `layouts[i]` has an `id`, an optional `master` and `placeholders`, each with an `id`, a `kind` and a position.

## Optional fields

The engine leaves a field out of its JSON when it's empty. A missing `anim` means no animation, and a missing `hide` means an empty list. The types mark these fields optional, so TypeScript makes you check:

```ts
const enter = el.anim?.enter;
const hidden = slide.hide ?? [];
```
