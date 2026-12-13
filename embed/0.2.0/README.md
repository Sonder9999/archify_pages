# Archify Embed 0.2.0

在 Markdown 文章内部直接显示 Archify 图表：一次外部脚本引入，加一个保存原始 JSON 的数据块。支持 10 种原生图表类型、Mist 与 Meadow（Meadow 暖野）皮肤，以及面向移动端的双指缩放、放大后单指平移与协同文章滚动。

[参数预览与代码复制](index.html) · [版本清单](manifest.json) · [返回首页](../../index.html)

## 正文接入

将下面两个 HTML 块粘贴到文章正文，去掉代码示例的反引号围栏。替换其中的图表 JSON 即可：

```html
<script src="https://sonder9999.github.io/archify_pages/embed/0.2.0/archify-embed.js" defer></script>
<script type="application/json" data-archify data-options='{"colorTheme":"meadow","height":560}'>
{
  "schema_version": 1,
  "diagram_type": "architecture",
  "meta": { "title": "应用架构", "locale": "zh-CN", "output": "app.html" },
  "components": [
    { "id": "web", "type": "frontend", "label": "网页", "pos": [40, 80], "size": [160, 80] },
    { "id": "api", "type": "backend", "label": "API", "pos": [300, 80], "size": [160, 80] }
  ],
  "connections": [
    { "id": "request", "from": "web", "to": "api", "label": "HTTPS" }
  ]
}
</script>
```

同一篇文章只需引入一次 `archify-embed.js`，每张后续图表再放一个 `data-archify` JSON 块即可。脚本会自动加载同目录的 `archify-embed.css` 与 `archify-embed-fonts.css`，并通过 Shadow DOM 与 constructable stylesheets 隔离样式。

## 常用参数

| 参数 | 正文数据块默认值 | 用途 |
| --- | --- | --- |
| `theme` | `"auto"` | 跟随宿主明暗；可选 `"light"`、`"dark"` |
| `height` | `420` | 画布高度，120–10000 的整数，单位 px（窄屏移动端自动限制不超过 `68dvh`） |
| `initialZoom` | `100`（未指定） | 初始与「完整适配」缩放倍率，50–250 的整数（百分比，如 `125` 表示 125%） |
| `caption` | 未指定 | 图表下方说明文字（最多 500 字，留空或 `null` 时隐藏） |
| `appearance` | `"blog"` | 文章配色；`"default"` 使用原预设外观 |
| `preset` | `"classic"` | `classic`、`signal-flow`、`blueprint`、`editorial`；`null` 沿用作者预设 |
| `colorTheme` | 未指定 | `"mist"` 读取宿主博客常用 CSS 变量；`"meadow"` 启用暖奶油/深可可双色皮肤 |
| `colors` | 未指定 | 覆盖 `surface`、`text`、`accent`、`muted`、`border` |
| `motion` | `"auto"` | 开启图表动态并尊重减少动态效果；`"still"` 关闭动态 |
| `showHelp` / `showZoom` / `showFit` / `showFullscreen` | `true` | 分别控制右下角帮助（?）、缩放（-/+）、完整适配、全屏按钮；全部关闭时自动隐藏底栏 |
| `showLegend` | `true` | 控制左下角图例显示 |
| `showMotion` / `showExport` / `showSearch` | `false` | 分别控制动态、导出（SVG/PNG）、节点搜索入口 |
| `showTitle` / `showTheme` / `showPreset` / `showNotes` / `showIndex` | `false` | 控制大标题、主题切换、皮肤切换、说明卡片与节点索引 |
| `interaction` | `"cooperative"` | 兼顾文章滚动；`"full"` 完整交互；`"none"` 禁用图表交互 |
| `loading` | `"lazy"` | 接近视口时加载；`"eager"` 立即加载 |
| `locale` | 使用图表语言 | 支持 `"zh-CN"`、`"en"` 等 8 种内置语言包 |

## 主题与皮肤

- **Mist (`colorTheme: "mist"`)**：自动读取宿主 `--card-bg`、`--tw-prose-body`、`--primary`、`--tw-prose-captions`、`--line-divider`。
- **Meadow（暖野奶油） (`colorTheme: "meadow"`)**：提供暖奶油浅色（`#FAF7EC`）与暖可可深色（`#231F1C`）双模式，配套薄荷绿、鼠尾草绿、薰衣草紫与蜂蜜琥珀语义色板，兼容 `theme: "light" | "dark" | "auto"`。
- **自定义颜色 (`colors`)**：可传入十六进制色值或 `var(...)`，优先级高于命名皮肤。

## 移动端触控与协同滚动

- **未放大时（默认适应视口）**：画布使用 `touch-action: pan-y`，单指上下滑动直接滚动文章正文，不会被整屏图表锁死。
- **双指缩放与平移**：双指捏合可直接缩放并同步平移图表，不触发浏览器整页缩放。
- **放大后单指平移（例如放大到 200%）**：缩放倍率高于初始适配或进入全屏后，自动开启单指平移；拖拽节点时会自动区分「轻点选中节点」与「拖动平移画布」，不会在移动后误触节点详情。
- **小屏高度约束**：宽度不超过 760px 的屏幕默认限制内嵌画布最大高度为 `68dvh`，保留文章上下滑动抓手。

## JSON 与 schema 支持

| `diagram_type` | 支持的 `schema_version` |
| --- | --- |
| `architecture` | 1 |
| `workflow` | 1、2 |
| `sequence` | 1 |
| `dataflow` | 1 |
| `lifecycle` | 3 |
| `erd` | 1 |
| `class` | 1 |
| `tree` | 1 |
| `timeline` | 1 |
| `waterfall` | 1 |

## 0.2.0 更新说明

- 同步上游 Archify `v3.3.5` 图表展示内核，新增 `erd`、`class`、`tree`、`timeline`、`waterfall` 5 种图表类型（合计 10 种）、自动布局与连线优化、Semantic Passport、钻取视图及 8 种语言包，剔除与图表展示无关的 Agent / Explainer 模块。
- 修复移动端触控交互：支持放大后单指平移、双指捏合缩放、节点轻点与平移消歧，以及不锁死文章滚动的协同滚动策略。
- 新增 `meadow`（Meadow 暖野）浅色/深色皮肤。
- 保留 `embed/0.1.0/` 与 `runtime/0.1.0/` 原样冻结，旧文章无需修改即可继续访问。

代码适用 [MIT](LICENSE)，JetBrains Mono 适用 [SIL OFL 1.1](JetBrainsMono-OFL.txt)。第三方许可详见根目录 [LICENSE](../../LICENSE)。
