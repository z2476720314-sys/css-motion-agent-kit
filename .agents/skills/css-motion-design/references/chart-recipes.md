# Chart integration examples · v3.1.0

[中文规范](chart-patterns.zh-CN.md) · [Design rules](chart-patterns.md) · [Chart tokens](../assets/chart-tokens.css)

接入时按顺序组合下方 HTML、CSS 和三个 JavaScript 片段。示例使用 ECharts 6.1.0，以 7 天模拟数据演示缺失值、零值、换肤和保活恢复。项目若已有合适的图表库，只需复用变量和交互规则。

Use only the parts that fit the host. The kit includes no chart runtime. The example below uses the [ECharts 6 modular API](https://echarts.apache.org/handbook/en/basics/import/) with a pre-existing bundler. Other engines can use the same CSS values, input priorities, and fallback table.

## 1. A scoped chart with a readable fallback

Copy [motion-tokens.css](../assets/motion-tokens.css) and [chart-tokens.css](../assets/chart-tokens.css) next to the stylesheet, or adjust both imports. A project that manages its own page theme can use the chart file alone. Set `data-cmk-chart="light"` or `"dark"` for an explicit local scheme. Keep the visible heading and data outside the engine mount.

```html
<figure data-cmk-chart aria-label="Daily visits by device">
  <figcaption>Daily visits by device · UTC</figcaption>
  <p data-summary></p>
  <div data-plot aria-hidden="true"></div>
  <details>
    <summary>Read daily values</summary>
    <table>
      <caption>Visits per UTC day</caption>
      <thead><tr><th scope="col">Day</th><th scope="col">Mobile</th><th scope="col">Desktop</th></tr></thead>
      <tbody></tbody>
    </table>
  </details>
</figure>
```

```css
@import "./motion-tokens.css";
@import "./chart-tokens.css";

[data-cmk-chart] {
  margin: 0;
  min-inline-size: 0;
  padding: clamp(12px, 3vw, 28px);
  border: 1px solid var(--cm-chart-grid);
  border-radius: 16px;
  background: var(--cm-chart-surface);
  color: var(--cm-chart-text);
  font: 14px/1.5 system-ui, sans-serif;
  font-variant-numeric: tabular-nums;
}
[data-cmk-chart] figcaption { font-size: 18px; font-weight: 650; }
[data-cmk-chart] [data-plot] { block-size: var(--cm-chart-height); margin-block: 12px; }
[data-cmk-chart] [data-summary] { color: var(--cm-chart-label); margin: 4px 0 0; }
[data-cmk-chart] summary { cursor: pointer; padding-block: 8px; }
[data-cmk-chart] caption { margin-block: 8px; color: var(--cm-chart-label); }
[data-cmk-chart] table { inline-size: 100%; border-collapse: collapse; }
[data-cmk-chart] :is(th, td) {
  padding: 6px;
  text-align: end;
  border-block-end: 1px solid var(--cm-chart-grid);
}
[data-cmk-chart] th:first-child { text-align: start; white-space: nowrap; }
[data-cmk-chart] summary:focus-visible { outline: 2px solid var(--cm-chart-cursor); }
@media (forced-colors: active) {
  [data-cmk-chart] [data-plot] { display: none; }
}
```

## 2. Connect CSS preferences to Canvas

Place the JavaScript blocks in order in one ES module. The first function also works without a chart library. Resolve `light-dark()` and OKLCH through a real element in the chart scope. Convert solid colors to sRGB for engines expecting RGB strings. Read the palette on mount or preference changes, never on pointer movement. Duration overrides used by this helper must resolve to literal `ms` or `s` values. Unknown durations fall back to zero.

```js
function chartSettings(shell) {
  const style = getComputedStyle(shell);
  const token = key => style.getPropertyValue('--cm-chart-' + key).trim();
  const ms = key => {
    const t = token(key).match(/^(\d*\.?\d+)(ms|s)$/);
    return t ? Number(t[1]) * (t[2] === 's' ? 1000 : 1) : 0;
  };
  const probe = document.createElement('span');
  probe.hidden = true;
  shell.append(probe);
  const ctx = document.createElement('canvas').getContext('2d', { willReadFrequently: true });
  const color = key => {
    probe.style.color = 'var(--cm-chart-' + key + ')';
    const css = getComputedStyle(probe).color;
    if (!ctx) return css;
    ctx.fillStyle = css;
    ctx.fillRect(0, 0, 1, 1);
    const [r, g, b] = ctx.getImageData(0, 0, 1, 1).data;
    return 'rgb(' + [r, g, b].join(',') + ')';
  };
  try {
    return {
      palette: [1, 2, 3, 4].map(color),
      grid: color('grid'), label: color('label'), line: parseFloat(token('line')),
      enter: ms('enter'), update: ms('update'), fade: ms('fade'), step: ms('step')
    };
  } finally {
    probe.remove();
  }
}
```

## 3. Render and update comparable series

This is a **read-only** plot with an accessible table. The example accepts validated, consecutive UTC days in ascending order, one row per day, with a unique day string and nonnegative counts or `null`. Materialize missing days as gaps before passing rows. For irregular time intervals switch to a time axis. Keep a separate application state for network errors, stale results, and retries.

Only an explicit, occasional pointer change to comparable data gets update motion. Keyboard, stream, preference, and resize paths are immediate. The table and summary update from the input snapshot before the chart animates. The example has two fixed series. When adding removable series, use stable IDs and `replaceMerge: ['series']` with the full desired series list for the current chart.

```js
import { init, use } from 'echarts/core';
import { LineChart } from 'echarts/charts';
import { GridComponent } from 'echarts/components';
import { CanvasRenderer } from 'echarts/renderers';

use([LineChart, GridComponent, CanvasRenderer]);

function mountVisits(shell, initial) {
  const plot = shell.querySelector('[data-plot]');
  const summary = shell.querySelector('[data-summary]');
  const tbody = shell.querySelector('tbody');
  const media = ['forced-colors: active', 'prefers-reduced-motion: reduce',
    'prefers-color-scheme: dark', 'prefers-contrast: more', 'prefers-reduced-transparency: reduce']
    .map(query => matchMedia('(' + query + ')'));
  const keys = ['mobile', 'desktop'];
  const number = new Intl.NumberFormat('en-US');
  let chart, rows = initial, theme, closed = false, pending = true;

  function describe() {
    const fragment = document.createDocumentFragment();
    let sum = 0, known = 0;
    for (const row of rows) {
      const tr = document.createElement('tr');
      const day = document.createElement('th');
      day.scope = 'row';
      day.textContent = row.day;
      tr.append(day);
      for (const key of keys) {
        const value = row[key];
        if (value != null) { sum += value; known++; }
        tr.insertCell().textContent = value == null ? 'Missing' : number.format(value);
      }
      fragment.append(tr);
    }
    tbody.replaceChildren(fragment);
    const complete = known === rows.length * keys.length;
    summary.textContent = known === 0 ? (rows.length ? 'No measurements' : 'No days selected')
      : number.format(sum) + (complete ? ' visits' : ' known visits · incomplete')
        + ' · Mobile solid / Desktop dashed';
    plot.hidden = known === 0;
  }

  function render(reason) {
    if (closed) return;
    if (media[0].matches) shell.querySelector('details').open = true;
    if (plot.hidden || !plot.clientWidth || !plot.clientHeight) {
      pending = true;
      return;
    }
    if (!chart) chart = init(plot, null, { renderer: 'canvas' });
    else if (chart.getWidth() !== plot.clientWidth || chart.getHeight() !== plot.clientHeight)
      chart.resize({ silent: true, animation: { duration: 0 } });
    // The user can turn motion off in the same task, before observers run.
    const instant = document.documentElement.dataset.motion === 'off'
      || shell.hasAttribute('data-cmk-instant') || media[1].matches;
    const duration = instant ? 0 : reason === 'enter' ? theme.enter : reason === 'compare' ? theme.update : 0;
    chart.setOption({
      animation: duration > 0, animationDuration: duration, animationDurationUpdate: duration,
      animationDelay: 0, animationDelayUpdate: 0, animationEasing: 'cubicOut',
      animationEasingUpdate: 'cubicOut', stateAnimation: { duration: 0 },
      grid: { left: 8, right: 12, top: 12, bottom: 8, containLabel: true },
      xAxis: { type: 'category', data: rows.map(r => r.day), axisTick: { show: false },
        axisLine: { lineStyle: { color: theme.grid } },
        axisLabel: { color: theme.label, hideOverlap: true, showMinLabel: true, showMaxLabel: true,
          formatter: day => day.slice(5).replace('-', '/') } },
      yAxis: { type: 'value', min: 0, minInterval: 1, axisLabel: { color: theme.label },
        splitLine: { lineStyle: { color: theme.grid } } },
      series: keys.map((key, i) => ({
        id: key, name: key, type: 'line', silent: true, smooth: false, connectNulls: false,
        symbol: i ? 'diamond' : 'circle', symbolSize: i ? 8 : 6, showAllSymbol: true,
        itemStyle: { color: theme.palette[i] },
        lineStyle: { color: theme.palette[i], width: theme.line, type: i ? 'dashed' : 'solid' },
        data: rows.map(r => ({ name: r.day, value: r[key] }))
      }))
    });
    pending = false;
  }

  function syncTheme() {
    if (closed) return;
    theme = chartSettings(shell);
    render('instant');
  }
  const size = new ResizeObserver(() => {
    if (!pending && chart && chart.getWidth() === plot.clientWidth && chart.getHeight() === plot.clientHeight) return;
    render('instant');
  });
  const prefs = new MutationObserver(syncTheme);
  prefs.observe(document.documentElement, { attributes: true, attributeFilter: ['data-motion'] });
  prefs.observe(shell, { attributes: true, attributeFilter: ['data-cmk-chart', 'data-cmk-instant'] });
  media.forEach(m => m.addEventListener('change', syncTheme));
  theme = chartSettings(shell);
  describe();
  render('enter');
  size.observe(plot);

  return {
    syncTheme,
    update(next, reason = 'instant') {
      if (closed) return;
      rows = next;
      describe();
      render(reason === 'compare' ? 'compare' : 'instant');
    },
    dispose() {
      if (closed) return;
      closed = true;
      size.disconnect();
      prefs.disconnect();
      media.forEach(m => m.removeEventListener('change', syncTheme));
      chart?.dispose();
    }
  };
}
```

```js
const shell = document.querySelector('[data-cmk-chart]');
const visits = mountVisits(shell, [
  { day: '2026-12-16', mobile: 128, desktop: 48 },
  { day: '2026-12-17', mobile: 98, desktop: 61 },
  { day: '2026-12-18', mobile: 123, desktop: null },
  { day: '2026-12-19', mobile: 145, desktop: 55 },
  { day: '2026-12-20', mobile: 116, desktop: 67 },
  { day: '2026-12-21', mobile: 0, desktop: 63 },
  { day: '2026-12-22', mobile: 157, desktop: 73 }
]);
// Call visits.update(nextRows, 'compare') for a comparable pointer-driven change.
// Use visits.update(nextRows) for keyboard, live, or incompatible data changes.
// Call visits.syncTheme() after app-managed theme changes on other ancestors.
// Call visits.dispose() when removing this component.
```

The seven-day example totals **1,134 known visits**. The mobile zero remains visible and the missing desktop reading stays missing. It uses ISO date keys within one year and shows every point in a small sample. For longer windows thin markers and keep year boundaries explicit. A pending redraw survives a hidden container even if it returns at the same size. See [data transitions](https://echarts.apache.org/handbook/en/how-to/animation/transition/), [chart sizing and disposal](https://echarts.apache.org/handbook/en/concepts/chart-size/), and [ARIA and decal patterns](https://echarts.apache.org/handbook/en/best-practices/aria/).

## 4. Adapt the recipe

| Need | Implementation |
| --- | --- |
| Line and area | Use `connectNulls: false`. Limit markers to meaningful observations, isolated points, and selection at high density. Read `--cm-chart-fill` for the top stop and fade to zero. Set fill to zero if overlap obscures another series |
| Bars | Register `BarChart`. For nonnegative vertical values use `borderRadius: [r, r, 0, 0]` with `r` bounded by half the bar width and actual height. Reverse the outer ends for negatives. Apply `animationDelay: i => Math.min(i, 6) * theme.step` only on first entry |
| Donut | Register `PieChart`. Sum the filtered raw values first. Use `radius: ['56%', '82%']` and a 2° gap for multiple meaningful slices. Give zero totals a separate empty state. Update the center label and table using the same denominator |
| Cursor and tooltip | Use a stable series and time key, map pointer positions to the nearest observation, and maintain a single tooltip. Keep pinning, keyboard access, Escape, and readouts independent of event timing. Prefer text nodes for untrusted labels |
| High rate | Keep the normalized source separate from render samples. Consider `sampling: 'lttb'` only after testing the line shape, gaps, and extrema. Do not use sampled points as the authoritative tooltip or aggregate. Batch the latest window once per frame with animation disabled |

A CSS theme change alone cannot repaint Canvas pixels. This example updates explicit colors on one instance. For a project using registered ECharts 6 themes, `setTheme` can update the same instance; reapply explicit palette overrides and verify that selection, zoom, and pinned keys survive. If data or media events arrive in bursts, coalesce updates in the host. Keep large data tables paged or virtualized and offer complete accessible data on demand.
