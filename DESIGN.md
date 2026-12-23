# Baduyifei Design System v0.8.0

Minimum Viable Design System · 最小可行设计系统

Humanistic Minimalism · 人文极简主义

## 1. Color / 色彩（已定稿）

9 个中性色角色 + 9 个强调色相。每个中性色具有 Light / Dark 映射，每个强调色具有 Soft / Deep 变体。每主题 27 个 CSS 色彩令牌，33 个独立 HEX 值。中性色不额外定义原始变量。浅色主题由浅到深，深色主题由深到浅，编号始终一致。

| Token | 功能 | Light | Dark |
|---|---|---|---|
| bg-1 | 主背景 | 微暖白 / Warm White `#F8F8F7` | 炭墨黑 / Charcoal Black `#292824` |
| bg-2 | 次级背景 | 素纸白 / Paper White `#EFEFEC` | 深墨灰 / Deep Ink Gray `#33322E` |
| bg-3 | 三级背景 | 陶泥白 / Clay White `#E8E7E3` | 深石灰 / Dark Stone Gray `#393833` |
| ui-1 | 默认界面 | 薄雾灰 / Mist Gray `#E3E2DE` | 深砾灰 / Dark Gravel Gray `#3E3D38` |
| ui-2 | 次级界面 | 亚麻灰 / Linen Gray `#D5D4CF` | 深烟灰 / Deep Smoke Gray `#4C4A45` |
| ui-3 | 三级界面 | 砂岩灰 / Sandstone Gray `#C4C2BC` | 岩石灰 / Stone Gray `#5E5C55` |
| tx-1 | 弱化文字 | 烟尘灰 / Ash Gray `#9B9992` | 浮尘灰 / Dust Gray `#85827A` |
| tx-2 | 次要文字 | 石墨灰 / Graphite Gray `#706E68` | 砂岩灰 / Sandstone Gray `#C4C2BC` |
| tx-3 | 主要文字 | 炭墨黑 / Charcoal Black `#292824` | 素纸白 / Paper White `#EFEFEC` |

| Token | 名称 | Soft | Deep |
|---|---|---|---|
| red | 朱砂红 / Cinnabar Red | `#C76B6B` | 深朱砂红 / Deep Cinnabar Red `#A04747` |
| orange | 陶土橙 / Terracotta Orange | `#D97757` | 深陶土橙 / Deep Terracotta Orange `#A54D32` |
| yellow | 燕麦黄 / Oat Yellow | `#C9AC68` | 深燕麦黄 / Deep Oat Yellow `#8A6B29` |
| green | 苔藓绿 / Moss Green | `#788C5D` | 深苔藓绿 / Deep Moss Green `#52683B` |
| cyan | 雾松青 / Mist Pine Teal | `#6E9E96` | 深雾松青 / Deep Mist Pine Teal `#39736B` |
| blue | 雾霭蓝 / Mist Blue | `#6A9BCC` | 深雾霭蓝 / Deep Mist Blue `#376C9F` |
| purple | 薰衣草紫 / Lavender Purple | `#9B8BC7` | 深薰衣草紫 / Deep Lavender Purple `#6E5B9E` |
| magenta | 蔷薇粉 / Rose Pink | `#C58FA6` | 深蔷薇粉 / Deep Rose Pink `#995573` |
| brown | 咖啡棕 / Coffee Brown | `#A2846B` | 深咖啡棕 / Deep Coffee Brown `#795C44` |

浅色主题主强调色使用 Deep，深色主题使用 Soft；`-2` 使用另一变体。色名是自主品牌名称。

## 2. Typography / 字体排版（建议基线）
系统无衬线字体，代码使用系统等宽字体。字号 12/14/16/20/28/40px；正文行高 1.7，标题 1.2。正文使用 tx-3，辅助文字 tx-2；tx-1 不用于必要阅读信息。

## 3. Spacing / 间距（建议基线）
4px 基础单位，尺度 4/8/12/16/24/32/48/64px。组件内优先 8–16px，区块间优先 24–48px。

## 4. Shape / 形状（建议基线）
圆角 0/4/8/12px 与胶囊形；边框 1px；默认不使用阴影。装饰分隔线可用 ui-2，必要控件边界用 tx-2。

### Radius Tokens / 圆角令牌

| Token | 数值 | 用途 |
|---|---:|---|
| `--radius-none` | 0px | 无圆角 |
| `--radius-sm` | 4px | 小圆角 |
| `--radius-md` | 8px | 中圆角 |
| `--radius-lg` | 12px | 大圆角 |
| `--radius-full` | 999px | 完全圆角 |

统一通过 Radius Tokens 管理圆角。
无需圆角的组件使用 `--radius-none`。
原有四个圆角等级保持不变。

## 5. Components / 基础组件（建议基线）
按钮（主、次、禁用、焦点）、链接、输入框、卡片、分隔线。主按钮使用 tx-3/bg-1；键盘焦点可见。错误状态需同时提供文字，不能只靠颜色。组件示例不是完整生产级组件库。

## 6. Elevation / 层级与阴影

采用独立 Elevation Tokens，深浅主题共用阴影参数。

共享阴影基色：炭墨黑 Charcoal Black，`#292824`，
RGB(41, 40, 36)。

| Token | Value |
|---|---|
| `--elevation-shadow-rgb` | `41, 40, 36` |
| `--shadow-none` | `none` |
| `--shadow-sm` | `0 1px 2px rgba(var(--elevation-shadow-rgb), 0.06)` |
| `--shadow-md` | `0 2px 8px rgba(var(--elevation-shadow-rgb), 0.12)` |
| `--shadow-lg` | `0 4px 12px rgba(var(--elevation-shadow-rgb), 0.15)` |

默认不使用阴影；需要表达层级时引用相应 Token。
使用 `rgba()`，不依赖 `color-mix()`。

## 使用方式
将 index.html 与 theme.css 放在同一目录，浏览器打开 index.html；无需服务器或依赖。应用通过 data-theme="light" 或 "dark" 切换。旧版 tx-1 与 tx-3 必须互换引用（破坏性变更）。

## 验收限制
颜色与命名已定稿；字体、间距、形状、组件为本次建议值。尚未进行完整 WCAG 审核、跨浏览器测试或现有项目迁移。tx-1 不满足普通文字 AA 对比度要求；强调色使用前需检查实际前景/背景组合。
