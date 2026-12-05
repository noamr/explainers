# Explainer: `border-shape` Geometry, Clipping, and Stroke Styling

## Proponents

- Noam Rosenthal (Google)

## Participate

- [CSS Borders 4 — `border-shape` specification](https://drafts.csswg.org/css-borders-4/#border-shape)
- [Original `border-shape` explainer](./border-shape-explainer.md)
- Related CSSWG issues addressed by this proposal:
  - [w3c/csswg-drafts#14918](https://github.com/w3c/csswg-drafts/issues/14918) — Filling the entire `border-shape` with the background
  - [w3c/csswg-drafts#14943](https://github.com/w3c/csswg-drafts/issues/14943) — What does `background-clip: padding-box` do with `border-shape`?
  - [w3c/csswg-drafts#14924](https://github.com/w3c/csswg-drafts/issues/14924) — Can `border-shape` trigger layout overflow?
  - [w3c/csswg-drafts#13506](https://github.com/w3c/csswg-drafts/issues/13506) — Allow overriding single-shape `border-shape` color/width
  - [w3c/csswg-drafts#14952](https://github.com/w3c/csswg-drafts/issues/14952) — Miter limit for `border-shape` paths is not specified
  - [w3c/csswg-drafts#14953](https://github.com/w3c/csswg-drafts/issues/14953) / [w3c/csswg-drafts#14149](https://github.com/w3c/csswg-drafts/issues/14149) — Interaction between `border-shape` and `border-style` / other border properties
  - [w3c/csswg-drafts#14150](https://github.com/w3c/csswg-drafts/issues/14150) — Defer two-shape `border-shape` for L5

---

## The Problem

As `border-shape` has moved into implementation and real-world prototyping, a cluster of seemingly separate CSSWG issues has emerged around two core tensions:

1. **Box geometry vs. visual contour ([#14918](https://github.com/w3c/csswg-drafts/issues/14918), [#14943](https://github.com/w3c/csswg-drafts/issues/14943), [#14924](https://github.com/w3c/csswg-drafts/issues/14924), [#13506](https://github.com/w3c/csswg-drafts/issues/13506)):**
   - **Inward contours vs. thin strokes:** A wavy or scalloped shape (e.g., a cloud badge) may dip `20px` inward while wanting only a `2px` stroke. Today, `border-width` controls both layout space and stroke thickness, forcing authors to misuse `padding` (which misplaces `position: absolute` children and scrollbars) or draw an overly thick `20px` stroke.
   - **Outward protrusions (speech-bubble tails, connecting arrows):** When a `border-shape` draws outside `border-box`, it is purely visual ink overflow—so it overlaps siblings, sits outside `getBoundingClientRect()` and `background-origin: border-box`, and creates an uncomfortable choice between broken hit-testing or unexpected layout-affecting scrollbars.
   - **Ambiguous `background-clip` edges:** Specs and implementations need clear, interoperable rules for `background-clip: border-box`, `padding-box`, and `content-box` under both one-shape and two-shape modes (including semi-transparent borders).

2. **Stroke styling and `border-style` interop ([#13506](https://github.com/w3c/csswg-drafts/issues/13506), [#14952](https://github.com/w3c/csswg-drafts/issues/14952), [#14953](https://github.com/w3c/csswg-drafts/issues/14953), [#14149](https://github.com/w3c/csswg-drafts/issues/14149)):**
   - Single-shape `border-shape` renders as a stroked path, yet authors currently have no way to control stroke `linecap`, `linejoin`, `miterlimit` (already causing undocumented heuristics in tests, [#14952](https://github.com/w3c/csswg-drafts/issues/14952)), `dasharray`, or `dashoffset`.
   - Interaction with `border-style` (`dashed`, `dotted`, `double`, 3D styles) is left unspecified, risking cross-engine divergence.
   - Zero-width borders (`border-width: 0` or `border-style: none`) currently cancel `border-shape` in some implementations rather than rendering a borderless shaped box (unlike `border-radius`).

Rather than patching each issue in isolation, this explainer proposes a small, cohesive set of additions and clarifications that resolve them together.

---

## Proposed Solution

### 1. Decouple Layout Border Space from Painted `border-width`: `border-area-width`

Introduce `border-area-width` (a shorthand for four physical and four flow-relative longhands, mirroring `border-width`):

```css
border-area-width: from-border | <length [0,∞]>{1,4}; /* initial: from-border */
```

- **Box-model effect:** Defines the width of the **border area**—the layout distance between the `padding-box` and `border-box` on each side.
  - When `from-border` (the initial value), the border area width on each side equals the used `border-width` on that side (preserving existing behavior).
  - When specified as `<length>` values, layout reserves that border area on each side independently of `border-width` and `border-style` (even when `border-style: none` or `border-width: 0`).
- **Painting when `border-shape: none`:** Standard `border-width` continues to define the painted thickness of the border, painted along the **outer** edge of the border area (with transparent space between the inner edge of the painted border and `padding-box`). This also works naturally with `border-image` and `corner-shape`.
- **`half-border-box` definition:** Update `half-border-box` ([CSS Shapes 1](https://drafts.csswg.org/css-shapes-1/#valdef-shape-box-half-border-box)) to be inset from `border-box` by **half of the painted `border-width`** on each side (a half-stroke inset), rather than half the distance to `padding-box`.
  - When `border-area-width: from-border`, this is identical to the midpoint between `border-box` and `padding-box`.
  - When `border-area-width` exceeds `border-width`, a stroked single-shape path still aligns flush inside `border-box` without unexpectedly shifting inward or overflowing.
- **Zero-width / borderless shapes:** Clarify that `border-width: 0` or `border-style: none` does **not** disable `border-shape` (matching `border-radius`). The shape still clips backgrounds/overflow and casts shadows with a `0`-width stroke, and can still reserve layout space via `border-area-width`.

#### Example: Wavy shape with thin stroke and clean progressive enhancement

```css
.cloud-badge {
  border: 2px solid rebeccapurple;
  border-area-width: 20px;
  border-shape: var(--cloudy-shape);
}
```

- Content, `padding`, `position: absolute` descendants, and scrollbars stay inside `padding-box` (`20px` clear of `border-box`).
- The stroke is `2px` wide, aligned cleanly inside `border-box` via `half-border-box`.
- Browsers without `border-shape` / `border-area-width` gracefully fall back to a clean `2px solid rebeccapurple` rectangular border (rather than a `20px` thick block).

#### Example: Speech bubble with an interactive, non-overlapping tail

```css
.speech-bubble {
  --tail: 20px;
  border: 2px solid black;
  border-area-width: 0 0 var(--tail) 0;
  background: skyblue;
  border-shape: shape(
    from 0% 0%,
    hline to 100%,
    vline to 100%,
    hline to 60%,
    line to 50% calc(100% + var(--tail)),
    line to 40% 100%,
    hline to 0%,
    close
  ) padding-box;
}
```

Because the tail lives inside the expanded `border-box`:
- Siblings below the bubble are pushed down automatically.
- `padding-box` stays on the main bubble body (text, abspos children, and scrollbars do not fall into the tail).
- `getBoundingClientRect()`, scrollable overflow, hit-testing, `background-clip: border-box`, and `background-origin: border-box` all cover the tail—with **zero layout circularity** and paint-only `border-shape` animations.

---

### 2. Overflow and Hit-Testing ([#14924](https://github.com/w3c/csswg-drafts/issues/14924))

- Consistent with the resolution in [#6997](https://github.com/w3c/csswg-drafts/issues/6997), `border-shape` remains **non-layout-affecting**.
- Any portion of a `border-shape` that extends *outside* `border-box` contributes to **ink overflow only**: it does not generate scrollable/layout overflow and does not expand hit-testing outside `border-box` (hit-testing uses `shaped border edge ∩ border-box`).
- Authors who want protruding tails, arrows, or spikes to participate in layout, scrollable overflow, `getBoundingClientRect()`, and hit-testing use `border-area-width` to include them inside `border-box`.

---

### 3. `background-clip` and Shaped Box Edges ([#14918](https://github.com/w3c/csswg-drafts/issues/14918), [#14943](https://github.com/w3c/csswg-drafts/issues/14943))

Explicitly connect `background-clip` to the shaped box edges defined in [CSS Box 4](https://drafts.csswg.org/css-box-4/#box-edges) and [CSS Borders 4](https://drafts.csswg.org/css-borders-4/#border-shape-box-edges):

- **`background-clip: border-box`** clips to the **`shaped border edge`** (the outer edge of the stroked path in single-shape mode, or the outer shape in two-shape mode). Backgrounds therefore extend under semi-transparent or dashed borders, matching `border-radius`.
- **`background-clip: padding-box`** clips to the **`shaped padding edge`** (the inner edge of the stroked path in single-shape mode, or the inner shape in two-shape mode).
- **`background-clip: content-box`** clips to **`unshaped content-box ∩ shaped padding edge`**—a rectangular content box intersected with the shaped inner edge. This avoids the geometric pitfalls of offsetting arbitrary Bezier paths by four unequal padding values, gives a clean rectangular clip whenever `content-box` fits inside the shape, and guarantees the background never leaks outside the border shape when `padding` is small or zero. *(The same `unshaped content-box ∩ shaped padding edge` rule can also be used for clipping replaced elements.)*

---

### 4. Stroke Styling Properties and `border-style` ([#13506](https://github.com/w3c/csswg-drafts/issues/13506), [#14952](https://github.com/w3c/csswg-drafts/issues/14952), [#14953](https://github.com/w3c/csswg-drafts/issues/14953), [#14149](https://github.com/w3c/csswg-drafts/issues/14149))

Because `border-area-width` leaves `border-width` and `border-color` as the single source of truth for stroke thickness and color, we do not need redundant stroke-width or stroke-color override properties. Instead, add focused stroke-detail longhands for single-shape `border-shape`:

| Property | Values | Initial |
| :--- | :--- | :--- |
| `border-shape-linecap` | `butt \| round \| square` | `butt` |
| `border-shape-linejoin` | `miter \| round \| bevel` | `miter` |
| `border-shape-miterlimit` | `<number [1,∞]>` | `4` |
| `border-shape-dasharray` | `auto \| none \| [<length-percentage> \| <number>]+#?` | `auto` |
| `border-shape-dashoffset` | `<length-percentage> \| <number>` | `0` |

- **Independent longhands:** These properties are **not** reset by `border-shape` (analogous to `outline-offset` not being reset by `outline`, or `border-radius` not being reset by `border`), so authors can animate or swap `border-shape` without losing `border-shape-miterlimit` or `border-shape-dasharray`. *(See [Naming & regular-border generalization (`border-stroke-*`)](#border-stroke--for-regular-borders) below if the WG prefers naming these for eventual use when `border-shape: none`.)*
- **Standard miter limit default ([#14952](https://github.com/w3c/csswg-drafts/issues/14952)):** `border-shape-miterlimit` defaults to `4` (matching SVG and 2D Canvas), replacing undocumented per-shape-type heuristics while letting authors raise it when sharp acute polygon miters are desired.
- **Normative `border-style` interaction ([#14953](https://github.com/w3c/csswg-drafts/issues/14953), [#14149](https://github.com/w3c/csswg-drafts/issues/14149)):**
  1. **Two-shape (fill) mode:** All non-`none`/`hidden` `border-style` values fill the region between the two shapes as `solid`. The `border-shape-*` stroke properties above have no effect.
  2. **Single-shape (stroke) mode:**
     - When `border-shape-dasharray` is `auto`: `dashed` and `dotted` (and optionally `double`) are respected with UA-defined dash/dot/gap proportions (matching how regular borders leave exact geometry UA-defined), while 3D styles (`groove`, `ridge`, `inset`, `outset`) render as `solid` (directional light-source bevels do not map meaningfully onto arbitrary closed curves).
     - When `border-shape-dasharray` is `none`: the stroke is solid (or `double`, if supported), ignoring `dashed`/`dotted`.
     - When `border-shape-dasharray` is an explicit dash list: it strokes the path with that dash pattern, overriding `dashed`/`dotted` (and dashing `solid`, or `double` if supported).

---

### 5. Keeping Two-Shape `border-shape` in CSS Borders 4 ([#14150](https://github.com/w3c/csswg-drafts/issues/14150))

Under this model, single-shape and two-shape modes share the exact same `border-area-width`, shaped-edge, `background-clip`, and overflow semantics—only the five `border-shape-*` stroke-detail properties are scoped to single-shape mode. In fact, `border-area-width` makes two-shape mode *more* ergonomic because outer shapes default to `border-box` and inner shapes default to `padding-box`. Keeping both modes in L4 honors existing WG resolutions ([#6997](https://github.com/w3c/csswg-drafts/issues/6997), [#13308](https://github.com/w3c/csswg-drafts/issues/13308)) and ensures future extensions remain compatible with both.

---

## Alternatives Considered

- **`border-shape-stroke-width` / `border-shape-stroke-color` instead of `border-area-width` ([#13506](https://github.com/w3c/csswg-drafts/issues/13506)):** Leaves the box model untouched, but produces worse progressive-enhancement fallbacks (`border: 20px solid` in non-supporting browsers), creates two competing width properties for the same stroke, does not help `border: none` protruding shapes, and does not generalize to two-shape `border-shape` or `border-image`.
- **Making `border-shape` directly alter `padding` or trigger scrollable overflow ([#14924](https://github.com/w3c/csswg-drafts/issues/14924)):** Deriving inward padding from an arbitrary curve/circle/star has no unique or animation-continuous inscribed rectangle; shifting `padding-box` into protruding tails misplaces abspos children and scrollbars; and coupling layout to arbitrary `%`-based paths introduces inline/block circularity and per-frame layout thrashing during `border-shape` animations.
- **Inline `stroke(...)` syntax inside `border-shape`:** Avoids new properties, but hurts cascade and animation ergonomics (animating `dashoffset` or changing `linejoin` would require repeating the entire `<basic-shape>`).
- **Deferring two-shape `border-shape` to L5 ([#14150](https://github.com/w3c/csswg-drafts/issues/14150)):** Does not simplify any of the core geometry, clipping, overflow, or stroke-styling issues (all of which exist for single-shape mode alone) and risks designing L4 features into a corner.

---

## Future Extensions

### `border-area-width: fit-shape`

Manual `border-area-width: <length>{1,4}` covers most practical cases cleanly with zero layout cycles. However, `border-area-width`'s syntax intentionally leaves room for an automatic **`fit-shape`** keyword in a future level:

```css
border-area-width: fit-shape;
```

- **Why it could be useful later:** Handles shapes whose tight bounding box is hard for authors to know in advance—such as complex Bezier curves, arcs, imported `path(...)` values, angle-dependent miter spikes, height-percentage protrusions (e.g., `120%` of block height), or reusable component styles swapping arbitrary `--shape` custom properties.
- **Why it is deferred from v1:** Computing `fit-shape` requires running 2D path resolution, stroke expansion, miter-limit calculation, and tight bounding-box computation inside the layout engine, plus defining reference-box re-anchoring (resolving the shape against `padding-box` to avoid `border-box` circularity) and rules for `min-content`/`max-content` intrinsic sizing and `box-sizing: border-box`. Shipping `border-area-width: from-border | <length>{1,4}` first delivers immediate value without blocking on layout-phase path-bounds complexity, while keeping `fit-shape` cleanly additive later.

### `border-stroke-*` for Regular Borders

An open naming and scope alternative is naming the stroke-detail properties **`border-stroke-*`** (`border-stroke-linecap`, `border-stroke-linejoin`, `border-stroke-miterlimit`, `border-stroke-dasharray`, `border-stroke-dashoffset`) so they can eventually apply even when `border-shape: none`—unlocking long-requested effects like custom dashed rectangular/rounded borders, rounded dash caps, and `dashoffset` animations without requiring `border-shape`.

- **Why regular-border support is deferred from v1:** Applying continuous-path stroking to regular 4-sided borders introduces significant edge-case complexity when borders are **non-uniform** (different `border-*-width`, `border-*-color`, or `border-*-style` per side, partial borders like `border-bottom`-only, `corner-shape` joins, and `border-collapse` tables).
- **Spec-hygiene note:** Rather than making regular-border support UA-optional (which would create interop divergence with no `@supports` detection), the WG should decide up front whether to:
  1. Keep the `border-shape-*` names strictly scoped to single-shape `border-shape` (zero legacy-border baggage and zero v1→v2 compatibility risk if authors toggle `border-shape: none` while leaving stroke properties set), **or**
  2. Adopt the `border-stroke-*` names now and specify regular-border behavior deterministically in a follow-up level (or define a clean rule for uniform/partial regular borders).

### Other Deferred Items
- Allowing `<basic-shape>` values in `background-clip` ([w3c/csswg-drafts#3140](https://github.com/w3c/csswg-drafts/issues/3140)) for custom background clipping independent of `border-shape`.
- Interactions between `border-shape` and newer unshipped Borders 4 features such as listified `border-color`/`border-width` ([w3c/csswg-drafts#13044](https://github.com/w3c/csswg-drafts/issues/13044)) and partial borders (`border-clip`), to be resolved in dedicated issues.

---

## Summary of Issue Resolutions

| Issue | Proposed Resolution |
| :--- | :--- |
| [#14918](https://github.com/w3c/csswg-drafts/issues/14918) | Editorial wiring to `shaped border edge` + `border-area-width` to bring tails/arrows inside `border-box`. |
| [#14943](https://github.com/w3c/csswg-drafts/issues/14943) | `border-box` → `shaped border edge`; `padding-box` → `shaped padding edge`; `content-box` → `unshaped content-box ∩ shaped padding edge`. |
| [#14924](https://github.com/w3c/csswg-drafts/issues/14924) | Protrusions past `border-box` are ink-overflow-only (no layout/scrollable overflow or expanded hit-testing); use `border-area-width` for layout + hit-testing. |
| [#13506](https://github.com/w3c/csswg-drafts/issues/13506) | `border-area-width` decouples layout space from `border-width`; `border-shape-*` adds stroke styling; `border-width: 0` / `border-style: none` does not cancel `border-shape`. |
| [#14952](https://github.com/w3c/csswg-drafts/issues/14952) | Add `border-shape-miterlimit` with initial value `4`. |
| [#14953](https://github.com/w3c/csswg-drafts/issues/14953) / [#14149](https://github.com/w3c/csswg-drafts/issues/14149) | Explicit `border-style` rules for 1-shape & 2-shape + `border-shape-dasharray` precedence. |
| [#14150](https://github.com/w3c/csswg-drafts/issues/14150) | Close no change; keep both one-shape and two-shape modes in CSS Borders 4. |

---

## Privacy & Security Considerations

These additions are purely CSS layout and painting primitives (`border-area-width` and `border-shape-*` stroke styling properties) with no new network, storage, identity, or cross-origin capabilities. No new privacy or security risks are introduced beyond standard CSS styling.
