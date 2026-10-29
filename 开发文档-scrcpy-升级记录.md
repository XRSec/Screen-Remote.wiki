# scrcpy Server 集成与升级

[English](Scrcpy-Server-Integration-and-Upgrade)

更新日期：2026-10-29

## 当前基线

Screen Remote 当前内置官方 scrcpy server `5.0.1`。`app/build.gradle.kts` 是版本、下载 URL、资产路径和 SHA-256 的唯一事实源：

- `scrcpyServerVersion = "5.0.1"`
- 资产：`app/src/main/assets/scrcpy-server.jar`
- 构建前校验：`:app:verifyScrcpyServerVersion`
- 明确更新任务：`:app:updateScrcpyServer`

不在 wiki 中另外维护可能与 Gradle 漂移的 hash 副本。

## 当前客户端协议假设

- server 启动参数显式开启 `send_device_meta=true` 和 `send_stream_meta=true`。
- scrcpy 根据 `accept()` 顺序分配 socket 角色，没有客户端角色握手。
- 客户端必须严格串行建立 video、可选 audio、control 通道，不得并发。
- 所有必需通道完整建立且 video dummy byte 就绪后，才能对上层暴露连接集合。
- 固定长度 metadata 必须完整读取，不得假设一次 read 填满头部。
- video 和 audio 分别协商；audio codec ID 为零时可在运行时禁用音频。
- 协商后 codec 和分辨率是运行时事实，不回写覆盖用户偏好。
- 关闭远程显示通过 control 消息 `SET_DISPLAY_POWER` 实现，不依赖过期 server 启动参数。

## 关键实现边界

| 边界 | 当前实现 |
| --- | --- |
| server 参数与启动 | `infrastructure/scrcpy/connection/internal/ServerSetup.kt` |
| SCID、forward 与 socket 建链 | `infrastructure/scrcpy/connection/` |
| video/audio metadata | `ConnectionMetadataReader.kt` 与 `infrastructure/scrcpy/stream/` |
| control protocol | `infrastructure/scrcpy/protocol/ScrcpyProtocol.kt` |
| control 写入 | `infrastructure/scrcpy/controller/ScrcpyControllerTransport.kt` |
| server 资产与校验 | `app/build.gradle.kts` |

## 升级流程

1. 先审阅上游 server 协议变化，不以桌面客户端 UI 变化替代协议审查。
2. 同步修改 `scrcpyServerVersion`、SHA-256 和客户端协议实现。
3. 运行 `./gradlew :app:updateScrcpyServer`，由构建任务下载与校验资产。
4. 核对 server 启动参数、socket 数量与顺序、dummy byte、metadata、packet 格式和 control 消息。
5. 运行协议与 socket 顺序测试，再运行完整单元测试与 debug 构建。
6. 在 USB、TCP 和 Wireless Debugging 至少一个真机链路上验证启动、视频、可选音频、control 和清理。

## 回归锚点

```bash
./gradlew testDebugUnitTest --tests '*ConnectionSocketOrderTest'
./gradlew testDebugUnitTest --tests '*ScrcpyStreamProtocolTest'
./gradlew :app:verifyScrcpyServerVersion
./gradlew assembleDebug
```

当 server 接口、metadata 或 control 协议变化时，还必须增加或更新对应的定向测试。
