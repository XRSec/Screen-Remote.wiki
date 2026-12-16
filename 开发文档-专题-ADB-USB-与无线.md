# ADB、USB 与无线

[English](ADB-USB-and-Wireless) · [接入指南](开发文档-接入指南)

本页定义 TCP、USB 和 mDNS 连接的共同模型与 transport 特有边界。连接池身份代表一次 ADB transport，不代表物理设备的全局唯一身份。

## 能力分层

- ADB 提供认证、transport、shell、文件、forward 和设备查询。
- 管理功能可在 ADB 可用后工作。
- 远控还需要 scrcpy server、顺序 sockets、metadata、decoder、渲染和控制。
- 因此“管理可用”不证明远控链路完整，“远控媒体断开”也不自动证明 ADB transport 已失效。

## Transport 与身份

`ConnectionTransport` 当前包含 `TCP`、`USB`、`MDNS` 与 `TAILSCALE`。`ConnectionCandidate.deviceIdentifier()` 生成：

- `usb:<serial>`
- `tcp:<normalized-host>:<port>`
- `mdns:<canonical-device-serial>`
- `tailscale:<normalized-host>:<port>`

mDNS 会话保存 service 信息用于解析，但运行身份经 `DeviceTransportSerial.mdnsDeviceSerial()` 归一化为设备 serial；resolved `ip:port` 只是当前端点，不替代 mDNS 身份。不要在业务层自动把 USB、TCP 与 mDNS 合并为同一物理设备。

## TCP / TLS

TCP 候选由 host 和 port 表达。connector 使用 dadb runtime 建链并验证 serial；是否为 TLS 由实际 Dadb 连接报告，而不是通过固定端口或新增 transport 枚举猜测。mDNS connect service 最终解析到一个网络端点，但连接池仍保留 mDNS transport 身份。

## USB Host

USB 主路径为：扫描 ADB interface → 请求权限 → 刷新授权后的 `UsbDevice` → 创建 dadb USB transport → verify → 注册 `usb:<serial>` 连接。权限请求有明确超时，扫描结果也包含尚未授权的候选供 UI 展示。

物理拔线是硬 transport 信号。`AdbConnectionManager` 监听 `ACTION_USB_DEVICE_DETACHED`，匹配当前 USB 连接后：

1. 标记 transport disconnected。
2. 从 registry 移除并关闭连接。
3. 发布 `UsbDeviceDisconnected` 与带 device id 的 `ConnectionLost`。

心跳是兜底，不能覆盖或延迟 detach 清理。USB 恢复应重新获取有效系统设备对象和权限状态，不机械套用网络端点重连假设。

## Wireless Debugging 与 mDNS

Wireless Debugging 是 pairing 与 connect 两个阶段。mDNS monitor 同时观察 TLS pairing/connect services，并为已保存的 mDNS 会话提供在线状态和选择列表。它按已跟踪会话或交互消费者启停；已连接的游戏会话可暂停发现以减少无关工作。

mDNS 不是自动配对。pairing service 可触发配对提示，connect service 只有在信任材料有效后才能完成 TLS ADB 连接。详细流程见 [设备配对与无线调试](开发文档-指南-设备配对与无线调试)。

在 Android API 37+（`targetSdk = 37`）上，`MdnsSessionDiscoveryManager` 的后台静默 mDNS 发现受 `android.permission.ACCESS_LOCAL_NETWORK` 门控（`shouldMonitorMdnsDiscovery`），避免在设置页等未授权场景误弹系统「选择要连接的设备」授权框；用户在扫描入口授权后自动恢复监听。

## 内置 Tailscale 与多地址并发竞速

Screen Remote 内置非 `VpnService` 用户态 Tailscale 运行时（`app/libs/tsnet-android.aar`，由 `Screen-Remote/tsnet-android/` 构建为 4-ABI 16 KB 页对齐 AAR 并适配 Android 11–16 SELinux `getifaddrs(3)`），跨公网连接不抢占系统 VPN 槽位：

- **凭据加密与自动续期**：OAuth 授权凭据与状态通过 Android Keystore AES-256-GCM 加密存储（`TailscaleCrypto` / `TailscaleConfigStore`），支持密钥自动续期与连接前按需拉起隧道（`TailscaleRuntimeManager`）。
- **并发连接竞速（`AdbConnectionRace`）**：单个会话可在 USB、mDNS、TCP 之外独立配置 Tailscale 地址槽位；建链时并发探测所有候选端点，并在 280 ms 决策窗口内按 `USB > MDNS > TCP > TAILSCALE` 优先级选优。
- **隧道租约与空闲回收（`ForwardLease`）**：每条活跃 Tailscale ADB 链路通过 `TailscaleTunnelResolver` 将 `ForwardLease` 绑定到 `AdbConnection` 生命周期，并结合前后台状态执行空闲 GC 回收本地转发端口。

## 附近设备发现

会话列表和会话编辑弹窗可按需启动“附近 ADB 设备发现”。当前会话发现会聚合：

- legacy mDNS 的 `_adb._tcp` 服务（可达的 ADB endpoint）；
- Wireless Debugging 的 `_adb-tls-connect._tcp` connect service；
- 历史会话的主机记录，并在常见端口与动态端口范围内发起局域网探测。

扫描器会通过 ADB 握手返回包识别目标的 TCP 或 TLS 类型，并把发现结果作为可复制地址候选返回到会话流程中（mDNS 作为 `mdns`，TCP 作为 `tcp`）。

该列表在会话弹窗内按当前快照更新，支持手动刷新。Android 14+ 启动扫描前需要授予局域网权限。

## 本机无线调试与期望状态架构

Screen Remote 引入了 `LocalAdbManager`，专门负责在本机配置、验证与维护回环 ADB 服务环境：

- **调试能力彻底解耦**：系统 `adb_wifi_enabled`（无线调试）与 `ADB_ENABLED`（USB 调试）实现完全物理隔离。开启无线调试绝不会暗中将 USB 调试开启。开发者选项（`DEVELOPMENT_SETTINGS_ENABLED`）与 USB 调试均配备独立的控制开关与系统读写通道。
- **系统属性反射与回环探测**：
  - 通过反射快速探测系统属性：Android 11+ TLS 动态端口 `service.adb.tls.port` 与传统 TCP 端口 `service.adb.tcp.port`。
  - 结合 `127.0.0.1:port` 的 Socket 连接性探测与安全超时判定，在宣告端口激活前完成真实回路校验。
- **期望状态对齐引擎 (Desired State Engine)**：
  - 界面开关（`localAdbDevSettingsEnabled`、`localAdbUsbDebugEnabled`、`localAdbWifiDebugEnabled`、`localAdbAutoConfigure`、`localAdbListenWifiState`）表达声明式用户意图。
  - 在应用启动期（`ScreenRemoteApp` / `MainActivity`）以及 Wi-Fi 网络发生漫游切换时（通过 `ConnectivityManager.NetworkCallback` 监听），系统执行自愈循环，自动将真实系统设置对齐至声明的期望状态。
- **前置/后置校验与开关即时回弹**：
  - UI 开关操作执行严格的同步校验链路。若底层必要条件未满足（例如在系统无障碍未启用的情况下开启无障碍自动授权，或 Root 命令执行失败），开关立即回弹为 `false`，并弹窗提示用户原因。
- **Root 执行辅助与特权能力下发**：
  - 在用户授权并检测到 Root 权限时，`LocalAdbManager` 通过原子 Shell 命令重启 adbd 并固定端口：`setprop service.adb.tcp.port <port> && stop adbd && start adbd`。
  - 集成一键 Shell 特权授权：`pm grant <pkg> android.permission.WRITE_SECURE_SETTINGS`、Android 13+ 受限设置提权 `appops set <pkg> ACCESS_RESTRICTED_SETTINGS allow`、无障碍服务静默启用（`settings put secure enabled_accessibility_services ...`）以及禁用授权超时（`settings put global adb_allowed_connection_time 0`）。
- **无障碍授权自动化服务 (`AdbAuthAccessibilityService`)**：
  - 监控并拦截系统调试授权弹窗。
  - 针对 AOSP、MIUI/HyperOS、ColorOS、OriginOS、EMUI/HarmonyOS、OneUI 等各大厂商 ROM 实现了启发式节点特征识别，自动勾选“一律允许”并点击“确定/允许”。
  - **安全租期令牌机制**：采用限时令牌栅栏 (`grantAuthPermit(durationMs)`)。无障碍服务仅在应用主动发起配对或连接的短暂租期窗口内响应弹窗，杜绝任何后台非预期的恶意授权确认。

## 排障分流

| 现象 | 首查 |
| --- | --- |
| USB 不出现或无权限 | USB interface 扫描、权限 receiver、授权后的设备刷新 |
| 拔线后仍显示在线 | detach 匹配、registry 移除、断线事件 |
| pairing 失败 | pairing endpoint、配对码时效、Android 版本、dadb runtime |
| pairing 成功但 connect 失败 | connect service/端口、TLS 信任材料、ADB verify |
| 管理可用但远控失败 | server、socket 顺序、metadata 与 decoder |
| 远控失败且管理也失败 | ADB registry、transport 健康与重建 |

## 回归锚点

- `DeviceTransportSerialTest`、`ConnectionCandidatePolicyTest` 与 `ConnectionCandidateTailscaleTest`：身份归一化和候选策略。
- `SessionDataEndpointTest`、`SessionDialogStateConnectionCandidatesTest` 与 `SessionDialogStateTailscaleSlotTest`：持久化与 UI 端点转换。
- `MdnsSessionPresenceTest`、`MdnsServiceSelectionTest` 与 `NearbyAdbScannerTest`：发现来源、API 37 权限门控、在线状态与选择。
- `TailscaleConfigAndOAuthTest`、`TailscaleRuntimeAndTunnelTest` 与 `AdbConnectionRaceAndClassifierTest`：Tailscale 凭据加密/续期、隧道租约与 280 ms 并发竞速。
- `NearbyAdbScanner` 与 `NearbyAdbScannerTest`：局域网扫描策略、响应类型识别和协议常量。
- USB 权限与物理 detach 仍需要真机验收。
