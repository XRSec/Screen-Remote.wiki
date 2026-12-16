# UI 设计系统

[English](UI-Design-System)

本文定义 Screen Remote 的 Compose 视觉与布局基线。项目保留 Android 的交互和窗口结构，吸收 iOS 工具型界面的密度、灰阶、圆角与层级；实现以 token 和共享组件为准，不逐像素复刻外部原型。

## 权威代码

- `core/common/constants/CoreUiConstants.kt`：`IosDesignTokens`、`AppDimens` 与 `AppTextSizes`。
- `core/designsystem/component/`：dialog、section、selector、dropdown 等共享原语。
- `core/designsystem/component/CommonDropdownMenuComponents.kt`：共享 popup 外观；每个调用方负责相对锚点定位。
- `feature/session/ui/component/SessionDialogRows.kt`：会话表单行。
- `feature/session/ui/component/SessionDialogTextFields.kt`：会话输入行。
- `feature/settings/ui/SettingsComponents.kt`：设置页 section 与 row。
- `core/designsystem/theme/Color.kt`、`core/common/constants/AppColors.kt`：浅色与深色语义颜色层级。
- `feature/session/ui/SessionManagementScaffold.kt`：管理页 card、control、top bar 与 drawer 的共享规格。
- `feature/session/ui/SessionManagementTerminalTheme.kt`：终端固定深色调色板。

文档中的数值用于解释当前设计，不替代代码常量。

## 设计原则

- 工具型优先：用间距、灰阶和分割线表达层级，避免高阴影和强装饰。
- token 优先：页面不得另起一套圆角、颜色、间距或字号体系。
- 共享骨架优先：窗口沿用 `DialogPage`、`DialogContainer`、`DialogHeader`；列表沿用已有 section/card/row。
- 双主题验收：每次视觉改动都要同时检查浅色与深色模式。
- 保留 Android 语义：不为“像 iOS”牺牲返回、滚动、键盘避让、无障碍或当前帮助入口。

## 当前 token 基线

| 语义 | 当前值 |
|---|---:|
| 表单行 | `40.dp` |
| dialog header | `50.dp` |
| dialog 圆角 | `8.dp` |
| card 圆角 | `12.dp` |
| 管理页紧凑控件高度 / 圆角 | `38.dp` / `18.dp` |
| 紧凑/标准水平 padding | `10.dp` / `16.dp` |
| 紧凑/标准间距 | `12.dp` / `16.dp` |
| divider alpha | `0.3f` |
| 标题/正文/辅助字号 | `17sp` / `15sp` / `13sp` |

新增 token 时先确认它具有跨页面语义；只服务单个控件的参数应留在该组件附近。

## 颜色层级

| 层级 | 浅色模式 | 深色模式 |
|---|---|---|
| 页面与普通 dialog 底色 | `#F5F5F5` | `#121212` |
| card 与分组盒子 | `#FFFFFF` | `#1E1E1E` |
| dialog header | `#FFFFFF` | `#1E1E1E` |
| 较高浮层 / alert | `#FFFFFF` | `#2C2C2E` |
| 更高容器 | `#E9E9EE` | `#3A3A3C` |
| 主文字 | `#1C1C1E` | `#F2F2F7` |
| 次文字 | `#6E6E73` | `#AEAEB2` |

- 设置页“通用”“ADB 管理”等标题位于页面底色上；标题下包住多行设置项的圆角大盒子是 card 层。普通 dialog header 与 card 使用同一表面色，但外层窗口仍是页面底色；判断对象时仍要区分结构层级。
- 浅色 card 保持纯白 `#FFFFFF`，通过 `#F5F5F5` 外层底色、轻阴影和分隔线建立层级，不把 card 改成灰白。
- 深色 card 保持 `#1E1E1E`；普通页面背景为 `#121212`，alert 和高浮层才使用更亮的深灰。
- `surfaceVariant`、带透明度的强调色只用于选中、状态、输入或紧凑操作控件，不替代普通 card 底色。

## 组件与布局规则

### Dialog、section 与 card

- 标题居中，左右 action slot 保持稳定宽度。
- 内容区允许滚动，小屏通过宽度收缩和滚动适配，不压缩核心控件高度。
- card 使用低装饰背景和轻分割线；section title 只承担分组语义。
- 常规窗口使用 `DialogPage` 体系，警告类窗口使用对应 alert 组件，不混用语义。
- **手机端全量子弹窗统一 `0.95f` 等宽**：`DialogPage`、`DialogContainer`、`IOSAlertDialog`、`SessionManagementCenteredDialog` 与全部设备发现选择弹窗（TCP / Tailscale / mDNS / USB）统一采用 `AppDimens.WINDOW_WIDTH_RATIO`（`0.95f`）并显式设置 `usePlatformDefaultWidth = false`，彻底消除手机端子窗口较外层双重缩窄的视觉割裂。
- 普通 dialog 外层圆角为 `8.dp`；alert 的 `22.dp`、胶囊的 `999.dp` 和小图标底座属于明确语义例外，不应反向改变 card 基线。
- 设置分组、编辑会话内部各 section、管理页普通 card 与顶部 card 使用 `12.dp`。
- 设备发现选择弹窗（TCP / Tailscale / mDNS / USB）统一迁移至 `DialogPage`，提供一致的等宽尺寸、刷新按钮、实时扫描进度条与自适应滚动高度。

### 表单行

不同交互类型必须使用不同宽度模型：

- 输入行：右侧编辑区吃掉剩余宽度，并保留尾部 padding，避免右对齐文本的光标压住末字。
- 开关行：右侧只为开关保留固定空间，左侧标题尽量完整显示。
- 选择行：右侧采用稳定的值展示区，值和图标作为一组，并保留内部缓冲。
- 标题与帮助图标属于同一内容组，图标应跟随文字，而不是贴住容器边缘。

这些规则是原“Edit Session Dialog Layout Notes”的长期结论；一次性修复过程不再单独保留。

紧凑密度是当前明确选择：设置项与编辑会话表单行保持 `40.dp`。管理页搜索框、命令输入和紧凑操作按钮使用 `38.dp` 高度与 `18.dp` 圆角。不要因为通用 Material 默认值而把它们自动扩回 `48.dp`，也不要把管理控件的高度套到设置表单行。

### 锚定菜单与 Popup

- `IOSStyledDropdownMenu` 负责 popup 的外观、尺寸、阴影和关闭行为；调用方拥有锚点几何与展开方向，因此必须显式提供 offset。
- 纵向位置应从锚点的真实尺寸 token 推导。位于标准设置行或编辑会话行下方的菜单使用 `AppDimens.listItemHeight`；外层容器已经完成定位时使用零偏移；设计为向上展开时使用对应控件高度的负 token。
- 不得用 `80.dp`、`100.dp`、`108.dp` 等目测常量把 popup 推到 `40.dp` 控件下方。这类偏移会产生依赖设备的空隙，也可能让菜单覆盖无关列表内容。
- 根据锚点边缘选择 alignment（如 `TopEnd`、`BottomStart`），并在可滚动 dialog 与紧凑窗口中检查展开状态。菜单必须紧邻触发控件，不能依赖其后恰好出现的列表行定位。
- Popup 表面色属于浮层层级，但不会改变下方 selector 的结构：选项分组与结果列表仍使用 card 表面，搜索框和紧凑筛选按钮可以使用 `surfaceVariant`。

### 页面系列

- 首页会话卡片：高度 `120.dp`、圆角 `12.dp`、阴影 `2.dp`、页面水平 padding `16.dp`、卡片间距 `16.dp`。彩色卡片是首页身份表达，不替换主题语义色。卡片右下角不设独立拖拽把手，由 `SessionCardGestures` 统一分流整卡手势：短按直连、**按住触发长按即弹出操作菜单**（无需等待松手），**按住继续挪动超过阈值自动收起菜单并无缝切入拖拽排序**；拖动时呈现 iOS 风格空间反馈（蓄力 `0.97f`、浮起 `1.04f` + `-0.7f` 微倾 + `22.dp` 同色系软阴影 + `1.2.dp` 高光描边、其余卡片 `0.985f`/`0.88f` 景深退让、`120.dp` 虚线落位槽盒子及 `isSettling` 期间 `zIndex(1f)` 防穿模）。
- 全功能引导卡片（`FirstSessionWelcomeCard` / `FirstSessionWelcomePages`）：14 页双语分页采用顶部进度条 + `1 / 14` 页码 + 「跳过/关闭」与底部显式 `insideMargin` 的「上一页 / 下一页（开始使用/完成）」`MiuixTextButton`，替代易溢出的圆点指示器；仅首次启动（`lastSeenVersion == null`）自动弹出，老用户可随时从「设置 → 反馈与支持 → 功能引导」重看。
- 水平滑动导航（`HorizontalSwipeNavigation`）：主页空闲态左滑进入设置，设置根页右滑附带实时 `translationX` 位移反馈退出设置，并通过方向比重判定避免误劫持纵向滚动。
- 设置与编辑会话：使用 `DialogPage`、`SectionCard` 和共享 row；设置 card 与编辑会话内部 section 均为 `12.dp`，表单行保持 `40.dp`。
- 编解码器选择器：编码器与解码器的选项分组、结果列表使用 card `surface`；搜索框和紧凑筛选控件使用 `surfaceVariant`。页面背景、内容 card、紧凑控件与 popup 浮层在两种主题下都必须保持独立语义层级。
- 管理功能：共享页面框架占窗口宽度 `98%`，detail 内容占窗口宽度 `95%`，并与 top row 一起位于该框架内；框架底部圆角裁剪为 `12.dp`。普通 card 和顶部 card 使用 `SessionManagementCardShape`（`12.dp`）；搜索与操作控件使用 `SessionManagementControlHeight`（`38.dp`）和 `SessionManagementControlShape`（`18.dp`）。状态 badge 和胶囊不受此圆角约束。
- 阴影用于区分层级而非装饰：设置 card 通常为 `0.5.dp`，共享框架内的普通管理 card 为扁平 `0.dp`，首页会话卡片为 `2.dp`，drawer 等覆盖层可以更高。

### 终端例外

管理终端在浅色和深色应用主题下都使用固定深色背景 `#18181A`，以保持命令输出对比和语义高亮稳定。错误、警告、成功、匹配、数字、字符串与路径使用 `SessionManagementTerminalTheme.kt` 的固定颜色；终端外层仍遵循管理 card 的 `12.dp` 圆角。终端是有意的主题例外，不应把其颜色复制到其它管理页面。

### 颜色与字体

- 页面、dialog、header、card、divider 必须形成可辨认但克制的层级。

## Miuix 设计系统集成 (0.9.3)

Screen Remote 全面完成了从 Material3 基线向 Miuix (`top.yukonga.miuix.kmp` 0.9.3) 的 UI 迁移，覆盖全部核心模块：
- **设置体系 (Phase 1)**：设置首页、外观、语言、关于、日志管理、自定义命令、备份恢复与 ADB 密钥。
- **设计系统封装 (Phase 2)**：共享组件（`CommonSectionComponents`、`GroupSelectorDialogContent`、`HelpComponents`、`LogViewerDialog`、`TreeNode`、`TagFilterDialog`）。
- **会话管理 (Phase 3)**：`SessionCard`、`FirstSessionWelcomeCard`、`AddSessionDialog` 与 `SessionListScreen`。
- **设备发现与配对 (Phase 4)**：`DevicePairingDialog`、`AddDeviceDialog`、`UsbDeviceDialog` 与 `DeviceManagementContent`。
- **远程控制与管理子页面 (Phase 5)**：`ConnectionStateOverlay`、命令页面、应用 UI、端口转发卡片与延迟测试页面。

应用层采用 `ScreenRemoteMiuixTheme` 作为统一主题包装，同时按需保留部分 Material3 基础组件（如 `Icon`、`IconButton`、`CircularProgressIndicator`、`OutlinedTextField`、`Surface`、`FloatingActionButton`、`FilterChip`、`Badge` 等）以适配特殊浮层或 Miuix 暂缺能力。

### Miuix 与 iOS 融合交互规范
- **统一行高标准**：全应用设置卡片与常规列表行高度严格锁定为 `40.dp`（`AppDimens.listItemHeight`），维持一致的垂直视线节奏，避免布局膨胀臃肿。
- **iOS 风格开关 (`IOSSwitch`)**：在设置与弹窗交互中全量规范使用 `IOSSwitch`，带来干脆、高对比度的触觉交互反馈，替换原有分散的原生与 Miuix 开关。
- **紧凑 Action 槽位与状态徽章**：复杂配置行采用精简状态徽章（如不超过 5 个汉字的极简状态说明）配合显式操作按钮（`配置`、`一键激活`、`前往开启`），移除长篇提示文本，杜绝多行折行推挤右侧开关。
- **即时前置/后置校验与回弹保护 (Fail-Fast & Rollback Pattern)**：涉及系统底层权限或特权能力的开关（如 Root 辅助、无障碍授权自动化），在用户点击时同步触发校验；若未满足开启条件或底层抛错，开关即刻回弹恢复为 `false` 并弹窗反馈，杜绝假阳性假象。
- 强调色只用于明确可操作项或状态，不作为大面积装饰。
- 优先使用 `MaterialTheme` 和项目 token；业务页面不硬编码颜色。
- 用户可见文字从双语文本对象取得，规则见[双语与文案](开发文档-专题-双语设计)。

## 修改与验收

1. 先改 token 或共享组件，再改具体页面。
2. 检查受影响的会话编辑、设置、配对、管理和 selector 页面。
3. 在浅色、深色、小屏和键盘弹出状态下验证。
4. 确认无文字提前截断、控件贴边、action 不对称或触控区域退化。
5. 视觉变化同时检查编译和相关 Compose/状态测试。
6. 对照层级检查实际对象：页面、dialog、header、card、control、badge 和终端不可只凭“盒子”名称合并判断。

## 不应回归的方向

- 在页面内复制一组 `dp`、`sp`、颜色和圆角。
- 为单一页面新增与现有组件同义的包装层。
- 把所有 dialog 改造成全屏导航页。
- 用固定像素截图作为不同设备的唯一验收标准。

相关资料：[会话参数选择器](开发文档-指南-会话参数选择器)、[远程交互性能与悬浮菜单](开发文档-专题-远程交互性能与悬浮菜单)、[工程与验证规则](开发文档-规范-工程规则)。