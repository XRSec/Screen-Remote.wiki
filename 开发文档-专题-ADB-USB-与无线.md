# ADB、USB 与无线

[English](ADB-USB-and-Wireless) · [接入指南](开发文档-接入指南)

本页定义 TCP、USB 和 mDNS 连接的共同模型与 transport 特有边界。连接池身份代表一次 ADB transport，不代表物理设备的全局唯一身份。

## 能力分层

- ADB 提供认证、transport、shell、文件、forward 和设备查询。
- 管理功能可在 ADB 可用后工作。
- 远控还需要 scrcpy server、顺序 sockets、metadata、decoder、渲染和控制。
- 因此“管理可用”不证明远控链路完整，“远控媒体断开”也不自动证明 ADB transport 已失效。

## Transport 与身份

`ConnectionTransport` 当前只有 `TCP`、`USB`、`MDNS`。`ConnectionCandidate.deviceIdentifier()` 生成：

- `usb:<serial>`
- `tcp:<normalized-host>:<port>`
- `mdns:<canonical-device-serial>`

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

## 附近设备发现

会话列表和会话编辑弹窗可按需启动“附近 ADB 设备发现”。当前会话发现会聚合：

- legacy mDNS 的 `_adb._tcp` 服务（可达的 ADB endpoint）；
- Wireless Debugging 的 `_adb-tls-connect._tcp` connect service；
- 历史会话的主机记录，并在常见端口与动态端口范围内发起局域网探测。

扫描器会通过 ADB 握手返回包识别目标的 TCP 或 TLS 类型，并把发现结果作为可复制地址候选返回到会话流程中（mDNS 作为 `mdns`，TCP 作为 `tcp`）。

该列表在会话弹窗内按当前快照更新，支持手动刷新。Android 14+ 启动扫描前需要授予局域网权限。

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

- `DeviceTransportSerialTest`、`ConnectionCandidatePolicyTest`：身份归一化和候选策略。
- `SessionDataEndpointTest`、`SessionDialogStateConnectionCandidatesTest`：持久化与 UI 端点转换。
- `MdnsSessionPresenceTest`、`MdnsServiceSelectionTest` 与 `NearbyAdbScannerTest`：发现来源、在线状态与选择。
- `NearbyAdbScanner` 与 `NearbyAdbScannerTest`：局域网扫描策略、响应类型识别和协议常量。
- USB 权限与物理 detach 仍需要真机验收。
