# ADB、USB 与无线

这一页把 ADB、USB Host、Wireless Debugging、dadb、远控连接和管理连接的关系整理到同一个专题里。

## 先看结论

- ADB 是基础连接能力，scrcpy 是远控会话能力，管理页可以只依赖 ADB，远控页必须依赖完整 scrcpy 链路。
- USB、TCP 和 mDNS 不只是入口不同，它们的 transport 生命周期、设备身份、重连边界也不同。
- dadb 是当前 Android 端 ADB 能力的关键依赖，应把它看成基础设施层能力，不要让业务页面直接承担 ADB 协议细节。
- 远程与管理要分开排障：管理功能可用不代表远控链路完整可用，远控断开也不必然代表管理 ADB 不可用。

## ADB transport serial 约定

连接池、会话运行时、前台保活和管理页都应使用带 transport 前缀的设备标识：

- `usb:<serial>`
- `tcp:<host>:<port>`
- `mdns:<service-name>`
- 如后续需要区分显式 TLS 端点，可使用 `adb-tls:<host>:<port>`

这里的 serial 是 ADB transport serial，不是物理设备唯一 ID。

重要约束：

- 不要在业务层推断 `usb:10AE...`、`tcp:192.168.5.13:5555`、`mdns:adb-..._adb-tls-connect._tcp` 是否为同一台物理设备。
- USB、TCP 和 mDNS 应被视为三个不同 transport。
- 会话、保活和管理态可以复用同一个 transport serial，但不要跨 transport 自动合并。
- 用户输入层可以填写裸 serial / endpoint / service，前缀由连接层统一生成。

## DADB 设计元素与架构方案

dadb 负责 Android 端 ADB 连接、认证、命令执行和无线调试相关能力。

当前项目使用 dadb 时应保持这些边界：

- ADB 连接能力归基础设施层。
- 配对和连接 UI 只表达用户流程。
- 会话运行时只消费已建立的连接能力。
- 前台服务负责需要保护的 ADB 心跳。
- 管理页通过统一 Shell/ADB 能力工作，不直接管理底层 transport。

优先阅读：

1. [dadb 集成说明](开发文档-dadb-集成说明)
2. [ADB 连接生命周期](开发文档-指南-ADB-连接生命周期)
3. [设备配对与无线调试](开发文档-指南-设备配对与无线调试)

## USB

USB 当前主链路已经可用，后续重点不是重复验证基础能力，而是继续收紧：

- USB 权限交互。
- USB transport 生命周期。
- 拔线后的清理和状态表达。
- USB 设备身份约束。
- USB 下是否错误沿用 TCP/IP 重连模型。

USB 问题排查时优先看 transport 生命周期，不要一上来怀疑 UI 或 decoder。

## Wireless Debugging

Wireless Debugging 要区分两个阶段：

- pairing：配对端口、配对码、TLS 认证。
- connect：连接端口、设备身份、后续 ADB 会话。

常见错误是 pairing 失败和 connect 失败混在一起看，或者把配对端口当连接端口继续使用。

### mDNS connect service

mDNS 在当前项目中主要服务于 Wireless Debugging connect 阶段：

- 发现 `_adb-tls-connect._tcp`
- 发现 `_adb-tls-pairing._tcp`
- 会话页目前使用 connect service 建立 `mdns:<service-name>` transport serial

mDNS 不是“自动配对”能力。扫描到 pairing 或 connect 服务后，配对码仍需用户在配对流程中输入。

UI 交互原则：

- 会话编辑页允许手动输入 mDNS service。
- 也允许从持续发现状态流中选择 service。
- mDNS 发现是持续状态流，不需要做传统意义上的刷新按钮。
- 选择 service 只回填 service name，不应把 resolved `ip:port` 当成会话身份。

## 远程与管理区别

管理功能通常依赖：

- ADB shell。
- 文件命令。
- 应用列表命令。
- 进程查询命令。
- 设备信息命令。

远控功能还额外依赖：

- scrcpy server push。
- server 启动。
- forward 建立。
- video socket。
- control socket。
- metadata 读取。
- decoder 初始化。
- Surface 可用。

因此排障时要先判断是哪条链路坏了：

- 管理不可用：优先看 ADB。
- 管理可用但远控不可用：优先看 scrcpy server、socket、metadata、decoder。
- 远控可用但管理局部失败：优先看具体 Shell 命令和权限。

## 相关资料

1. [USB 与 Wireless Debugging 当前状态](开发文档-交接-USB-与-Wireless-Debugging-当前状态)
2. [ADB 连接生命周期](开发文档-指南-ADB-连接生命周期)
3. [设备配对与无线调试](开发文档-指南-设备配对与无线调试)
4. [运行时主链路](开发文档-架构-运行时主链路)
5. [管理功能](开发文档-专题-管理功能)

## 验收清单

- pairing 和 connect 日志能分开读。
- USB 权限、USB transport、Wireless Debugging transport 有独立状态。
- TCP、USB、mDNS 的 transport serial 不被自动合并。
- ADB 保活不和 scrcpy 重连互相抢职责。
- 管理连接和远控连接的失败提示不同。
- `delayed_ack` 作为连接画像被复用和保活重建遵守。
