# dadb 集成说明

`external/dadb` 是当前项目 ADB 能力的重要基础，不只是一个第三方依赖快照。

## 它负责什么

- 通用 ADB 协议能力
- 直接 TCP 连接
- Android USB Host 传输
- Wireless Debugging 配对
- STLS / TLS 连接
- Android 运行时包装能力

## 当前项目为什么依赖它

因为项目运行在 Android 端，需要：

- 更可控的 ADB 身份管理
- 不依赖宿主机 `adb server`
- 能直接在应用内处理 USB、TLS、配对等链路

## 当前边界

- `dadb`：更偏通用 JVM / ADB 协议层
- `dadb-android`：更偏 Android 专用能力

## 近期已经同步进来的重点

结合本地历史会话与当前代码，近期可确认的重点包括：

- 无线调试相关状态机与 TLS 相关能力已经在库中占据重要位置
- Android 侧补入了 mDNS 发现能力
- `AdbRuntime` 可以承担 app 私有目录下的 ADB 身份与运行时入口
- 已跟进 dadb 2.0 错误模型，ADB 操作失败不再只靠字符串或异常兜底
- Kadb 中非 CRT RSA 私钥兼容思路已移植到本地 dadb Android 证书派生路径

## 2026-07-16 上游审阅基线

- `dadb/main` 与 `upstream/master` 的共同基点是 `1566896913459127dd149fa55a80cfd430cfce73`
- 审阅时 `upstream/master` 位于 `55cb08849b9b17c1e627156a0de11d91d36034de`
- 已等价移植 stream local ID 防碰撞、socket 写入停滞超时、消息队列读失败唤醒，以及 `list()` 超时参数顺序修复
- 已合入上游 2.0 错误模型：传输故障统一为 `AdbException` 子类，`push`、`pull`、`install`、`uninstall`、`root` 等操作改为显式结果类型
- Screen Remote 的文件传输、安装和卸载入口已处理 `SyncResult`、`InstallResult`、`UninstallResult`，不再把操作失败误判为成功
- 保留本地 TLS、USB、delayed ack、reverse、sync v2、Android runtime、mDNS 与 helper 扩展

同日审阅的 `Kadb` 更新区间为 `95c4ac5..a3fc534`。其中非 CRT RSA 私钥兼容思路已移植到本地 dadb；新增的状态化、多设备 mDNS 发现模型已作为 Android 侧持续发现能力参考落地。当前仍不应直接暴露或替换 dadb 通用 API。

## mDNS 发现补充

近期已把 Android 侧 mDNS 发现能力补到 `dadb-android`，目标是：

- 发现 `_adb-tls-connect._tcp`
- 发现 `_adb-tls-pairing._tcp`
- 提供更贴近 Android 应用的发现入口
- 提供持续状态流，供配对页和会话编辑页消费
- 保留 service name 作为 mDNS transport serial 的核心，不把 resolved `ip:port` 当成同一身份

但对最终用户文档仍然建议优先使用配对码，因为实际使用中配对码更稳。

## 连接身份与主工程约定

主工程消费 dadb 时，应把设备身份理解为 ADB transport serial：

- USB：`usb:<serial>`
- TCP：`tcp:<host>:<port>`
- mDNS：`mdns:<service-name>`

这不是物理设备身份合并规则。即使三种 transport 指向同一台手机，也应在连接池中作为不同连接入口处理。

## 对主工程的意义

- 减少主工程自己维护底层 ADB 细节的压力
- 让 USB、TLS、配对和运行时存储有较明确的承载层
- 为后续进一步收敛 ADB 逻辑提供基础

## 使用时要记住

- 主工程不应在页面层直接重复实现 `dadb` 已承担的能力
- 与 Android 运行时、配对、USB Host 相关的能力，优先看 `dadb-android`
- 与通用 ADB 协议、传输、helper 能力相关的内容，优先看 `dadb`
