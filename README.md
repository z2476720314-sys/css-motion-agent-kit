# CSS Motion Agent Kit

**中文** · [English](README.en.md) · [下载 v3.0.0 ZIP](https://github.com/z2476720314-sys/css-motion-agent-kit/archive/refs/tags/v3.0.0.zip)

一套供编程 Agent 和前端开发者共用的界面动效规范。用同一组 CSS 变量和验收标准，决定哪些交互应该动、动多久，以及什么时候应当立即响应。

例如，鼠标点击可以让标签指示条在 260ms 内滑到目标位置，键盘方向键切换则立即显示选中项和焦点。关闭动效后，输入、滚动位置恢复和弹窗关闭仍需正常工作。

[通用入口](AGENTS.md) · [动效设计](.agents/skills/css-motion-design/SKILL.md) · [代码审计](.agents/skills/css-motion-audit/SKILL.md) · [CSS 变量](.agents/skills/css-motion-design/assets/motion-tokens.css)

## 快速开始

下载上方 ZIP 并解压，或在项目的上级目录运行以下命令。

```sh
git clone --depth 1 --branch v3.0.0 https://github.com/z2476720314-sys/css-motion-agent-kit.git
```

### 交给 Agent 使用

让 Agent 能读取 `css-motion-agent-kit` 目录，保留其中的隐藏目录 `.agents/`。如果工具只能访问当前项目，可把整套规范放在项目的 `docs/css-motion-agent-kit/` 下，并相应调整提示中的路径。保留项目已有的规则文件。

**实现交互**

> 先读 css-motion-agent-kit/AGENTS.md，按设计指南改进筛选面板。鼠标打开时保持轻快，键盘打开时立即就绪。关闭动效后验证焦点恢复和表单内容，列出实际测试结果。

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

## 内容索引

| 需要解决的问题 | 从这里开始 |
| --- | --- |
| 决定是否需要动画，选择曲线、时长与起点 | [设计指南](.agents/skills/css-motion-design/SKILL.md) |
| 表单、弹层、通知、滚动、轮播、材质与视图转场 | [24 组组件配方](.agents/skills/css-motion-design/references/recipes.md) |
| 动效开关、输入光标、任务进度、页面保活与导航 | [4 组工作台模式](.agents/skills/css-motion-design/references/workbench-patterns.md) |
| 判断原生能力可否使用、失败时保留什么 | [浏览器兼容表 · 2026-12](.agents/skills/css-motion-design/references/compat-2026.md) |
| 定位卡顿、布局跳动、焦点丢失和降级问题 | [12 项审计清单](.agents/skills/css-motion-audit/SKILL.md) |

## 接入与验收

- **常规交互**优先使用原生 CSS。应用负责业务状态、焦点、偏好持久化和同文档视图转场的启动。使用本包无需新增动画库。
- **系统减动效**通过 `prefers-reduced-motion: reduce` 处理。组件要移除位移、缩放和晃动，必要的淡入淡出控制在 150ms 内。
- **用户关闭动效**时在 `<html>` 上设置 `data-motion="off"`。变量表会将时长和错峰间隔归零。单独编写的循环动画、滚动效果和脚本转场还要在组件中显式关闭。
- **验证交互**时覆盖键盘、触屏、高对比和无动画路径。保存、关闭、卸载不应等待动画事件。在目标设备上检查帧耗与重绘。

## 反馈与贡献

欢迎在 [Issues](https://github.com/z2476720314-sys/css-motion-agent-kit/issues) 提交最小复现，请附浏览器版本、输入方式、动效偏好和预期结果。修改配方时，请说明触发条件、降级行为和实际验证范围，并同步受影响的审计条目。
