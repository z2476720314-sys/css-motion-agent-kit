# Workbench & High-Density App Smooth Motion Patterns (v3.1.0)

Use these patterns for data-heavy applications, desktop interfaces, and task-oriented dashboards. They complement the [component recipes](recipes.md) and share the same [motion tokens](../assets/motion-tokens.css).

---

## 1. Global User Motion Toggle (`html[data-motion="off"]`)

Provide a persistent, immediately effective user preference switching between **"Smooth Motion"** (default) and **"Instant / No Motion"** (`html[data-motion="off"]`), operating alongside OS `@media (prefers-reduced-motion: reduce)`.

- **Non-negotiable invariant**: Disabling motion must NEVER disable keep-alive instant page switching, scroll-position restoration, input responsiveness, or stable layout (`scrollbar-gutter: stable`).
- **Never depend on `transitionend`** to commit state, close modals, or unmount sleeping panels—`0ms` paths must complete synchronously.

```css
/* Pair with :root[data-motion="off"] token overrides in assets/motion-tokens.css */
:root[data-motion="off"] *,
:root[data-motion="off"] *::before,
:root[data-motion="off"] *::after {
  scroll-behavior: auto;
}
:root[data-motion="off"] .running-title-shimmer,
:root[data-motion="off"] .skeleton::after,
:root[data-motion="off"] .marquee-track,
:root[data-motion="off"] .cta-sheen::after {
  animation: none;
}
```

---

For embedded charts, notify the drawing engine when the preference changes. A CSS duration override alone does not stop Canvas or scripted animation. See [chart integration](chart-recipes.md).

## 2. Fluid text caret for native inputs

Use an optional visual caret only when the input can preserve native editing behavior.

- **Native input first**: Keep genuine `<input>` / `<textarea>` receiving text immediately, preserving native selection, undo/redo, and IME composition.
- **Measurement architecture**:
  - Measure ONLY the currently focused input; clear the mirror on `blur`.
  - Maintain a fixed mirror element on `document.body` synchronized with font, letter-spacing, wrapping, box size, and padding; compute caret coordinates via `Range` + `selectionStart`, subtracting horizontal/vertical scroll and compensating CSS zoom/transform scale.
  - Batch measurement to at most once per animation frame (`rAF`); incrementally update tail appends on long text.
  - **Chromium padding pitfall**: On single-line `<input>`, `clientLeft` / `clientTop` already reflect border offsets—when the mirror includes padding, compute origin from the inner border edge to avoid double padding shift.
  - **First `ResizeObserver` guard**: On initial `ResizeObserver` notification, only schedule a re-measure without triggering transition so CJK IME commit does not flash twice.
- **Visual rhythm & native fallback**:
  - Caret width `2px`, centered on insertion point; same-line motion follows via `transform 80ms ease`; `1s` stepped blink reset on every keystroke.
  - Line wraps, first focus placement, and inner scroll snap directly into place (`0ms`, no diagonal fly-in).
  - Always yield back to the native caret during IME composition (`compositionstart`..`compositionend`), non-collapsed selections, `password` / API-key / OTP / `readonly` / hidden fields, `html[data-motion="off"]`, and `@media (forced-colors: active)`.
- **Input scheduling**. Update the local draft immediately. Schedule expensive filtering after IME composition ends. Debounce preference persistence by about `220ms` and flush pending edits on `blur`, route leave, and `pagehide`.
- **Verification target**: Pixel-compare custom caret against native insertion point (`0–1px` reference delta) across CJK, Cyrillic, long paths, mid-text insertion, line wrap, and density toggles.

---

## 3. Real-Time AI & Batch Activity Feed

For streaming AI progress, multi-step jobs, and background batch operations:

- **Data integrity**: Show real task stages and elapsed time; isolate streams by task ID, deduplicate consecutive identical messages, and ignore stale late notifications.
- **Track geometry & motion**:
  - Fixed line height `1.65em`, visible window `2–4` lines, keep latest `6` entries.
  - Shift the whole track at most `2` lines per step over `400ms var(--ease-smooth)` (or `420ms cubic-bezier(0.22, 0.61, 0.36, 1)` when matching legacy workbench specs); on burst floods, jump directly near the tail to prevent scrolling across blank gaps.
  - Apply edge fade masks (`mask-image`) only once scrollable; active running headers may show a subtle `3s` sheen/shimmer sweep while running (stop immediately upon completion, under `prefers-reduced-motion: reduce`, `prefers-contrast: more`, and `html[data-motion="off"]`).
- **Incremental copy reveal**:
  - Short status phrases: reveal in `1–3` character chunks, `14ms` apart, capped at `160ms` cumulative delay, `240ms` fade-in; long messages render as full lines immediately.
  - Editable generated outputs: write the complete payload once, gently fade in (`240ms`) only while idle, cancel immediately on focus, and never overwrite user edits.

---

## 4. Keep-Alive Workbench Pages, Shared Nav Glider & Scroll Stability

For heavy multi-tab consoles (data grids, forms, media studios) where remounting destroys latency and scroll context:

- **Heavy-page keep-alive**:
  - For [charts](chart-patterns.md), suspend work while hidden. Keep the latest snapshot and track whether the chart needs a redraw. On return, remeasure and draw pending data even at the same size. Retain valid zoom, selection and pinned keys. Clear subscriptions and dispose the instance on unmount.
  - Mount heavy views lazily on first visit, then keep instances alive while inactive using `hidden` + `inert` (never keep background keyboard shortcuts or popovers active while sleeping; isolate updates via component memoization).
  - Hide outgoing page immediately; enter incoming page from `opacity: 0; transform: translateY(10px) scale(0.995)` to resting state over `var(--dur-page) var(--ease-smooth)` (`400ms`; nested sub-panels `var(--dur-subpage)` `220ms`). Never trigger full-page synchronous reflow (`offsetWidth`) to replay transitions.
- **Shared navigation glider (sidebar / platform switcher / stepper)**:
  - Single shared glider element: position `var(--dur-move)` (`260ms`) `var(--spring-tactile)`, size `var(--dur-move)` `var(--ease-out-expo)`, opacity `var(--dur-fast)` (`150ms`).
  - On `@media (hover: hover) and (pointer: fine)`: hover pre-follows the hovered item and springs back to the active item on pointer leave.
  - On first render and real `ResizeObserver` size changes: snap directly (`transition: none` for calibration frame) so the glider never flies in from `(0, 0)`. On narrow viewports, scroll only the nav strip to bring the active item into view.
  - On keyboard navigation (`:focus-visible` / shortcuts): snap instantly (`0ms`).
- **Scroll restoration & layout stability**:
  - Persist scroll positions and form drafts keyed by route + business scope (e.g. `platform:step`); restore immediately on return, compensate async height via `ResizeObserver`, and yield immediately when the user scrolls.
  - Lock layout geometry with `scrollbar-gutter: stable` on primary scroll containers, `overflow-anchor: none` where dynamic prepends cause jumps, and `font-variant-numeric: tabular-nums` on all live metrics/counters.
  - Use `content-visibility: auto` + accurate `contain-intrinsic-size` on long lists, explicitly excluding active edit rows and open popovers.
  - List entrance stagger: animate only visible first-screen items (high-frequency views: first `6` items, `10ms` step, `135ms` each; low-frequency batch cards: up to `8` items, `45ms` step). Never replay full-table entrances during live search typing or incremental table refreshes.

```css
/* Workbench Keep-Alive Page Enter */
@media (prefers-reduced-motion: no-preference) {
  :root:not([data-motion="off"]) .wb-page-active {
    animation: wb-page-in var(--dur-page) var(--ease-smooth) both;
  }
  :root:not([data-motion="off"]) .wb-subpage-active {
    animation: wb-page-in var(--dur-subpage) var(--ease-out-quint) both;
  }
}
@keyframes wb-page-in {
  from {
    opacity: 0;
    transform: translateY(10px) scale(0.995);
  }
  to {
    opacity: 1;
    transform: translateY(0) scale(1);
  }
}

/* Primary Scroll Region Stability */
.wb-scroll-main {
  scrollbar-gutter: stable;
  overflow-anchor: none;
}
```
