# Modules Endgame: CSS and Other Resource Types

Discussions around [`<link rel="stylesheet" import="...">`](https://github.com/MicrosoftEdge/MSEdgeExplainers/blob/main/ShadowDOM/explainer.md) ([whatwg/html#10673](https://github.com/whatwg/html/issues/10673)), `@import` in CSS modules ([WICG/webcomponents#759](https://github.com/WICG/webcomponents/issues/759#issuecomment-490685490)), import maps in CSS ([w3c/csswg-drafts#8297](https://github.com/w3c/csswg-drafts/issues/8297)), and `specifier:` ([whatwg/html#12163](https://github.com/whatwg/html/issues/12163)) all point to the same question: what's the endgame for modules across JS, HTML, and CSS?

Here's a stab at a cohesive model:

1. Classic CSS `@import` stays as today.
2. CSS gets a new `module` `<url-modifier>` (`url("..." module)`).
3. Inside modules, `@import` only accepts `module` - never implicitly.
4. HTML imports modules via the `import` attribute, with `href`/`src` as fallback using ordinary fetching.
5. Future module types (images, fonts, etc.) plug into the same `import` attribute and `module` modifier.

| Surface | Module syntax | Classic / fallback |
| :--- | :--- | :--- |
| **JS** | `import x from "spec" with { type }` | `fetch(url)` / `<script src>` |
| **HTML** | `import="spec"` attribute | `href="..."` / `src="..."` |
| **CSS** | `url("spec" module)` / `src("spec" module)` | `url("...")` / `@import "..."` |

HTML and CSS slots already fix the expected module type, preserving the same security guarantee as JS `with { type }` without extra syntax.

---

## 1. CSS: `url("..." module)`

Builds on [CSS Values 5 `<url-modifier>`](https://drafts.csswg.org/css-values-5/#request-url-modifiers) alongside `cross-origin()` etc:

```css
@import url("design-system/tokens" module) layer(tokens);
@import url("./base.css" module);
@import url("https://cdn.example/print.css" module integrity("sha384-...")) print;
```

- **Classic → module, never module → classic:** Classic stylesheets can opt into importing modules via `@import url("..." module)` (mirroring dynamic `import()` from a classic JS script). Inside CSS modules, classic `@import` stays disallowed as today—just as JS modules cannot import classic scripts, a CSS module graph needs uniform guarantees (resolved up front in the module map, CORS/origin-clean, and deduplicated as shared constructed `CSSStyleSheet`s rather than async, `no-cors`, 1:1 classic sheets).
- **Explicit `module`, never implicit:** Unlike JS, `@import "foo.css"` is already valid classic CSS with different semantics (relative URL vs. bare specifier, ignoring vs. respecting import maps). Requiring `module` means a `.css` file never changes meaning based on how it was loaded, and avoids silently converting currently-ignored `@import` rules inside CSS modules into module imports. *(Existing property-level `url()` in CSS modules stays classic unless opted in.)*
- **Progressive fallback:** Unknown `<url-modifier>`s invalidate the declaration ([w3c/csswg-drafts#14056](https://github.com/w3c/csswg-drafts/issues/14056)), allowing `url("..." module)` to fail closed and fall back cleanly in older browsers.

---

## 2. CSSOM, cascade, and edge cases

*(Note: the CSSOM and edge-case details below are initial direction and to be discussed in detail at a later stage.)*

Mirrors constructed stylesheets and `<link rel="stylesheet" import="...">` (addressing [WICG/webcomponents#759](https://github.com/WICG/webcomponents/issues/759#issuecomment-490685490)). 

- **Shared sheet:** `@import url("base" module)`, `<link import="base">`, and JS `import` share one constructed `CSSStyleSheet` (`ownerNode`, `parentStyleSheet`, `ownerRule` are `null`). Classic `@import` keeps its 1:1 tree.
- **Cascade:** Applies at the `@import` position; use `layer(...)` for fixed ordering regardless of import order.
- **Cycles:** Allowed in the module graph (like JS); broken during cascade traversal by skipping active ancestors (like classic `@import`).
- **`supports()` / `media`:** False `supports()` skips the fetch. Media-qualified imports stay in the graph; `CSSImportRule.media` is its own `MediaList` (not an alias of `styleSheet.media` as in classic `@import`), and both must match for rules to apply.
- **Live mutation:** Mutating a CSS module (`insertRule`, `deleteRule`, `replace`/`replaceSync`, `disabled`, `media`) updates in place and invalidates all direct and transitive consumers (generalizing `adoptedStyleSheets` fan-out to a parent-sheet graph with cycle tracking). Per-rule `layer`/`media`/`supports` stay intact, and CORS module fetches ensure `origin-clean` CSSOM access.
- **Imperative CSSOM:** Async `replace()` resolves `@import url("..." module)` (still ignoring classic `@import`). `replaceSync()` keeps stripping `@import`; `insertRule()` keeps throwing `SyntaxError` on constructed sheets (and stays async on classic sheets).

---

## 3. HTML: the `import` attribute

[`<link rel="stylesheet" import="...">`](https://github.com/MicrosoftEdge/MSEdgeExplainers/blob/main/ShadowDOM/explainer.md) sets the pattern: one specifier per resource slot, with `href`/`src` as fallback in older browsers.

```html
<link rel="stylesheet" import="design-system/base" href="/fallback/base.css">
<script type="module" import="my-app/entry" src="/fallback/entry.js"></script>
<link rel="modulepreload" import="design-system/base" as="style">
<link rel="modulepreload" import="brand/logo" as="image">
<img import="brand/logo" src="/fallback/logo.webp" alt="Logo">
```

Non-subresource elements (`<a>`, `<iframe>`, `<form>`, `<link rel="preconnect">`) don't take `import`.

---

## 4. Other resource types (images, fonts, etc.)

Even for immutable assets—just like `text` and `bytes` modules ([whatwg/html#9444](https://github.com/whatwg/html/issues/9444))—the module system gives you:

- **Cache-busting & `scopes`:** Remap hashed asset URLs in one import map without invalidating external CSS ([fetch-maps](https://discourse.wicg.io/t/proposal-fetch-maps/4259)).
- **Centralized `integrity`, CORS, and pinning:** One SRI table and document-scoped module map pinning.
- **JS & future inline assets:** Static JS access without `fetch()` waterfalls, and automatic reuse if inline/bundled modules land later.

```html
<script type="importmap">
  {
    "imports": {
      "brand/theme": "/assets/v2/theme.css",
      "brand/logo": "/assets/v2/logo.webp",
      "brand/sans": "/assets/v2/brand-sans.woff2"
    }
  }
</script>
<link rel="stylesheet" import="brand/theme" href="/assets/v2/theme.css">
<img import="brand/logo" src="/assets/v2/logo.webp" alt="Logo">
```

```css
@import url("brand/theme" module) layer(brand);

@font-face {
  font-family: "BrandSans";
  src: url("brand/sans" module), url("/assets/v2/brand-sans.woff2");
}

.badge {
  background-image: url("/assets/v2/logo.webp");
  background-image: url("brand/logo" module);
}
```

### 4.1 Responsive images (`srcset`)

For `srcset` / `imagesrcset`, an `import` (or `module`) descriptor in the microsyntax mirrors CSS `url("..." module)` and gets progressive fallback for free—HTML's `srcset` parser drops candidates with unknown descriptors in older browsers, while supporting browsers keep the first match for each density/width:

```html
<img src="/fallback/1x.webp"
     srcset="brand/logo-1x 1x import, brand/logo-2x 2x import,
             /fallback/1x.webp 1x, /fallback/2x.webp 2x">
```

*(Alternative: a parallel `importset` / `imageimportset` attribute mirroring `import` vs. `src`, avoiding repeated keywords per candidate.)*

---

## 5. Inline stylesheets and named exports (`@sheet`)

Both inline stylesheets and [`@sheet`](https://github.com/w3c/csswg-drafts/issues/11509) are orthogonal to the base `import` / `module` syntax, but compose cleanly with it:

- **Inline stylesheets:** Declarative inline modules (e.g., `<style type="css-module" specifier="resets">` from [whatwg/html#10673](https://github.com/whatwg/html/issues/10673)) populate the module map and plug straight into the same surfaces—`<link rel="stylesheet" import="resets">`, `@import url("resets" module)`, and JS `import`—including across shadow roots. Document-local fragment directives (e.g., `#:~:inline(#resets)` or shadow-piercing paths) are a separate question of how inline sources are *addressed* rather than how modules are imported.
- **Named exports (`@sheet`):** JS can select a named export (`import { buttons } from "sheets" with { type: "css" }`), whereas HTML `import="..."` and CSS `url("..." module)` import the default export. If HTML and CSS later need to select a named export, two directions fit this model:
  - **Modifier / attribute:** e.g., a CSS `<url-modifier>` (`url("design-system/sheets" module export(buttons))`) and matching HTML attribute, keeping bare specifiers and import-map lookups unchanged.
  - **Fragment directive:** e.g., `sheets.css#:~:export(buttons)`, which works anywhere a URL string fits (including import-map values), though using it directly on bare specifiers (`"design-system/sheets#:~:export(buttons)"`) would require specifier parsing to handle directives.

---

## Alternatives considered

Broadly, module-ness can either be encoded **inside the URL** (like a protocol or fragment) or expressed **beside the URL as a modifier** (like CORS or `integrity`). The tradeoffs below point to the modifier approach being more feasible and suitable:

- **`specifier:` URLs ([whatwg/html#12163](https://github.com/whatwg/html/issues/12163)):** Import maps are designed so importers don't need to know whether a URL is remapped—requiring a `specifier:` prefix forces awkward nested URLs (`specifier:https://cdn.example.com/theme.css`) and hard-fails in older browsers. `specifier:` could still be useful as a general URL-mapping mechanism, but it doesn't replace an explicit opt-in for importing via the module map.
- **Boolean `import` attribute + `specifier:`:** Possible, but clunky since importers still have to know when they're going through an import map. This tension is specific to HTML because `href`/`src` already reflect as URLs—a boolean `module` URL modifier in CSS doesn't have this issue.
- **Hash-fragment directives (e.g., `#:~:module`):** Possible, but feels like the wrong tool—fragments normally address something inside the content rather than how it's fetched, cached, or resolved (and don't solve bare specifiers).
- **Implicit module `@import` (`<style type="module">`):** Context-dependent meaning for `@import "foo.css"`, no bridge from classic CSS, and doesn't cover property `url()`.
- **`type="module"` + `nomodule` on `<link>`:** Repurposes MIME `type`, overloads `href`, needs duplicate fallback elements, and doesn't work on `<img>`.
- **`@import-module` / `module()`:** Either stylesheet-only or duplicates `<url>`/`<src>` instead of reusing `<url-modifier>` once.

---

## Open questions

- **`CSSImportRule` reflection:** How `cssText`/`href` serialize `url("foo" module)`, and whether to expose module mode or resolved URL.
- **`@import` fallback:** Is `@supports` / HTML `<link import href>` enough, since `@import` lacks single-rule fallback?
- **Ambiguous CSS `<url>` slots:** Picking expected module type for properties like `mask-image` or `filter` (image vs. SVG).
