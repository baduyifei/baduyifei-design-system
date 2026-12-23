# Baduyifei Design System v0.1.0
日期：2026-12-22（北京时间）
作者：八度易飞

## 范围
服务个人网站的五个核心模块。简约、克制、纯粹、精致、秩序。功能优先、避免装饰性堆叠。独立展示站；未修改既有网站。

三个文件：index.html（展示与交互）、theme.css（唯一设计变量来源及样式）、DESIGN.md（规范和版本）。不引入构建工具与组件框架。

## 1. 色彩 Color
原始变量按 neutral、red、green、amber、blue、purple 分组（23 个候选值，深浅共用）。

原始色不随模式变化。

语义变量：bg、surface、surface-subtle、text、muted、border、accent、accent-hover、accent-soft、on-accent、success、warning、info、violet。

使用 var(--accent) 等语义变量，不在产品中散布 HEX。

浅色暖白 #FAF9F5、墨灰 #34322D、强调红 #9F332E；

深色背景 #191917、正文 #F0EFEB、强调 #E9948B。

具体值以 theme.css 为准。

禁用状态降低透明度；

键盘焦点使用 accent；

颜色不能作为唯一状态信号。
切换：在 html 上设置 data-theme="light" 或 "dark"。

色板可点击复制。

## 2. 字体 Typography
系统字体：-apple-system, BlinkMacSystemFont, Helvetica Neue, PingFang SC, Noto Sans SC, sans-serif。代码：ui-monospace, SFMono-Regular, Menlo, Consolas, monospace。
H1 32px/700；H2 24px/600；H3 20px/600；H4 18px/600；H5 16px/600；H6 14px/600；标题行高 1.3。正文 16px/400/1.75；小字 14px/400/1.75；图注 12px/400/1.5；常规字间距 0。展示站的封面大标题是专用样式，非通用正文 H1。

## 3. 内容排版 Content
用语义 HTML 结构；支持 H1–H6、正文、粗斜体、删除线、链接（下划线及悬停）、无序/有序/任务列表、引用、行内代码、代码块、表格、图像、图注、分割线。引用用强调色左边框；代码块用次级背景；段落间距 16px。

## 4. 布局 Layout & Spacing
基础尺度 4/8/12/16/24/32/48/64px。文章最大宽度 720px；普通页面最大宽度 960px；移动横向边距 20px。区块 24px，章节 48px。圆角 4px；边框 1px。小屏单列、表格内容自然换行，代码横向滚动。

## 5. 组件 Components
导航、按钮（主要、次要、悬停、焦点、禁用）、标签、文章列表、卡片、分割线、页脚。按钮最小高度 40px，使用 .btn / .btn.primary；标签 .tag / .tag.accent；卡片 .card。只在必要处使用卡片及细边框，无大面积阴影。

## 应用与扩展
将 theme.css 的原始变量和语义变量复用到个人站，保留同一命名。

展示页专用布局置于 CSS 的 Showcase 注释后，迁移时可排除。

未来如需 Obsidian 适配，将 --bg 等映射为 Obsidian 对应 CSS 变量；

Markdown 编辑器沿用内容组件；原生应用通过人工/脚本映射生成平台变量。

第一版无需额外 JSON 或构建工具。

## CHANGELOG
### v0.1.0 — 2026-12-22
- 建立五个核心视觉模块和 CSS 设计变量；提供交互色板、深浅模式、排版样张与基础组件。
- 增加下载入口和后续平台扩展说明。
- 初始候选规范，待现有个人网站真实验证后再调整。

## v0.2.0 · Stage 01 — Initial Color Palette

历史代表时间：2026-12-23 11:24:27 UTC+8。

本阶段在 v0.1.0 基础上探索新的初始色彩体系，
以四个核心色值作为设计锚点。

| Token | 中文 | English | HEX |
|---|---|---|---|
| `--palette-orange` | 橙色 | Orange | `#D97757` |
| `--palette-green` | 绿色 | Green | `#788C5D` |
| `--palette-blue` | 蓝色 | Blue | `#6A9BCC` |
| `--palette-purple` | 紫色 | Purple | `#9B8BC7` |

保留原有基础色板、语义色映射、排版、布局及组件规范。

本阶段不代表 v0.2.0 最终版本。
Token 命名及代码实现为后续整理形成。

## v0.2.0 · Stage 02 — Minimal Color Architecture

历史代表时间：2026-12-23 11:35:59 UTC+8。

### Architecture

- 8 个基础中性色角色。
- 9 种强调色，每种包含 Soft / Deep 两个变体。
- 中性色提供 Light / Dark 两套映射。
- 共 34 条色彩映射记录。
- 5 条已确认色值，29 条参考重建值。

### Neutral Colors

| Role | Light | Evidence | Dark | Evidence |
|---|---|---|---|---|
| `bg` | `#F8F8F7` | Confirmed | `#292824` | Reconstructed |
| `bg-2` | `#EFEFEC` | Reconstructed | `#33322E` | Reconstructed |
| `ui` | `#E3E2DE` | Reconstructed | `#3E3D38` | Reconstructed |
| `ui-2` | `#D5D4CF` | Reconstructed | `#4C4A45` | Reconstructed |
| `ui-3` | `#C4C2BC` | Reconstructed | `#5E5C55` | Reconstructed |
| `tx-3` | `#9B9992` | Reconstructed | `#85827A` | Reconstructed |
| `tx-2` | `#706E68` | Reconstructed | `#C4C2BC` | Reconstructed |
| `tx` | `#292824` | Reconstructed | `#EFEFEC` | Reconstructed |

### Accent Colors

| Color | Soft | Evidence | Deep | Evidence |
|---|---|---|---|---|
| red | `#C76B6B` | Reconstructed | `#A04747` | Reconstructed |
| orange | `#D97757` | Confirmed | `#A54D32` | Reconstructed |
| yellow | `#C9AC68` | Reconstructed | `#8A6B29` | Reconstructed |
| green | `#788C5D` | Confirmed | `#52683B` | Reconstructed |
| cyan | `#6E9E96` | Reconstructed | `#39736B` | Reconstructed |
| blue | `#6A9BCC` | Confirmed | `#376C9F` | Reconstructed |
| purple | `#9B8BC7` | Confirmed | `#6E5B9E` | Reconstructed |
| magenta | `#C58FA6` | Reconstructed | `#995573` | Reconstructed |
| brown | `#A2846B` | Reconstructed | `#795C44` | Reconstructed |

### Implementation Boundary

- 本阶段保留创始版本原有语义色和组件样式。
- 新架构作为独立色板及主题预览提供。
- `--bds-color-*` 为色彩 Design Tokens 的命名前缀。
- 参考重建值主要依据相邻后续版本。
- 不将参考重建值冒充为原始历史色值。
- 尚未引入后续版本的九角色编号及正式色彩名称。

## v0.3.0 — Dual-theme Color Architecture

历史代表时间：2026-12-23 11:36:00 UTC+8。

### Architecture

- 9 个基础中性色角色。
- Background / Interface / Text 各 3 个角色。
- 9 种强调色，每种包含 Soft / Deep 两个变体。
- 36 条色彩映射记录。
- 每个主题提供 27 个语义色映射。

### Neutral Colors

| Role | Light | Dark |
|---|---|---|
| `bg-1` | `#F8F8F7` | `#292824` |
| `bg-2` | `#EFEFEC` | `#33322E` |
| `bg-3` | `#E8E7E3` | `#393833` |
| `ui-1` | `#E3E2DE` | `#3E3D38` |
| `ui-2` | `#D5D4CF` | `#4C4A45` |
| `ui-3` | `#C4C2BC` | `#5E5C55` |
| `tx-3` | `#9B9992` | `#85827A` |
| `tx-2` | `#706E68` | `#C4C2BC` |
| `tx-1` | `#292824` | `#EFEFEC` |

### Accent Colors

| Color | Soft | Deep |
|---|---|---|
| red | `#C76B6B` | `#A04747` |
| orange | `#D97757` | `#A54D32` |
| yellow | `#C9AC68` | `#8A6B29` |
| green | `#788C5D` | `#52683B` |
| cyan | `#6E9E96` | `#39736B` |
| blue | `#6A9BCC` | `#376C9F` |
| purple | `#9B8BC7` | `#6E5B9E` |
| magenta | `#C58FA6` | `#995573` |
| brown | `#A2846B` | `#795C44` |

### Semantic Mapping

- Light：强调色主要映射使用 Deep，次级映射使用 Soft。
- Dark：强调色主要映射使用 Soft，次级映射使用 Deep。
- tx-1 为主要文字，tx-3 为弱化文字。
- 尚未引入 v0.6.0 的文字角色编号反转。

### Implementation Boundary

- 使用独立的 bds-v03 命名空间。
- 保留此前历史色板及原有主题样式。
- 新语义映射应用于 v0.3.0 展示区。
- 全站旧组件迁移不在本次重建范围内。
- 原始完整源码尚未找回。

## v0.4.0 — Accent Color Naming

历史代表时间：2026-12-23 13:33:00 UTC+8。

### Official Accent Color Names

| Identifier | 中文名称 | English Name | Soft | Deep |
|---|---|---|---|---|
| `red` | 朱砂红 | Cinnabar Red | `#C76B6B` | `#A04747` |
| `orange` | 陶土橙 | Terracotta Orange | `#D97757` | `#A54D32` |
| `yellow` | 燕麦黄 | Oat Yellow | `#C9AC68` | `#8A6B29` |
| `green` | 苔藓绿 | Moss Green | `#788C5D` | `#52683B` |
| `cyan` | 雾松青 | Mist Pine Teal | `#6E9E96` | `#39736B` |
| `blue` | 雾霭蓝 | Mist Blue | `#6A9BCC` | `#376C9F` |
| `purple` | 薰衣草紫 | Lavender Purple | `#9B8BC7` | `#6E5B9E` |
| `magenta` | 蔷薇粉 | Rose Pink | `#C58FA6` | `#995573` |
| `brown` | 咖啡棕 | Coffee Brown | `#A2846B` | `#795C44` |

### Naming Principles

- 建立九个强调色的正式中英文名称。
- 正式名称用于设计规范与色彩展示。
- 保留 v0.3.0 的工程标识及底层 Token。
- Soft / Deep 色值保持不变。
- Light / Dark 语义映射保持不变。
- 基础中性色命名不属于本阶段范围。

### Implementation Boundary

- 新增强调色命名展示区。
- 继续使用 bds-v03 色彩 Token。
- 不创建新的底层色彩值。
- 不修改任何既有 HEX。
- 原始完整源码尚未找回。
- 当前实现依据历史命名记录重建。

---

## BDS v0.5.0 — Neutral Color Naming

历史代表时间：2026-12-23T13:45:00+08:00

正式确定 15 个基础中性色名称。

| 中文名称 | English Name | HEX |
|---|---|---|
| 微暖白 | Warm White | `#F8F8F7` |
| 素纸白 | Paper White | `#EFEFEC` |
| 陶泥白 | Clay White | `#E8E7E3` |
| 薄雾灰 | Mist Gray | `#E3E2DE` |
| 亚麻灰 | Linen Gray | `#D5D4CF` |
| 砂岩灰 | Sandstone Gray | `#C4C2BC` |
| 烟尘灰 | Ash Gray | `#9B9992` |
| 浮尘灰 | Dust Gray | `#85827A` |
| 石墨灰 | Graphite Gray | `#706E68` |
| 岩石灰 | Stone Gray | `#5E5C55` |
| 深烟灰 | Deep Smoke Gray | `#4C4A45` |
| 深砾灰 | Dark Gravel Gray | `#3E3D38` |
| 深石灰 | Dark Stone Gray | `#393833` |
| 深墨灰 | Deep Ink Gray | `#33322E` |
| 炭墨黑 | Charcoal Black | `#292824` |


### Historical Constraints

- 保留 v0.4.0 的九个强调色正式名称。
- 保留全部历史 HEX 与已有 Design Tokens。
- 保留 v0.3.0 的历史文字角色语义。
- 不提前引入 v0.6.0 的九角色收敛方案。
- 本版本依据早期设计记录整理形成。
