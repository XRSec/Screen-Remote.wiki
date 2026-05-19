# 编解码器策略、Low Latency 与 C2

更新日期：2026-07-19

相关文档：

- [编码与解码](开发文档-专题-编码与解码)
- [编解码器配置](开发文档-指南-编解码器配置)
- [Metadata 与编解码器分析](开发文档-分析-Metadata-与编解码器分析)
- [传输、控制流与缓冲结论](开发文档-研究-传输控制流与缓冲结论)
- [Server、Socket 与控制流细节](开发文档-研究-Server-Socket-与控制流细节)

## 研究范围

本报告汇总以下研究与落地结果：

- 对比 Screen Remote 与 `external/ScrcpyForAndroid-Miuzarte` 的音视频选择和解码链路。
- 评估 Genymobile/scrcpy `4.0 → 4.1` 对当前客户端的影响。
- 全面升级本地、远端编解码能力模型和运行时 fallback。
- 分析 Vivo/Qualcomm 设备上的 `c2.qti.hevc.decoder.low_latency` 日志与偶发崩溃。
- 明确实时远控场景下 H.264、H.265、AV1、VP8、VP9 及 Opus、AAC、FLAC、RAW 的定位。

这里的“速度”优先指端到端交互延迟、首帧时间和持续稳定性，不只指单帧编码耗时或压缩率。

## 结论摘要

1. 当前默认均衡策略应保持 `H.264 + Opus`。H.264 通常具有更低延迟和最广硬件覆盖，Opus 面向交互式实时音频；这也是 scrcpy 的默认组合。
2. 带宽紧张时使用 `H.265 + Opus`。H.265 的优势是同码率画质或同画质带宽，不应被理解为所有设备上的最低延迟格式。
3. `C2` 是 Android Codec2 组件体系，不是编码格式。不能仅凭名称前缀判断硬件能力，API 29+ 应以 `isHardwareAccelerated`、`isSoftwareOnly`、`isVendor` 和 `isAlias` 为准。
4. 视频 decoder 的 `FEATURE_LowLatency` 是有效加分项，但不能压过“格式匹配、硬件实现、尺寸可用、真实 configure/start 成功”等基本条件。
5. `Codec2Client setOutputSurface -- failed ... BAD_INDEX` 不是本次崩溃根因。日志中 Surface 配置、CSD 解析、视频帧入队都继续成功，真正致命异常是 `ForegroundServiceDidNotStartInTimeException`。
6. 编解码自动选择必须建立在“远端 encoder 能力 × 本地 decoder 能力”的 MIME 交集上，运行时还必须验证尺寸、Surface、configure/start，并能淘汰失败候选。

## 两份前置研究的关键发现

### scrcpy 4.1 的集成影响

从 `2322868e` 更新到 `2926c06c` 后，与当前项目最相关的变化是：

- 新增 VP8、VP9 视频编码与对应协议标识。
- 编码尺寸约束改为首次编码失败后再应用，并通过 `VideoCapabilities.isSizeSupported()` 寻找可用尺寸。
- 新增 `--ignore-video-encoder-constraints`，用于绕过厂商错误上报的编码器能力。
- 修复 VP8/VP9 没有 codec config packet 时的启动和录制处理。
- 修正视频初始尺寸在线程间传递的竞态。

因此客户端不能只增加下拉选项，还必须同步处理 codec ID、MIME、无 CSD 的 VPx 启动路径、decoder 配置和真机测试。

### Miuzarte 与当前项目的互补点

Miuzarte 当时更优秀的部分：

- 保守的 H.264 + Opus 默认值。
- 保留远端 encoder 的格式、硬件/软件、vendor、alias 等结构化信息。
- decoder 失败后的会话重启、分辨率降级和视频启动包恢复。
- 通用 VP8/VP9 MediaCodec 输入路径。
- 更积极的低延迟 AudioTrack 配置。

Screen Remote 原有优势：

- 能配对远端 encoder 与本地 decoder，并支持用户固定具体实现。
- H.264/H.265 CSD 解析和厂商差异处理更完整。
- Opus、AAC、FLAC 配置解析和动态 AudioTrack 输出格式更完整。
- Surface 生命周期、会话事件、日志和用户配置能力更完整。

原实现的主要断层是：远端 MIME 在中间层被降级为名称后重新猜测；VP8/VP9 能被选中但运行时不能完成配置；音频 decoder 名称没有真正用于创建；视频 PTS 被错误缩放；decoder 在 `configure()` 失败后缺少真实候选回退。

## 本轮已落地的编解码升级

### 统一格式目录

`CodecCatalog` 现在是格式名称和 MIME 的唯一映射来源：

| 媒体 | 格式 | MIME |
|---|---|---|
| 视频 | H.264 | `video/avc` |
| 视频 | H.265 | `video/hevc` |
| 视频 | AV1 | `video/av01` |
| 视频 | VP9 | `video/x-vnd.on2.vp9` |
| 视频 | VP8 | `video/x-vnd.on2.vp8` |
| 音频 | Opus | `audio/opus` |
| 音频 | AAC | `audio/mp4a-latm` |
| 音频 | FLAC | `audio/flac` |
| 音频 | RAW | `audio/raw` |

自动探测和运行时主链路不再通过实现名称猜格式；名称推断只保留给用户手填实现名的末级兜底。

### 结构化能力模型

远端 `EncoderCapability` 保留：

- encoder 名称
- codec 与 MIME
- 音频/视频类型
- hardware、software、hybrid、unknown
- vendor
- alias 与 canonical 实现

本地 `DecoderCapability` 保留：

- decoder 名称
- 支持的全部 MIME
- 加速类型
- vendor 与 alias
- 按 MIME 记录的 low-latency 能力

本地枚举使用 `MediaCodecList.REGULAR_CODECS`，避免把不可直接选择的特殊实现混入普通候选。能力缓存以 `ANDROID_ID + Build.FINGERPRINT + SDK_INT + SECURITY_PATCH` 为运行环境签名，系统或安全补丁变化后音视频列表一起失效。

### 自动选择策略

当前选择顺序是：

1. 先按用户首选格式排列格式目录。
2. 只保留远端可编码、本地可解码且 MIME 完全匹配的组合。
3. 用户固定 encoder 或 decoder 时严格验证，不静默换成另一个实现。
4. 自动 encoder 优先非 alias 的硬件实现，其次 hybrid、unknown、software。
5. 自动 video decoder 优先非 alias 的硬件实现，并给当前 MIME 的 low-latency 能力加分。
6. 候选必须经过实际创建、尺寸预检、configure 和 start；失败实现只在当前会话内淘汰，再尝试下一候选。

关闭硬件解码时，候选集合会真正限制为软件 decoder，而不是只改变 UI 排序。

### 视频运行时

- VP8、VP9 已接入 codec ID、MIME、metadata 与无 CSD 的 VPx 配置路径。
- scrcpy 协议 PTS 以微秒直接送入 MediaCodec，不再错误除以 1000。
- H.264 继续使用 SPS/PPS；H.265 支持合并 CSD 和拆分 `csd-0/1/2` 两种厂商路径。
- decoder 预检当前宽高及旋转后的宽高，避免旋转后才暴露尺寸不支持。
- configure/start 失败会淘汰候选；若所有候选都因尺寸失败，可计算建议 `maxSize` 并执行单会话有限次数的降级重连。
- Android 11+ 配置视频 decoder 时请求 `KEY_LOW_LATENCY`。

### 音频运行时

- 用户或自动选择得到的音频 decoder 名称已经进入实际 `createByCodecName()` 路径。
- 创建、configure、start 或运行时解码失败时，可在非固定模式下淘汰当前实现并重建下一候选。
- Opus 解析 `OpusHead`、pre-skip、codec delay 与 seek preroll。
- AAC 解析 `AudioSpecificConfig`。
- FLAC 解析 STREAMINFO。
- RAW 直接走 PCM 播放，不创建压缩音频 decoder。
- AudioTrack 启用平台低延迟性能模式，但保留完整阻塞写循环，防止部分写入导致 PCM 尾部丢失。

### 协议不变量

scrcpy server 不通过额外握手识别 video、audio、control 的角色，只按 `accept()` 顺序分配。因此三个 socket 必须严格串行建立：

1. video
2. audio（启用时）
3. control

任何把三条连接改成 `async/awaitAll` 的优化都会引入角色错配风险。当前实现和单元测试已显式锁定这个顺序。

## 实时远控格式策略

### 视频

| 格式 | 一般延迟倾向 | 带宽效率 | 硬件覆盖 | 当前定位 |
|---|---|---|---|---|
| H.264 | 最低或接近最低 | 中 | 最广 | 默认、速度优先、兼容优先 |
| H.265 | 略高但设备差异大 | 高 | 较广 | 弱网、同码率画质优先 |
| VP8 | 可低延迟 | 较低 | 编码端差异较大 | 特定设备实测后的备选 |
| VP9 | 编码复杂度较高 | 高 | 硬件编码覆盖不稳定 | 非默认，需双端硬件实测 |
| AV1 | 编码复杂度最高 | 最高 | 新设备才逐步普及 | 带宽效率实验项，不作为速度默认值 |

scrcpy 官方文档明确指出 H.265 可能提供更好画质，但 H.264 应提供更低延迟；AV1 encoder 在 Android 设备上仍不普遍。这个结论适合作为默认排序，但不能替代具体设备基准测试。

### 音频

| 格式 | codec 延迟 | 带宽 | 当前定位 |
|---|---|---|---|
| RAW PCM | 最低 | 最高 | USB 或高质量局域网的极限延迟实验 |
| Opus | 很低 | 低 | 默认实时音频方案 |
| AAC | 低至中 | 低 | 广泛兼容的稳定 fallback |
| FLAC | 中 | 高 | 无损需求，不作为低延迟默认值 |

RAW 没有编解码耗时，但大流量可能增加 socket 和 AudioTrack 缓冲，因此“没有 codec 延迟”不等于所有网络上的端到端延迟最低。Opus 是更稳妥的实时压缩默认值。

### 推荐预设

- 默认/最低交互延迟：`H.264 + vendor hardware encoder + vendor hardware low-latency decoder + Opus`。
- 带宽受限：`H.265 + vendor hardware encoder/decoder + Opus`。
- 最大兼容：`H.264 + AAC`。
- USB/稳定局域网极限音频实验：`H.264 + RAW`，但必须同时观察网络队列和 AudioTrack 缓冲。

同一芯片上的某条 H.265 low-latency 路径可能优于有缺陷的 H.264 实现，所以最终结论仍以“首帧、持续 FPS、丢帧、温度、端到端延迟”的真机数据为准。

## C2 与硬件实现的判断

### C2 不是格式

以下名称描述的是实现组件，不是 H.264/H.265 等格式本身：

- `c2.qti.*`：Qualcomm vendor Codec2 实现。
- `c2.exynos.*`：Samsung/Exynos vendor 实现。
- `c2.mtk.*`：MediaTek vendor 实现。
- `c2.android.*`：Android 平台 Codec2 实现，通常是软件路径。
- `OMX.google.*`：Google OMX 软件实现。

名称只能作为低版本 Android 的启发式信息。API 29+ 的权威判断应来自 `MediaCodecInfo` 的结构化标志；`c2.android.*` 不能因为带有 `c2` 就被当成硬件实现。

### Low Latency 的正确使用

- `FEATURE_LowLatency` 是 decoder 能力，不是通用 encoder 能力。
- Android 11+ 可通过 `MediaFormat.KEY_LOW_LATENCY` 请求 decoder 低延迟运行。
- 名称含 `.low_latency` 是厂商实现提示，不应代替能力查询。
- low-latency 可能增加功耗，且仍需经过实际 configure/start 和真机数据验证。

Vivo/Qualcomm 日志中的 `c2.qti.hevc.decoder.low_latency` 是一个很有价值的 Qualcomm H.265 低延迟候选；它适合 H.265 弱网/画质方案，但不能据此推出“H.265 一定比 H.264 更快”。

## `BAD_INDEX` 与实际崩溃复盘

### 日志证据

日志先出现：

```text
Codec2Client setOutputSurface -- failed to set consumer usage (6/BAD_INDEX)
```

但紧接着又出现：

```text
Surface configure completed
H.265 解码器 配置完成（使用真实 Surface）
H265 CSD 已累积并完成配置
已送入视频帧
输出格式变化
```

说明该条 `BAD_INDEX` 是 Qualcomm Codec2 在设置同一 Surface/consumer usage 时的可恢复日志，本次没有阻止 decoder 配置和帧输入。

真正导致进程退出的是：

```text
android.app.RemoteServiceException$ForegroundServiceDidNotStartInTimeException
Context.startForegroundService() did not then call Service.startForeground()
```

### 根因

前台服务的 ADD、REMOVE、心跳移除和停止存在竞态：旧的停止请求可能正在 `stopSelf()`/降级前台状态，新的 `startForegroundService(ACTION_ADD_DEVICE)` 又到达；代码因旧 `isRunning` 状态没有及时、无条件执行新的 `startForeground()`，最终触发系统前台化超时。

这也解释了问题为什么偶发、后续重新连接又可能正常。

### 已实施修复

- 每次 `ACTION_ADD_DEVICE` 都立即调用 `startForeground()`，不依赖旧 `isRunning`。
- 使用 `stopSelfResult(startId)` 拒绝过期停止请求，避免旧请求关闭更新的 start。
- Service 生命周期和通知更新统一回到主线程串行执行。
- 改为 `START_NOT_STICKY`，避免空 intent 重启无法恢复保护列表却再次违反前台化时限。
- 心跳任务使用引用身份确认保护对象，旧心跳结果不能删除同 ID 的新保护请求。
- 心跳协程使用 `SupervisorJob` 并正确传播取消。
- ADB 重连只恢复原始精确 transport/endpoint，旧连接结果不能误断开更新后的连接。

## 验证状态

2026-07-19 已执行以下针对性 JVM 回归：

```bash
./gradlew :app:testDebugUnitTest \
  --tests 'com.screen.remote.android.core.domain.model.CodecCatalogTest' \
  --tests 'com.screen.remote.android.infrastructure.media.codec.CodecSelectorTest' \
  --tests 'com.screen.remote.android.infrastructure.media.video.VideoNalParserTest' \
  --tests 'com.screen.remote.android.infrastructure.media.video.VideoPacketCodecModeTest' \
  --tests 'com.screen.remote.android.infrastructure.media.audio.*' \
  --tests 'com.screen.remote.android.infrastructure.scrcpy.connection.VideoCodecHeaderTest' \
  --tests 'com.screen.remote.android.infrastructure.scrcpy.connection.ConnectionSocketOrderTest' \
  --tests 'com.screen.remote.android.service.ScrcpyServiceHeartbeatMonitorTest'
```

结果：`BUILD SUCCESSFUL`。

当前仍需真机覆盖：

- Qualcomm、MediaTek、Exynos 至少各一台设备。
- H.264/H.265/AV1/VP8/VP9 的首帧、旋转、Surface 重建和断线重连。
- Opus/AAC/FLAC/RAW 的初始化、运行时 fallback、长时间播放和音画同步。
- 厂商能力误报、超大分辨率和 `maxSize` 自动降级。
- 连续快速连接/断开时的前台服务竞态压力测试。
- 同一设备上 H.264 与 H.265 的首帧、帧延迟、掉帧、功耗和温度基准。

## 主要代码位置

- `core/domain/model/CodecCapabilities.kt`：格式目录与结构化能力模型。
- `core/data/datastore/LocalDecoderCache.kt`：本地能力检测和 low-latency 查询。
- `infrastructure/media/codec/CodecSelector.kt`：双端能力交集与候选排序。
- `infrastructure/media/video/VideoCodecManager.kt`：尺寸预检和 decoder 候选管理。
- `infrastructure/media/video/VideoDecoderConfigurator.kt`：配置、低延迟请求与 configure fallback。
- `infrastructure/media/video/VideoDecoderPacketProcessor.kt`：CSD、VPx 和视频 PTS。
- `infrastructure/media/audio/AudioFormatHandler.kt`：音频格式解析和 decoder fallback。
- `infrastructure/media/audio/AudioTrackManager.kt`：播放缓冲与完整写入。
- `infrastructure/scrcpy/connection/ConnectionSocketManager.kt`：媒体/控制 socket 串行建链。
- `service/ScrcpyForegroundService.kt`：前台化与 start/stop 竞态修复。
- `service/ScrcpyServiceHeartbeatMonitor.kt`：保护对象身份和精确连接重建。

## 外部依据

- [scrcpy 视频文档](https://github.com/Genymobile/scrcpy/blob/master/doc/video.md)
- [scrcpy 音频文档](https://github.com/Genymobile/scrcpy/blob/master/doc/audio.md)
- [Android MediaCodecInfo](https://developer.android.com/reference/android/media/MediaCodecInfo)
- [Android CodecCapabilities](https://developer.android.com/reference/android/media/MediaCodecInfo.CodecCapabilities)
- [Android 支持的媒体格式](https://developer.android.com/media/platform/supported-formats)
- [Android 11 低延迟媒体能力](https://developer.android.com/about/versions/11/features)
- [Opus RFC 6716](https://datatracker.ietf.org/doc/rfc6716/)
