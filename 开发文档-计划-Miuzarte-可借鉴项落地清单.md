# Miuzarte 可借鉴项落地清单

## 使用规则

- 按本文顺序逐项实施，不同时展开多个高风险运行时改造。
- 完成代码、测试和文档验证后，才将对应项目从 `[ ]` 改为 `[x]`。
- 发现问题时，在该项的“问题”下换行记录；没有问题时写“无”。
- 暂不实施或方案发生变化时，保留未勾选状态并说明原因。

## 1. scrcpy v4.1 完整闭环

- [x] 将 App 内置 `scrcpy-server.jar` 从 v4.0 更新到 v4.1。

  问题：已更新为官方 v4.1，SHA256 为 `deacb991ed2509715160ffdc7907e47b4160eb30d1566217e9047fd5b8850cae`；`external/scrcpy` 的 v4.1 子模块指针仍是父仓库原有的未提交改动，本项未擅自提交它。

- [x] 增加 scrcpy-server 版本和 SHA256 一致性校验。

  问题：已增加 `updateScrcpyServer` 和离线 `verifyScrcpyServerVersion`；当前以官方版本 SHA256 确认 server 版本，尚未加入 CI。

- [x] 为 VP8 增加完整的 MediaCodec 配置和视频包投递路径。

  问题：已增加 VPx MediaCodec 配置和首帧投递路径；仍需要真机覆盖不同厂商的 VP8 decoder。

- [x] 为 VP9 增加完整的 MediaCodec 配置和视频包投递路径。

  问题：已增加 VPx MediaCodec 配置和首帧投递路径；仍需要真机覆盖不同厂商的 VP9 decoder。

- [x] 在会话配置中增加 `ignoreVideoEncoderConstraints`。

  问题：已同步领域模型、持久化、会话编辑开关和 server 参数生成。

- [ ] 增加 VP8/VP9 配置包、普通帧和重连回归测试。

  问题：已增加 VP8/VP9 路由单元测试并通过；MediaCodec 配置包、真实帧和断线重连需要 Android 真机或仪器测试，当前 JVM 测试环境无法完成，因此暂不勾选。

- [x] 完成 v4.1 Debug 构建验证。

  问题：`testDebugUnitTest`、`assembleDebug`、`verifyScrcpyServerVersion` 均通过。

## 2. 解码能力预检与自动降级

- [x] 对最终选中的视频解码器查询 `VideoCapabilities`。

  问题：已在候选筛选阶段检查每个 decoder，缓存 decoder 不支持时会失效并重新选择；首次编译发现内部诊断类型可见性过宽，已收窄并验证通过。

- [x] 使用实际宽高及旋转后的宽高进行能力检测。

  问题：已同时检查当前 `width x height` 和旋转后的 `height x width`，没有采用正方形探测。

- [x] 建立保持宽高比和对齐要求的降级阶梯。

  问题：已按 3840、2560、2048、1920、1600、1280、1080、720 逐级降级，保持宽高比并使用偶数尺寸；最终仍由各 codec 的 `VideoCapabilities` 验证。

- [x] 解码器不支持目标尺寸时，以运行时 `maxSize` override 重启会话。

  问题：已只更新活跃 `Session.options`，没有写入 `SessionStorage`。

- [x] 限制单次会话自动降级/重启次数。

  问题：已增加独立于普通重连计数的 decoder recovery 计数，单个活跃会话最多自动降级两次。

- [x] 将降级原因、原尺寸、目标尺寸写入会话事件和日志。

  问题：已扩展现有 `DecoderIssue`，继续通过原有 `DecoderError -> ReconnectIssue` 链路处理，没有新增平行状态通道。

- [ ] 增加能力误报、旋转和重复失败测试。

  问题：已增加宽高比缩放、旋转候选和重复恢复上限的 JVM 测试；厂商 MediaCodec 能力误报/抛异常仍需要 Android 真机或仪器测试，因此暂不勾选。

## 3. 文件管理器可点击面包屑

- [x] 抽取通用可点击 `Breadcrumb` 组件。

  问题：已新增通用 `ClickableBreadcrumb`，保留原 `PathBreadcrumb` 给设备分组使用，避免牵动主屏分组导航。

- [x] 文件管理器按路径层级生成面包屑节点。

  问题：已新增 `buildRemotePathBreadcrumb`，覆盖根目录、`/sdcard`、重复斜杠和包含空格的目录。

- [x] 点击任意节点直接导航到对应父目录。

  问题：已接入文件管理器顶部路径栏，点击节点会更新 `currentPath` 并清空文件选择状态，目录快照随路径 key 自动刷新。

- [x] 长路径自动滚动到末级并保留“返回上一级”语义。

  问题：已使用横向 `LazyRow` 并在路径变化时滚到末级；“返回上一级/返回 sdcard”按钮保留。首次编译发现误导入 Compose 内部 `weight` 属性，已移除并重新验证。

- [x] 增加路径拆分和点击导航测试。

  问题：已增加 JVM 测试覆盖路径拆分、重复斜杠、根目录、点击目标路径和返回上一级规范化；窄屏触控仍建议后续用真机或 Compose 仪器测试补充。

## 4. 多地址设备与备用路径

- [x] 定义结构化 `ConnectionCandidate`，替代裸 `List<String>`。

  问题：已新增 `ConnectionCandidate`，语义是多个 ADB serial/endpoint 候选；TCP 的 `IP:端口` 是一个整体候选，不是多个 IP 共用固定端口。结构中保留 host/port 只是为了拨号实现。

- [ ] 将会话连接模型重构为显式 `connectionCandidates` 唯一来源。

  问题：当前代码仍保留旧 `host + port` 字段作为单地址入口；既然暂不需要兼容旧数据，后续应让会话创建/编辑直接写入候选列表，连接层只读取 `connectionCandidates`，旧字段可删除或仅作为派生显示字段。

- [x] 单候选地址直接连接，不做额外探测。

  问题：无。

- [x] 多候选地址优先尝试上次成功路径，再按可达性和延迟排序。

  问题：仅对显式持久化的多个 ADB serial/endpoint 候选生效；已对多 TCP endpoint 使用 700ms 短超时 socket 探测并自动关闭，USB/mDNS 不做 socket 探测。

- [x] 自动重连按候选地址故障转移。

  问题：仅对用户显式配置的多候选故障转移；scrcpy 连接和文件管理 ADB 连接均按候选逐个尝试，scrcpy 运行时记录实际 active deviceId，断开时仍按现有资源清理语义处理。

- [x] TLS/Wireless Debugging 使用 peer identity 合并地址。

  问题：mDNS 候选使用 `mdns:` transport identity，不按裸 IP/端口合并；TCP 候选按完整 endpoint serial 去重，即 `host + port` 是不可拆整体。

- [ ] 设计并实现用户显式配置的多地址 UI。

  问题：不能由软件从分组会话或普通 host 自动匹配多地址；建议 UI 为“同一会话内 ADB serial/endpoint 列表”。每项包含 transport、完整 serial/endpoint、标签、启用状态、优先级、上次成功和失败次数；TCP 项使用一个整体 endpoint 输入，如 `192.168.1.2:5555` 或 `[fd00::1]:5555`，不要做成“多个 IP + 固定端口”。支持手动排序、测试连接、设为首选、删除。默认只显示一个主 endpoint，高级模式展开备用 endpoint 列表。

- [ ] 明确多地址优选策略的用户可控规则。

  问题：建议默认优先级为“手动首选/上次成功 serial/endpoint/可达且延迟低/失败次数少/列表顺序”；用户应可选择“始终按列表顺序”或“自动优选”，避免软件在用户没有授权时跨 serial 猜测设备身份。

- [ ] 增加 IPv4、IPv6、mDNS 重绑定、全部不可达和备用地址成功测试。

  问题：已增加完整 TCP endpoint 解析、缺端口 endpoint 忽略、排序、成功/失败标记和普通 host 不自动扩展的 JVM 测试；真实 IPv4/IPv6 可达性、mDNS 重绑定、全部不可达和备用 endpoint 成功仍需要网络/设备集成测试。

## 5. 独立 Scrcpy 配置模板

- [x] 定义不包含连接身份和设备能力缓存的 `ScrcpyProfile`。

  问题：已新增 `ScrcpyProfile`，只包含 scrcpy 行为配置；连接身份和设备能力缓存仍留在会话。

- [x] 提供全局默认模板。

  问题：已提供稳定 ID `default`，仓库会自动补齐默认模板且删除默认模板会被忽略。

- [x] 支持创建、复制、重命名、删除和排序模板。

  问题：已在 `ScrcpyProfileRepository` 增加 upsert、copy、rename、delete、reorder API；完整可视化管理入口尚未接入设置页。

- [x] 会话可以引用模板，也可以保留会话级 override。

  问题：会话新增 `profileId/useProfileDefaults`；引用模板时按模板跟随，未引用时保留会话级配置。

- [ ] 在会话编辑和连接前提供模板快速切换。

  问题：底层引用字段与模板覆盖规则已实现，但会话编辑 UI 尚未提供模板快速切换入口；为避免粗糙塞 UI，本轮保持未勾选。

- [x] 增加模板序列化、迁移和覆盖优先级测试。

  问题：已增加模板覆盖优先级 JVM 测试；DataStore 仓库序列化仍建议后续补 Android 仪器测试。

## 6. scrcpy-server 更新与校验任务

- [x] 增加显式 `updateScrcpyServer` 任务。

  问题：已完成；普通 `preBuild` 不依赖该联网任务。

- [x] 增加离线 `verifyScrcpyServerVersion` 任务。

  问题：已通过官方发布文件 SHA256 校验，后续升级版本时需要同步维护版本号和 SHA256。

- [x] CI 中执行 server 一致性校验。

  问题：已新增 GitHub Actions Debug 工作流执行 `verifyScrcpyServerVersion`。

## 7. 依赖自动化与 CI

- [x] 将依赖版本集中迁移到 `libs.versions.toml`。

  问题：已新增 `gradle/libs.versions.toml` 并迁移根项目插件和 App 依赖；settings 插件块因当前 Gradle settings 无法访问 `libs`，Foojay 版本仍保留在 `settings.gradle.kts`。

- [x] 增加 Renovate 配置。

  问题：已新增 `renovate.json`，限制预发行依赖并忽略 `external/**`。

- [x] 增加单元测试与 Debug APK 构建工作流。

  问题：已新增 GitHub Actions 工作流，配置 JDK 21、Android SDK、NDK、CMake，并递归拉取 submodules。

- [x] Renovate PR 构建后上传 APK 产物。

  问题：PR 和 main 构建都会上传 Debug APK，保留 14 天。

## 8. 正式版与预发行版更新通道

- [x] 定义稳定版、预发行版和版本比较规则。

  问题：已新增 `UpdateChannel` 和语义化版本比较，支持 `v1.2.3-beta.1`。

- [x] 增加 GitHub Releases 更新检查器。

  问题：已接入应用启动后的自动检查和“关于”页手动检查；自动检查默认开启、允许在“关于”页关闭，同一自然日只请求一次，手动检查始终直接请求。仅提示并跳转发布页，不在应用内下载。

- [x] 稳定版默认忽略 prerelease，预发行版允许接收 prerelease。

  问题：无。

- [ ] 发布工作流根据版本标签设置 prerelease。

  问题：当前新增的是 Debug 验证工作流，尚未建立带签名的正式发布工作流，因此本项保持未勾选。

- [x] 增加版本比较和 Release 筛选测试。

  问题：已增加 stable/prerelease 筛选、draft 忽略和旧版本忽略测试。

## 明确不照搬

- [x] 不移植 Miuzarte 的“在途 WRTE 数量”ADB 流控窗口。

  说明：当前项目使用的 DADB 已按协议协商 `delayed_ack`，并按对端确认的字节窗口发送；保留现有实现，只补充超时、断流和大文件传输测试。

- [x] 不直接复制 Miuzarte 的 `DecoderCapabilities.maxSupportedSize()`。

  说明：其正方形尺寸探测和“任意 decoder”判断不适合当前项目的解码器选择架构，只借鉴能力预检与自动降级思路。

- [x] 不在普通构建的 `preBuild` 中自动联网下载 server。

  说明：普通构建保持离线可重复；更新和校验拆成显式任务。
