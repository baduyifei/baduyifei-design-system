# BDS Changelog

## [v0.8.0] — 2026-12-23

### Added

- 新增 `--radius-none: 0px` 圆角令牌。
- 将无圆角正式纳入 Radius Tokens 规范。
- 圆角展示区新增 0px 示例。

### Changed

- 圆角令牌由四级扩展为五级。

### Unchanged

- 保留 4px、8px、12px、999px 圆角等级。
- 保留现有 Elevation Tokens 与阴影等级。
- 保留现有色彩、字体、间距及主题映射。

## [v0.7.0] — 2026-12-23

### Added

- 新增 Elevation System（层级与阴影系统）。
- 新增共享阴影基色 Token：`--elevation-shadow-rgb`。
- 新增四级阴影 Token：`--shadow-none`、`--shadow-sm`、`--shadow-md`、`--shadow-lg`。
- 深浅主题共用阴影参数，使用 `rgba()` 实现。

### Unchanged

- 原有色彩、字体、间距、圆角及主题映射保持不变。
- 原有组件样式保持不变。

## [v0.6.0] — 2026-12-23

### Added

- 建立完整的最小可行设计系统。
- 建立 Color、Typography、Spacing、Shape、Components 五个核心模块。
- 建立字体、间距、形状及基础组件的建议基线。
- 提供完整的双主题设计规范展示站及交互色板。

### Changed

- 基础中性色统一为 9 个角色。
- 统一采用 bg-1～3、ui-1～3、tx-1～3 编号。
- tx-1 调整为弱化文字。
- tx-3 调整为主要文字。
- 中性色采用 Light / Dark 双主题映射。

### Breaking Changes

- tx-1 与 tx-3 的语义角色互换，旧版引用需要同步迁移。

### Unchanged

- 保留 9 个强调色类别及其正式中英文名称。
- 保留历史色彩 HEX 值。
- 保留 Soft / Deep 双变体及双主题映射机制。


## [v0.5.0] — 2026-12-23
### Added

- 正式确定 15 个基础中性色中英文名称。
- 新增 Neutral Color Naming 展示区及色值复制功能。
- 新增中性色命名规范。

### Unchanged

- 全部色彩 HEX 保持不变。
- 九个强调色名称保持不变。
- 现有 Design Tokens 与主题映射保持不变。

## [v0.4.0] — 2026-12-23
### Added

- 建立九个强调色的正式中英文名称。
- 朱砂红 / Cinnabar Red。
- 陶土橙 / Terracotta Orange。
- 燕麦黄 / Oat Yellow。
- 苔藓绿 / Moss Green。
- 雾松青 / Mist Pine Teal。
- 雾霭蓝 / Mist Blue。
- 薰衣草紫 / Lavender Purple。
- 蔷薇粉 / Rose Pink。
- 咖啡棕 / Coffee Brown。
- 新增正式命名展示区及 18 个可复制色块。

### Unchanged

- 9 个基础中性色角色。
- 9 个强调色类别。
- 36 条色彩映射。
- 每主题 27 个语义映射。
- 全部 HEX 和底层色彩 Token。
- Light / Dark 双主题映射规则。
- tx-1 为主要文字，tx-3 为弱化文字。

## [v0.3.0] — 2026-12-23
### Added

- 新增 bg-3 三级背景角色。
- 建立 9 个基础中性色角色及双主题映射。
- 建立 36 条色彩映射。
- 建立每主题 27 个语义色映射。
- 新增九角色双主题色彩架构展示区。

### Changed

- bg 统一编号为 bg-1。
- ui 统一编号为 ui-1。
- tx 统一编号为 tx-1。
- 保持 tx-1 为主要文字，tx-3 为弱化文字。

## [v0.2.0] — 2026-12-23
### Stage 01 — Initial Color Palette

#### Added

- 建立初始色彩探索体系。
- 引入四个核心色值：#D97757、#788C5D、#6A9BCC、#9B8BC7。
- 新增四个独立色彩 Token。
- 在设计规范展示站新增初始色板。
- 补充对应设计规范。

### Stage 02 — Minimal Color Architecture

#### Added

- 建立 8 个基础中性色角色。
- 建立 Light / Dark 中性色映射。
- 建立 9 组 Soft / Deep 强调色。
- 新增独立的最小色彩架构展示区。
- 新增 34 条色彩映射。

#### Changed

- 将当前展示站版本标识更新为 BDS v0.2.0。

## [v0.1.0] — 2026-12-22
### Added

- 创立 Baduyifei Design System。
- 建立五个核心模块：
  - Color / 色彩
  - Typography / 字体
  - Content Styling / 内容排版
  - Layout & Spacing / 布局与间距
  - Components / 基础组件
- 建立 23 个原始色彩变量及 14 个语义色。
- 建立浅色与深色主题。
- 提供独立设计规范展示站及交互色板。
- 提供独立 CSS 与设计规范文档。
