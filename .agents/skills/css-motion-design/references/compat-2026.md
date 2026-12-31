# CSS motion compatibility matrix · 2026-12 · v3.1.0

2026-only reference. Compatibility records are anchored to [MDN Browser Compat Data v8.1.14](https://github.com/mdn/browser-compat-data/tree/v8.1.14) (data date `2026-12-17`), [web-features 3.51.0](https://www.npmjs.com/package/web-features/v/3.51.0), and direct spec definitions. Recorded versions guide engineering decisions and do not replace testing on target devices.

## 1. Core features and version requirements

| Syntax / Sub-feature | Observable Behavior & Milestone | Chrome / Edge | Safari | Firefox | Behavior on Gap / Engineering Gotcha & Source |
| --- | --- | --- | --- | --- | --- |
| `linear()` easing | Native multi-stop spring timing (Baseline) | 113+ | 17.2+ | 112+ | Use directly in `:root`; no legacy `@supports` wrapper needed. |
| `:has()` & `:user-invalid` | Parent state & post-interaction validation (Baseline Widely Available) | 105+ / 119+ | 15.4+ / 16.5+ | 121+ / 88+ | Scope `:has()` to direct children (`>`); never use raw `:invalid` for initial state. |
| `@starting-style` | Initial frame for `display: none -> shown` entry (Baseline) | 117+ | 17.5+ | 129+ | Same specificity as target rule—MUST follow `[open]` / `:popover-open`. [BCD](https://github.com/mdn/browser-compat-data/blob/v8.1.14/css/at-rules/starting-style.json) |
| `transition-behavior: allow-discrete` (property parsing) | Recognizes `allow-discrete` keyword (Baseline) | 117+ | 17.4+ | 129+ | Parsing alone does NOT guarantee `display: none` exit transitions—see Row 1 of Table 2. [BCD](https://github.com/mdn/browser-compat-data/blob/v8.1.14/css/properties/transition-behavior.json) |
| `light-dark()` + `color-scheme` + `color-mix()` | Declarative dual-theme tokens (Baseline) | 123+ | 17.5+ | 120+ | Never use global `* { transition: background-color }`. |
| `::details-content` | Native `<details>` body pseudo-element (Baseline 2025.09) | 131+ | 18.4+ | 143+ | Pair with `overflow: clip`; `auto` height interpolation requires `interpolate-size` (Table 2). |
| Same-doc `document.startViewTransition()` | Built-in DOM snapshot morph (Baseline 2025.10) | 111+ | 18+ | 144+ | Requires host JS entry (`document.startViewTransition`); isolate types via `:active-view-transition-type()`. [Docs](https://developer.chrome.com/docs/web-platform/view-transitions/same-document) |
| `view-transition-class` | Batch transition styling across card groups | 125+ | 18.2+ | 144+ | Pair with `match-element` below (combined Safari floor is `18.4+`). [BCD](https://github.com/mdn/browser-compat-data/blob/v8.1.14/css/properties/view-transition-class.json) |
| `view-transition-name: match-element` | Automatic same-document DOM identity naming | 137+ | 18.4+ | 144+ | Same-document only; clear scope attribute after transition completes so unrelated transitions never inherit it. [BCD](https://github.com/mdn/browser-compat-data/blob/v8.1.14/css/properties/view-transition-name.json) |
| CSS Anchor Positioning — core & current property names | Core anchor (`anchor-name`, `position-anchor`, `anchor()`) Baseline subset 2026-01; full web-features group (`position-try-fallbacks`, `position-area`, `position-visibility`) 2026-12-08 | Core 125+; `position-try-fallbacks` 128+; `position-area` 129+ | 26+ | 147+ | Never share one `anchor-name` across multiple visible triggers—use implicit `popovertarget` or `anchor-scope`. Never transition `position-area`. [webstatus](https://webstatus.dev/features/anchor-positioning) · [fallbacks BCD](https://github.com/mdn/browser-compat-data/blob/v8.1.14/css/properties/position-try-fallbacks.json) · [area BCD](https://github.com/mdn/browser-compat-data/blob/v8.1.14/css/properties/position-area.json) |
| `field-sizing: content` | Native auto-grow inputs & textareas (Baseline Mid-2026) | 123+ | 26.2+ | 152+ | Always pair with `min/max-block-size` or `min/max-inline-size`; never transition height while typing. |
| `sibling-index()` / `sibling-count()` | Zero-JS 1-based tree index & count (Baseline 2026.08) | 138+ | 26.2+ | 154+ | Cap stagger delay with `min(sibling-index() - 1, var(--stagger-cap))`; remember `sibling-count()` counts all sibling elements in the container. |
| Scroll-Driven (`scroll()` / `view()` + `animation-range`) | Compositor-friendly scroll timelines (Baseline 2026.10) | 115+ | 26+ | 159+ | Declare `animation-timeline` & `animation-range` AFTER `animation` shorthand; clip ancestors with `overflow: clip`. |
| Cross-Doc `@view-transition` (MPA) | Same-origin multi-page transitions (Baseline 2026.12) | 126+ | 18.2+ | 162+ | Both same-origin pages must opt in. For shared elements, use explicit names that match across pages and are unique on each page. Avoid `match-element` and cross-origin redirects. [Docs](https://developer.chrome.com/docs/web-platform/view-transitions/cross-document) |

## 2. Sub-Feature Gaps & 2026 Progressive Enhancements (Explicit Failure Mode)

| Syntax / Sub-feature | Chrome / Edge | Safari | Firefox | Failure / Degraded Behavior & Source |
| --- | --- | --- | --- | --- |
| Discrete `display` & `content-visibility` exit transitions | 117+ | 18+ (Safari 27+ has specific `<dialog>`/popover caveats) | Unsupported (verified in Firefox 162) | Entry via `@starting-style` works; closing `display: none` hides immediately in Firefox. Never block state cleanup on exit `transitionend`. [display BCD](https://github.com/mdn/browser-compat-data/blob/v8.1.14/css/properties/display.json) |
| `overlay` (top-layer exit retention) | 117+ | Unsupported | Unsupported | Element drops out of top layer immediately on close in Safari/Firefox; exit animation may be skipped or clipped behind high `z-index`. |
| Animating `anchor()` / `anchor-size()` values | 125+ | 26+ | Unsupported | Anchored position stays accurate; indicator snaps cleanly instead of gliding in Firefox. [anchor() BCD](https://github.com/mdn/browser-compat-data/blob/v8.1.14/css/types/anchor.json) |
| `appearance: base-select` + `::picker(select)` | 135+ | 27+ | Nightly flag | Non-supporting browsers ignore rules and render OS native `<select>`. Support for these two selectors does not imply complete top-layer exit animation. [appearance BCD](https://github.com/mdn/browser-compat-data/blob/v8.1.14/css/properties/appearance.json) · [picker BCD](https://github.com/mdn/browser-compat-data/blob/v8.1.14/css/selectors/picker.json) |
| `corner-shape` / `superellipse()` | 139+ | 27.3+ | Nightly / flag | Requires non-zero `border-radius`; non-supporting engines cleanly render standard `border-radius`. |
| `interpolate-size: allow-keywords` / `calc-size()` | 129+ | Preview only | In development | Unresolved for Safari stable (Playwright WebKit parsing does not prove Safari stable interpolation). Scope to accordions; degrades to instant readable open/close. [BCD](https://github.com/mdn/browser-compat-data/blob/v8.1.14/css/properties/interpolate-size.json) |
| `@container scroll-state(stuck / snapped / scrollable)` | 133+ (144+ expanded) | Unsupported | Unsupported | Gate behind `@supports (container-type: scroll-state)`; preserve a static border or Baseline `scroll()` fallback. Never mutate queried container size inside `stuck`. [MDN](https://developer.mozilla.org/en-US/docs/Web/CSS/Guides/Conditional_rules/Container_scroll-state_queries) |
| CSS Overflow 5 Carousel (`::scroll-button()`, `::scroll-marker`, `:target-current`) | 135+ / 142+ | Unsupported | Unsupported | Non-supporting engines retain native `scroll-snap-type` rail and keyboard-focusable scroll region; provide ordinary buttons if explicit click controls are mandatory. |
| Scoped View Transitions (`element.startViewTransition()`) | 147+ Stable | In progress | In progress | Feature-detect; fall back to `document.startViewTransition()` (or instant update if full-page snapshot is unacceptable). [MDN](https://developer.mozilla.org/en-US/docs/Web/API/Element/startViewTransition) |
| `<input type="checkbox" switch>` | Limited | 17.4+ | Limited | Use `<input type="checkbox" role="switch">` + `appearance: none` for consistent cross-engine styling. |
| `@media (prefers-reduced-transparency: reduce)` | 118+ | Lagging | Flag / in progress | Safe to pair with `(prefers-contrast: more)`; unsupported engines ignore cleanly. |

## Chart rendering

This table describes browser primitives. It does not guarantee a library version, rendering speed, or GPU availability. See [chart rules C1 and C6](chart-patterns.md) for engine selection, actual workload tests, and fallbacks. [Chart tokens](../assets/chart-tokens.css) use `light-dark()` and OKLCH. For Canvas, resolve them to actual colors whenever the effective scheme changes. See [the integration example](chart-recipes.md).

## 3. Unresolved Verification Boundaries
- `clip-path` compositor offloading varies across engines and devices; measure paint cost in DevTools before enabling theme circular reveals on low-end mobile GPUs.
- Playwright WebKit builds cannot substitute for real Safari stable hardware verification (especially for `interpolate-size`, `base-select`, and top-layer exits).
