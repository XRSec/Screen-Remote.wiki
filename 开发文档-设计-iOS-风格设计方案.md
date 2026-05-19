# iOS 风格设计方案

这一页是 Screen Remote 的 iOS 风格落地方案。它整理自现有 iOS 原型分析、代码审计、窗口尺寸分析和资源映射文档，用于指导后续 UI 改造、代码评审和设计 token 收口。

核心结论：当前项目不应该逐像素复刻 iOS 原型，而应该保留现有 Android / Compose 的窗口、section、row 和子弹窗结构，把 iOS 原型中稳定的表单密度、灰阶层级、圆角、边框、字体和远控工具层 token 注入到现有设计系统里。

## 设计目标

- 让会话编辑、设置、配对、日志、管理页等工具型页面形成统一的 iOS 风格。
- 让 iOS 风格由 token 和共享组件驱动，而不是继续散落 `dp`、`sp`、圆角和颜色字面量。
- 保留当前 Compose 工程已经稳定的 `DialogPage`、section/card、row、selector 子窗口体系。
- 让远控页底部工具层使用更接近 iOS 原型的低饱和、黑色半透明、轻量图标风格。
- 为后续代码评审提供明确标准：改 UI 时优先改 token 和共享骨架，不先复制样式。

## 不做什么

- 不把所有弹窗强行改成全屏 iOS 导航页。
- 不删除当前 section/card/row 结构，只降低 Material 感。
- 不因为 iOS 原型没有帮助图标，就移除当前项目的帮助入口。
- 不机械照搬 iOS 系统弹窗尺寸；Android/Compose 的窗口壳仍由项目自己的组件负责。
- 不为了“更像 iOS”继续拆出大量只有视觉转发意义的小包装组件。

## 当前基础

项目已经有可复用基础，不是从零开始：

- [IosDesignTokens.kt](https://github.com/XRSec/Screen-Remote/blob/main/Screen-Remote/app/src/main/java/com/screen/remote/android/core/common/constants/IosDesignTokens.kt)：iOS 风格尺寸、圆角、间距和透明度 token。
- [AppDimens.kt](https://github.com/XRSec/Screen-Remote/blob/main/Screen-Remote/app/src/main/java/com/screen/remote/android/core/common/constants/AppDimens.kt)：已把窗口、行高、卡片等常用尺寸代理到 `IosDesignTokens`。
- [AppColors.kt](https://github.com/XRSec/Screen-Remote/blob/main/Screen-Remote/app/src/main/java/com/screen/remote/android/core/common/constants/AppColors.kt)：浅色 / 深色模式颜色基础。
- [AppTextSizes.kt](https://github.com/XRSec/Screen-Remote/blob/main/Screen-Remote/app/src/main/java/com/screen/remote/android/core/common/constants/AppTextSizes.kt)：文字尺寸基础。
- [CommonDialogComponents.kt](https://github.com/XRSec/Screen-Remote/blob/main/Screen-Remote/app/src/main/java/com/screen/remote/android/core/designsystem/component/CommonDialogComponents.kt)：`DialogPage`、`DialogContainer`、`DialogHeader` 等窗口骨架。
- [SessionDialogRows.kt](https://github.com/XRSec/Screen-Remote/blob/main/Screen-Remote/app/src/main/java/com/screen/remote/android/feature/session/ui/component/SessionDialogRows.kt)：会话表单 row 骨架。
- [SessionDialogTextFields.kt](https://github.com/XRSec/Screen-Remote/blob/main/Screen-Remote/app/src/main/java/com/screen/remote/android/feature/session/ui/component/SessionDialogTextFields.kt)：会话输入行和右对齐输入策略。
- [SettingsComponents.kt](https://github.com/XRSec/Screen-Remote/blob/main/Screen-Remote/app/src/main/java/com/screen/remote/android/feature/settings/ui/SettingsComponents.kt)：设置页 section、row、divider 等共享结构。

当前主要问题不是“没有设计系统”，而是设计系统还没有成为所有页面的唯一事实来源。

## 视觉原则

### 工具型而非装饰型

iOS 原型整体是工具型配置页：白 / 黑 / 灰为主，装饰少，依靠边框、透明度、留白和控件密度建立层级。

落地到当前项目时，应优先控制：

- 背景灰阶
- divider 透明度
- row 高度
- 输入框边框和圆角
- icon 视觉重量
- section/card 的背景强度

### 固定高度，宽度自适应

iOS 原型里的 `40pt` 输入框高度是固定逻辑尺寸，不随小屏自动缩小。小屏策略是：

- 控件高度固定
- 宽度跟父容器变窄
- 页面可滚动
- 键盘出现时滚动避让

Android/Compose 侧应继续使用固定核心控件高度，不要为小屏单独缩成另一套行高。

### 保留工程结构，迁移视觉 token

原型是全屏导航页 + `UIScrollView` + 垂直表单；当前项目是 `DialogPage` + 自定义 header + section/card + 多个子窗口。

最稳方案是：

- 保留当前 `DialogPage`
- 保留 section/card
- 保留帮助 icon 和 trailing action
- 迁移 iOS 表单 token
- 降低 Material 风格的背景、阴影和强调色存在感

## Token 方案

### 表单与窗口尺寸

| 语义 | 推荐值 | 当前落点 |
|---|---:|---|
| 核心表单行高 | `40.dp` | `IosDesignTokens.formRowHeight` |
| 按钮高度 | `45.dp` | 建议补充明确 token |
| Dialog header 高度 | `50.dp` | `IosDesignTokens.dialogHeaderHeight` |
| 输入框圆角 | `5.dp` | 建议补充 `formFieldCornerRadius` |
| 按钮圆角 | `6.dp` | 建议补充 `formButtonCornerRadius` |
| Dialog 圆角 | `8.dp` | `IosDesignTokens.dialogCornerRadius` |
| 卡片圆角 | `12.dp` | `IosDesignTokens.cardCornerRadius` |
| 主水平 gutter | `15.dp` 优先，当前可兼容 `16.dp` | `standardHorizontalPadding` |
| 紧凑行内 padding | `10.dp` | `compactHorizontalPadding` |
| 表单主间距 | `12.dp` / `15.dp` | `compactSpacing` / `standardSpacing` |
| 分割线透明度 | `0.3f` | `IosDesignTokens.dividerAlpha` |

### 字体层级

| 语义 | 推荐值 |
|---|---:|
| 导航 / dialog 标题 | `17sp` |
| 表单主标签 | `16sp` |
| 输入内容 | `15sp` 到 `16sp` |
| 二级说明 | `14sp` |
| 辅助说明 / 底栏标签 | `13sp` |

长期建议以 `MaterialTheme.typography` 作为一线入口，`AppTextSizes` 只保留兼容或少量特殊值，避免字体系统出现两个同等入口。

### 颜色与层级

浅色模式：

- 页面背景：白或非常浅灰。
- dialog 背景：浅灰，但避免过重。
- header 背景：接近 iOS `systemGray6`。
- card 背景：白或近白。
- divider：低透明度浅灰。
- 主要文字：黑 / 深灰。
- 辅助文字：灰。
- 强调色：保留 `iOSBlue`，但只用于可操作文字、返回、确认等明确动作。

深色模式：

- 页面背景：接近 `rgb(0.1, 0.1, 0.1)`。
- dialog / card：分层深灰。
- divider：低对比深灰。
- 主要文字：近白。
- 辅助文字：浅灰。

远控工具层：

- 画面背景：黑。
- 底部菜单栏：`rgba(0, 0, 0, 0.85)`。
- 长按提示条：半透明白。
- 图标和文字：白 / 灰，避免高饱和强调色。

## 组件策略

### Dialog

当前 `DialogPage` 是项目窗口体系主入口，应继续保留。

改造重点：

- header 继续模拟 iOS navigation bar，但降低自定义感。
- header 背景用浅灰 / 深灰分层，避免强 Material surface 感。
- 标题居中，左右 action slot 保持对称。
- 内容区默认可滚动，避免小屏压缩控件。
- `IOSAlertDialog` 继续作为系统 alert 风格窗口，不和常规 `DialogPage` 混用。

### Form Row

`SessionDialogRows.kt` 和 `SettingsComponents.kt` 应成为 row 风格主入口。

规则：

- 行高优先使用 `IosDesignTokens.formRowHeight`。
- label、help、trailing action 的宽度策略保持稳定，避免不同页面右侧值跳动。
- 帮助 icon 保留，但降低视觉重量，不抢标题注意力。
- arrow / trailing icon 使用低存在感灰色。
- row 内 padding 不在页面里重新定义。

### Text Field

输入行应围绕 `SessionDialogTextFields.kt` 收口。

规则：

- 高度固定。
- 右对齐输入保留 cursor gap，这是 Android 文本渲染补偿，不应为了贴原型删除。
- 输入框圆角、边框、内容 inset 需要 token 化。
- placeholder 使用低对比灰色。
- 错误态只改变必要边框 / 文案颜色，不引入过强视觉噪音。

### Section / Card

当前项目比 iOS 原型多了 section/card，这是工程上合理的增强。

改造重点：

- 不删除 section/card。
- 降低 card 背景和 divider 的存在感。
- section title 弱化，接近 iOS Settings 的说明标签。
- 分割线保持轻，不做强边框卡片。

### Switch

`IOSSwitch` 的 `51 x 31dp` 方向正确，建议保留。

注意点：

- 不再为普通开关新增第二套外观。
- 开关行标题和开关之间保持稳定间距。
- 开关状态色要和浅色 / 深色模式一致。

### Remote Menu

远控底部工具层可以更接近 iOS 原型。

规则：

- 底部菜单栏高约 `80.dp`。
- 长按提示条高约 `60.dp`。
- 菜单背景使用黑色高透明度。
- 图标资源优先使用已映射的 `ic_toolbar_*` 和 `ic_action_*`。
- 常规系统语义图标可使用 Android vector；远控 chrome 可使用 iOS 提取资源。

## 页面落地策略

### 会话编辑

会话编辑是第一优先级。

原因：

- 页面复杂度高。
- 表单、开关、选择器、帮助 icon、子窗口都集中在这里。
- 现有实现已经有 row/text field 骨架，适合做 token 收口。

落地顺序：

1. 固定 `DialogPage` 外壳，不改成全屏页。
2. 用 token 统一 row 高度、padding、圆角、border、divider。
3. 收敛 `SessionDialogRows.kt` 和 `SessionDialogTextFields.kt` 中的局部字面量。
4. 检查 selector 子窗口是否复用同一套 dialog 和 row token。
5. 最后再评估 header 是否需要更接近导航栏。

### 设置页

设置页和会话编辑共享很多结构，应作为第二优先级。

落地重点：

- `SettingsComponents.kt` 与会话 row token 对齐。
- section title、divider、card 背景降低视觉重量。
- Appearance、Language、About、Log Management 等二级页复用 `DialogPage` token。

### 配对与密钥类页面

配对页、ADB Keys、文件路径等页面更接近 iOS 原型中的工具型表单。

落地重点：

- 输入框高度 `40.dp`。
- 主按钮高度 `45.dp`。
- 输入框和按钮边框 / 圆角统一。
- 键盘场景优先保证可滚动和输入可见。

### 远控页

远控页不走表单体系，应单独按 chrome 处理。

落地重点：

- 底部菜单栏黑色半透明。
- 长按引导条半透明白。
- 图标来自已整理的 iOS asset mapping。
- 不把远控工具层套进 settings/card 风格。

## 迁移计划

### 第一阶段：冻结 token

- 补齐 `IosDesignTokens` 中缺失的语义 token，例如按钮高度、输入框圆角、按钮圆角、输入框边框、远控底栏高度。
- 明确 `AppDimens` 是兼容入口，新增代码优先使用语义更明确的 `IosDesignTokens`。
- 明确字体入口，避免 `AppTextSizes` 和 `MaterialTheme.typography` 并行扩散。

### 第二阶段：统一共享骨架

- 调整 `CommonDialogComponents.kt` 的 header、content padding、divider 层级。
- 调整 `SessionDialogRows.kt` 和 `SessionDialogTextFields.kt` 的 row、label、trailing、input token。
- 调整 `SettingsComponents.kt` 的 section、row、divider、card 背景。

### 第三阶段：清理热点页面

- 优先处理 `SessionManagementScreen.kt`。
- 再处理 `AboutScreen.kt`、`LogViewerContent.kt`、配对和密钥相关窗口。
- 删除只做视觉转发的局部 helper。
- 把裸 `dp` / `sp` / `RoundedCornerShape(...)` 替换为 token 或共享组件。

### 第四阶段：资源与远控 chrome

- 继续使用 `ic_toolbar_*` 表达远控工具栏语义。
- 继续使用 `ic_action_*` 表达操作项语义。
- 对需要状态变色或多尺寸缩放的图标，优先转 Android vector。
- 对远控 chrome 中明显需要贴近 iOS 原型的图标，可保留提取资源。

## 验收标准

一轮 iOS 风格改造完成后，至少满足：

- 新增页面不直接写核心行高、按钮高度、常用圆角、常用 padding。
- 会话编辑和设置页的 row 高度、divider、section title、help icon 视觉重量一致。
- Dialog header、content padding、bottom spacing 来自统一 token。
- 浅色 / 深色模式都能保持黑白灰低饱和层级。
- 小屏不压缩控件高度，依赖滚动和键盘避让。
- 远控底栏不套用设置页卡片风格。
- 资源命名遵守 `ic_toolbar_*`、`ic_action_*`、`bg_*` 或 `*_bg`。

## 评审清单

提交 UI 变更时检查：

- 是否新增裸 `38.dp`、`40.dp`、`45.dp`、`50.dp`、`8.dp`、`10.dp`、`12.dp`、`16.dp`。
- 是否新增裸 `RoundedCornerShape(...)`。
- 是否绕过 `DialogPage`、`SessionDialogRows`、`SessionDialogTextFields`、`SettingsComponents`。
- 是否把帮助 icon 做得比标题或输入值更抢眼。
- 是否把原型不存在的结构误当成必须复刻。
- 是否破坏了编辑会话和设置页共用的窗口体系。

## 参考文档

- [iOS Adaptation Code Audit](开发文档-研究-iOS-Adaptation-Code-Audit)
- [iOS Prototype Session/Edit Page Analysis](开发文档-研究-iOS-Prototype-Session-Edit-Page-Analysis)
- [iOS Prototype Window And Sizing Analysis](开发文档-研究-iOS-Prototype-Window-And-Sizing-Analysis)
- [iOS Asset Mapping](开发文档-研究-iOS-Asset-Mapping)
- [Android AI 重构规范](开发文档-规范-Android-AI-重构规范)
- [工程规则](开发文档-规范-工程规则)
