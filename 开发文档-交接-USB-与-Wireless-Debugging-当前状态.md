# USB 与 Wireless Debugging 当前状态


相关文档：

- [运行时主链路](开发文档-架构-运行时主链路)
- [会话状态与事件](开发文档-架构-会话状态与事件)
- [排障方法](开发文档-分析-排障方法)
- [开放问题与后续项](开发文档-交接-开放问题与后续项)
- [协作规则](开发文档-规范-协作规则)

## 当前连接路径图

```mermaid
flowchart TD
    A[USB Device Attached] --> B[requestUsbPermission]
    B --> C[UsbTransportFactory]
    C --> D[Dadb.create]
    D --> E[verifyDadb]
    E --> F[AdbConnection]
    F --> G[forward / start_scrcpy]
    G --> H[SocketForwarder]
    H --> I[scrcpy sockets]

    J[Wireless Debugging Pairing] --> K[key / peer material]
    K --> L[TLS connect]
    L --> M[verify / forward / start_scrcpy]
```

## 当前状态判断

项目当前已经跨过“主链路能不能跑通”的阶段，进入“边界是否稳定、路径是否统一”的阶段。

这意味着后续工作重点不是重复验证基础能力，而是继续清理生命周期和连接策略边界。

## USB 主链路现状

当前 USB Host 场景下，主链路已经具备完整可用性：

- USB 可枚举
- 权限可申请
- ADB 可握手
- shell 可执行
- server 可启动
- 视频可建立
- 控制可建立

这是当前最重要的基础结论。

在代码上，USB 线最值得优先关注的对象包括：

- `AdbConnectionConnector`
- `AdbConnectionManager`
- `SocketForwarder`
- `ScrcpyServiceHeartbeatMonitor`

当前更具体的路径是：

1. 申请 USB 权限
2. 刷新可用 USB 设备对象
3. 通过 `UsbTransportFactory` 创建 transport
4. 使用 `Dadb.create(...)` 创建连接
5. 执行 `verifyDadb`
6. 放入连接注册表
7. 继续走 forward 和 scrcpy 主链路

## USB 线真正重要的后续问题

现在 USB 线最值得继续盯住的，不是首次连接，而是失效处理。

重点包括：

- 物理拔线后的 transport 生命周期
- 坏连接是否及时移除
- 是否误把 USB 失效当成普通会话结束
- 是否错误沿用 TCP/IP 的重连模型

其中最关键的工程判断是：

- `ACTION_USB_DEVICE_DETACHED` 应优先视为 transport 失效信号
- heartbeat 只应作为兜底，不应继续承担主检测职责

当前 `AdbConnectionManager` 已对 `ACTION_USB_DEVICE_DETACHED` 注册广播接收，并在识别到匹配连接后：

1. 标记 transport disconnected
2. 从连接池移除并关闭连接
3. 推送 `UsbDeviceDisconnected`
4. 推送 `ConnectionLost`

这条链路是 USB 稳定性的关键，不应再被其他“软判断”覆盖。

## USB 时序

USB 连接顺序：

1. 用户选择 USB 设备并连接。
2. App 调用 `requestUsbPermission`。
3. 权限授予后进入 `connectUsb(...)`。
4. 通过 `UsbTransportFactory` 创建 transport。
5. 使用 `Dadb.create(...)` 创建连接。
6. 执行 `verifyDadb`。
7. 生成 `usb:<serial>` 设备标识。
8. 推送 `AdbConnected`。
9. 继续进入 forward、push、`start_scrcpy` 和 socket 建链。

USB 断连顺序：

1. 系统发出 `ACTION_USB_DEVICE_DETACHED`。
2. `AdbConnectionManager` 匹配 `usb:<serial>`。
3. registry 移除并关闭连接。
4. 推送 `UsbDeviceDisconnected`。
5. 推送 `ConnectionLost(deviceId)`。
6. 会话进入 disconnected / reconnect 路径。

这里最重要的工程含义是：物理 detach 是硬信号，registry 清理必须及时，事件推送应和清理动作对齐。

## 设备身份约束

设备身份需要稳定统一，但这里说的是 ADB transport serial，不是物理设备唯一身份。

推荐理解方式是：

- 会话层、连接层、保活层都使用同一套 transport serial

如果不同层对同一设备使用不同表示法，后续连接复用、断连清理和状态追踪都会变得不可靠。

当前推荐统一为：

- `usb:<serial>`
- `tcp:<host>:<port>`
- `mdns:<service-name>`

不要自动判断三者是不是同一台物理设备。即使它们最终连到同一部手机，也应被视为三个 transport。

## Wireless Debugging 现状

Wireless Debugging 当前也已经进入“可用但仍需收口细节”的阶段。

核心结论：

- pairing 已可完成
- TLS 连接已可建立
- 端口不应再被理解为固定值

当前工程含义是：

- pairing 成功后，应保存并复用必要的密钥和 peer 材料
- connect 阶段再进入真正的 TLS 建链和 pin 相关逻辑
- mDNS connect service 可作为会话入口，但 service name 才是 mDNS 会话身份

这意味着：

- 不能再通过固定端口推断 TLS 与否
- pairing 结果应被视为 connect 的前置材料，而不是 connect 成功本身
- 不能把 mDNS 解析得到的 `ip:port` 写回为会话身份

## Wireless Debugging 时序

配对阶段：

1. 用户在被控设备打开无线调试并显示配对码。
2. 用户在 App 输入 IP、配对端口和配对码。
3. App 发起 pairing request。
4. 设备返回 pairing success。
5. App 保存 key / peer materials。

连接阶段：

1. App 创建 network / TLS transport。
2. TLS transport 连接设备。
3. 握手成功后执行 `verifyDadb`。
4. 生成 deviceId / serial。
5. 推送 `AdbConnected`。
6. 继续进入 forward 和 `start_scrcpy`。

这两个阶段必须分开记录、提示和排障。pairing 成功不代表 connect 一定成功，connect 失败也不应该立刻归因到配对能力本身。

## Wireless Debugging 后续重点

后续最应继续做清楚的，是三件事：

1. pairing 与 connect 的边界
2. pin 的学习与校验流程
3. 失败路径的提示和观测

## 接手建议

### 先确认是不是回归

不要重新回到已经被验证通过的基础问题，除非出现新的实证回归。

### 先看 transport 边界

USB 问题优先看 transport 生命周期，不要一上来怀疑 UI 或 decoder。

### 先分阶段再排查

Wireless Debugging 问题要先分清：

- pairing 阶段
- connect 阶段
- pin 校验阶段

### 先看真实状态，再决定是否回滚路径

当前正式主路径已经是新 transport 路径，因此除非明确发现回归，不要轻易回退到历史调试路径。

## 接手时最应优先验证的信号

### USB

- 是否收到 detach 广播
- 是否正确匹配到 `usb:<serial>`
- 坏连接是否从 registry 移除
- 后续重连是否走新 transport 路径

### Wireless Debugging

- pairing 是否真正产出密钥材料
- connect 是否进入 TLS 建链
- pin 学习或校验是否有明确结果
- mDNS 是否发现 `_adb-tls-connect._tcp`
- mDNS 会话是否保持 `mdns:<service-name>`，而不是退化为 `tcp:<ip>:<port>`

## 一句话总结

当前项目的连接主链路已经可用，接下来最关键的是把 USB 和 Wireless Debugging 的生命周期边界、错误边界和重连边界继续收紧。
