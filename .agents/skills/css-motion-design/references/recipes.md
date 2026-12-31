# CSS motion recipes · 24 patterns · v3.1.0

Use the [motion tokens](../assets/motion-tokens.css) with the relevant examples below. Check the [compatibility matrix](compat-2026.md) against the target browsers. For text input, task updates, persistent pages, and the global motion toggle, see [workbench patterns](workbench-patterns.md).

Adapt the examples to the host application. Check keyboard and pointer input, reduced motion, high contrast, forced colors, and immediate state changes. Explicitly gate loops, scroll effects, fixed delays, and scripted transitions that do not use the duration tokens.

---

For charts, reuse these control and overlay patterns around the plot. Use the [chart rules](chart-patterns.md) and [chart integration examples](chart-recipes.md) for the data marks, reading values, and rendering pipeline.

## Part 1: Controls, Forms & Micro-Interactions (1–9)

## 1. Tactile Button Press & Zero-Shift Loading State
Single-cell CSS Grid locks button width when toggling `[aria-busy="true"]`. Press feedback triggers on `:active` (`scale(0.97)`), disabled while `:disabled` or busy. Host toggles `aria-busy` / `disabled`.
```css
.btn {
  display: inline-grid;
  place-items: center;
  padding: 0.625rem 1.125rem;
  border: 1px solid transparent;
  border-radius: 8px;
  transition:
    transform var(--dur-press) var(--ease-out-quint),
    background-color var(--dur-fast) ease,
    opacity var(--dur-fast) ease;
}
.btn > * {
  grid-area: 1 / 1;
}
.btn:active:not(:disabled, [aria-busy="true"]) {
  transform: scale(0.97);
}
.btn:focus-visible {
  outline: 2px solid currentColor;
  outline-offset: 2px;
}
.btn:disabled {
  opacity: 0.5;
  cursor: not-allowed;
}
.btn-label,
.btn-spinner {
  transition:
    transform var(--dur-fast) var(--ease-emphasized),
    opacity var(--dur-fast) ease-out;
}
.btn-spinner {
  opacity: 0;
  transform: scale(0.75);
  pointer-events: none;
}
.btn[aria-busy="true"] .btn-label {
  opacity: 0;
  transform: translateY(-4px);
}
.btn[aria-busy="true"] .btn-spinner {
  opacity: 1;
  transform: scale(1);
}
@media (prefers-reduced-motion: reduce) {
  .btn:active:not(:disabled, [aria-busy="true"]),
  .btn-spinner,
  .btn[aria-busy="true"] .btn-label,
  .btn[aria-busy="true"] .btn-spinner {
    transform: none;
  }
}
@media (forced-colors: active) {
  .btn:disabled {
    color: GrayText;
    border-color: GrayText;
    opacity: 1;
  }
}
```

## 2. Toggle Switch with Compositor-Safe Pill Stretch
Use `<input type="checkbox" role="switch">`. Uses `--dur-base` (`200ms`) for thumb glide and `--dur-fast` (`150ms`) for track color. Never animate thumb `width` on press—use `scaleX(1.22)` with state-aware `transform-origin`. Verify visually that on/off states stay distinct in Windows Forced Colors.
```css
.switch {
  --track-w: 44px;
  --track-h: 24px;
  --thumb: 18px;
  --pad: 3px;
  --travel: calc(var(--track-w) - var(--thumb) - var(--pad) * 2);

  appearance: none;
  display: inline-grid;
  align-items: center;
  inline-size: var(--track-w);
  block-size: var(--track-h);
  padding: var(--pad);
  border: 1px solid transparent;
  border-radius: 999px;
  background: light-dark(#cbd5e1, #334155);
  cursor: pointer;
  transition: background-color var(--dur-fast) ease;
}
.switch::before {
  content: "";
  inline-size: var(--thumb);
  block-size: var(--thumb);
  border-radius: 999px;
  background: #ffffff;
  transform-origin: left center;
  transform: translateX(0) scaleX(1);
  transition: transform var(--dur-base) var(--ease-emphasized);
}
.switch:checked {
  background: #2563eb;
}
.switch:checked::before {
  transform-origin: right center;
  transform: translateX(var(--travel)) scaleX(1);
}
.switch:active::before {
  transform: translateX(0) scaleX(1.22);
}
.switch:checked:active::before {
  transform: translateX(var(--travel)) scaleX(1.22);
}
.switch:focus-visible {
  outline: 2px solid currentColor;
  outline-offset: 2px;
}
@media (prefers-reduced-motion: reduce) {
  .switch::before {
    transition-duration: 0ms;
  }
  .switch:active::before {
    transform: translateX(0);
  }
  .switch:checked:active::before {
    transform: translateX(var(--travel));
  }
}
@media (forced-colors: active) {
  .switch {
    border: 2px solid ButtonText;
    background: Canvas;
  }
  .switch::before {
    background: CanvasText;
  }
  .switch:checked {
    background: Highlight;
    border-color: Highlight;
  }
  .switch:checked::before {
    background: HighlightText;
  }
}
```

## 3. Checkbox SVG `pathLength="1"` Draw-In
Set `pathLength="1"` on the SVG `<path>` to normalize dash length (`--dur-press` `120ms`, checkmark `--dur-fast` `150ms` with `20ms` delay). For `>=50` bulk-toggled table rows, swap `stroke-dashoffset` for compositor `opacity` + `scale(0.75 -> 1)`.
```css
.checkbox-box {
  display: inline-grid;
  place-items: center;
  inline-size: 20px;
  block-size: 20px;
  border: 2px solid light-dark(#64748b, #94a3b8);
  border-radius: 6px;
  transition:
    background-color var(--dur-press) ease-out,
    border-color var(--dur-press) ease-out,
    transform var(--dur-press) var(--ease-out-quint);
}
.checkbox:active .checkbox-box {
  transform: scale(0.95);
}
.checkbox:has(:focus-visible) .checkbox-box {
  outline: 2px solid currentColor;
  outline-offset: 2px;
}
.checkbox-check {
  fill: none;
  stroke: #ffffff;
  stroke-width: 2.5;
  stroke-linecap: round;
  stroke-linejoin: round;
  stroke-dasharray: 1;
  stroke-dashoffset: 1;
  transition: stroke-dashoffset var(--dur-fast) var(--ease-emphasized) 20ms;
}
.checkbox:has(:checked) .checkbox-box {
  background: #2563eb;
  border-color: #2563eb;
}
.checkbox:has(:checked) .checkbox-check {
  stroke-dashoffset: 0;
}
@media (prefers-reduced-motion: reduce) {
  .checkbox:active .checkbox-box {
    transform: none;
  }
  .checkbox-check {
    transition-duration: 0ms;
    transition-delay: 0ms;
  }
}
@media (forced-colors: active) {
  .checkbox-box {
    border-color: ButtonText;
    background: Canvas;
  }
  .checkbox:has(:checked) .checkbox-box {
    background: Highlight;
    border-color: Highlight;
  }
  .checkbox-check {
    stroke: HighlightText;
  }
}
```

## 4. Radio Spring Selection (`--dur-move` `260ms`, Crisp Uncheck)
Apply `--spring-tactile` at `--dur-move` (`260ms`, stays within the `<=300ms` micro-interaction ceiling) only when checking; unchecking exits fast without overshoot.
```css
.radio {
  appearance: none;
  display: inline-grid;
  place-items: center;
  inline-size: 20px;
  block-size: 20px;
  border: 2px solid light-dark(#64748b, #94a3b8);
  border-radius: 999px;
  cursor: pointer;
}
.radio::before {
  content: "";
  inline-size: 10px;
  block-size: 10px;
  border-radius: 999px;
  background: #2563eb;
  opacity: 0;
  transform: scale(0.4);
  transition:
    transform var(--dur-press) ease-out,
    opacity var(--dur-press) ease-out;
}
.radio:checked {
  border-color: #2563eb;
}
.radio:checked::before {
  opacity: 1;
  transform: scale(1);
  transition:
    transform var(--dur-move) var(--spring-tactile),
    opacity var(--dur-press) ease-out;
}
.radio:focus-visible {
  outline: 2px solid currentColor;
  outline-offset: 2px;
}
@media (prefers-reduced-motion: reduce) {
  .radio::before,
  .radio:checked::before {
    transform: none;
  }
}
@media (forced-colors: active) {
  .radio {
    border-color: ButtonText;
  }
  .radio:checked {
    border-color: Highlight;
  }
  .radio::before {
    background: Highlight;
  }
}
```

## 5. Modern `:has()` Floating Label & `field-sizing: content` Auto-Grow
Scope `:has()` strictly to direct `input`/`textarea` controls—never write `:has(:not(:placeholder-shown))` unscoped because `<label>` itself always matches `:not(:placeholder-shown)` and traps the label floated on empty inputs. Use static labels for controls without placeholders (e.g. `date`, `<select>`). Pair `field-sizing: content` with min/max bounds and zero height transitions.
```html
<div class="field">
  <label for="title">Title</label>
  <input id="title" type="text" placeholder=" ">
</div>
```
```css
.field {
  position: relative;
}
.field > label {
  position: absolute;
  inset-inline-start: 12px;
  inset-block-start: 50%;
  transform-origin: left top;
  transform: translateY(-50%) scale(1);
  color: light-dark(#64748b, #94a3b8);
  pointer-events: none;
  transition:
    transform var(--dur-fast) var(--ease-emphasized),
    color var(--dur-fast) ease-out;
}
.field:has(> :is(input, textarea):is(:focus, :not(:placeholder-shown))) > label {
  transform: translateY(-125%) scale(0.78);
  color: #2563eb;
}
textarea.auto-grow {
  field-sizing: content;
  min-block-size: 3lh;
  max-block-size: 12lh;
  inline-size: 100%;
  resize: none;
}
input.auto-width {
  field-sizing: content;
  min-inline-size: 8ch;
  max-inline-size: 32ch;
}
@media (prefers-reduced-motion: reduce) {
  .field > label {
    transition-duration: 0ms;
  }
}
```

## 6. `:user-invalid` Damped Validation Shake (First-Entry & Optional Replay)
Always use `:user-invalid` (never raw `:invalid`) and keep associated error text persistently readable. Because `:user-invalid` is a persistent state, a second submit on an already-invalid field will NOT replay CSS keyframes automatically. For optional per-attempt replay without `offsetWidth` reflow, toggle `data-shake="a"|"b"` between two identical keyframes from the host's single validation handler (never re-trigger form submission; clear `data-shake` on input/reset; skip for keyboard/instant/reduced-motion paths).
```css
@keyframes field-shake {
  0%, 100% { transform: translateX(0); }
  15%      { transform: translateX(-7px); }
  30%      { transform: translateX(6px); }
  45%      { transform: translateX(-4px); }
  60%      { transform: translateX(2px); }
  75%      { transform: translateX(-1px); }
}
@keyframes field-shake-again {
  0%, 100% { transform: translateX(0); }
  15%      { transform: translateX(-7px); }
  30%      { transform: translateX(6px); }
  45%      { transform: translateX(-4px); }
  60%      { transform: translateX(2px); }
  75%      { transform: translateX(-1px); }
}
.input:user-invalid {
  border-color: #dc2626;
}
@media (prefers-reduced-motion: no-preference) {
  /* Default: shakes on first entry into :user-invalid, or per attempt when host toggles data-shake="a"|"b" */
  .input:user-invalid {
    animation: field-shake var(--dur-shake) var(--ease-snap);
  }
  .input:user-invalid[data-shake="b"] {
    animation-name: field-shake-again;
  }
}
@media (prefers-reduced-motion: reduce) {
  .input:user-invalid {
    animation: none;
    background-color: light-dark(#fef2f2, #450a0a);
    outline: 2px solid #dc2626;
    outline-offset: -1px;
  }
}
```
```js
// Optional host wiring for repeat-attempt replay (native validation only; zero external libraries):
function signalInvalid(field, instant = false) {
  if (instant || !matchMedia("(prefers-reduced-motion: no-preference)").matches) {
    delete field.dataset.shake;
    return;
  }
  field.dataset.shake = field.dataset.shake === "a" ? "b" : "a";
}
```

## 7. Contextual Icon Swap (Zero-Blur Compositor Crossfade)
Stack icons in one CSS Grid cell (`grid-area: 1 / 1`). Transition `opacity` + `scale(0.65 -> 1)` (never `scale(0)`; avoid `filter: blur()` repaint overhead).
```css
.icon-swap {
  display: inline-grid;
  place-items: center;
}
.icon-swap > svg {
  grid-area: 1 / 1;
  transition:
    transform var(--dur-fast) var(--ease-emphasized),
    opacity var(--dur-fast) ease-out;
}
.icon-swap .icon-done,
.icon-swap[data-state="done"] .icon-idle {
  opacity: 0;
  transform: scale(0.65);
}
.icon-swap[data-state="done"] .icon-done {
  opacity: 1;
  transform: scale(1);
}
@media (prefers-reduced-motion: reduce) {
  .icon-swap .icon-done,
  .icon-swap[data-state="done"] .icon-idle,
  .icon-swap[data-state="done"] .icon-done {
    transform: none;
  }
}
```

## 8. Direction-Aware Underline (RTL-Safe + `0ms` Keyboard Focus)
Major engines reject `transform-origin: inline-start/inline-end`; flip physical `left`/`right` via `:dir(rtl)` instead. Hover animates over `--dur-base` (`200ms`); keyboard `:focus-visible` reveals immediately (`0ms`).
```css
.link-underline {
  --from: left;
  --to: right;
  position: relative;
  text-decoration: none;
}
.link-underline:dir(rtl) {
  --from: right;
  --to: left;
}
.link-underline::after {
  content: "";
  position: absolute;
  inset-inline: 0;
  inset-block-end: -2px;
  block-size: 2px;
  background: currentColor;
  transform: scaleX(0);
  transform-origin: var(--to);
  transition: transform var(--dur-base) var(--ease-emphasized);
}
@media (hover: hover) and (pointer: fine) {
  .link-underline:hover::after {
    transform: scaleX(1);
    transform-origin: var(--from);
  }
}
.link-underline:focus-visible::after {
  transform: scaleX(1);
  transform-origin: var(--from);
  transition-duration: 0ms;
}
@media (prefers-reduced-motion: reduce) {
  .link-underline::after {
    transition-duration: 0ms;
  }
}
```

## 9. Customizable Native `<select>` (`appearance: base-select`, 2026 Progressive Enhancement)
Declare `appearance: base-select` on both `select` and `::picker(select)`. Supported in Chrome 135+ and Safari 27+ (Firefox behind Nightly flag; non-supporting browsers fall back to OS `<select>`). Note that `overlay` exit retention remains Chromium-only.
```css
select.modern-select,
select.modern-select::picker(select) {
  appearance: base-select;
}
select.modern-select::picker-icon {
  transition: transform var(--dur-fast) var(--ease-emphasized);
}
select.modern-select:open::picker-icon {
  transform: rotate(180deg);
}
select.modern-select::picker(select) {
  margin-block-start: 4px;
  border: 1px solid light-dark(#e2e8f0, #334155);
  border-radius: 10px;
  background: light-dark(#ffffff, #0f172a);
  box-shadow: 0 12px 28px -8px rgb(0 0 0 / 0.16);
  transform-origin: top center;
  opacity: 0;
  transform: translateY(-4px) scale(0.95);
  transition:
    opacity var(--dur-base-exit) ease-out,
    transform var(--dur-base-exit) var(--ease-emphasized),
    display var(--dur-base-exit) allow-discrete,
    overlay var(--dur-base-exit) allow-discrete;
}
select.modern-select::picker(select):popover-open {
  opacity: 1;
  transform: translateY(0) scale(1);
  transition-duration: var(--dur-base);
}
@starting-style {
  select.modern-select::picker(select):popover-open {
    opacity: 0;
    transform: translateY(-4px) scale(0.95);
  }
}
@media (prefers-reduced-motion: reduce) {
  select.modern-select::picker-icon {
    transition-duration: 0ms;
  }
  select.modern-select::picker(select),
  select.modern-select::picker(select):popover-open {
    transform: none;
  }
  @starting-style {
    select.modern-select::picker(select):popover-open {
      transform: none;
    }
  }
}
```

---

## Part 2: Overlays, Drawers, Toasts & Expandable Containers (10–14)

## 10. Multi-Instance Anchor Popover with Edge-Safe Flip
Never share one `anchor-name` across multiple visible triggers (resolves to the last matching anchor in DOM order). Use implicit `popovertarget` + unique `id` (or `anchor-scope` per pair). Use `top span-all` + `flip-block, --tip-right, --tip-left` so wide panels never collide with the button; because final flipped side is unknown, fade `opacity` cleanly without a hardcoded directional slide/origin.
```html
<button type="button" popovertarget="hint-a">Info A</button>
<button type="button" popovertarget="hint-b">Info B</button>
<div id="hint-a" popover class="tip">Details for A</div>
<div id="hint-b" popover class="tip">Details for B</div>
```
```css
.tip[popover] {
  position: fixed;
  inset: auto;
  margin: 0;
  margin-block-end: 8px;
  position-area: top span-all;
  position-try-fallbacks: flip-block, --tip-right, --tip-left;
  max-inline-size: min(26rem, calc(100dvw - 2rem));
  box-sizing: border-box;
  overflow-wrap: anywhere;
  border: 1px solid transparent;
  opacity: 0;
  transition:
    opacity var(--dur-base-exit) ease-out,
    display var(--dur-base-exit) allow-discrete,
    overlay var(--dur-base-exit) allow-discrete;
}
@position-try --tip-right {
  position-area: right span-all;
  margin: 0 0 0 8px;
}
@position-try --tip-left {
  position-area: left span-all;
  margin: 0 8px 0 0;
}
.tip[popover]:popover-open {
  opacity: 1;
  transition-duration: var(--dur-base);
}
@starting-style {
  .tip[popover]:popover-open {
    opacity: 0;
  }
}
@media (prefers-reduced-motion: reduce) {
  .tip[popover] {
    transition-duration: var(--dur-base-exit);
  }
}
```

## 11. Top-Layer `<dialog>` Modal, Side Drawer & Bottom Sheet (`@starting-style`)
Place `@starting-style` AFTER `[open]`. Large modals and drawers MUST synchronize dialog and `::backdrop` on `--dur-panel` (`340ms`) / `--dur-panel-exit` (`260ms`) with fluid `--ease-smooth` (compact workbench dialogs may enter faster at `--dur-subpage` `220ms` with `--dur-fast` `150ms` backdrop). Both `.drawer-right` and `.drawer-bottom` enforce `box-sizing: border-box`, scrollable overflow, safe-area inset, and `overscroll-behavior: contain`; bottom sheet explicitly animates on the Y axis. Host calls `showModal()`/`close()` and never blocks closing on `transitionend`.
```css
.modal-dialog {
  border: 1px solid transparent;
  overscroll-behavior: contain;
  opacity: 0;
  transform: translateY(10px) scale(0.96);
  transition:
    opacity var(--dur-panel-exit) ease-out,
    transform var(--dur-panel-exit) var(--ease-smooth),
    overlay var(--dur-panel-exit) allow-discrete,
    display var(--dur-panel-exit) allow-discrete;
}
.modal-dialog:is(.drawer-right, .drawer-bottom) {
  box-sizing: border-box;
  max-inline-size: 100dvw;
  overflow: auto;
}
.modal-dialog.drawer-right {
  margin: 0 0 0 auto;
  inline-size: min(420px, 100dvw);
  block-size: 100dvh;
  max-block-size: 100dvh;
  transform: translateX(100%);
}
.modal-dialog.drawer-bottom {
  margin: auto 0 0;
  inline-size: 100%;
  max-block-size: 85dvh;
  padding-block-end: max(1rem, env(safe-area-inset-bottom));
  transform: translateY(100%);
}
.modal-dialog::backdrop {
  background: rgb(15 23 42 / 0.55);
  opacity: 0;
  transition:
    opacity var(--dur-panel-exit) ease-out,
    overlay var(--dur-panel-exit) allow-discrete,
    display var(--dur-panel-exit) allow-discrete;
}
.modal-dialog[open] {
  opacity: 1;
  transform: translate(0, 0) scale(1);
  transition-duration: var(--dur-panel);
}
.modal-dialog[open]::backdrop {
  opacity: 1;
  transition-duration: var(--dur-panel);
}
@starting-style {
  .modal-dialog[open] {
    opacity: 0;
    transform: translateY(10px) scale(0.96);
  }
  .modal-dialog.drawer-right[open] {
    opacity: 0;
    transform: translateX(100%);
  }
  .modal-dialog.drawer-bottom[open] {
    opacity: 0;
    transform: translateY(100%);
  }
  .modal-dialog[open]::backdrop {
    opacity: 0;
  }
}
@media (prefers-reduced-motion: reduce) {
  .modal-dialog,
  .modal-dialog.drawer-right,
  .modal-dialog.drawer-bottom,
  .modal-dialog[open],
  .modal-dialog.drawer-right[open],
  .modal-dialog.drawer-bottom[open] {
    transform: none;
  }
  @starting-style {
    .modal-dialog[open],
    .modal-dialog.drawer-right[open],
    .modal-dialog.drawer-bottom[open] {
      transform: none;
    }
  }
}
```

## 12. Single Top-Layer Toast Container & Optional Compact Stack
NEVER put `popover="manual"` on individual `.toast` items inside a grid (top-layer children detach from the parent grid and collapse onto the viewport corner). Put `popover="manual"` on the SINGLE `.toast-stack` container and render ordinary `.toast` children inside it; remove dismissed toasts from the container (keep live `role="status"` announcements outside). Default expanded for touch/keyboard/reduced-motion; add `data-compact` ONLY for <=3 glanceable non-actionable notices (never hide actionable errors or undo buttons).
```html
<section id="notices" class="toast-stack" popover="manual" aria-label="Notifications">
  <div class="toast">Draft saved</div>
  <div class="toast">Preview ready</div>
</section>
```
```css
.toast-stack[popover] {
  position: fixed;
  inset: auto;
  inset-block-end: 24px;
  inset-inline-end: 24px;
  margin: 0;
  padding: 0;
  border: 0;
  background: transparent;
  inline-size: min(22rem, calc(100dvw - 48px));
  max-block-size: calc(100dvh - 48px);
  overflow: auto;
  overscroll-behavior: contain;
  --travel: 0px;
}
.toast-stack:popover-open {
  display: grid;
  gap: 10px;
}
.toast-stack > .toast {
  padding: 0.75rem;
  overflow-wrap: anywhere;
  background: Canvas;
  color: CanvasText;
  border: 1px solid currentColor;
  border-radius: 0.625rem;
  transition: opacity var(--dur-fast) ease;
}
@media (prefers-reduced-motion: no-preference) {
  .toast-stack {
    --travel: 16px;
  }
  .toast-stack > .toast {
    transition:
      transform var(--dur-move) var(--ease-smooth),
      opacity var(--dur-fast) ease;
  }
}
@starting-style {
  .toast-stack:popover-open > .toast {
    opacity: 0;
    transform: translateY(var(--travel));
  }
}
@media (hover: hover) and (pointer: fine) and (prefers-reduced-motion: no-preference) {
  .toast-stack[data-compact] {
    padding-block-start: 20px;
  }
  .toast-stack[data-compact]:popover-open:not(:hover, :focus-within) > .toast {
    grid-area: 1 / 1;
    --depth: min(2, sibling-count() - sibling-index());
    transform:
      translateY(calc(-10px * var(--depth)))
      scale(calc(1 - 0.04 * var(--depth)));
  }
}
@media (prefers-reduced-motion: reduce) {
  .toast-stack > .toast {
    transform: none;
  }
  @starting-style {
    .toast-stack:popover-open > .toast {
      transform: none;
    }
  }
}
```

## 13. Zero-JS `<details>` Accordion (`::details-content` + `interpolate-size` & Universal `0fr -> 1fr`)
Never use legacy `max-height: 1000px`. Option A uses `<details>` + `::details-content` + scoped `interpolate-size: allow-keywords` (smooth in Chromium 129+; Safari still preview; Firefox/Safari degrade cleanly to readable instant toggle). Option B uses `grid-template-rows: 0fr -> 1fr` (host toggles `data-open` + `aria-expanded`; collapsed links stay unfocusable via `visibility: hidden` / `inert`).
```css
/* Option A: 2026 Native <details name="faq"> Accordion */
.faq-accordion details {
  interpolate-size: allow-keywords;
}
.faq-accordion details::details-content {
  block-size: 0;
  overflow: clip;
  opacity: 0;
  transition:
    block-size var(--dur-move) var(--ease-out-quint),
    opacity var(--dur-base) ease-out,
    content-visibility var(--dur-move) allow-discrete;
}
.faq-accordion details[open]::details-content {
  block-size: auto;
  opacity: 1;
}

/* Option B: Universal 3-Engine Smooth Accordion */
.accordion-panel {
  display: grid;
  grid-template-rows: 0fr;
  transition: grid-template-rows var(--dur-move) var(--ease-out-quint);
}
.accordion-panel[data-open="true"] {
  grid-template-rows: 1fr;
}
.accordion-inner {
  min-height: 0;
  overflow: clip;
  visibility: hidden;
  transition: visibility var(--dur-move);
}
.accordion-panel[data-open="true"] .accordion-inner {
  visibility: visible;
}
@media (prefers-reduced-motion: reduce) {
  .faq-accordion details::details-content,
  .accordion-panel,
  .accordion-inner {
    transition-duration: 0ms;
  }
}
```

## 14. Sliding Tab Indicator (Single-Candidate Anchor + `0ms` Keyboard Focus)
Option A uses `anchor-scope: --active-tab` to isolate a single active candidate. Keyboard focus takes priority over pointer preview, then the selected item. Avoid transitions on `position-area`. Option B uses equal-width radio controls. Verify arrow-key navigation in the target engine. Where `:focus-visible` misses a keyboard move, use `:focus` or an explicit host input-mode flag for the instant path and focus outline.
```css
/* Option A: 2026 Variable-Width Anchor Tab Indicator */
.anchor-tabs {
  position: relative;
  display: flex;
  gap: 0.5rem;
  anchor-scope: --active-tab;
  --selected: --active-tab;
  --hovered: none;
}
.anchor-tabs > .anchor-tab[aria-selected="true"] {
  anchor-name: var(--selected);
}
@media (hover: hover) and (pointer: fine) {
  .anchor-tabs:has(> .anchor-tab:hover) {
    --selected: none;
    --hovered: --active-tab;
  }
  .anchor-tabs > .anchor-tab:hover {
    anchor-name: var(--hovered);
  }
}
.anchor-tabs:has(> .anchor-tab:focus-visible) {
  --selected: none;
  --hovered: none;
}
.anchor-tabs > .anchor-tab:focus-visible {
  anchor-name: --active-tab;
  outline: 2px solid currentColor;
  outline-offset: 2px;
}
.anchor-tabs > .anchor-indicator {
  position: absolute;
  position-anchor: --active-tab;
  inset-block-end: anchor(bottom);
  inset-inline-start: anchor(start);
  inline-size: anchor-size(inline);
  block-size: 2px;
  background: currentColor;
  pointer-events: none;
  transition:
    inset-inline-start var(--dur-move) var(--ease-emphasized),
    inline-size var(--dur-move) var(--ease-emphasized);
}
.anchor-tabs:has(> .anchor-tab:focus-visible) > .anchor-indicator {
  transition-duration: 0ms;
}

/* Option B: Equal-Width GPU Transform Radio Tabs */
.tab-radio {
  position: absolute;
  inline-size: 1px;
  block-size: 1px;
  overflow: hidden;
  clip-path: inset(50%);
}
.tab-bar {
  position: relative;
  display: grid;
  grid-template-columns: repeat(3, 1fr);
}
.tab-slider {
  position: absolute;
  inset: 4px auto 4px 4px;
  inline-size: calc((100% - 8px) / 3);
  transition: transform var(--dur-move) var(--ease-emphasized);
}
#tab-1:checked ~ .tab-bar .tab-slider { transform: translateX(0%); }
#tab-2:checked ~ .tab-bar .tab-slider { transform: translateX(100%); }
#tab-3:checked ~ .tab-bar .tab-slider { transform: translateX(200%); }
.tab-radio:focus-visible ~ .tab-bar .tab-slider {
  transition-duration: 0ms;
}
#tab-1:focus-visible ~ .tab-bar label[for="tab-1"],
#tab-2:focus-visible ~ .tab-bar label[for="tab-2"],
#tab-3:focus-visible ~ .tab-bar label[for="tab-3"] {
  outline: 2px solid currentColor;
  outline-offset: 2px;
}
@media (prefers-reduced-motion: reduce) {
  .anchor-indicator,
  .tab-slider {
    transition-duration: 0ms;
  }
}
```

---

## Part 3: Scroll-Driven, Scroll-State & Native Carousel Primitives (15–18)

## 15. Top Reading Progress Bar (`scroll(root block)` + `scaleX`)
Baseline 2026 (Chrome 115+, Safari 26+, Firefox 159+). Never animate `width`; declare `animation-timeline` AFTER `animation`.
```css
.reading-progress {
  position: fixed;
  inset-block-start: 0;
  inset-inline: 0;
  block-size: 3px;
  background: var(--accent, #2563eb);
  transform-origin: 0 50%;
  transform: scaleX(0);
  pointer-events: none;
}
@media (prefers-reduced-motion: no-preference) {
  .reading-progress {
    animation: progress-grow linear both;
    animation-timeline: scroll(root block);
  }
}
@keyframes progress-grow {
  to { transform: scaleX(1); }
}
```

## 16. Page-Scrolled Shadow, True Sticky `stuck` Elevation & Overflow Fade
Route A fades a pre-baked shadow over the first `32px` of root scroll (Baseline 2026). Route B1 uses Chromium 133+ `@container scroll-state(stuck: top)` when elevation must trigger ONLY when the heading actually pins (e.g. content sits above it or inside an inner scroll panel)—mutate ONLY a descendant shadow layer, never container size, and keep a solid fallback border. Route B2 fades horizontal scrollable edges.
```html
<header class="pinned-heading">
  <span class="heading-shadow" aria-hidden="true"></span>
  Order List
</header>
```
```css
/* Route A: Baseline 2026 "Page Has Scrolled 32px" Shadow */
.site-header {
  position: sticky;
  inset-block-start: 0;
  isolation: isolate;
}
.site-header::after {
  content: "";
  position: absolute;
  inset: 0;
  box-shadow: 0 8px 24px rgb(15 23 42 / 0.14);
  opacity: 0;
  pointer-events: none;
  z-index: -1;
}
@media (prefers-reduced-motion: no-preference) {
  .site-header::after {
    animation: header-shadow linear both;
    animation-timeline: scroll(root block);
    animation-range: 0px 32px;
  }
}
@keyframes header-shadow {
  to { opacity: 1; }
}

/* Route B1: True Sticky State (Chromium 133+ Progressive Enhancement) */
.pinned-heading {
  position: sticky;
  inset-block-start: 0;
  background: Canvas;
  border-block-end: 1px solid currentColor;
}
.heading-shadow {
  position: absolute;
  inset: 0;
  pointer-events: none;
  opacity: 0;
  box-shadow: 0 6px 14px rgb(0 0 0 / 0.14);
}
@supports (container-type: scroll-state) {
  .pinned-heading {
    container: heading / scroll-state;
  }
  @container heading scroll-state(stuck: top) {
    .heading-shadow {
      opacity: 1;
    }
  }
  /* Route B2: Horizontal Overflow Edge Fade */
  .scroll-tray {
    overflow-x: auto;
    container-type: scroll-state;
  }
  @container scroll-state(scrollable: right) {
    .scroll-tray-inner {
      mask-image: linear-gradient(to right, #000 88%, transparent);
    }
  }
}
@media (prefers-reduced-motion: no-preference) {
  .heading-shadow {
    transition: opacity var(--dur-fast) ease;
  }
}
```

## 17. Scroll-Driven Reveal (`view()`) & Cross-Document MPA `@view-transition`
Both reached Baseline 2026. Clip non-scrolling ancestors with `overflow: clip`, keep base `opacity: 1`, and declare `animation-timeline` / `animation-range` AFTER `animation`. For cross-document MPA paired morphs, both same-origin pages must declare `@view-transition { navigation: auto; }` and use matching explicit unique `view-transition-name` values (never `match-element`, which is same-document only) without cross-origin redirects.
```css
.reveal-section {
  overflow-x: clip;
}
.reveal-card {
  opacity: 1;
}
@media (prefers-reduced-motion: no-preference) {
  .reveal-card {
    animation: card-rise linear both;
    animation-timeline: view();
    animation-range: entry 0% cover 30%;
  }
  @view-transition {
    navigation: auto;
  }
}
@keyframes card-rise {
  from { opacity: 0; transform: translateY(24px) scale(0.96); }
  to   { opacity: 1; transform: translateY(0) scale(1); }
}
```

## 18. CSS Overflow 5 Carousel (`::scroll-button()` Positioned + `::scroll-marker`)
Wrap each carousel in `.carousel-frame` with `anchor-scope: --carousel` and explicitly anchor `inline-start` / `inline-end` buttons to opposite edges so they never stack on one coordinate. Non-supporting engines retain a clean horizontal `scroll-snap-type` rail (add ordinary buttons if explicit click controls are mandatory cross-browser).
```html
<div class="carousel-frame">
  <div class="carousel" tabindex="0" aria-label="Featured gallery">
    <div class="slide">Slide 1</div>
    <div class="slide">Slide 2</div>
  </div>
</div>
```
```css
.carousel-frame {
  position: relative;
  anchor-scope: --carousel;
}
.carousel {
  display: grid;
  grid-auto-flow: column;
  grid-auto-columns: 100%;
  overflow-x: auto;
  overscroll-behavior-x: contain;
  scroll-snap-type: x mandatory;
  scroll-behavior: smooth;
  scroll-marker-group: after;
  anchor-name: --carousel;
}
.carousel > .slide {
  scroll-snap-align: center;
}
.carousel::scroll-button(inline-start) {
  position: fixed;
  position-anchor: --carousel;
  inset: auto;
  inset-inline-start: calc(anchor(start) + 8px);
  inset-block-start: anchor(center);
  transform: translateY(-50%);
  content: "<" / "Previous slide";
}
.carousel::scroll-button(inline-end) {
  position: fixed;
  position-anchor: --carousel;
  inset: auto;
  inset-inline-end: calc(anchor(end) + 8px);
  inset-block-start: anchor(center);
  transform: translateY(-50%);
  content: ">" / "Next slide";
}
.carousel::scroll-marker-group {
  display: flex;
  justify-content: center;
  gap: 0.5rem;
}
.carousel > .slide::scroll-marker {
  content: "";
  inline-size: 0.625rem;
  block-size: 0.625rem;
  border-radius: 999px;
  background: rgb(0 0 0 / 0.25);
}
.carousel > .slide::scroll-marker:target-current {
  background: currentColor;
}
.carousel::scroll-button(*):focus-visible,
.carousel > .slide::scroll-marker:focus-visible {
  outline: 2px solid Highlight;
  outline-offset: 2px;
}
@media (prefers-reduced-motion: reduce) {
  .carousel {
    scroll-behavior: auto;
  }
}
```

---

## Part 4: Loading Feedback, Surfaces & Optical Polish (19–22)

## 19. Indeterminate progress, spinner, and skeleton shimmer
The default effects animate `transform`. Check actual paint costs on the target device. Under reduced motion, the example uses a low-frequency opacity pulse (`2s`) and slower spinner (`2.5s`). For instant mode, use a readable static status and stop the animations.
```css
.progress-track {
  position: relative;
  inline-size: 100%;
  block-size: 4px;
  border-radius: 999px;
  background: light-dark(#e2e8f0, #1e293b);
  overflow: clip;
}
.progress-bar {
  block-size: 100%;
  inline-size: 100%;
  background: #2563eb;
  transform-origin: left center;
  animation: indeterminate-slide 1.7s var(--ease-snap) infinite;
}
@keyframes indeterminate-slide {
  0%   { transform: translateX(-100%) scaleX(0.2); }
  50%  { transform: translateX(25%) scaleX(0.55); }
  100% { transform: translateX(100%) scaleX(0.2); }
}

.spinner {
  display: inline-block;
  inline-size: 16px;
  block-size: 16px;
  border: 2px solid color-mix(in oklab, currentColor 25%, transparent);
  border-block-start-color: currentColor;
  border-radius: 999px;
  animation: spin-gpu 800ms linear infinite;
}
@keyframes spin-gpu {
  to { transform: rotate(1turn); }
}

.skeleton {
  position: relative;
  overflow: clip;
  background: light-dark(#e5e7eb, #1f2937);
}
.skeleton::after {
  content: "";
  position: absolute;
  inset: 0;
  background: linear-gradient(90deg, transparent 20%, rgb(255 255 255 / 0.55) 50%, transparent 80%);
  transform: translateX(-100%);
  animation: shimmer-gpu 1.5s ease-in-out infinite;
}
@keyframes shimmer-gpu {
  to { transform: translateX(100%); }
}
@media (prefers-reduced-motion: reduce) {
  .progress-bar {
    transform: none;
    animation: gentle-pulse 2s ease-in-out infinite;
  }
  .spinner {
    animation-duration: 2.5s;
  }
  .skeleton::after {
    animation: none;
    display: none;
  }
}
@keyframes gentle-pulse {
  0%, 100% { opacity: 0.35; }
  50%      { opacity: 1; }
}
```

## 20. Unclipped Baked Shadow Card, `:has()` Spotlight & Fine-Pointer Sheen Sweep
Never put `overflow: clip` on `.card-inner` (it clips the outer `::after` box-shadow); clip inside `.card-content` instead. Keep keyboard `:focus-within` / `:focus-visible` instant (`0ms`, crisp outline + shadow, no lift/sheen). Disable sibling dimming and sheen sweeps under `prefers-contrast: more`.
```html
<div class="card-grid">
  <div class="card-wrap">
    <div class="card-inner">
      <div class="card-content">Card body</div>
    </div>
  </div>
</div>
```
```css
.card-wrap {
  position: relative;
}
.card-inner {
  position: relative;
  isolation: isolate;
  border-radius: 14px;
  border: 1px solid transparent;
  box-shadow: 0 2px 6px rgb(0 0 0 / 0.06);
  transition:
    transform var(--dur-base) var(--ease-out-quint),
    opacity var(--dur-base) ease;
}
.card-content {
  border-radius: inherit;
  overflow: clip;
}
.card-inner::after {
  content: "";
  position: absolute;
  inset: 0;
  border-radius: inherit;
  box-shadow: 0 18px 36px rgb(15 23 42 / 0.16);
  opacity: 0;
  pointer-events: none;
  z-index: -1;
  transition: opacity var(--dur-base) var(--ease-out-quint);
}
@media (hover: hover) and (pointer: fine) {
  .card-grid:has(> .card-wrap:hover) > .card-wrap:not(:hover) > .card-inner {
    opacity: 0.45;
    transform: scale(0.98);
  }
  .card-wrap:hover > .card-inner {
    transform: translateY(-6px);
  }
  .card-wrap:hover > .card-inner::after {
    opacity: 1;
  }
}
.card-wrap:focus-within > .card-inner {
  outline: 2px solid currentColor;
  outline-offset: 2px;
}
.card-wrap:focus-within > .card-inner::after {
  opacity: 1;
  transition-duration: 0ms;
}

.cta-sheen {
  position: relative;
  overflow: clip;
  isolation: isolate;
}
.cta-sheen::after {
  content: "";
  position: absolute;
  inset-block: 0;
  inline-size: 40%;
  background: linear-gradient(90deg, transparent, oklch(1 0 0 / 0.35), transparent);
  transform: translateX(-160%) skewX(-20deg);
  pointer-events: none;
}
@media (hover: hover) and (pointer: fine) {
  .cta-sheen:hover::after {
    transform: translateX(360%) skewX(-20deg);
    transition: transform var(--dur-sheen) var(--ease-out-quint);
  }
}
@media (prefers-reduced-motion: reduce) {
  .card-grid:has(> .card-wrap:hover) > .card-wrap:not(:hover) > .card-inner,
  .card-wrap:hover > .card-inner {
    transform: none;
  }
  .cta-sheen::after {
    display: none;
  }
}
@media (prefers-contrast: more) {
  .card-grid:has(> .card-wrap:hover) > .card-wrap:not(:hover) > .card-inner {
    opacity: 1;
  }
  .cta-sheen::after {
    display: none;
  }
}
```

## 21. Tiered Gradient Borders (Static First, One-Shot Conic) & `corner-shape`
Start with static borders: `.edge-solid` (double background) for opaque cards, `.edge-clear` (`mask-composite: exclude`) for transparent surfaces. Reserve `.glow-card` rotating conic gradient ONLY for rare attention highlights, running ONCE (`1`, complying with WCAG 2.2.2) instead of looping forever. Non-zero `border-radius` is required before enabling `corner-shape: squircle` / `superellipse(K)`. High contrast and forced colors fall back to crisp solid borders.
```html
<div class="glow-card">
  <div class="glow-card-body">Hero card content</div>
</div>
```
```css
/* Tier 1 & 2: Static Gradient Borders (Preferred Default) */
.edge-solid,
.edge-clear {
  position: relative;
  border: 2px solid currentColor;
  border-radius: 16px;
}
.edge-solid {
  --fill: light-dark(#ffffff, #111827);
  border-color: transparent;
  background-image:
    linear-gradient(var(--fill), var(--fill)),
    linear-gradient(120deg, #2563eb, #0d9488);
  background-origin: border-box;
  background-clip: padding-box, border-box;
}
@supports (mask-composite: exclude) {
  .edge-clear {
    border-color: transparent;
  }
  .edge-clear::before {
    content: "";
    position: absolute;
    inset: -2px;
    border-radius: inherit;
    padding: 2px;
    pointer-events: none;
    background: linear-gradient(120deg, #2563eb, #0d9488);
    mask: linear-gradient(#000 0 0) content-box, linear-gradient(#000 0 0);
    mask-composite: exclude;
  }
}

/* Tier 3: One-Shot GPU Rotating Conic Highlight (Portrait H > 2.1*W: use height: 150%; width: auto;) */
.glow-card {
  position: relative;
  padding: 2px;
  border-radius: 16px;
  overflow: clip;
  isolation: isolate;
}
.glow-card-body {
  position: relative;
  border-radius: 14px;
  background: light-dark(#ffffff, #0f172a);
}
@supports (corner-shape: superellipse(2)) {
  .glow-card,
  .glow-card-body {
    corner-shape: squircle; /* Equivalent to superellipse(2); requires non-zero border-radius */
  }
}
.glow-card::before {
  content: "";
  position: absolute;
  width: 240%;
  aspect-ratio: 1;
  top: 50%;
  left: 50%;
  background: conic-gradient(from 0deg, transparent 0%, #38bdf8 20%, #2563eb 35%, transparent 55%);
  transform: translate(-50%, -50%) rotate(0deg);
  animation: spin-border 4s linear 1;
  z-index: -1;
}
@keyframes spin-border {
  to { transform: translate(-50%, -50%) rotate(1turn); }
}
@media (prefers-reduced-motion: reduce) {
  .glow-card::before {
    animation: none;
    background: linear-gradient(135deg, #38bdf8, #2563eb);
  }
}
@media (prefers-contrast: more), (forced-colors: active) {
  .edge-solid,
  .edge-clear {
    background-image: none;
    border-color: CanvasText;
  }
  .edge-solid {
    background-color: Canvas;
  }
  .edge-clear::before,
  .glow-card::before {
    display: none;
  }
  .glow-card {
    padding: 0;
    border: 2px solid ButtonBorder;
  }
}
```

## 22. Frosted Glass Surface (W3C Backdrop Root Guard & Reduced Transparency)
Keep blur static and `<=12px`. Per W3C Filter Effects Level 2, Backdrop Roots are created by the root element, `opacity < 1`, `filter != none`, `backdrop-filter != none`, `mask`/`clip-path != none`, `mix-blend-mode != normal`, and `will-change` hinting those properties (standalone `transform` and `isolation: isolate` are NOT Backdrop Roots). Verify blur sampling at animation start, mid-flight, and end.
```css
.glass-panel {
  background-color: light-dark(oklch(1 0 0 / 0.65), oklch(0.2 0 0 / 0.65));
  backdrop-filter: blur(12px) saturate(150%);
  border: 1px solid light-dark(oklch(0 0 0 / 0.1), oklch(1 0 0 / 0.14));
}
@media (prefers-reduced-transparency: reduce), (prefers-contrast: more) {
  .glass-panel {
    backdrop-filter: none;
    background-color: light-dark(#ffffff, #141416);
    color: light-dark(#111111, #f5f5f7);
    border-color: light-dark(#475569, #cbd5e1);
  }
}
@media (forced-colors: active) {
  .glass-panel {
    backdrop-filter: none;
    background-color: Canvas;
    color: CanvasText;
    border-color: CanvasText;
  }
}
```

---

## Part 5: Lists, Typography, View Transitions 2.0 & System Accessibility (23–24)

## 23. `sibling-index()` Stagger, `tabular-nums`, `overflow: clip` Text Reveal & Wired Pause Marquee
`min(sibling-index() - 1, var(--stagger-cap))` caps delay steps at `240ms` (item 1 = `0ms`, item 7+ = `240ms`); it does NOT limit how many items animate—slice visible items in long lists separately. The marquee uses a working keyboard-focusable checkbox pause control (WCAG 2.2.2; alternatively wire a button toggling `aria-pressed` + `data-paused`), keeps the duplicate decorative copy `aria-hidden="true"` with zero focusable descendants, and wraps cleanly as static text under reduced motion.
```html
<label class="pause-ticker">
  <input type="checkbox" aria-controls="ticker"> Pause scrolling
</label>
<div class="marquee" id="ticker">
  <div class="marquee-track">
    <span class="marquee-item">Item A · Item B · Item C</span>
    <span class="marquee-item" aria-hidden="true">Item A · Item B · Item C</span>
  </div>
</div>
```
```css
.metric-value {
  font-variant-numeric: tabular-nums;
}

.stagger-item {
  opacity: 1;
  transform: translateY(0);
  transition:
    opacity var(--dur-base) ease-out,
    transform var(--dur-move) var(--ease-out-quint);
  transition-delay: calc(min(sibling-index() - 1, var(--stagger-cap)) * var(--stagger-step));
}
@starting-style {
  .stagger-item {
    opacity: 0;
    transform: translateY(10px);
  }
}

.text-reveal-mask {
  overflow: clip;
  overflow-clip-margin: 0.15em;
}
.text-reveal-inner {
  display: inline-block;
  transform: translateY(0);
  transition: transform var(--dur-move) var(--ease-out-quint);
}
@starting-style {
  .text-reveal-inner {
    transform: translateY(100%);
  }
}

.marquee {
  overflow: clip;
  mask-image: linear-gradient(90deg, transparent, #000 10%, #000 90%, transparent);
}
.marquee-track {
  display: flex;
  width: max-content;
  animation: marquee-loop 14s linear infinite;
}
@media (hover: hover) and (pointer: fine) {
  .marquee:hover .marquee-track {
    animation-play-state: paused;
  }
}
.marquee:focus-within .marquee-track,
.marquee[data-paused="true"] .marquee-track,
.pause-ticker:has(> input:checked) + .marquee .marquee-track {
  animation-play-state: paused;
}
.marquee-item {
  flex-shrink: 0;
  padding-right: 1.5rem;
}
@keyframes marquee-loop {
  from { transform: translateX(0); }
  to   { transform: translateX(-50%); }
}
@media (prefers-reduced-motion: reduce) {
  .stagger-item,
  .text-reveal-inner {
    transform: none;
    transition-delay: 0ms;
  }
  @starting-style {
    .stagger-item,
    .text-reveal-inner {
      transform: none;
    }
  }
  .pause-ticker,
  .marquee-item[aria-hidden="true"] {
    display: none;
  }
  .marquee {
    mask-image: none;
  }
  .marquee-track {
    animation: none;
    width: auto;
    flex-wrap: wrap;
  }
  .marquee-item {
    min-inline-size: 0;
    max-inline-size: 100%;
    overflow-wrap: anywhere;
  }
}
```

## 24. Typed View Transitions 2.0 (Scoped / Document / Instant), Theme Reveal & `forced-colors`
Isolate `reorder` and `theme` via `:active-view-transition-type(...)` so theme circular reveals NEVER hijack card reorders. Apply `data-vt-list` only during an active reorder and clear on `finished` (prevents stale card naming during an immediate theme toggle). Measure circular `clip-path` paint cost on target mobile devices. Keep transparent outlines on shadow-styled focus rings for Windows Forced Colors.
```css
:root {
  --surface: light-dark(#ffffff, #111214);
  --ink: light-dark(#141518, #f2f4f8);
  --surface-elevated: color-mix(in oklab, var(--surface) 92%, var(--ink) 8%);
}

.vt-card {
  border: 1px solid transparent;
}
@media (prefers-reduced-motion: no-preference) {
  [data-vt-list] .vt-card {
    view-transition-name: match-element;
    view-transition-class: card-morph;
  }
  :active-view-transition-type(reorder)::view-transition-group(.card-morph) {
    animation-duration: var(--dur-panel);
    animation-timing-function: var(--ease-out-quint);
  }
  :root:active-view-transition-type(theme)::view-transition-old(root),
  :root:active-view-transition-type(theme)::view-transition-new(root) {
    animation: none;
    mix-blend-mode: normal;
  }
  :root:active-view-transition-type(theme)::view-transition-new(root) {
    z-index: 1;
    animation: theme-reveal var(--dur-panel) var(--ease-out-quint);
  }
}
@keyframes theme-reveal {
  from { clip-path: circle(0% at var(--toggle-x, 100%) var(--toggle-y, 0%)); }
  to   { clip-path: circle(150% at var(--toggle-x, 100%) var(--toggle-y, 0%)); }
}

.focus-ring:focus-visible {
  box-shadow: 0 0 0 3px oklch(0.6 0.2 250 / 0.45);
  outline: 2px solid transparent;
  outline-offset: 2px;
}
@media (forced-colors: active) {
  .focus-ring:focus-visible {
    outline: 3px solid Highlight;
  }
}
```
```js
// Minimal native View Transition entry (supports Scoped Chrome 147+, Document Baseline, and instant path; zero libraries):
const listRuns = new WeakMap();
function updateView(update, { scope, type = "reorder", instant = false } = {}) {
  const host = type !== "theme" && typeof scope?.startViewTransition === "function"
    ? scope : document;
  if (instant || !matchMedia("(prefers-reduced-motion: no-preference)").matches ||
      typeof host.startViewTransition !== "function" ||
      !CSS.supports("selector(:active-view-transition-type(theme))")) {
    update();
    return null;
  }
  if (type !== "reorder" || !scope) {
    return host.startViewTransition({ types: [type], update });
  }
  const token = {};
  listRuns.set(scope, token);
  scope.setAttribute("data-vt-list", "");
  const clear = () => {
    if (listRuns.get(scope) !== token) return;
    scope.removeAttribute("data-vt-list");
    listRuns.delete(scope);
  };
  try {
    const run = host.startViewTransition({ types: [type], update });
    run.finished.then(clear, clear);
    return run;
  } catch (error) {
    clear();
    throw error;
  }
}
```
