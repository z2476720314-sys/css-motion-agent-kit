# CSS Motion Agent Kit

[中文](README.md) · **English** · v3.1.0 · [GitHub main ZIP](https://github.com/z2476720314-sys/css-motion-agent-kit/archive/refs/heads/main.zip)

A shared motion and chart design guide for coding agents and frontend developers. Use the sections that apply to controls, data-heavy workbenches, or interactive charts. Follow the project’s existing stack and metric definitions.

A new comparable time range can move a line to its updated values over 260ms. Keyboard changes and live feeds update immediately. Tables, tooltips, and exports read the same snapshot without waiting for animation.

[Start here](AGENTS.md) · [Design](.agents/skills/css-motion-design/SKILL.md) · [Charts](.agents/skills/css-motion-design/references/chart-patterns.md) · [Audit](.agents/skills/css-motion-audit/SKILL.md) · [CSS tokens](.agents/skills/css-motion-design/assets/motion-tokens.css)

## Quick start

When using an archive, extract it with the hidden `.agents/` directory intact. The command below clones the current GitHub default branch. Check the version in that checkout.

```sh
git clone --depth 1 https://github.com/z2476720314-sys/css-motion-agent-kit.git
```

### Work with a coding agent

Give your agent read access to `css-motion-agent-kit`, including the hidden `.agents/` directory. If the agent can only read files inside the current project, place the entire kit in `docs/css-motion-agent-kit/` and adjust the paths in the prompts. Keep your project's existing instructions intact.

**Implement a feature**

> Read css-motion-agent-kit/AGENTS.md and follow the design guide for the filter panel. Make pointer entry feel responsive and keyboard entry immediate. Verify focus restoration and form values with motion turned off. Report what you tested.

**Design or update a chart**

> Read css-motion-agent-kit/AGENTS.md and the chart design guide. Use the current chart engine to compare mobile and desktop visits over the last 30 complete calendar days. Highlighting through the legend should preserve totals. Check zeros, gaps, keyboard, narrow screens, theme changes, and instant mode.

**Review an existing change**

> Read css-motion-agent-kit/AGENTS.md and audit the current changes. Check rapid tab switching, repeated invalid submissions, reduced motion, and touch input. Include file and line references, explanations, suggested fixes, and verification status.

Both skills follow the [Agent Skills](https://agentskills.io/specification) `SKILL.md` format. Tools with skill discovery can load both directories under `.agents/skills/` together. Any agent with file access can follow the links from [AGENTS.md](AGENTS.md). No vendor-specific command or installer is required.

### Use the CSS directly

Copy [motion-tokens.css](.agents/skills/css-motion-design/assets/motion-tokens.css) next to your main stylesheet. Put the import before other style rules. This link reveals its underline on fine-pointer hover and shows it immediately on keyboard focus.

```css
@import "./motion-tokens.css";

.motion-link {
  text-decoration-line: underline;
  text-underline-offset: 0.2em;
}

@media (hover: hover) and (pointer: fine) {
  .motion-link:not(:hover, :focus-visible) {
    text-decoration-color: transparent;
  }
  .motion-link:not(:focus-visible) {
    transition: text-decoration-color var(--dur-fast) ease;
  }
}

.motion-link:focus-visible {
  outline: 2px solid currentColor;
  outline-offset: 3px;
}
```

The stylesheet sets `color-scheme: light dark` on `:root`. If your project already manages themes or uses the same token names, merge only the properties you need together with their reduced-motion and instant-mode overrides. Apply recipes to the relevant components.

### Add chart guidance when needed

1. Start with the [chart design guide](.agents/skills/css-motion-design/references/chart-patterns.md). Define the metric, time window, and legend semantics before choosing a chart and renderer.
2. For shared colors and durations, copy [chart-tokens.css](.agents/skills/css-motion-design/assets/chart-tokens.css) and import it after the base styles. Add `data-cmk-chart` to the wrapper, optionally set to `"light"` or `"dark"`. Unmarked pages receive no chart overrides.
3. See the [integration examples](.agents/skills/css-motion-design/references/chart-recipes.md) for tokens, a readable data table, and motion preferences. The kit bundles no chart library. The example targets ECharts 6. Keep other suitable engines already in use.

## Guide map

| Task | Reference |
| --- | --- |
| Decide whether to animate and choose easing, duration, and origin | [Design guide](.agents/skills/css-motion-design/SKILL.md) |
| Build forms, overlays, toasts, carousels, surfaces, and view transitions | [24 component recipes](.agents/skills/css-motion-design/references/recipes.md) |
| Handle preferences, text carets, task updates, and persistent workspaces | [4 workbench patterns](.agents/skills/css-motion-design/references/workbench-patterns.md) |
| Choose an engine, define metrics, encode values, and plan for large data | [Chart design and motion C1–C6](.agents/skills/css-motion-design/references/chart-patterns.md) |
| Connect CSS tokens, Canvas, a data table, and theme preferences | [Chart integration examples](.agents/skills/css-motion-design/references/chart-recipes.md) |
| Choose browser features and define fallback behavior | [Compatibility matrix · December 2026](.agents/skills/css-motion-design/references/compat-2026.md) |
| Diagnose jank, layout shifts, lost focus, and fallback failures | [12 general checks and 6 chart-specific checks](.agents/skills/css-motion-audit/SKILL.md) |

## Integration and verification

- **Routine interactions** use native CSS by default. The host application handles state, focus, saved preferences, and starting same-document view transitions. The kit requires no additional animation library.
- **System reduced motion** uses `prefers-reduced-motion: reduce`. Remove travel, zoom, and shake in component styles. Keep necessary fades at or below 150ms.
- **Instant mode** uses `data-motion="off"` on `<html>`. The tokens set durations and stagger intervals to zero. Explicitly disable independent loops, scroll effects, and scripted transitions in the affected components.
- **Test the complete interaction** with keyboard, touch, high contrast, and motion disabled. Saving, closing, and cleanup must work without animation events. Check frame time and paint on your target devices. For charts, compare plotted and tabular values before and after filtering. Update a hidden plot and restore it at its previous size.
