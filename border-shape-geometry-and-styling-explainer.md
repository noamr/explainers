# `border-shape`: Geometry, Clipping, and Stroke Styling

A few open `border-shape` issues—[#14918](https://github.com/w3c/csswg-drafts/issues/14918), [#14943](https://github.com/w3c/csswg-drafts/issues/14943), [#14924](https://github.com/w3c/csswg-drafts/issues/14924), [#13506](https://github.com/w3c/csswg-drafts/issues/13506), [#14952](https://github.com/w3c/csswg-drafts/issues/14952), [#14953](https://github.com/w3c/csswg-drafts/issues/14953)/[#14149](https://github.com/w3c/csswg-drafts/issues/14149), and [#14150](https://github.com/w3c/csswg-drafts/issues/14150)—are really facets of the same problem: how `border-shape` interacts with box geometry, `background-clip`, overflow/hit-testing, and stroking.

Here is a proposal to solve them together.

## 1. `border-area-width` ([#13506](https://github.com/w3c/csswg-drafts/issues/13506), [#14924](https://github.com/w3c/csswg-drafts/issues/14924), [#14918](https://github.com/w3c/csswg-drafts/issues/14918), [#14149](https://github.com/w3c/csswg-drafts/issues/14149)) *(regular borders, one-shape, and two-shape)*

![border-area-width diagrams showing regular box, wavy single-shape, and protruding speech-bubble tail](./images/border-shape-area-width.svg)

When a shape is wavy (like a cloud with a `2px` stroke inside a `20px` band) or protrudes (like a speech-bubble tail), coupling layout space to `border-width` breaks down. Using `padding` instead misplaces abspos elements and scrollbars, while a `border-stroke-width` override can't automatically expand the layout border area from the shape (`from-border-shape` / `from-shape(...)`).

To decouple layout border space from painted `border-width`, introduce `border-area-width` (shorthand + physical/logical longhands; name TBD—`border-area` or `border-gutter` are alternatives):

```css
border-area-width: from-border | from-border-shape | from-shape(<basic-shape>) | <length [0,∞]>{1,4}; /* initial: from-border */
```

- Sets the layout width between `padding-box` and `border-box`, even when `border-style: none` or `border-width: 0`.
- `from-border-shape` / `from-shape(<basic-shape>)` expand the border area on each side to enclose the shape's outer bounding box (including stroke width for single-shape `border-shape`; `shape-outside` already resolves `<basic-shape>` geometry in layout). To avoid circularity, when a shape uses a `border-box`-dependent reference box (such as `border-box` or the default `half-border-box`), it resolves assuming `border-area-width: from-border` (anchored around `padding-box`)—and for `from-border-shape`, `border-shape` keeps that same unexpanded reference box when painting so protruding edges land flush with the expanded `border-box`.
- When `border-shape: none`, `border-width` paints along the outer edge of the border area (also useful for `border-image` and `corner-shape`).
- `half-border-box` is inset from `border-box` by half the painted `border-width` (a half-stroke inset), so single-shape strokes still sit flush inside `border-box`.
- `border-width: 0` / `border-style: none` does not cancel `border-shape` (matching `border-radius`).

```css
/* Wavy cloud: 20px layout band, 2px stroke */
.cloud {
  border: 2px solid rebeccapurple;
  border-area-width: 20px;
  border-shape: var(--cloudy-shape);
}

/* Speech bubble: tail stays inside border-box; content/abspos/scrollbars stay in padding-box */
.bubble {
  border: 2px solid black;
  border-area-width: from-border-shape;
  border-shape: shape(
    from 0% 0%, hline to 100%, vline to 100%,
    hline to 60%, line to 50% calc(100% + 20px), line to 40% 100%,
    hline to 0%, close
  );
}
```

## 2. Overflow and hit-testing ([#14924](https://github.com/w3c/csswg-drafts/issues/14924)) *(both one-shape and two-shape)*

![Overflow and hit-testing comparison between default ink-only protrusion and opt-in border-area-width](./images/border-shape-overflow-hittest.svg)

`border-shape` stays non-layout-affecting by default ([#6997](https://github.com/w3c/csswg-drafts/issues/6997)): anything extending outside `border-box` is strictly ink overflow and does not expand hit-testing (`shaped border edge ∩ border-box`).

We specifically want to avoid inventing an exotic ink-overflow-ish hybrid that expands painting and hit-testing without affecting layout—that immediately opens awkward questions around `getBoundingClientRect()`, scrollable reachability, and overlap with siblings. Expanding `border-box` via `border-area-width` (explicit lengths, `from-border-shape`, or `from-shape(...)`) is a much more robust way to handle protruding tails or arrows: layout, hit-testing, scrollable overflow, `getBoundingClientRect()`, and `background-origin` all stay consistent.

## 3. `background-clip` ([#14918](https://github.com/w3c/csswg-drafts/issues/14918), [#14943](https://github.com/w3c/csswg-drafts/issues/14943)) *(both one-shape and two-shape)*

![background-clip comparison for border-box, padding-box, and content-box with a semi-transparent border-shape](./images/border-shape-background-clip.svg)

- `border-box` → `shaped border edge` (outer stroke edge / outer shape; paints under translucent borders, matching `border-radius`).
- `padding-box` → `shaped padding edge` (inner stroke edge / inner shape).
- `content-box` → `unshaped content-box ∩ shaped padding edge` (rectangular, never leaking outside the border shape, without arbitrary path insetting; same rule works for replaced elements).

## 4. Stroke properties & `border-style` ([#13506](https://github.com/w3c/csswg-drafts/issues/13506), [#14952](https://github.com/w3c/csswg-drafts/issues/14952), [#14953](https://github.com/w3c/csswg-drafts/issues/14953), [#14149](https://github.com/w3c/csswg-drafts/issues/14149)) *(one-shape only)*

![Stroke styling diagrams showing miterlimit, linejoin, dashing with border-style, and two-shape fill mode](./images/border-shape-stroke-styling.svg)

Since `border-width` and `border-color` remain the source of truth for width and color, add independent longhands (not reset by `border-shape`):

- `border-shape-linecap`: `butt | round | square` (initial `butt`)
- `border-shape-linejoin`: `miter | round | bevel` (initial `miter`)
- `border-shape-miterlimit`: `<number [1,∞]>` (initial `4`, aligning with `outline`/`box-shadow` and resolving [#14952](https://github.com/w3c/csswg-drafts/issues/14952))
- `border-shape-dasharray`: `auto | none | [<length-percentage> | <number>]+#?` (initial `auto`)
- `border-shape-dashoffset`: `<length-percentage> | <number>` (initial `0`)

`border-style` interaction (exact dash/dot proportions remain UA-defined, like regular borders):
- **Two-shape (fill):** all non-`none`/`hidden` styles fill as `solid`; the stroke properties above do not apply.
- **One-shape (stroke):** with `dasharray: auto`, `dashed` and `dotted` (and optionally `double`) use UA-defined patterns while 3D styles (`groove`/`ridge`/`inset`/`outset`) render as `solid`. An explicit `dasharray` overrides `dashed`/`dotted` (and dashes `solid`/`double`); `none` forces solid.

**Naming / future extension (`border-stroke-*`):** We could name these `border-stroke-*` if we want to generalize them to regular borders (`border-shape: none`) later. Non-uniform 4-sided borders and `border-collapse` make regular borders hairy, so this should stay a deterministic future extension rather than UA-optional—or keep `border-shape-*` scoped strictly to `border-shape`.
