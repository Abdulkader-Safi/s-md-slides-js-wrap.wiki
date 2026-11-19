Read-only questions about the current deck. None of them change the text.

## Hit testing

```ts
deck.elementsAt(slide, x, y); // ["high", "low"]
```

Returns the ids of the elements under a point, topmost first. `x` and `y` are canvas units, so convert from screen pixels first: `x = (clientX - rect.left) * (canvas.width / rect.width)`. Rotation is taken into account. Master elements are not included, because they belong to the master, not the slide.

## Search

```ts
deck.search("revenue");
// [{ slide: 2, element: "chart", field: "body" }, { slide: 0, field: "notes" }]
```

Case-insensitive. It looks in element bodies and speaker notes, not in front matter or attributes. A notes hit has no `element`.

## Resolved style

```ts
deck.resolvedStyle("t2");
// { font: "Noto Sans", size: 72, color: "#1f2328", weight: 700, align: "start",
//   valign: "top", "line-height": 1.3, padding: [0, 0, 0, 0], fill: null,
//   stroke: null, "stroke-width": 0, radius: 0, dir: "ltr" }
```

The final style of an element, with theme roles turned into colors and defaults filled in. Numbers are numbers here, unlike the raw strings in `element.style`. `padding` is always four values (top, right, bottom, left). `fill` and `stroke` are `null` when there is none. Returns `null` for an unknown id. It works for master elements too.

## Assets

```ts
deck.assets();
// [{ path: "assets/hero.png", kind: "background", used_by: ["slide:0"] },
//  { path: "assets/logo.svg", kind: "image", used_by: ["logo"] }]
```

Every file the deck refers to, once each. `kind` is `"image"`, `"video"`, `"poster"`, `"background"` or `"theme"`. `used_by` lists element ids, `"slide:N"` for a slide background, and `"front"` for a theme file named in front matter. Paths are exactly as written in the deck, relative to the deck file.

Use it to find missing files, to copy a deck with its assets, or to load every asset before an export (see [[Exporting]]).

## Canvas and theme

```ts
deck.canvas; // { width: 1920, height: 1080 }
deck.theme;  // { colors: { accent1: "#2563eb", ... }, fonts: { heading, body, code }, background: "background" }
```

`deck.theme` is the theme in use: inline front matter merged over the built-in theme. If front matter names a theme file (`theme: brand.json`), load it first:

```ts
const problems = deck.loadTheme((path) => readBytes(path)); // Diagnostic[]
```

A missing file gives a `W-MISSING-ASSET` diagnostic and the built-in theme stays. Load the theme before you call `resolvedStyle` or export, since both read it.
