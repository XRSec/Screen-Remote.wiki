# 远程 UI 布局分析

[English](Remote-UI-Layout-Analysis)

远程布局检查器把目标设备的 `uiautomator dump` XML 转成语义节点，再映射到远程画面的覆盖层。它分析的是无障碍树，不是截图像素。

## 权威代码

- `feature/remote/presentation/RemoteUiLayoutParser.kt`：XML 安全解析、分类、标签、过滤与去重。
- `feature/remote/model/RemoteUiLayoutModels.kt`：bounds、节点、标签来源和 snapshot 模型。
- `feature/remote/ui/internal/RemoteLayoutInspectorUi.kt`：坐标映射与覆盖层绘制。
- `RemoteUiLayoutParserTest.kt`：解析规则回归测试。

## 数据链路

1. 在目标设备执行 `uiautomator dump` 并取得 XML。
2. 禁用外部实体/DTD，以安全配置解析 XML。
3. 遍历节点，记录 bounds、class、resource id、文本、content description 和交互/状态属性。
4. 生成 `INPUT`、`BUTTON`、`TEXT`、`TOGGLE`、`IMAGE`、`CONTAINER` 或 `OTHER`。
5. 过滤不可见、无面积、系统装饰和无意义节点，按语义优先级去重。
6. 用 root bounds 或节点范围建立 viewport，把节点映射到当前远程画面并绘制。

## 节点与状态

`RemoteUiLayoutNode` 保存：

- 原始身份：package、class、resource id、text、content description。
- 几何信息：`RemoteUiLayoutBounds`。
- 交互属性：clickable、focusable、scrollable、enabled。
- 状态属性：focused、checkable、checked、selected、password、visible-to-user。
- 派生信息：kind、label、label source、component key 和 descendant 摘要。

toggle 的有效选中状态按以下顺序判断：`checked`/`selected` 为真时选中；否则先识别“未选中/unchecked”等否定描述，再识别“已选中/checked”等肯定描述。

## 分类与标签

- `EditText`、`TextInput`、`AutoComplete` 优先归为 `INPUT`。
- `CompoundButton`、`CheckBox`、`Switch`、`Toggle`、`RadioButton` 归为 `TOGGLE`。
- `Button`、`Chip` 归为 `BUTTON`；Image/Text 类分别归为 `IMAGE`/`TEXT`。
- 小型可交互 View、Image 或容器可根据 checkable、resource id、content description 和协议文本上下文提升为自绘 toggle。
- 带标签和按钮形态的可点击容器可提升为自绘 button。
- label 优先使用有意义的 text 或 content description；必要时人类化 resource id。密码输入不会泄露内容。

这些启发式服务于通用语义识别。新增应用特例前，应先寻找可泛化信号并补测试，避免把包名和单一资源名堆进主链路。

## 过滤、去重与绘制

- 不绘制 `visible-to-user=false`、零面积、系统栏/键盘装饰或纯噪音节点。
- 对重叠或同组件候选按语义优先级保留更有价值的节点，输入、toggle 和 button 高于普通容器。
- snapshot 优先使用 XML 根节点 bounds 作为 viewport；缺失时才根据节点推导。
- 覆盖层颜色按 kind 区分，并显示标签、边框和适用的状态指示。
- 覆盖层是语义可视化，不保证复刻目标应用真实像素样式。

## 已知边界

- 自绘控件若不暴露状态，分类正确也可能无法可靠判断是否选中。
- Canvas、游戏或关闭无障碍语义的页面只能得到有限节点。
- resource id 和描述启发式存在误判/漏判，需要以真实 XML 样本和单元测试驱动调整。
- viewport、旋转、裁剪或画面比例变化会影响坐标映射，修改时必须同时检查解析和绘制两端。

## 修改规则与测试

1. 将脱敏 XML 最小化为可复现 fixture。
2. 先写或更新 `RemoteUiLayoutParserTest`，覆盖分类、标签、状态、过滤与去重。
3. 修改解析器后确认旧 fixture 不退化。
4. 修改坐标或绘制规则时，用至少一个横屏和一个竖屏设备人工验证。
5. 不在日志、fixture 或 wiki 中保存账号、密码或完整私人页面内容。

相关资料：[远程交互性能与悬浮菜单](开发文档-专题-远程交互性能与悬浮菜单)、[工程与验证规则](开发文档-规范-工程规则)。
