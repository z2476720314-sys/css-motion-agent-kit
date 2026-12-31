# CSS Motion Agent Kit · v3.1.0

Use this guide for UI motion, chart design, data visualization, and review. Follow the host project's requirements, browser targets, and existing design system. Resolve links from this file even when the kit is nested inside another project.

## Choose a task

| Task | Read first | Deliver |
| --- | --- | --- |
| Add or refine an interaction | [Design guide](.agents/skills/css-motion-design/SKILL.md) | A focused implementation with input, fallback, and verification notes |
| Design or update a chart, sparkline, or linked dashboard | [Design guide](.agents/skills/css-motion-design/SKILL.md) and [chart rules](.agents/skills/css-motion-design/references/chart-patterns.md) · [中文](.agents/skills/css-motion-design/references/chart-patterns.zh-CN.md) | Metric definition, encoding, renderer choice, motion policy, and evidence from the target context |
| Review a change or diagnose jank | [Audit guide](.agents/skills/css-motion-audit/SKILL.md) | Apply the 12 UI checks as relevant. Add C1–C6 for charts. Provide file and line references, a verdict, and outstanding checks |

Read the relevant sections of these resources as needed.

- [Motion tokens](.agents/skills/css-motion-design/assets/motion-tokens.css) define durations, easing curves, springs, and preference overrides. Check existing names and theme settings before importing.
- [Component recipes](.agents/skills/css-motion-design/references/recipes.md) cover controls, overlays, scrolling, visual surfaces, and view transitions.
- [Workbench patterns](.agents/skills/css-motion-design/references/workbench-patterns.md) cover text input, task updates, persistent views, and the motion preference.
- [Compatibility matrix](.agents/skills/css-motion-design/references/compat-2026.md) separates syntax support from observable behavior and documents fallback paths.

For chart tasks only, consult the [scoped tokens](.agents/skills/css-motion-design/assets/chart-tokens.css) and [integration examples](.agents/skills/css-motion-design/references/chart-recipes.md) when implementing the design. Read one language of the chart rules. No chart dependency is required to use the rest of the kit.

## Shared rules

1. **Choose motion by input and frequency.** Update keyboard focus, shortcuts, command palettes, live search results, and frequently repeated actions immediately. The kit uses 100 interactions per day as its default high-frequency threshold. Remove both duration and delay. Gate hover effects with `@media (hover: hover) and (pointer: fine)`.
2. **Use native CSS for ordinary controls.** Let the host handle state, focus, and starting same-document view transitions. Reuse existing animation infrastructure where necessary. Reserve additional physics code for direct manipulation with momentum or velocity-preserving interruption.
3. **Keep layout stable.** Prefer `transform` and `opacity`. List properties explicitly. Avoid `transition: all`, global theme color transitions, interactive `ease-in`, entrances from `scale(0)`, forced reflow for replay, and permanent `will-change`. Measure exceptions.
4. **Keep interactions independent.** Give each anchored control a unique target or an isolated scope. Keep toast items inside one top-layer container. Scope theme and reorder transitions separately. Check the intended backdrop when using glass surfaces.
5. **Keep the interface usable without motion.** Respect both `prefers-reduced-motion` and `html[data-motion="off"]`. Check high contrast, forced colors, and reduced transparency. Saving, closing, focus restoration, and cleanup must work even when animation events never fire.
6. **Keep data faithful.** Use one snapshot for the figure, labels, totals, accessible values, and export. The chart engine may draw and update marks. Keep CSS in charge of surrounding controls. Never overshoot numeric values, infer missing samples, or recompute totals from a downsampled plot.

## Verify the result

Exercise the affected states with the available input methods. Include interruption and repeated actions. Verify stable layout, visible focus, and the instant path. Release temporary listeners, timers, and layer hints on completion, cancellation, or unmount. Report observed results separately from untested devices and performance assumptions.
