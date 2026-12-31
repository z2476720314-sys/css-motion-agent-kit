# Chart design and motion · v3.1.0

[中文](chart-patterns.zh-CN.md) · [Design](../SKILL.md) · [Chart tokens](../assets/chart-tokens.css) · [Integration examples](chart-recipes.md) · [Audit](../../css-motion-audit/SKILL.md)

Use this chapter for charts, sparklines, live plots, and linked dashboards. Follow the host application's metric definitions, design system, and supported browsers. Skip it for work without charts.

**Start with a question.** For example, an operator needs to compare mobile and desktop visits over 30 complete calendar days and identify the day with the largest gap. Define the task, unit, time range, visible series, and available inputs before selecting a chart. Treat the dimensions, timings, and load bands below as starting points to test.

## C1　Choose a renderer and engine

Inspect the installed stack, target devices, visible marks, update rate, instance count, and export and distribution needs. Retain a suitable existing chart engine. Native CSS owns ordinary controls, filters, and overlays. The chart engine owns geometry, interpolation, hit testing, and zoom. Give each moving mark one owner.

| Scenario | Candidates | Check first |
| --- | --- | --- |
| Plain TypeScript, single-file HTML, mixed frameworks | [Apache ECharts 6](https://echarts.apache.org/handbook/en/basics/import/) with selective imports. Evaluate [VChart](https://github.com/VisActor/VChart) for visual storytelling | Register only required charts, components, and renderers. For offline HTML, bundle the actual dependencies and notices, then open with networking disabled |
| React product UI | [Recharts 3 with shadcn/ui](https://ui.shadcn.com/docs/components/base/chart) | Set a real container height. Check peer dependencies, hydration, initial measurement, and clipped tooltips |
| Fine-grained interaction | Study [Bklit UI](https://github.com/bklit/bklit-ui) and [EvilCharts](https://github.com/legions-developer/evilcharts) for focus, fills, and hatching | Adapt the effects to project tokens. Check dependencies, maintenance, and permission before copying components |
| Vue 3 | [Unovis](https://unovis.dev/) or [shadcn-vue](https://www.shadcn-vue.com/docs/components/chart) for compact views. Consider ECharts for complex drilldowns | Test hidden tabs, resize, and runtime theme changes |
| Static reports and exploration | [Observable Plot](https://observablehq.com/plot/what-is-plot) or existing SVG tools | Check print, text, legends, and export before adding interactive code |
| Monitoring and markets | [uPlot](https://github.com/leeoniya/uPlot) for columnar series, [Liveline](https://github.com/benjitaylor/liveline) for a live React line, [Lightweight Charts](https://github.com/tradingview/lightweight-charts) for financial timelines | Confirm time ordering, precision, cursor behavior, history windows, and pause/resume. Use a category-aware engine for categorical bars or pies |
| Dense scatter or very large inputs | First benchmark aggregation and Canvas. Then evaluate WebGL or [ChartGPU](https://github.com/ChartGPU/ChartGPU) if needed | Detect device support, test context loss, and retain an aggregated Canvas, static chart, or table fallback |

**Before distribution**, record version, modules, delivery model, and license evidence for dependencies and embedded code. For ECharts review the shipped [LICENSE](https://github.com/apache/echarts/blob/6.1.0/LICENSE), [NOTICE](https://github.com/apache/echarts/blob/6.1.0/NOTICE), and subcomponent notices. Check [Lightweight Charts attribution and link terms](https://github.com/tradingview/lightweight-charts#license). For [ApexCharts](https://apexcharts.com/license/), check the actual version, organization, distribution, configurable products, and open-source exceptions. For [AG Charts](https://www.ag-grid.com/charts/javascript/community-vs-enterprise/), verify features against the chosen tier. Flag unresolved terms. A watermark-free preview cannot establish permission.

## C2　Make the numbers reproducible

1. **One snapshot.** Define metric, unit, currency, timezone, grain, deduplication key, and cutoff. Titles, totals, marks, tooltips, tables, and exports use the same revision of the source data. Filter before aggregation. Round after aggregation and abbreviate only for display.
2. **Comparable periods.** Mark a partial day and compare equivalent elapsed windows or exclude it. Relative change is `(current − previous) / previous`. A missing or zero baseline gets a dash with a reason. Prefer absolute change for a negative baseline. From 3% to 4% is a rise of one percentage point, about 33.3% relative.
3. **Zero, gaps, and errors.** Plot a measured zero. Preserve gaps and label invalid readings. Never interpolate unknown values. Calculate rates from summed numerators and denominators instead of averaging daily percentages.
4. **Legend semantics.** Highlight preserves totals and denominators. Filtering updates the scope label, current and prior totals, percentages, tooltip, and table, with a way back to all series. Keep stable series IDs and time keys through reordering.
5. **States.** Reserve the final dimensions while loading. During refresh, keep usable data with its timestamp. Explain an empty selection, retain a zero baseline for all-zero data, and mark partial coverage. Preserve successful series during a failure and retry only the affected read. Ignore stale responses. Hover, view changes, and theming must not reload the dataset.

**Acceptance example.** Mobile contributes 98,610 visits and desktop 58,790. Total visits are 157,400, with shares of 62.6% and 37.4%. Highlighting mobile leaves its share at 62.6%. Filtering to mobile gives 98,610 and 100% of the selection. If displayed shares must sum to 100%, allocate rounding remainders using the largest-remainder method and preserve the exact underlying values.

## C3　Choose an encoding and visual hierarchy

| Reading task | Chart | Preserve |
| --- | --- | --- |
| Trends | Lines, areas, sparklines | Use real time spacing for irregular dates. Default to straight segments. Bound optional smoothing between neighboring samples and split at gaps. Anchor areas to a meaningful baseline. Pair a sparkline with a value and window |
| Comparisons and rankings | Columns, grouped or horizontal bars | Start magnitude bars at zero, including a common zero for mixed signs. Prefer horizontal bars for long names. Preserve time order and key ranking changes by ID. Round only outer ends and never inflate small values with a minimum length |
| Composition over time | Stacks, 100% stacks | State whether the axis shows counts or share. Keep series order stable, distinguish missing segments, and expose raw counts in percentage views |
| Parts of one whole | Donut, pie | Prefer 2–5 mutually exclusive nonnegative categories. For zero totals show an empty state. Switch to bars for negatives, overlap, or precise comparison. Start with inner diameter 65%–72% of outer diameter and identify the center value |
| Density, outliers, relationships | Heatmaps, scatter | Use sequential colors for magnitudes, diverging colors only around a meaningful midpoint. Label units, thresholds, and missing values. Aggregate dense clouds and label counts per cell |
| Live values and OHLC data | Rolling lines, candlesticks | Label interval, timezone, latency, and incomplete buckets. Preserve spikes and OHLC values. Do not smooth trade prices or threshold crossings |

**Layout.** Put units and scope in the heading. Use tabular figures and an explicit comparison period. Keep controls outside the plot and legends stable. Start with 24–32px of desktop padding, 12–16px on narrow screens, and a 240–360px plot. Try 12–13px axis text, 5–8 wide-screen x labels and 3–4 on narrow screens. Thin ticks before shortening labels. Keep endpoints, signs, currency, and decimals legible.

**Color and stroke.** Bind orange, teal, blue, and purple slots to stable business keys. Use explicit direction and text for gains or losses because an increase can be unfavorable. Start with a 2.5px primary line, dashed or distinct markers for peers, lighter reference lines, and a quiet 1px grid. Fade area fills from about 16% opacity to zero. Recheck contrast after overlap. Give bars or groups roughly 60%–75% of the category slot. Use sparse hatching as a second cue. Avoid 3D distortion, heavy shadows, perpetual glows, looping sheen, and dense point markers.

**Theme.** [Chart tokens](../assets/chart-tokens.css) apply only to `[data-cmk-chart]` and reuse the [base timing tokens](../assets/motion-tokens.css). A bare attribute inherits the page's color scheme. Values `light` or `dark` override the chart locally. Prefer existing semantic colors. SVG can consume variables directly. For Canvas, resolve colors when theme or preferences change and redraw the same instance. Preserve zoom, selection, legend state, and pinned readings. Clear an invalid pin with an explanation when its key disappears.

## C4　Interaction and access

- **Pointer and touch.** Enable hover only on fine pointers. Align cursor, markers, and values to one observed time. Keep tooltips inside bounds, away from the pointer and critical marks. Click or tap to pin, repeat or press Escape to dismiss. Retain vertical scrolling on touch. Provide buttons to zoom and reset, and an alternative way to read key values.
- **Keyboard and screen readers.** Name the plot and summarize scope, unit, and main trend. For dense interactive plots use a single focus target, arrows for steps, and Home/End for boundaries. Synchronize focus with readings. Use native legend buttons and `aria-pressed`. Offer a data table or equivalent detailed description. Announce user actions and meaningful changes without narrating each tick. See [WAI complex images](https://www.w3.org/WAI/tutorials/images/complex/) and [hover or focus content](https://www.w3.org/WAI/WCAG22/Understanding/content-on-hover-or-focus.html).
- **Perception.** Target [4.5∶1 for normal text](https://www.w3.org/WAI/WCAG22/Understanding/contrast-minimum.html) and [3∶1 against adjacent colors for necessary graphics](https://www.w3.org/WAI/WCAG22/Understanding/non-text-contrast.html). Separate overlapping marks with borders, gaps, or patterns. [Use more than color](https://www.w3.org/WAI/WCAG22/Understanding/use-of-color.html). Remove translucent decoration for high contrast or reduced transparency. In forced colors use system colors and shape cues. Prefer a readable table if a Canvas cannot retain distinctions.

## C5　Motion and updates

**Priority.** Commit the correct data and final state first. Disable motion for explicit instant mode, keyboard, frequent actions, live input or streams, dragging, resize calibration, and view restoration. Under reduced motion suppress geometric interpolation and stagger. Apply the policy to CSS, the rendering engine, scripts, overlays, and timers.

| Action | Default | Behavior |
| --- | --- | --- |
| First visible plot | `--cm-chart-enter` 400ms | Reveal only once. Draw lines from the left, grow bars from baseline, and sweep rings in proportion. `--cm-chart-step` is 12ms for up to six delay steps, 472ms maximum including the wait. Skip staggering in dense batches |
| Comparable period or filter update | `--cm-chart-update` 260ms | Interpolate only matched identities, units, and scales. On interruption continue from current geometry or snap to the latest result. Drop obsolete animations |
| Type or unit changes | `--cm-chart-fade` 150ms | Fade or snap when there is no one-to-one mapping. Aggregate real values before switching a line to a share view |
| Cursor, focus, dragging, live updates | 0ms | Show the reading immediately. Do not queue transitions. Only an occasional tooltip shell may fade |
| OS reduced motion | Geometry and delay 0ms | An optional 120ms opacity change may remain. No travel, zoom, rolling digits, or springs |
| `html[data-motion="off"]` or `data-cmk-instant` | All 0ms | Clear delays and stop active effects at current data. Updates, focus, selection, and dismissal work without animation events |

Never overshoot values or coordinates. DOM containers can use `--cm-chart-ease`. Choose a non-overshooting engine easing such as `cubicOut`. Keep tweened numbers decorative. Tooltips, tables, and exports always use the target snapshot. Diff by ID and remove obsolete series without clearing and replaying the entire plot.

## C6　Performance and verification

Choose load tests by **visible marks per plot, update frequency, instance count, and device**. These bands adapt the 2026 chart ecosystem survey into test cases. Ten thousand points in a single path have a different cost from ten thousand nodes. Compare [ECharts renderers](https://echarts.apache.org/handbook/en/best-practices/canvas-vs-svg/) for actual memory, zoom, and chart requirements.

| Sample workload | First comparison |
| --- | --- |
| Under 2,000 | SVG or Canvas. Compare clarity, interaction, export, and multi-instance memory |
| 2,000 to under 10,000 | Reduce individual symbols and labels. Test hit testing, dense scatter, and pan |
| 10,000 to under 50,000 | Try Canvas, windowing, and aggregation first. Disable per-point motion |
| 50,000 to 250,000 | Compare columnar series, Canvas, and peak-preserving reduction. Try LTTB for trends and retain raw extrema and alerts separately |
| Above 250,000 or high-rate streams | Bound the window and apply aggregation and backpressure. Benchmark GPU only if needed. Fall back to aggregated views on unsupported hardware |

- **Sampling is for drawing.** Sort and deduplicate by time, split gaps, and sample to the viewport budget. Keep totals, anomalies, percentiles, and exports on the original data. Tooltips show an original observation or an explicit bucket and range. Never hide an alert or bridge a gap through sampling.
- **Live and persistent views.** Bound buffers and windows. Coalesce draws to at most one per frame. Preserve a user's historical window and provide a jump to latest. Support pause, resume, or frequency controls for auto-updates per [WCAG 2.2.2](https://www.w3.org/WAI/WCAG22/Understanding/pause-stop-hide.html). Suspend drawing when hidden. Measure nonzero dimensions before resuming with the latest snapshot. Dispose charts, observers, subscriptions, timers, and animation frames on unmount.
- **Acceptance.** Cover 320px, tablet, desktop, 200% zoom, both themes, keyboard, touch, both motion preferences, a single point, empty/all-zero/missing/negative values, repeated timestamps, slow responses, and rapid switches. Verify no duplicate fetches and no loss of successful series during partial failure. Record device, browser, DPR, point and series counts, time to first readable plot, P95 input-to-next-frame latency, long tasks, and memory after unmount. Frame budgets of about 16.7/8.3ms at 60/120Hz are targets. State measured results, simulations, and remaining gaps separately.
