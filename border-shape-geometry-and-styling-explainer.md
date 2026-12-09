# `border-shape`: Geometry, Clipping, and Stroke Styling

A few open `border-shape` issues—[#14918](https://github.com/w3c/csswg-drafts/issues/14918), [#14943](https://github.com/w3c/csswg-drafts/issues/14943), [#14924](https://github.com/w3c/csswg-drafts/issues/14924), [#13506](https://github.com/w3c/csswg-drafts/issues/13506), [#14952](https://github.com/w3c/csswg-drafts/issues/14952), [#14953](https://github.com/w3c/csswg-drafts/issues/14953)/[#14149](https://github.com/w3c/csswg-drafts/issues/14149), and [#14150](https://github.com/w3c/csswg-drafts/issues/14150)—are facets of the meta-issue of how `border-shape` interacts with box geometry, `background-clip`, overflow/hit-testing, and stroking.

Here is a proposal to solve them together.

## 1. `border-stroke-width` & `border-width: enclose-border-shape` ([#13506](https://github.com/w3c/csswg-drafts/issues/13506), [#14924](https://github.com/w3c/csswg-drafts/issues/14924), [#14918](https://github.com/w3c/csswg-drafts/issues/14918), [#14149](https://github.com/w3c/csswg-drafts/issues/14149))

![Diagrams showing border-width with border-stroke-width on a wavy cloud, border-width: enclose-border-shape on a speech bubble, and borderless enclose-border-shape](./images/border-shape-area-width.svg)

When a shape is wavy (like a cloud with a `2px` stroke inside a `20px` band) or protrudes (like a speech-bubble tail), coupling the layout border area to the drawn stroke width doesn't convey the author's intent, and using `padding` instead misplaces abspos elements and scrollbars.

Rather than adding a new box-model property, keep `border-width` as the box model's border area (`padding-box` to `border-box`), and decouple it from the drawn stroke width using two additions:

```css
/* Override the drawn stroke width for single-shape border-shape */
border-stroke-width: from-border | <line-width>; /* initial: from-border */

/* Allow each border-*-width longhand (and thus the border-width / border shorthands) to enclose the border-shape */
border-*-width: <line-width> | enclose-border-shape;
```

- **`border-stroke-width`** *(one-shape only)*: overrides the drawn stroke width while `border-*-width` keeps controlling the box-model border area.
- **`enclose-border-shape`** *(both one-shape and two-shape)*: a value on each `border-*-width` longhand (and therefore usable via the `border-width` / `border` shorthands). Each side gets its own **used value** expanding to enclose `border-shape`'s outer bounding box on that side (including stroke width for single-shape `border-shape`), even when `border-style: none`.
- **Avoiding circularity:** When resolving `border-shape` for a side set to `enclose-border-shape`, that side resolves assuming a `border-width` equal to the stroke width (`border-stroke-width` if explicit, `medium` if `from-border` with a non-`none` `border-style`, or `0` if `border-style: none` or in two-shape mode). `border-shape` keeps that same unexpanded reference box when painting so protruding edges land flush with `border-box`.
- **`half-border-box`** is inset from `border-box` by half the drawn stroke width (which equals half `border-width` when `border-stroke-width: from-border`), so single-shape strokes still sit flush inside `border-box`.
- `border-width: 0` / `border-style: none` does not cancel `border-shape` (matching `border-radius`).

```css
/* Wavy cloud: 20px border area in layout, 2px drawn stroke */
.cloud {
  border: 20px solid rebeccapurple;
  border-stroke-width: 2px;
  border-shape: var(--cloudy-shape);
}

/* Speech bubble: tail stays inside border-box; content/abspos/scrollbars stay in padding-box */
.bubble {
  border: solid black;
  border-width: enclose-border-shape;
  border-stroke-width: 2px;
  border-shape: shape(
    from 0% 0%, hline to 100%, vline to 100%,
    hline to 60%, line to 50% calc(100% + 20px), line to 40% 100%,
    hline to 0%, close
  );
}
```

## 2. Overflow and hit-testing ([#14924](https://github.com/w3c/csswg-drafts/issues/14924)) *(both one-shape and two-shape)*

![Overflow and hit-testing comparison between default ink-only protrusion and opt-in border-width: enclose-border-shape](./images/border-shape-overflow-hittest.svg)

`border-shape` stays non-layout-affecting by default ([#6997](https://github.com/w3c/csswg-drafts/issues/6997)): anything extending outside `border-box` is strictly ink overflow and does not expand hit-testing (`shaped border edge ∩ border-box`).

We specifically want to avoid inventing an exotic ink-overflow-ish hybrid that expands painting and hit-testing without affecting layout—that immediately opens awkward questions around `getBoundingClientRect()`, scrollable reachability, and overlap with siblings. Expanding `border-box` via `border-width: enclose-border-shape` (or an explicit `border-width` + `border-stroke-width`) is a much more robust way to handle protruding tails or arrows: layout, hit-testing, scrollable overflow, `getBoundingClientRect()`, and `background-origin` all stay consistent.

## 3. `background-clip` ([#14918](https://github.com/w3c/csswg-drafts/issues/14918), [#14943](https://github.com/w3c/csswg-drafts/issues/14943)) *(both one-shape and two-shape)*

![background-clip comparison for border-box, padding-box, and content-box with a semi-transparent border-shape](./images/border-shape-background-clip.svg)

- `border-box` → `shaped border edge` (outer stroke edge / outer shape; paints under translucent borders, matching `border-radius`).
- `padding-box` → `shaped padding edge` (inner stroke edge / inner shape).
- `content-box` → `unshaped content-box ∩ shaped padding edge` (rectangular, never leaking outside the border shape, without arbitrary path insetting; same rule works for replaced elements).

## 4. Stroke properties & `border-style` ([#13506](https://github.com/w3c/csswg-drafts/issues/13506), [#14952](https://github.com/w3c/csswg-drafts/issues/14952), [#14953](https://github.com/w3c/csswg-drafts/issues/14953), [#14149](https://github.com/w3c/csswg-drafts/issues/14149)) *(one-shape only)*

![Stroke styling diagrams showing miterlimit, linejoin, dashing with border-style, and two-shape fill mode](./images/border-shape-stroke-styling.svg)

Alongside `border-stroke-width` (with `border-color` remaining the source of truth for color), add independent stroke longhands (not reset by `border-shape`; exact prefix `border-stroke-*` vs `border-shape-*` TBD):

- `border-stroke-width`: `from-border | <line-width>` (initial `from-border`)
- `border-stroke-linecap`: `butt | round | square` (initial `butt`)
- `border-stroke-linejoin`: `miter | round | bevel` (initial `miter`)
- `border-stroke-miterlimit`: `<number [1,∞]>` (initial `4`, aligning with `outline`/`box-shadow` and resolving [#14952](https://github.com/w3c/csswg-drafts/issues/14952))
- `border-stroke-dasharray`: `auto | none | [<length-percentage> | <number>]+#?` (initial `auto`)
- `border-stroke-dashoffset`: `<length-percentage> | <number>` (initial `0`)

`border-style` interaction (exact dash/dot proportions remain UA-defined, like regular borders):
- **Two-shape (fill):** all non-`none`/`hidden` styles fill as `solid`; the stroke properties above do not apply.
- **One-shape (stroke):** with `dasharray: auto`, `dashed` and `dotted` (and optionally `double`) use UA-defined patterns while 3D styles (`groove`/`ridge`/`inset`/`outset`) render as `solid`. An explicit `dasharray` overrides `dashed`/`dotted` (and dashes `solid`/`double`); `none` forces solid.

**Future extension to regular borders (`border-shape: none`):** Using the `border-stroke-*` prefix leaves room to generalize these properties to regular borders later. Non-uniform 4-sided borders and `border-collapse` make regular borders hairy, so this should stay a deterministic future extension rather than UA-optional—or keep `border-shape-*` scoped strictly to `border-shape`.

## Alternatives considered

- **Introducing a separate `border-area-width` property instead of `border-stroke-width` + `border-width: enclose-border-shape`:** `border-area-width` would also apply to regular borders and `border-image` without `border-shape`, but adds a whole new 8-longhand box-model property group (and collides terminologically with `background-clip: border-area`). Keeping `border-width` as the layout border area and adding `enclose-border-shape` + `border-stroke-width` is smaller and keeps stroke controls in one family.
- **A standalone `enclose-shape(<basic-shape>)` value on `border-width`:** Less clean than `enclose-border-shape` because a standalone `<basic-shape>` doesn't carry the border's stroke width.
- **Expanding the background and hit-testing area without expanding layout (a new ink-overflow-ish mode):** Introduces too many undefined invariants—e.g. what `getBoundingClientRect()`, `background-origin`, and scrollable overflow should report when clickable painted regions live outside `border-box`, and how they avoid overlapping siblings. Expanding `border-box` explicitly via `border-width` keeps all of those invariants intact.
