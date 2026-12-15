# 🔬 altic-dev/FluidVoice — 全方位深度调研

> 调研日期：2026-12-16 | 版本：v1.6.14 | Stars: 13,587 ⭐ | Forks: 1,038 | Open Issues: 147 | 许可证：GPL-3.0（Fluid Intelligence 引擎私有）
> GitHub: https://github.com/altic-dev/FluidVoice

## 📌 一句话定位

macOS 上的全本地语音听写应用——多种本地语音模型（Parakeet/Nemotron/Whisper/Cohere/Apple Speech）+ 可选的本地 AI 增强（Fluid Intelligence）+ 命令/写作双模式，音频不出机；核心 GPLv3 开源、增强引擎私有。

> **本次重写说明（2026-12-16）**：旧稿（4,323⭐ 时代）三处源码均为"简化骨架"伪代码，且错过三个重大变化：①架构从 macOS 独占扩张为 Windows/iPhone beta、Linux/Android waitlist；②核心模型矩阵重构（Parakeet 重建、Cohere V2 加入、Nemotron 3.5）；③隐私信任事件——README 新增假官网 `fluidvoice.org` 警示。本次实读 `ASRService.swift`（8,527 行）等真实源码，补一手 Issue 与 2026 横评。

---

## ⭐ 项目亮点（差异化）

1. **"代码公开、执行私密"的产品哲学** — 语音识别、AI 增强、音频历史全在本地；除非用户主动填入 OpenAI/Groq API Key，否则没有任何数据离开 Mac。律师/记者/金融从业者的"物理隔离"比隐私承诺更有说服力。
2. **Parakeet 流式实现的"几乎零延迟"** — NVIDIA Parakeet TDT 0.6B v3 吞吐号称 ~3,333× 实时、感知延迟 <100ms（第三方引 NVIDIA Open ASR Leaderboard，需交叉核对）；对比 Whisper"录完整段才出字"，主观体验差异极大。
3. **两段式处理流水线** — 第一段语音模型转原始文字，第二段 Fluid Intelligence 本地模型补大小写/标点/理格式；增强层可关闭或换云端。
4. **Write Mode + Command Mode 双模式** — 不只听写，还能语音操控 Mac（开 App、跑快捷指令、选中文本改写），从"输入工具"升级为"自动化入口"。
5. **多平台扩张中** — Mac 稳定，Windows/iPhone beta，Linux/Android waitlist（旧稿称"macOS 独占"已过时）。

---

## 🏗️ 项目架构全景

```
Sources/Fluid/
├── fluidApp.swift / AppDelegate.swift / ContentView.swift   # 应用入口与 SwiftUI 主视图
├── Services/                      # 核心服务层（90+ 文件，本次实读目录）
│   ├── ASRService.swift           # ASR 中央调度（8,527 行！含 TranscriptionExecutor）
│   ├── ASRService+DictationLiteralFormatting.swift          # 字面格式化
│   ├── ASRService+SpokenPunctuationFormatting.swift         # 口述标点格式化
│   ├── AppleSpeechProvider.swift / AppleSpeechAnalyzerProvider.swift
│   ├── CohereV2Provider.swift / CohereV2SpeechModelCatalog.swift
│   ├── CommandModeService.swift / AppleIntelligenceCommandProvider.swift
│   ├── DictationPostProcessingService.swift                 # AI 增强编排
│   ├── DictationAIPostProcessingGate.swift                  # 增强开关与回退门禁
│   ├── DictationAIStreamPreviewBuffer.swift                 # 流式预览缓冲
│   ├── AudioDeviceService.swift / AudioCaptureIdlePolicy.swift
│   ├── AudioCaptureReadinessGate.swift / AudioStartupGate.swift
│   ├── AudioEngineRetirementDrain.swift / BoundedAudioHardwareQueue.swift
│   ├── DictationGPUCoordinator.swift / DictationMuteTimeline.swift
│   ├── AccessibilityMessagingTimeout.swift / ActiveAppMonitor.swift
│   └── ...（DictationOverlay/ContextCapture/AutoSend/CustomDictionary 等）
├── TextNormalization/            # 文本归一化（内置词典、URL 保护）
├── Persistence/                  # Keychain / UserDefaults
├── Networking/                   # AI Provider（OpenAI/Groq）
├── Models/ / UI/ / Views/ / Analytics/ / Theme/
├── CoreAudioCaptureSupportBridge.c/.h                       # C 层音频采集桥
└── Resources/ / Assets.xcassets/
```

**架构演进信号**：旧稿描述"~40 服务文件"，实际当前 90+ 文件；新出现 `AudioCaptureIdlePolicy`/`AudioStartupGate`/`AudioEngineRetirementDrain`/`BoundedAudioHardwareQueue` 等一组"音频硬件生命周期治理"类——说明项目已从"能用"进入"稳定期工程深耕"，这是 README 看不到的成熟度线索。

---

## 💡 应用场景与启发（重点章节）

### 典型场景

- **程序员语音编码**：Write Mode 在 VS Code/Cursor 语音写代码注释，每应用独配 prompt。
- **隐私敏感职业**：律师/医生/记者，音频与转录全本地，不出机。
- **语音自动化**：Command Mode 语音开 App、跑快捷指令（需熟悉指令语法）。
- **离线环境**：飞机、火车、弱网场景，本地模型首次下载后可离线工作。
- **残障辅助**：免费、离线、跨应用文本注入，降低语音输入门槛。

### 给同类需求的解决思路

1. **"核心开源 + 增强引擎私有"的可持续模式** — 核心听写 GPLv3 免费，本地 AI 增强引擎（Fluid Intelligence）私有维护。但要注意它对信任的反噬：上游横评提到"Fluid Intelligence 闭源，安全审计无法全链路"——**开源增值与可审计性是一对矛盾**，需要在产品叙事上处理。
2. **Privacy-by-Default 的实现方式值得抄** — 不是"隐私政策承诺"，而是架构堵死出口：本地处理 + 云端 API Key 手动配置 + Analytics opt-out + README 明确"Not Collected"清单（声音/转录/选中文本/提示词/终端命令/窗口标题/文件路径/剪贴板）。
3. **串行化 + 可取消的任务链** — `TranscriptionExecutor` 用 Task 链严格串行化 CoreML 转录，并新增 `cancelAndAwaitPending()` 真正取消排队任务（旧稿伪代码只画了串行，没画取消）。任何"GPU 推理不能并发"的场景都能借鉴这个 actor 模式。

---

## 🧠 核心源码深度解读（实读，代码克制）

### 模块一：`TranscriptionExecutor` — 可取消的串行化任务链

实读 `Sources/Fluid/Services/ASRService.swift`（8,527 行文件头）。旧稿伪代码只有简化串行，真实实现多了**取消登记**与**可观测埋点**：

```swift
private actor TranscriptionExecutor {
    private var lastTask: Task<Void, Never>?
    private var operationCancellations: [UUID: () -> Void] = [:]
    func run<T>(benchmarkSessionID: Int?, _ operation: @escaping () async throws -> T) async throws -> T {
        let previous = self.lastTask
        let operationID = UUID()
        let task = Task<T, Error> {
            _ = await previous?.result           // 等前一个完成
            try Task.checkCancellation()         // 关键：等完后仍检查取消
            return try await operation()
        }
        self.operationCancellations[operationID] = { task.cancel() }
        self.lastTask = Task { _ = try? await task.value }
        defer { self.operationCancellations.removeValue(forKey: operationID) }
        return try await task.value
    }
    func cancelAndAwaitPending() async {          // teardown 时取消真实排队工作
        for cancel in self.operationCancellations.values { cancel() }
        _ = await self.lastTask?.result
        self.operationCancellations.removeAll()
    }
}
```

洞察：`wait previous → checkCancellation → run` 三段式解决"排队时在等待中被取消却仍执行"的竞态；`cancelAndAwaitPending()` 让退出应用时能回收正在排队的转录。这是"严格串行 + 可取消"的完整范式，旧稿完全缺失后半段。旁边还有 `logTranscriptionExecutorPhase` 按 `systemUptime` 打点——性能诊断做进生产代码。

### 模块二：`ASRStopUIInvalidationGate` — 停止按钮与最终转录的顺序博弈

同文件，结构体用状态位协调"停止时 UI 刷新"与"最终转录落盘"的顺序：

```swift
struct ASRStopUIInvalidationGate {
    private(set) var isDeferring = false
    private var hasOutputPipelineHold = false
    private var stopDidFinish = false
    mutating func holdForOutputPipeline() {   // 延迟 UI 失效，等输出管线
        self.isDeferring = true
        self.hasOutputPipelineHold = true
    }
    // 注释：owner 必须始终 finish gate；重复 finish 无害，便于提前返回路径共享清理
}
```

洞察：注释明确"owner 必须始终 finish gate，重复 finish 无害"——这是幂等清理契约，避免早退路径漏清理导致 UI 永久卡住。这类"生命周期闸门"在异步流水线里极常见。

### 模块三：口述标点/字面格式化拆成独立扩展文件

`ASRService+DictationLiteralFormatting.swift` 与 `ASRService+SpokenPunctuationFormatting.swift` 把"口述标点识别"和"字面格式化"拆为独立 extension，配合 `TextNormalization/` 目录的内置词典（见 Issue #1571 词典会改写 URL 路径的 bug）。洞察：**文本后处理是独立于 ASR 的可测试层**，扩展文件拆分让它能单独迭代而不动 8,527 行的主调度器——这是超大单文件常用拆分手法。

---

## 🌐 全网口碑画像（2026 年，均标注来源）

1. **[什么值得买《macOS 最强本地语音输入来了》](https://post.m.smzdm.com/p/a7089p85/)** — 好评：隐私"从架构堵死出口"，按住说话松手出字；两段式处理（语音模型 + Fluid Intelligence 补标点大小写）。客观提示：Apple Silicon Neural Engine 延迟 <100ms，Intel Mac 用 Whisper 体验打折；8GB 内存建议 Parakeet 系列。
2. **[AI星球《开源免费平替 Wispr Flow》](https://www.aixq.cc/56112.html)** — 关键数据：Stars ~5,400（2026-07）、核心维护者 2–3 人、Bus Factor 偏低；v1.6.0 Parakeet 重建后连续上 Trending，单日最高 +830。局限：中文增强不如英文、多人说话不区分、Fluid Intelligence 闭源无法全链路审计。
3. **[The Tech Archive 英文评测](https://aitecharchive.com/articles/best-free-local-dictation-mac-fluid-voice-guide)** — Parakeet TDT 0.6B v3 vs Whisper Large v3 吞吐对比（~3,333× vs 50–100× 实时，延迟 <100ms vs 500ms–2s，WER 6.34% vs 5–7%，25 vs 99+ 语言，引 NVIDIA Open ASR Leaderboard）；实测坑：首次模型下载进度条卡 3% 数分钟属正常（分配存储+校验权重），别强退。
4. **[YapToText 双厂商自报对比](https://yaptotext.com/wispr-flow-vs-fluidvoice)** — 立场声明清晰（作者自产竞品，已标注）：FluidVoice 免费 GPL-3.0、本地、macOS 15+，Windows/iPhone beta；Wispr Flow $15/月云处理、四平台。结论一致：FluidVoice 胜在免费与隐私，Wispr 胜在全平台与润色。
5. **[Infina 三方对比](https://www.infina.so/fluidvoice-vs-wispr-flow)** — 指出两者共同缺口：都需按键/点击启动，非免提；Infina 主打免提（"type/send it/open"语音触发）作为第三选项。（竞品立场，已标注）
6. **一手 Issue 群（2026-12，均 open）** — 高频可靠性问题密集爆发：[#1574](https://github.com/altic-dev/FluidVoice/issues/1574) fluid-1.1-splash 长听写不吐结束符，"TL;DR," 重复 167 次直到 maxOutputTokens 且被输入；[#1573](https://github.com/altic-dev/FluidVoice/issues/1573) Command Mode 在 Gemini 3/4 模型 HTTP 400（functionCall parts 缺 thought_signature）；[#1571](https://github.com/altic-dev/FluidVoice/issues/1571) 内置词典在 History 前改写 HTTP(S) URL 路径与查询值；[#1568](https://github.com/altic-dev/FluidVoice/issues/1568) Smart Capitalization 改掉内联代码标识符大小写；[#1567](https://github.com/altic-dev/FluidVoice/issues/1567) Apple 屏幕共享时插入杂散 "v" 或无文本；[#1572](https://github.com/altic-dev/FluidVoice/issues/1572) v1.6.14 隐藏 Dock 图标时 Cmd+W 退出整个 App。
7. **信任事件：假官网警示** — README 明确列出非官方域名，提醒用户只从官方 GitHub / Homebrew 安装。AI 产品在获客期出现冒名站点是常见风险，项目把它写进 README 是负责任的做法。

---

## ⚔️ 竞品对比 + 🎯 核心研判

| 维度 | FluidVoice | Wispr Flow | SuperWhisper | macOS 内置听写 |
|---|---|---|---|---|
| 价格/许可 | 免费 GPL-3.0（增强引擎私有） | $144/年 专有 | $84.99 买断 专有 | 免费内置 |
| 处理位置 | 全本地（可选云） | 云端为主 | 本地/云混合 | 本地 |
| 语音模型 | Parakeet/Nemotron/Whisper/Cohere/Apple 多种 | 云端黑盒 | 多模型 | Apple Speech |
| 平台 | macOS 稳，Win/iOS beta | Mac/Win/iOS/Android | macOS | macOS |
| AI 润色 | 本地 Fluid-1 + 可选云 | 云端内置 | 部分 | 无 |
| 语音控制 | Command Mode | 部分 | 无 | 无 |
| 稳定性信号 | 147 open issues，近期 bug 密集 | 成熟商业 | 成熟商业 | 系统级 |

**核心研判**：FluidVoice 是**"用开源与隐私换取细分市场"的典型**——在"Mac + 隐私 + 免费 + 低延迟"这个四象限里几乎无对手，Parakeet 流式体验是真实差异点。但它有三个结构性短板：①**Bus Factor 2–3 人**、维护压力随 147 open issues 上升；②**Fluid Intelligence 私有化**与开源审计诉求冲突；③近期（v1.6.14）可靠性 bug 密集爆发（增强循环 167 次、词典改 URL、屏幕共享注入失败），说明快速迭代正在牺牲稳定性。

**风险点**：①假官网冒名（README 已警示，用户需走官方渠道）；②本地效果强依赖硬件（8GB 内存建议 Parakeet，Intel 体验打折）；③中文增强成熟度明显低于英文，中文用户预期需下调。

**趋势判断**：macOS 本地听写赛道正被"Wispr Flow 式云润色"与"FluidVoice 式本地隐私"两条路线撕开。FluidVoice 的多平台扩张（Win/iOS beta）说明它想突破 macOS 天花板，但当前稳定性问题会拖累扩张。**用它的人：重视隐私的 Mac 用户、愿忍受磨合期的早期采用者；别用于：需要开箱即用稳定性的生产工作流或强中文场景。**

---

## 📂 关键文件路径速查

| 文件 | 说明 |
|---|---|
| `Sources/Fluid/Services/ASRService.swift` | ASR 中央调度（8,527 行；TranscriptionExecutor 串行化+取消，本次实读）|
| `Sources/Fluid/Services/ASRService+SpokenPunctuationFormatting.swift` | 口述标点格式化（独立可测层）|
| `Sources/Fluid/Services/ASRService+DictationLiteralFormatting.swift` | 字面格式化 |
| `Sources/Fluid/Services/AudioCaptureReadinessGate.swift` 等音频组 | 音频硬件生命周期治理（新增稳定性工程）|
| `Sources/Fluid/Services/CohereV2Provider.swift` | Cohere V2 语音模型集成（新）|
| `Sources/Fluid/Services/DictationAIPostProcessingGate.swift` | AI 增强开关/回退门禁 |
| `Sources/Fluid/Services/CommandModeService.swift` | 命令模式（语音控制 Mac）|
| `Sources/Fluid/TextNormalization/` | 文本归一化 + 内置词典（Issue #1571 相关）|
| `CoreAudioCaptureSupportBridge.c/.h` | C 层音频采集桥 |
| `Package.swift` | SPM 依赖（FluidAudio/DynamicNotchKit/AppUpdater）|
