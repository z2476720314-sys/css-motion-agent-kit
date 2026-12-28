---
name: css-motion-design
description: Design and implement accessible CSS motion for controls, overlays, navigation, scrolling, and data-heavy interfaces. Use for new interactions or refinements to existing motion.
metadata:
  version: "3.0.0"
  baseline: "2026-12"
---

# CSS motion design and workbench interactions · v3.0.0

Use native CSS for styling, interpolation, and fallbacks. Connect application state and same-document view transitions through the host application. Existing projects may reuse the Web Animations API or an installed animation library for complex sequences. For a review, follow the [audit guide](../css-motion-audit/SKILL.md).

## Failure Mode Priority (Avoid in Order)
1. **Worst failure — Over-animating high-frequency or keyboard actions**: Animating keyboard shortcuts, command palettes, arrow-key/focus navigation, or live search table refreshes. State and focus indicators update instantly (`0ms`); pointer motion activates only on fine-pointer input.
2. **Second failure — Broken layout/DOM wiring, Backdrop Root breaks & unmeasured paint**: Putting `popover="manual"` on individual toast items inside a grid, sharing one `anchor-name` across multiple triggers, matching `<label>` inside `:has(:not(:placeholder-shown))`, clipping `::after` shadows with `overflow: clip`, or animating global theme colors / `box-shadow` / `background-position` / `offsetWidth` reflows.
3. **Third failure — Legacy patterns & broken accessibility**: Falling back to pre-2026 patterns (`max-height` accordions, `:invalid` initial misfires, DOM-reversed `input + label`, JS `--i` stagger loops, `-ms-high-contrast`), starting entrances from `scale(0)`, omitting `prefers-reduced-motion`, `html[data-motion="off"]`, `prefers-contrast: more`, or `forced-colors: active` fallbacks.

## Four-Step Design Decision Flow

### Step 1: Frequency & Input Mode Gate (Input Mode Overrides Duration)
- **>=100x/day, keyboard shortcuts, command palettes, focus navigation (`:focus-visible`)**: `0ms` instant state & clear focus ring (no sliding/lifting/sheen on keyboard focus; pass an explicit `instant` flag from the host for programmatic/shortcut triggers).
- **Pointer-clicked quick dropdowns / filters**: Crisp `--dur-fast` (`150ms`) micro-reveal so clicks feel responsive without harsh flashing.
- **Occasional pointer UI state changes** (switches, popovers, shared nav gliders, accordions, dialogs, drawers, toasts, cards): Purposeful, crisp motion gated to `@media (hover: hover) and (pointer: fine)` where hover-driven.
- **Rare / structural events** (workbench page enter, onboarding, theme reveal): Fluid `--ease-smooth`, native `linear()` springs, or typed View Transitions.

### Step 2: Purpose & Spatial Coherence
Every animation must serve a concrete purpose: tactile feedback, spatial continuity, state indication, or preventing hard cuts.
- **Entrances**: Never start from `scale(0)`. Popovers/toasts/dialogs start from `scale(0.94)`–`scale(0.98)` + `opacity: 0` (full SPA keep-alive pages from `scale(0.995)` + `translateY(10px)`); contextual icon swaps start from `scale(0.65)`.
- **Origin & Anchor safety**:
  - Never share one `anchor-name` across multiple simultaneously visible triggers. Use implicit `popovertarget` or isolate each component group with `anchor-scope` (single active candidate at a time).
  - When `position-try-fallbacks` can flip sides and final placement is unknown, fade opacity only instead of fixing a mismatched directional slide.
- **Backdrop pairing (tiered by surface size)**:
  - **Large modals & drawers/sheets**: Panel and `::backdrop` MUST share identical enter/exit durations (`--dur-panel` `340ms` / `--dur-panel-exit` `260ms`).
  - **Compact workbench dialogs**: Dialog may enter crisply at `--dur-subpage` (`220ms`) with a matching or slightly faster `--dur-fast` (`150ms`) backdrop fade.

### Step 3: Unified Curve Selection (Zero Variable Conflicts — No Raw `cubic-bezier()`)
Use [motion-tokens.css](assets/motion-tokens.css) to select the timing and easing for each interaction.
- **Never use `ease-in`** on interactive UI triggers.
- **Fluid large travel (pages, drawers, toasts, sheets)**: `var(--ease-smooth)` (`cubic-bezier(0.32, 0.72, 0, 1)`).
- **Standard response (forms, underlines, anchor tabs)**: `var(--ease-emphasized)` (`cubic-bezier(0.2, 0, 0, 1)`).
- **Snappy enter (popovers, compact modals, cards)**: `var(--ease-out-quint)` (`cubic-bezier(0.23, 1, 0.32, 1)`).
- **Ultra-snappy burst / size calibration**: `var(--ease-out-expo)` (alias `var(--ease-glide)`, `cubic-bezier(0.16, 1, 0.3, 1)`).
- **Symmetric travel / progress / damped shake**: `var(--ease-snap)` (`cubic-bezier(0.4, 0, 0.2, 1)`) or `var(--ease-in-out)`.
- **Physics springs (replaces harsh single-peak bezier overshoot)**: Native `linear()` springs `var(--spring-tactile)` (default `5.4%` subtle overshoot), `var(--spring-crisp)` (`0%` critically damped), or `var(--spring-m3e)` (`9.5%` expressive).
- **Opacity / color fades & short `<=150ms` uncheck exits**: Built-in `ease` or `ease-out` is explicitly allowed.
- **Continuous / scroll-linked**: `linear`.

### Step 4: Unified Golden Duration Tiers
| Interaction | Token / Value | Notes |
| --- | --- | --- |
| High-frequency / keyboard / focus move | `--dur-instant` (`0ms`) | Instant state & focus ring; also zero `transition-delay` |
| Button / checkbox `:active` press | `--dur-press` (`120ms`) | `scale(0.97)` / `scale(0.95)`; disable on `:disabled` / `[aria-busy="true"]` |
| Hover, quick dropdown, icon swap, quick exit | `--dur-fast` / `--dur-base-exit` (`150ms`) | Exit ~25% faster than enter |
| Switch glide, popover, underline | `--dur-base` (`200ms`) | Routine UI stays `<=300ms` |
| Compact workbench modal / sub-panel | `--dur-subpage` (`220ms`) | Snappy console feel |
| Shared nav glider, radio spring, accordion, toast | `--dur-move` (`260ms`) | Hover pre-follow + snap-back; zero fly-in on first render/resize |
| Large modal, drawer, theme & card View Transition | `--dur-panel` (`340ms`) / `--dur-panel-exit` (`260ms`) | Exit ~24% faster; sync `::backdrop`; isolate VT types |
| Full SPA keep-alive page enter | `--dur-page` (`400ms`) | `hidden + inert` keep-alive; `10px` rise + `scale(0.995)` |
| Validation shake / one-shot hover sheen | `--dur-shake` (`320ms`) / `--dur-sheen` (`500ms`) | Damped shake on `:user-invalid`; sheen on fine-pointer hover only |
| Stagger (`sibling-index()`) | `--stagger-step` (`40ms`) capped at `--stagger-cap` (`6`) | Caps wait at `240ms`; high-freq lists may use first `6` items at `10ms` step |

## 2026 Compositor, Workbench & Engineering Guardrails
- **2026-only primitives**: Prefer `:user-invalid`, `:has()`, `field-sizing: content` (with `min/max` bounds and no height transition), `sibling-index()` / `sibling-count()`, `linear()`, `@starting-style` + `allow-discrete`, Anchor Positioning (`anchor-scope`, `position-try-fallbacks`), `scroll()`/`view()`, `light-dark()` + `color-mix()`, typed View Transitions (`:active-view-transition-type()`, `view-transition-class`, `match-element`), `overflow: clip`, plus progressive 2026 features (`appearance: base-select`, `interpolate-size`, `@container scroll-state()`, `::scroll-button()`/`::scroll-marker`, `corner-shape`).
- **Compositor-first (measure, never assume 120fps)**: Prefer `transform` and `opacity`, and verify actual frame cost in DevTools. Single anchor indicators, accordion height, `<50` checkbox strokes, and color fades are conditional exceptions; for `>=50` bulk checkboxes switch to `opacity` + `scale`.
- **Shadow clipping & layout stability**: Never put `overflow: clip` on the same element whose `::after` casts an outer box-shadow (clip inside `.card-content`). Lock loading buttons via single-cell Grid (`grid-area: 1 / 1`); stabilize live metrics with `font-variant-numeric: tabular-nums`; lock primary scroll containers with `scrollbar-gutter: stable` and `overflow-anchor: none` as needed.
- **Explicit property lists & no resting `will-change`**: Never write `transition: all` or global `* { transition: background-color }`; release temporary `will-change`, listeners, and timers on animation finish/cancel/unmount.
- **W3C Backdrop Root & Blur discipline**: Keep `backdrop-filter` static and `<=12px`. Per W3C Filter Effects Level 2, Backdrop Roots are created by root, `opacity < 1`, `filter`, `backdrop-filter`, `mask`, `clip-path`, `mix-blend-mode`, and `will-change` targeting those properties (standalone `transform` and `isolation: isolate` do NOT define a Backdrop Root). Verify sampling at start/mid/end.
- **Running-state shimmer vs decorative sheen**: Infinite sheen on static CTAs is forbidden; **active running indicators** (skeleton `1.5s`, running AI/job header `3s` light shimmer) are allowed ONLY while running and MUST stop immediately on completion, `prefers-reduced-motion: reduce`, `prefers-contrast: more`, and `html[data-motion="off"]`.
- **Zero-event business safety**: Never block state commits, dialog closing, or DOM cleanup on `transitionend` or View Transition completion.

## Touch, High Contrast & Accessibility (Mandatory)
1. **Hover isolation & keyboard immediacy**: Gate pointer hover motion behind `@media (hover: hover) and (pointer: fine)`. Keyboard `:focus-visible` shows clear focus rings and final state at `0ms`.
2. **Dual motion-off support**: Support BOTH OS `@media (prefers-reduced-motion: reduce)` ("drop travel, keep `<=150ms` fades") AND explicit persistent user toggle `html[data-motion="off"]` (`0ms` instant mode while keeping keep-alive switching, scroll restore, and input priority intact). Never use blanket `* { transition: none !important; }`.
3. **Forced Colors, High Contrast & Reduced Transparency**:
   - Pre-place `border: 1px solid transparent` on shadow cards and `outline: 2px solid transparent; outline-offset: 2px` on shadow-styled focus rings for Windows `@media (forced-colors: active)`; preserve native text caret under `forced-colors`.
   - Provide explicit system colors (`ButtonText`, `Highlight`, `HighlightText`, `GrayText`) on custom controls and verify distinguishable states visually.
   - Under `@media (prefers-contrast: more)`, strip decorative sheen, rotating conic borders, running shimmers, and sibling opacity dimming, and switch frosted glass panels to opaque high-contrast surfaces alongside `@media (prefers-reduced-transparency: reduce)`.
   - Per WCAG 2.2.2, any auto-starting non-essential motion >5s (marquee) must have a working keyboard-accessible pause control.

## On-Demand References
- [24 component recipes](references/recipes.md) cover controls, forms, overlays, drawers, notifications, tabs, scroll effects, carousels, surfaces, and view transitions.
- [4 workbench patterns](references/workbench-patterns.md) cover the user motion toggle, a mirror-measured text caret, live task updates, and persistent views with a shared navigation indicator.
- [Compatibility matrix](references/compat-2026.md) records sub-feature support, fallbacks, and remaining verification boundaries.

## Capability Boundary
Do **not** force pure CSS when an interaction requires:
- 1:1 finger-tracked dragging with release-velocity momentum projection or rubber-banding;
- High-frequency mid-flight velocity-preserving gesture interruption (CSS `linear()` is time-based).
Use native Pointer Events with the Web Animations API or a lightweight spring solver where needed. Prefer a suitable library already present in the host project.
