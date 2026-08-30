# 事件、监控与 Shell 接入

[English](Events-Monitoring-and-Shell-Integration) · [会话状态与事件](开发文档-架构-会话状态与事件)

项目有两套用途不同的事件模型：`SessionEvent` 是活动远控会话的正式运行时输入；`ScrcpyEventBus` 是应用级跨组件通知、统计和兼容投影。后者不能替代 Session 状态机。

## Session 事件优先

会改变 ADB/server/socket/decoder/cleanup/reconnect 事实的事件进入当前 `Session.handleEvent()`，由单一 Channel 串行归纳为 `SessionState` 与 component snapshot。新主链路不得只推全局 bus 而不更新 Session。

`ScrcpyEventBus` 适合：

- USB detach、connection lost 等跨模块通知。
- Shell/forward/file push 的观测统计。
- 视频/音频帧、socket bytes 等可采样遥测。
- Native 状态/错误回调和主线程投递。

它不适合保存用户配置、拥有连接资源、决定重连预算或成为 UI 唯一真相。

## Bus 流转与采样

`ScrcpyEventLoop` 使用 unbounded Channel 串行取事件，先由 `ScrcpyEventLogger` 记录，再调用该事件类注册的 handler。`ScrcpyEventMonitor` 把 Shell、forward、文件、ADB verify、server log、socket、媒体、设备屏幕、连接和异常投影到 device monitor state。

- `needsSampling()` 的高频事件每 100 个记录一次，统计仍累计总量。
- 生命周期、失败、用户动作和资源边界不采样，否则会丢失关键顺序。
- 因 Channel 无界，生产者仍需在源头聚合高频数据；不能把每个 byte 或 pointer sample 无限制推入 bus。
- handler 注册当前按事件 class 只保留一个函数；新增消费者前先确认是否会覆盖既有 handler。
- monitor state 是诊断投影，断开时按 device id 清理；不反向驱动 Session。

## Shell API

`AdbShellManager.execute(connection, command, retryOnFailure, reportToEventBus)` 在 IO dispatcher 执行命令，并按结果发布 `ShellCommandExecuted` 或 `ShellCommandFailed`。只读属性、heartbeat 等内部探测可关闭 bus 上报，避免噪音。

选择入口：

- 单次命令：`AdbConnection.executeShell()`；需要统一统计时通过 `AdbShellManager.execute()`。
- 持续输出：`openStreamingShellStream()`，使用 delayed-ACK 流式 lane。
- 交互终端：`openPtyShellStream()`，失败时由实现决定是否回退 raw stream。
- scrcpy 专用 server/forward 编排仍归 `ConnectionLifecycle`，不要塞进通用 Shell manager。

会话启动流程会把 `ScrcpyConfig` 中的 `shellPassword` 传入 `AdbConnection`。`shellPassword` 仅在会话启动与兼容模式启动应用等明确需要提权执行的入口上，以调用端明确要求的方式（`useShellPassword = true`）执行。

连接侧不再对所有命令做通用 `echo <password> | su -c <command>` 自动兜底重试；是否使用 `su` 由具体调用点决定。

## 接入检查

- 这是会话事实、跨模块通知、遥测，还是单纯函数返回值？
- 是否有 device/session correlation，且不会把 mDNS resolved endpoint 冒充 transport identity？
- command 的参数是否安全引用，输出是否可能包含敏感信息或无界大文本？
- 失败、取消和 stream close 是否只上报一次且保持取消语义？
- 高频数据是否在源头聚合并明确采样？
- 投影是否被误用为资源所有者或重连触发器？
