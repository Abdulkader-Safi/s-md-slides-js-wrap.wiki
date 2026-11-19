A deck is one markdown file. Each box on a slide is a one-line HTML comment that says where it sits, followed by normal markdown for what goes in it. Markdown viewers hide the comments, so the file still reads as a document.

```markdown
---
s-md-slides: 1
title: Q3 review
canvas: 16:9
---

<!-- text id=t1 x=120 y=80 w=1680 h=200 size=72 weight=bold -->
# Revenue grew 18%

<!-- image id=i1 x=120 y=320 w=900 h=600 fit=contain -->
![Revenue by month, rising each month](assets/revenue.png)

<!-- notes -->
Mention the new pricing first.

---

# A second slide

Plain markdown with no comments becomes one text box that fills the slide.
```

This page covers what the library needs you to know. The full reference, with every element and attribute, is the engine's [format document](https://github.com/Abdulkader-Safi/s-md-slides/blob/main/engine/docs/format.md). To have an AI agent write decks, give it the engine's [agent skill](https://github.com/Abdulkader-Safi/s-md-slides/blob/main/engine/skills/s-md-slides/SKILL.md).

## The parts

- Front matter is optional YAML at the top: `title`, `author`, `canvas` (`16:9` is 1920 x 1080, `4:5` is 1080 x 1350, or `WxH`), `dir`, `lang`, `theme`, `transition`.
- A line that is exactly `---` separates sections. Inside slide text, write a horizontal rule as `***` or `___`.
- A section that starts with `<!-- master ... -->` or `<!-- layout ... -->` holds definitions. Every other section is a slide, optionally opened by `<!-- slide ... -->`.
- An element is a directive line, `<!-- kind key=value ... -->`, then its body: the lines up to the next directive or `---`.
- `<!-- notes -->` starts the slide's speaker notes. They run to the end of the slide.

Element kinds: `text`, `image`, `shape`, `code`, `table`, `diagram` (Mermaid), `math`, `video`, `embed`, `group`.

## Coordinates and units

- `x`, `y`, `w`, `h` are canvas units from the top left. A 16:9 deck is 1920 x 1080 units whatever the screen size.
- `rot` is degrees. `delay` and `dur` are milliseconds.
- Positions are never mirrored. In a right-to-left deck, `x=80` is still 80 units from the left.

## Ids

Ids are short. They use 1 to 32 characters of `a-z`, `0-9` and `-`, and each is unique in the deck. Elements without an `id=` get one on load (a kind letter plus a counter, such as `t1` or `i4`). The id is written into the file the first time that element is edited, so every edit has a stable target.

Markdown before a slide's first directive becomes an implicit text box filling the slide's safe area. It has an id like any other element and can be edited with ops. The first edit writes a real directive line for it.

## Things the engine keeps

Anything the engine doesn't understand survives every edit in place: unknown front matter keys, unknown attributes, and unknown directive kinds that carry an `id=`. So do the file's line endings, a byte order mark and a missing final newline. Nothing is reformatted. An unchanged deck saves byte for byte.
