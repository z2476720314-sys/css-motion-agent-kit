# CSS Motion Agent Kit

**中文** · [English](README.en.md) · v3.1.0 · [GitHub 主分支 ZIP](https://github.com/z2476720314-sys/css-motion-agent-kit/archive/refs/heads/main.zip)

一套供编程 Agent 和前端开发者共用的界面动效与图表设计规范。涵盖常规控件、数据密集型工作台和交互式图表。按任务读取相关章节，项目原有的技术栈与业务口径优先。

例如，筛选时间范围后，折线可以用 260ms 过渡到新值。键盘切换和实时推送直接落位。数据表、提示和导出都读取同一份数据，不等待动画结束。

[通用入口](AGENTS.md) · [动效设计](.agents/skills/css-motion-design/SKILL.md) · [图表规范](.agents/skills/css-motion-design/references/chart-patterns.zh-CN.md) · [代码审计](.agents/skills/css-motion-audit/SKILL.md) · [CSS 变量](.agents/skills/css-motion-design/assets/motion-tokens.css)

## 快速开始

使用下载包时，解压并保留隐藏的 `.agents/` 目录即可。以下命令克隆 GitHub 当前主分支，版本以检出文件为准。

```sh
git clone --depth 1 https://github.com/z2476720314-sys/css-motion-agent-kit.git
```

### 交给 Agent 使用

让 Agent 能读取 `css-motion-agent-kit` 目录，保留其中的隐藏目录 `.agents/`。如果工具只能访问当前项目，可把整套规范放在项目的 `docs/css-motion-agent-kit/` 下，并相应调整提示中的路径。保留项目已有的规则文件。

**实现交互**

> 先读 css-motion-agent-kit/AGENTS.md，按设计指南改进筛选面板。鼠标打开时保持轻快，键盘打开时立即就绪。关闭动效后验证焦点恢复和表单内容，列出实际测试结果。

**设计或调整图表**

> 先读 css-motion-agent-kit/AGENTS.md 和中文图表规范。用项目现有图表库对比最近 30 个完整自然日的移动端与桌面端访问量。图例只高亮，保持总计不变。验证零值、缺失数据、键盘、窄屏、切换主题及关闭动效。

**审查现有代码**

> 先读 css-motion-agent-kit/AGENTS.md，按审计清单检查这次改动。重点看快速切换标签、重复提交校验、减少动态效果和触屏操作。给出文件与行号、原因、修复建议和验证状态。

两份技能均采用 [Agent Skills](https://agentskills.io/specification) 的 `SKILL.md` 结构。支持技能发现的工具可一起加载 `.agents/skills/` 下的两个目录。只支持普通文件的工具可以从 [AGENTS.md](AGENTS.md) 逐层阅读，无需专用命令或安装脚本。

### 直接使用 CSS

将 [motion-tokens.css](.agents/skills/css-motion-design/assets/motion-tokens.css) 放在应用的样式入口旁边，把 `@import` 放在其他样式规则之前。下例为链接增加仅在精细指针悬停时出现的下划线，键盘聚焦时立即显示。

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

变量表会在 `:root` 上声明 `color-scheme: light dark`。已有主题或同名变量的项目可只合并需要的变量及其减动效、无动画覆盖。不要把示例中的规则整份加到全局样式里。

### 按需接入图表

1. 阅读[中文图表规范](.agents/skills/css-motion-design/references/chart-patterns.zh-CN.md)，先定义指标、时间窗和图例筛选规则，再决定图形与渲染方式。
2. 需要共享配色和时长时，复制 [chart-tokens.css](.agents/skills/css-motion-design/assets/chart-tokens.css)，在基础样式之后引入。给图表外层加 `data-cmk-chart`，显式配色可设为 `"light"` 或 `"dark"`。没有这个标记的页面不受图表变量影响。
3. 参考[接入示例](.agents/skills/css-motion-design/references/chart-recipes.md)把变量、可访问数据表和动效偏好接入渲染器。规范包不捆绑图表库。示例使用 ECharts 6，宿主项目可继续使用其他已验证的引擎。

## 内容索引

| 需要解决的问题 | 从这里开始 |
| --- | --- |
| 决定是否需要动画，选择曲线、时长与起点 | [设计指南](.agents/skills/css-motion-design/SKILL.md) |
| 表单、弹层、通知、滚动、轮播、材质与视图转场 | [24 组组件配方](.agents/skills/css-motion-design/references/recipes.md) |
| 动效开关、输入光标、任务进度、页面保活与导航 | [4 组工作台模式](.agents/skills/css-motion-design/references/workbench-patterns.md) |
| 选图库、核对指标口径、设计图形和大数据降级方案 | [图表设计与动效 C1–C6](.agents/skills/css-motion-design/references/chart-patterns.zh-CN.md) |
| 连接 CSS 变量、Canvas、数据表和主题偏好 | [图表接入示例](.agents/skills/css-motion-design/references/chart-recipes.md) |
| 判断原生能力可否使用、失败时保留什么 | [浏览器兼容表 · 2026-12](.agents/skills/css-motion-design/references/compat-2026.md) |
| 定位卡顿、布局跳动、焦点丢失和降级问题 | [12 项通用检查与 6 项图表专项检查](.agents/skills/css-motion-audit/SKILL.md) |

## 接入与验收

- **常规交互**优先使用原生 CSS。应用负责业务状态、焦点、偏好持久化和同文档视图转场的启动。使用本包无需新增动画库。
- **系统减动效**通过 `prefers-reduced-motion: reduce` 处理。组件要移除位移、缩放和晃动，必要的淡入淡出控制在 150ms 内。
- **用户关闭动效**时在 `<html>` 上设置 `data-motion="off"`。变量表会将时长和错峰间隔归零。单独编写的循环动画、滚动效果和脚本转场还要在组件中显式关闭。
- **验证交互**时覆盖键盘、触屏、高对比和无动画路径。保存、关闭、卸载不应等待动画事件。在目标设备上检查帧耗与重绘。涉及图表时，核对筛选前后的数据表与图形，并测试隐藏期间发生更新、恢复时容器尺寸未变的场景。
