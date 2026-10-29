# dadb 集成边界

[English](Dadb-Integration-Boundary)

更新日期：2026-07-24

## 当前集成方式

Screen Remote 通过 `Screen-Remote/settings.gradle.kts` 中的 `includeBuild("../external/dadb")` 使用本地 dadb `2.0.0` included build。依赖替换将：

- `dev.mobile:dadb` 映射到 `external/dadb/dadb`
- `dev.mobile:dadb-android` 映射到 `external/dadb/dadb-android`

`external/dadb` 是独立 Git 工作树和上游能力边界，不是主工程随意放置 ADB 工具类的目录。

## 子项目职责

| 子项目 | 所有权 |
| --- | --- |
| `dadb` | 通用 JVM ADB 协议、消息、stream、shell/sync、install/uninstall、forward/reverse 与 transport 抽象 |
| `dadb-android` | Android runtime 封装、USB Host transport、STLS/TLS、Wireless Debugging 配对、mDNS 发现、证书/存储与 Android 专用错误映射 |
| `dadb-helper` | 在被控设备上运行的 helper；主工程构建 `dadb-helper.jar` 并同步到 app 资产 |

## 主工程消费边界

- `ScreenRemoteApp` 确定 app 私有 runtime root，并在启动时初始化 `AdbRuntimeProvider`。
- `AdbRuntimeProvider` 只持有一个已初始化 `AdbRuntime`，不向 UI 暴露新的全局建链策略。
- `infrastructure/adb` 负责把 dadb transport、pairing、USB、mDNS 和主工程会话/连接生命周期连接起来。
- `feature` 层只调用主工程定义好的场景入口，不在 Compose 页面中重复实现 ADB 协议或 transport。

## 当前能力边界

- 普通 TCP ADB transport。
- Android USB Host transport 与 USB 权限后的 ADB 连接。
- STLS/TLS transport 升级，以及扫码配对和配对码流程共用的 Wireless Debugging pairing 协议。
- `_adb-tls-pairing._tcp` 与 `_adb-tls-connect._tcp` mDNS 发现，包括持续 `StateFlow` 状态。
- app 私有目录下的 ADB 身份、TLS 存储和 runtime 文件。
- `DadbSession` 路由：一个逻辑网络 session 同时拥有主连接和一条共享、可重试的 delayed-ACK 流式连接。若本 session 的流式 route 在路由建立/握手阶段失败，可回退到主连接继续运行，且不改变 transport 身份与连接所有权。
- 流式 shell 协商在对端接受时使用 `shell_v2`；对端不支持该 feature，或声明支持却拒绝打开服务时，自动降级到旧版 `shell:`，并在本连接内记住拒绝。旧版协议会把 stderr 合并到 stdout，且不携带退出状态，因此 EOF 时合成退出码 `0`；PTY shell 仍要求 `shell_v2`。
- 内置 helper 提供类型化设备管理快照、结构化应用信息与图标、目录列表、进程快照、远端文本注入、按请求输出 JPEG 帧的截图流，以及逐事件确认的实时触摸流；截图后端包括 `DisplaySurface` 与 `SurfaceControl`。
- 共享 helper 协议版本为 `1.4.2`，稳定路径是 `/data/local/tmp/dadb-helper.jar`。`prepareRemoteDadbHelper()` 通过 `HelperVersionMain` 校验已安装 JAR：版本匹配时直接复用，文件缺失或版本不符时上传并再校验一次；各功能 helper 不再各自维护远端 JAR 或上传规则。
- 实时触摸流先校验固定 protocol magic，再串行发送 action/x/y 请求并等待每个事件的确认；错误使用有长度上限的 UTF-8 文本返回，停止使用显式命令。关闭 stream 必须能中断正在等待的请求，且不能插入另一个命令。
- `dadb-android` 的库与 native 构建边界现统一支持 Android API 21；平台兼容 helper 会避开旧 Android runtime 不具备的新 Java 文件系统与并发 API。
- 原生 `tcpip` 协议命令支持（`tcpip(port)`，支持直接向设备发送命令切换为指定端口的网络监听）。
- 内核级 `TcpKeepAlive` 探测机制，支持 Android Q+ 与 ExtendedSocketOptions，并具备平台向下兼容降级能力。
- 传输错误模型加固：将 `AdbStreamClosed` 明确分类为不可恢复错误（unrecoverable），避免错误重放非幂等命令并保护底层健康链路。
- 核心并发安全与 Sync 吞吐量优化：`AdbStream.close()` 基于 `AtomicBoolean` 实现原子安全关闭；`MessageQueue.stopListening()` 加锁并唤醒所有等待线程；`AdbSync` 移除冗余的单缓冲区 flush 提升 push 吞吐量，并增加零进展（zero-progress）死循环防御；文件与 stream 统一采用 `.use { }` 防范描述符泄漏。
- `SyncResult`、`InstallResult`、`UninstallResult` 等显式操作结果；主工程不得把 failure 当成成功。

这些是库和主工程当前都有实现证据的能力，不保留旧页中的一次性上游 commit 对比记录。

## 连接身份

主工程使用 `ConnectionCandidate` 区分 transport，并生成 ADB transport serial：

| Transport | 身份格式 |
| --- | --- |
| USB | `usb:<serial>` |
| TCP | `tcp:<host>:<port>`，IPv6 使用标准化 host/port 表达 |
| mDNS | `mdns:<service-name>` |

transport serial 是连接入口身份，不是物理设备合并标识。USB、TCP 和 mDNS 即使指向同一台设备，也是不同的候选路由。mDNS 保留 service name，不用解析后 `ip:port` 替换持久身份。

## 错误与生命周期边界

- dadb 传输错误映射到明确的 ADB/TLS/USB 错误类型或操作结果。
- 主工程负责会话所有权、连接候选策略、重连、运行时状态和 UI 反馈。
- dadb 提供 transport 与协议原语，不替代 Screen Remote 的会话状态机。
- 修改 dadb 与主工程交界时，必须同时检查取消、socket/stream 清理、`delayed_ack`、TLS 升级和错误分类。

## 更新与验证

dadb 升级不能只更换版本号。至少需要：

1. 审阅 `dadb`、`dadb-android` 和 helper 的 API/协议变化。
2. 核对主工程所有 `SyncResult` / install / uninstall 结果消费点。
3. 运行 dadb JVM/Android 测试（包括 `DadbSessionTest` 和受影响的 helper 协议测试），以及主工程 ADB、USB、mDNS、connection、兼容触摸与 scrcpy socket 顺序定向测试。
4. 运行主工程 `testDebugUnitTest` 和 `assembleDebug`。
5. 对受影响 transport 执行真机连接、取消和重连验证。

主工程与 `external/dadb` 状态、提交和推送依然独立处理。
