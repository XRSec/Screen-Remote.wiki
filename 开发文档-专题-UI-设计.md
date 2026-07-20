# UI 设计

这一页是 UI 设计专题入口，目标是把卡片、圆角、主题、复用组件和 iOS 风格方案统一到一个可执行规则里。

核心结论：当前项目不需要推翻现有 Compose 结构，应保留 `DialogPage`、section/card、row、selector 子窗口体系，把 iOS 原型里稳定的密度、圆角、灰阶、分割线和字体层级沉淀为 token。

## 先看结论

- UI 改造优先改 token 和共享组件，不要在页面里继续散落 `dp`、`sp`、颜色和圆角。
- 设置页的 section/card 是当前卡片风格的重要参考，应作为其他工具页的统一方向。
- 深色模式和浅色模式必须同时看，不能只在单一主题下调样式。
- 下拉框、窗口头部、按钮、输入框、背景颜色都应该从设计系统入口取值。

## 卡片设计

卡片风格应接近 iOS Settings 的低装饰分组，而不是高阴影 Material Card。

规则：

- 卡片圆角优先使用 `IosDesignTokens.cardCornerRadius`。
- 分割线使用低透明度，不做强边框。
- section title 弱化，承担说明和分组语义。
- 设置页的 section/card 是复用参考，不要每个页面重新定义卡片骨架。

参考：

1. [iOS 风格设计方案](开发文档-设计-iOS-风格设计方案)
2. [iOS Prototype Session/Edit Page Analysis](开发文档-研究-iOS-Prototype-Session-Edit-Page-Analysis)
3. [iOS Prototype Window And Sizing Analysis](开发文档-研究-iOS-Prototype-Window-And-Sizing-Analysis)
4. [工程规则](开发文档-规范-工程规则)

## 主题设计

主题的核心不是换色，而是保持层级稳定：

- 页面背景。
- dialog 背景。
- header 背景。
- card 背景。
- divider。
- 主要文字。
- 辅助文字。
- 强调色。

浅色模式：

- 背景使用白或非常浅灰。
- card 保持近白。
- divider 轻，不喧宾夺主。
- 强调色只用于可操作动作。

深色模式：

- 背景使用接近黑色的深灰。
- card 和 dialog 使用分层深灰。
- divider 低对比。
- 文字层级靠透明度和灰阶区分。

## 复用框架

优先复用这些组件与 token：

- 窗口：`DialogPage`、`DialogContainer`、`DialogHeader`。
- 行：会话表单 row、设置 row。
- 输入：会话输入框组件。
- 开关：`IOSSwitch`。
- 下拉和选择：selector 子窗口；纵向参数选择器的交互与边界见 [会话参数选择器](开发文档-指南-会话参数选择器)。
- 颜色与尺寸：`AppColors`、`AppDimens`、`AppTextSizes`、`IosDesignTokens`。

复用规则：

- 页面不要直接引入默认 Material 风格组件，除非项目内没有同类组件。
- 新增控件先判断能否变成共享组件。
- 背景颜色和按钮颜色不要在业务页面硬编码。
- header 左右 action slot 保持对称，避免不同弹窗节奏不一致。

## iOS 风格设计方案

完整方案见 [iOS 风格设计方案](开发文档-设计-iOS-风格设计方案)。

这份方案已经把项目文档里的 iOS 原型分析、窗口尺寸分析、资源映射和代码审计合并成落地规则。它是后续 UI 改造的主要依据。

## 验收清单

- 卡片、圆角、输入框、按钮都来自 token。
- 设置页、会话编辑页、配对页视觉密度一致。
- 浅色和深色模式都可读。
- 下拉框和子窗口不再各自发明一套样式。
- 页面改造没有破坏当前 `DialogPage` 结构。
