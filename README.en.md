# CSS Motion Agent Kit

[中文](README.md) · **English** · [Download v3.0.0 ZIP](https://github.com/z2476720314-sys/css-motion-agent-kit/archive/refs/tags/v3.0.0.zip)

Motion guidelines for coding agents and frontend developers. Use a shared set of CSS custom properties and review criteria to decide when a transition helps, how long it should take, and when a control should respond immediately.

A tab indicator, for example, can glide into place in 260ms after a pointer click. Arrow keys should move the selection and focus ring immediately. Turning motion off should preserve text input, scroll restoration, and dialog dismissal.

[Start here](AGENTS.md) · [Design](.agents/skills/css-motion-design/SKILL.md) · [Audit](.agents/skills/css-motion-audit/SKILL.md) · [CSS tokens](.agents/skills/css-motion-design/assets/motion-tokens.css)

## Quick start

Download and extract the ZIP above or run this command from the parent directory of your project.

```sh
git clone --depth 1 --branch v3.0.0 https://github.com/z2476720314-sys/css-motion-agent-kit.git
```

### Work with a coding agent

Give your agent read access to `css-motion-agent-kit`, including the hidden `.agents/` directory. If the agent can only read files inside the current project, place the entire kit in `docs/css-motion-agent-kit/` and adjust the paths in the prompts. Keep your project's existing instructions intact.

**Implement a feature**

> Read css-motion-agent-kit/AGENTS.md and follow the design guide for the filter panel. Make pointer entry feel responsive and keyboard entry immediate. Verify focus restoration and form values with motion turned off. Report what you tested.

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

## Guide map

| Task | Reference |
| --- | --- |
| Decide whether to animate and choose easing, duration, and origin | [Design guide](.agents/skills/css-motion-design/SKILL.md) |
| Build forms, overlays, toasts, carousels, surfaces, and view transitions | [24 component recipes](.agents/skills/css-motion-design/references/recipes.md) |
| Handle preferences, text carets, task updates, and persistent workspaces | [4 workbench patterns](.agents/skills/css-motion-design/references/workbench-patterns.md) |
| Choose browser features and define fallback behavior | [Compatibility matrix · December 2026](.agents/skills/css-motion-design/references/compat-2026.md) |
| Diagnose jank, layout shifts, lost focus, and fallback failures | [12-point audit](.agents/skills/css-motion-audit/SKILL.md) |

## Integration and verification

- **Routine interactions** use native CSS by default. The host application handles state, focus, saved preferences, and starting same-document view transitions. The kit requires no additional animation library.
- **System reduced motion** uses `prefers-reduced-motion: reduce`. Remove travel, zoom, and shake in component styles. Keep necessary fades at or below 150ms.
- **Instant mode** uses `data-motion="off"` on `<html>`. The tokens set durations and stagger intervals to zero. Explicitly disable independent loops, scroll effects, and scripted transitions in the affected components.
- **Test the complete interaction** with keyboard, touch, high contrast, and motion disabled. Saving, closing, and cleanup must work without animation events. Check frame time and paint on your target devices.

## Feedback and contributions

Open an [issue](https://github.com/z2476720314-sys/css-motion-agent-kit/issues) with a minimal reproduction, browser version, input method, motion preference, and expected result. For recipe changes, document the trigger, fallback, and test coverage. Update the corresponding audit guidance when it changes.
