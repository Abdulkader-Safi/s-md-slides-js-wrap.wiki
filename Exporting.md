The package has three exports. All of them run in WASM with no fonts and no rasterizer: the browser that shows the output does the text layout. For PDF, PNG, JPEG and GIF, use the engine's native `s-md-slides export` command or the Rust `s-md-slides-render` crate.

| Method | Output | Styles |
| --- | --- | --- |
| `presentationHtml(opts?)` | A whole HTML document with a built-in player | Included |
| `slideHtml(slide, opts?)` | One `<section>` for one slide | Needs `SLIDE_CSS` on the page |
| `slideSvg(slide, opts?)` | One `<svg>` document for one slide | Included |

Each returns `{ text, diagnostics }`. `slideHtml` and `slideSvg` return `null` for a slide index that doesn't exist.

## Options

```ts
{
  resolver?: (path: string) => Uint8Array | ArrayLike<number> | null | undefined,
  embed?: boolean,              // default false
  frame?: "start" | "end" | number, // slideHtml and slideSvg only, default "end"
}
```

`frame` picks the moment of the slide's animation: `"start"` before anything plays, `"end"` after every click, or a time in milliseconds into the timeline (see [[Animation]]).

## Assets and resolvers

The engine never reads files. Image paths, video posters, background images and theme files reach it through your resolver. It takes a path exactly as written in the deck (relative to the deck file) and returns the bytes, or `undefined` when there is no such file.

| Options | Asset paths in the output |
| --- | --- |
| No resolver | Left as written. Nothing is checked |
| `resolver` | Left as written. Missing files give `W-MISSING-ASSET` diagnostics |
| `resolver` and `embed: true` | Replaced with `data:` URIs. The output works on its own |

The MIME type comes from the file extension: png, jpg, jpeg, gif, webp, svg, avif, mp4, m4v, webm, mov, json and woff2. Anything else is `application/octet-stream`.

The resolver must return synchronously. If your files come from an async source (`fetch`, an async file API, a database), load them all first and answer from memory:

```ts
const bytes = new Map<string, Uint8Array>();
for (const { path } of deck.assets()) {
  const data = await readAsync(path); // your storage
  if (data) bytes.set(path, data);
}
const out = deck.presentationHtml({ resolver: (p) => bytes.get(p), embed: true });
```

In Node and Bun, `fileResolver(deckPath)` reads from disk next to the deck. Decks are untrusted input, so it refuses absolute paths and any path that leaves the deck's folder, including through symlinks. Write your own resolvers with the same rule: a deck that says `![](../../.ssh/id_rsa)` must not get that file embedded.

A resolver that throws counts as a missing file. The export carries on.

## Presentation HTML

```ts
import { writeFileSync } from "node:fs";
import { Deck, fileResolver } from "s-md-slides";

const { text, diagnostics } = deck.presentationHtml({ resolver: fileResolver("deck.md"), embed: true });
writeFileSync("deck.html", text);
```

One file with every slide, the deck's animations and transitions, and a player. In the browser:

- Right arrow, down arrow, space or Page Down: next click or slide. The left, up and Page Up keys go back. Home and End jump to the ends
- F: full screen. P: opens a presenter window with notes, the next slide and a timer, kept in sync with the main one
- Swipe on touch screens. The URL hash (`#3`) holds the current slide
- `prefers-reduced-motion` skips the animations
- `window.smd` has `next()`, `prev()`, `go(slide, step)` and `state()` for scripts in a host page

The page sets a Content Security Policy. Its own script is the only one that runs, and images and video load only from the page's own origin, `file:`, `data:` and `blob:`. An `https://` image URL in a deck won't load in the presentation. Without `embed: true`, keep the HTML file next to the deck's assets so the relative paths work.

## Slide HTML

```ts
import { Deck, SLIDE_CSS } from "s-md-slides";

const style = document.createElement("style");
style.textContent = SLIDE_CSS; // once per page
document.head.append(style);

container.innerHTML = deck.slideHtml(0, { frame: "start" })!.text;
```

The `<section class="smd-slide">` is exactly canvas size in CSS pixels (1920 by 1080 for 16:9), with each element absolutely positioned inside it. To fit a smaller box, scale it with a CSS transform: `transform: scale(box.width / canvas.width); transform-origin: 0 0`.

Use slide HTML when you want slides in your own page: thumbnails, an editor canvas, a print layout. It has no player and no script.

## Slide SVG

```ts
const svg = deck.slideSvg(2, { resolver, embed: true })!.text;
```

A standalone SVG with its own styles. Shapes and images are SVG. Text is HTML inside `<foreignObject>`, so the browser lays it out, right-to-left text included. Two consequences:

- Browsers render it, but most SVG tools outside a browser (rasterizers like resvg or ImageMagick, design apps) skip `foreignObject` and draw no text. For PNG or PDF, use the native engine.
- Shown through `<img src>` or a CSS background, an SVG can't load external files, so pass `embed: true` with a resolver.

## What the exports do with content

Markdown in text boxes becomes HTML. Raw HTML in the markdown goes through an allowlist: no `<script>`, no `on*` handlers, no `javascript:` URLs, no `<iframe>`. Each removal is reported as a `W-HTML-REMOVED` diagnostic.

Embed elements are the exception: an `embed` element becomes an `<iframe>` on purpose, in slide HTML and the presentation. YouTube links are rewritten to youtube-nocookie.com. The presentation's Content Security Policy only lets YouTube and Vimeo frames load. Slide HTML carries no policy, so an embed there loads any `https://` page the deck names. If you insert slide HTML into your own page and the deck isn't trusted, set a `frame-src` policy on that page, or drop embed elements before you show it. Slide SVG shows the embed's `poster` image instead.

Video elements become `<video controls>`. Diagram and math elements show their source as plain text. To draw them, render `content.source` with Mermaid or a LaTeX library and place the result over the element's box.

Every element carries its id in a `data-id` attribute: a `div.smd-el` in slide HTML, a `<g>` in slide SVG. A click on the page maps back to an element:

```ts
const id = (event.target as Element).closest("[data-id]")?.getAttribute("data-id");
```

Master elements are drawn too, with their master's ids. In slide HTML they also carry a `data-master` attribute; in SVG nothing marks them, so check the id against `slide.elements` before you treat a click as a selection.

Fonts are referenced by name, such as `Noto Sans` from the theme, and never embedded. If the viewer's system lacks a font, the browser falls back to a generic family. A host that needs exact fonts should load them with `@font-face` in its page.
