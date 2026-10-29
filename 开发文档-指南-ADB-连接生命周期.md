# ADB 连接生命周期

[English](ADB-Connection-Lifecycle) · [ADB、USB 与无线](开发文档-专题-ADB-USB-与无线)

本页说明 ADB 连接池、主/流式通道、前台心跳和 scrcpy 健康监控的责任边界。旧文档中“scrcpy 与 management 通过 delayed-ACK 画像互相接管”的描述已经过期；当前网络连接在一个 `AdbConnection` 内按用途管理 lanes。

## 所有权

| 组件 | 责任 |
| --- | --- |
| `AdbConnectionManager` | TCP/mDNS/USB 统一 API、按 device id 互斥、registry、USB detach |
| `AdbConnectionConnector` | 创建/验证 `DadbSession`，预热可选流式 route，并构造 `AdbConnection` |
| `AdbConnectionRegistry` | device id → connection 的当前对象与 connected device flow |
| `AdbConnection` | 命令、shell/stream、forward、设备信息和 lane 生命周期 |
| `ScrcpyServiceHeartbeatMonitor` | 对被保护 transport 每 15 秒检查并按同一精确身份重建 |
| `ConnectionHealthMonitor` | 观察当前 scrcpy video/audio/control sockets，不重建 ADB registry |

`AdbConnectionManager` 没有第二套周期性全局 keepalive。scrcpy socket 健康与前台服务 ADB 心跳是两个不同数据面。

## 连接与复用

- TCP/mDNS 按 transport device id 加锁；已有对象先 verify，成功则复用，失败或强制重连则关闭并替换。
- USB 同样按归一化 `usb:<serial>` 加锁并 verify；权限和系统 `UsbDevice` 生命周期由 USB 路径处理。
- 连接竞速胜出后，Session、server、监控和清理必须持有同一个 `AdbConnection` 对象。
- 删除连接时优先使用条件删除 `disconnectDeviceIfCurrent`，避免旧心跳结果关闭刚刚替换的新对象。

## 主 lane 与流式 lane

网络 connector 创建 `DadbSession`：主 Dadb 使用 `withDelayedAck=false` 并立即可用。主路验证成功后，后台预热一条使用 `withDelayedAck=true` 的流式 route。并发调用 `DadbSession.route(STREAMING)` 共享同一次创建；创建失败后可重试，不关闭主 route。主连接建立但流式 route 握手/创建失败时，连接会回退到主 route 并继续保有本 session 的所有权。关闭逻辑 session 时统一释放两条物理连接。USB 是独占 transport，因此它的 `DadbSession` 只有一个 Dadb，两种 route 都映射到同一连接。

`AdbConnection` 将普通命令、management shell、文件/helper 操作与普通 TCP 端口转发留在主 route；上传/启动 scrcpy server、localabstract sockets、scrcpy forward 和远程 encoder 探测请求流式 route。流式 forward 使用独立 registry，以保持两条 lane 各自的资源所有权。

因此：

- delayed-ACK 是 lane/协商能力，不再是“远控连接”和“管理连接”两种互斥产品画像。
- `supportsDelayedAck()` 只在流式 route 已就绪且未回退到主路时报告 delayed-ACK 能力；它不会为查询而阻塞建链，也不能用于推断页面所有权。
- 流式 lane 因连接错误回退后，连接本身不再使用 delayed-ACK；后续该 session 的 scrcpy/ADB 流量仍在主 route 完成，且不会立即销毁 session 重建。
- 普通与流式工作必须选择相应 API。单次 management 命令不创建副 lane；scrcpy 到达流式操作时等待共享的预热 route。

## 前台心跳

前台服务只检查登记为 protected 的精确 transport identity。连接缺失或 `isConnected()` 为 false 时，它解析原 device id，并通过对应 USB、mDNS 或 TCP API重建；返回的 device id 必须与原身份一致，否则关闭意外连接并判为失败。

每轮对设备并发检查，但删除时比较 `ProtectedAdbDevice` 和期望 `AdbConnection` 对象，防止异步旧结果删除已更新状态。持续失败的条目会从 protected 集合移除。

## 与 scrcpy 的边界

- ADB 心跳回答“transport 是否仍可用”。
- scrcpy health monitor 回答“当前媒体/控制 sockets 是否仍活着”。
- ADB 可用而 socket 失效时，重建 scrcpy 链路，不先销毁健康 transport。
- USB detach 等硬信号先清 registry 并发布断线事件；心跳只做兜底。
- 主动关闭造成的 socket 断开不得被误判为新的重连请求。

## 变更与回归

- 检查 device-id 锁和 conditional removal，避免连接替换竞态。
- 网络主路验证必须在预热流式 route 之前完成；两条 route 保持同一 endpoint 和逻辑 session 所有者。
- protected transport 必须按原 TCP/USB/mDNS 身份重建。
- 运行 dadb `DadbSessionTest`、app `ConnectionSocketOrderTest` 与 `ScrcpyServiceHeartbeatMonitorTest`，并对 USB detach、网络失效/恢复和 delayed-ACK route 建立做真机验证。

## 本地 ADB 管理与无障碍授权

Screen Remote 引入了 `LocalAdbManager` 与 `AdbAuthAccessibilityService`，支持本地 ADB 服务实例的管理，并通过无障碍服务自动化处理 ADB 配对与授权确认，显著提升受限或无头环境下的连接成功率。
