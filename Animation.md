Elements animate with the `enter`, `exit`, `order`, `delay` and `dur` attributes (see [[The deck format|Deck-format]]). The engine turns those into a timeline. The HTML presentation, the native GIF export and your own code all read the same timeline, so a slide plays the same everywhere.

## The timeline

```ts
const tl = deck.timeline(1); // null if there is no slide 1
```

```ts
{
  initial: { b1: { opacity: 1, dx: -920, dy: 0, scale: 1 }, s1: { opacity: 0, dx: 0, dy: 0, scale: 0.5 } },
  steps: [
    { start: 0,   duration: 0,   entries: [] },                          // plays when the slide appears
    { start: 0,   duration: 800, entries: [/* b1, b2 fly in */] },       // click 1
    { start: 800, duration: 400, entries: [/* s1 scales in */] },        // click 2
  ],
  duration: 1200,
}
```

`steps[0]` holds the effects with no `order`, which play as soon as the slide shows. Every later step is one click, so a slide needs `steps.length - 1` clicks. `start` is the step's position when all steps play back to back, and `duration` covers the longest `delay + dur` in it.

`initial` is the state of each animated element before anything plays. Elements without `enter` or `exit` never appear in a timeline. Draw them as they are.

Each entry describes one effect:

```ts
{ id: "b1", phase: "enter", effect: "fly-left", delay: 300, dur: 500,
  from: { opacity: 1, dx: -920, dy: 0, scale: 1 },
  to:   { opacity: 1, dx: 0,    dy: 0, scale: 1 } }
```

A fly-in starts off the slide at full opacity, so `dx` and `dy` move it in from the edge.

## State at a moment

```ts
deck.stateAt(1, 1000);    // all steps played back to back, 1000 ms in
deck.stateAt(1, 200, 2);  // 200 ms into click 2, with steps 0 and 1 finished
```

Both return `{ [id]: { opacity, dx, dy, scale } }` for every animated element, or `null` if there is no such slide. A time past the end gives the final state.

To draw an element at a moment, start from its place on the slide, then apply the state:

- `opacity` multiplies the element's own `opacity`
- `dx` and `dy` are offsets in canvas units
- `scale` scales around the element's center

The first form suits recording or previewing a slide as one continuous clip. The second suits a live presenter, where each click starts the next step: call it with the current click number and the time since that click, frame by frame.

Easing is already applied: every effect uses ease-out cubic, `1 - (1 - p)^3`, and `stateAt` returns eased values.
