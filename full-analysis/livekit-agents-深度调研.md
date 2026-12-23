# livekit/agents 深度调研

> 重写日期：2026-12-24｜原调研：2026-08-30｜Stars：13,546 → **16,010**（+18%）｜Forks：4,432｜Open Issues：1,339｜语言：Python（另有 AgentsJS）｜许可：Apache-2.0（轮次检测模型另有 LiveKit Model License）｜最后推送：2026-12-23
>
> **重写说明**：旧稿「源码深度解读」明言「源自 README 示例与结构」，未读任何实现文件；口碑仅列仓库硬信号并自承「具体第三方评测未逐条抓取、未编造外部引用」，全文 0 条外部口碑链接。本次实读 `llm/_strict.py`、`llm/fallback_adapter.py`、`voice/amd/_fsm.py` 等核心实现，结合 2026-12 多份独立评测与一手 Issue 全文重写，并纠正「唯一可完整自托管全栈」等过度表述。

## 1. 项目定位（一句话）

**LiveKit Agents 是构建实时语音/多模态 Agent 的开源框架**：把 Agent 作为参与者接入 WebRTC 房间，用 `AgentServer`（任务调度）→ `AgentSession`（单次会话编排）→ `Agent`（指令与工具）三层原语组合 STT/LLM/TTS 或端到端 Realtime 模型，配合语义轮次检测、MCP 工具、SIP 电话与 judge 测试框架；可自托管 LiveKit server 与任意模型，也可搭配 LiveKit Cloud。

## 2. 项目亮点（差异化）

1. **房间模型（Room Model）而非纯电话流水线**：Agent 以 participant 身份加入 WebRTC room，天然支持语音+视频+屏幕共享+多人同房间+人工接管，这是纯 SIP/电话编排框架不具备的底座能力。
2. **Answering Machine Detection（AMD）是可解释状态机**：`voice/amd/_fsm.py` 把「真人 / 语音信箱 / IVR / 筛选器 / 不可用」建模为显式 FSM，且区分「阶段」与「每轮预测」（`uncertain`/`wait` 不改变阶段），允许后续轮次纠正早先判断。
3. **工具调用的严格 schema 与语音专属控制**：`llm/_strict.py` 把 Pydantic schema 转成 OpenAI strict 方言（禁止 `additionalProperties`、全部字段 required，并提供 `null_sentinel_for_defaults` 与解码侧配合）；另有 `disallow_interruptions()`、四种 `on_duplicate` 模式与中断工具结果保留，避免模型重复调用。
4. **多 LLM 故障切换 Adapter**：`FallbackAdapter` 带 `attempt_timeout`/`first_token_timeout`/`sticky`/`retry_on_chunk_sent`，首 token 超时即 failover，连模型「长时间思考不吐字」也能触发切换。
5. **可观测与测试内建**：`telemetry/loop_monitor.py` + OpenTelemetry 埋点，配合 `uv run pytest --unit` 与 `result.expect.next_event().is_function_call(...).judge(llm, intent=...)` 的 judge 式事件序列断言。

## 3. 核心架构

- **核心包**：`livekit-agents/livekit/agents/` 下按职责分 `voice/`（`agent.py` / `agent_session.py` / `agent_activity.py` / `endpointing.py` / `generation.py` / `speech_handle.py` / `amd/` / `ivr/` / `avatar/` / `room_io/` / `background_audio.py`）、`llm/`（provider format、realtime、fallback_adapter、strict、mcp、tool_context）、`stt/`、`tts/`、`telemetry/`、`job.py`。
- **调度与会话**：`AgentServer` 接收 LiveKit dispatch 并为每个 job 起 `JobContext`；`AgentSession` 管一次交互的 VAD/STT/LLM/TTS、轮次与工具；`Agent` 是可热插拔的指令+工具单元，通过 `on_enter` 与返回下一个 Agent 实现 handoff。
- **双路线模型接入**：级联管线（STT → LLM → TTS，模型可任意替换）与端到端 Realtime（OpenAI Realtime / GPT-Live / Gemini Live / Meta 等 `_realtime/` 实现）并存，另有 `duplex_adapter.py` / `decision_fallback_adapter.py` 做混合编排。
- **传输层**：WebRTC room（`room_io/`）、SIP 电话（配合 LiveKit telephony stack）、RPC/Data API 与客户端交换数据；`_pre_connect_audio.py` 处理接通前音频，IVR 与 AMD 在电话场景前置分流。
- **多语言**：Python 为主，JS/TS 对应 `livekit/agents-js`。

## 4. 应用场景与启发

- **适用**：App 内语音/视频助手、多模态同屏客服、数字人/虚拟导购、多人协同会议翻译、人工热转接与电话呼入/呼出（SIP + AMD/IVR）、数据不出域的合规语音 AI。
- **可复用架构思路**：① **「房间/会话/ Agent」三层解耦**把媒体传输、交互生命周期与业务逻辑分离，同一会话内可热插拔模型与交接 Agent；② **AMD 阶段与每轮预测分离 + RECOMMENDED 仅作引导不设硬限**，是「模型分类结果不可靠时如何做状态机」的实用范式；③ **strict schema 转换器与解码侧 sentinel 成对设计**，避免把「可选字段」硬塞进不支持 default 的严格模式。
- **不适用/边界**：纯文本对话（杀鸡用牛刀）；不愿运维媒体服务器的极简需求（应选托管 SaaS）；复杂分支 IVR 流程在房间模型下比 Pipecat 帧级 DAG 更受约束（[Context Studios 评测](https://www.contextstudios.ai/guides/best-ai-voice-agents-voice-ai-tools-2026)）；默认轮次检测模型受独立专有许可，禁止在 LiveKit 框架外使用。

## 5. 源码深度解读（真实片段）

### 5.1 AMD 呼叫分类状态机（`livekit-agents/livekit/agents/voice/amd/_fsm.py`，2.6 KB）

```python
RECOMMENDED = {
    AMDCategory.MACHINE_SCREENING: frozenset({AMDCategory.MACHINE_SCREENING,
        AMDCategory.HUMAN, AMDCategory.MACHINE_VM, AMDCategory.MACHINE_IVR,
        AMDCategory.MACHINE_UNAVAILABLE, AMDCategory.UNCERTAIN, AMDCategory.WAIT}),
    AMDCategory.HUMAN: frozenset(),
    AMDCategory.MACHINE_UNAVAILABLE: frozenset(),
}
LIKELY_HUMAN_STAGES = frozenset({AMDCategory.MACHINE_SCREENING, AMDCategory.MACHINE_IVR})

def transition(state: AMDCategory, prediction: AMDCategory) -> Transition:
    if not RECOMMENDED[state]:
        raise ValueError(f"invalid AMD transition: {state} -> {prediction}")
    match prediction:
        case AMDCategory.HUMAN | AMDCategory.MACHINE_UNAVAILABLE:
            return Transition(prediction, (Effect.COMPLETE,))
        case AMDCategory.MACHINE_IVR:
            return Transition(prediction, (Effect.EXTRACT_MENU,))
        case AMDCategory.UNCERTAIN | AMDCategory.WAIT:
            return Transition(state)
```

设计要点写在模块 docstring：`uncertain` 与 `wait` 是**每轮预测而非阶段**，保持当前状态；`RECOMMENDED` 只引导分类器、不限制其它类别纠正早先阶段；在 screening/IVR 阶段首次预测为 `HUMAN` 时归为 `uncertain`，由下一轮定夺——把「短问候既像真人也像录音」的语音歧义显式建模。

### 5.2 OpenAI strict 工具 schema 转换器（`livekit-agents/livekit/agents/llm/_strict.py`，12.5 KB）

```python
def to_strict_json_schema(model, *, null_sentinel_for_defaults: bool = False) -> dict[str, Any]:
    """Convert a model's JSON schema to the strict dialect the OpenAI API expects.
    Strict mode doesn't support the ``default`` keyword, so defaults are always removed.
    With ``null_sentinel_for_defaults``, a defaulted field additionally accepts ``null``
    as a sentinel meaning "use the Python default" — only enable this when the decode
    side resolves the sentinel before validation, as the tool pipeline does in
    ``_prepare_function_arguments``.
    """
```

配套注释列明 strict 模式要求：每个对象的 `additionalProperties=false`、所有字段标 `required`、可选字段以 `null` 作为类型选项。函数把「可选参数」的语义从 schema 层移到编解码两侧协同解决，而不是简单丢弃 Pydantic 默认值。

### 5.3 多 LLM 故障切换（`livekit-agents/livekit/agents/llm/fallback_adapter.py`，18.2 KB）

```python
@dataclass
class _LLMStatus:
    available: bool
    recovering_task: asyncio.Task[None] | None
    selection_id: int = 0

class FallbackAdapter(LLM[Literal["llm_availability_changed"]]):
    def __init__(self, llm: list[LLM], *, attempt_timeout: float = 5.0,
                 first_token_timeout: float | None = None,
                 max_retry_per_llm: int = 0, retry_interval: float = 0.5,
                 retry_on_chunk_sent: bool = False, sticky: bool = False) -> None:
```

`sticky=True` 时按 `selection_id` 把最近成功实例排到队首，避免高优先级模型恢复后打断在途会话；`first_token_timeout` 把「连接活着但不出字（含推理耗时）」判为失败；恢复探测用 `recovering_task` 单任务去重。该实现也与一手 Issue #9213 的诉求直接相关（当前每轮探测恢复、未遵守 `Retry-After`）。

## 6. 社区口碑（独立评测 + 一手 Issue）

- **独立横评位次**：[Anchor Terminal 2026-12-17 基准](https://www.anchorterminal.com/best/voice-agents) 在 28 个语音 Agent API 中给 LiveKit Agents **76.5/100 排第 1**（Retell 73.8、OpenAI Realtime 73.6），称赞 Apache-2.0、`allowed_tools`/`filter_tools()`/`tool_result_resolver`、`disallow_interruptions()` 与四种 `on_duplicate`；同时点名两大短板：**轮次检测模型为禁止在 LiveKit 外使用的专有许可**，且「未发现审批原语或 prompt-injection 指南」。[VersusRef 开发者榜](https://www.versusref.com/voice-ai/best/developer/) 同样将其列为自定义管线控制首选；[Simplismart](https://simplismart.ai/blog/best-ai-voice-agent-platforms) 与 [Context Studios](https://www.contextstudios.ai/guides/best-ai-voice-agents-voice-ai-tools-2026) 指出需 LiveKit server、复杂分支流程不如 Pipecat 灵活。
- **成本与规模拐点（第三方观点，需自行核算）**：[企业选型指南](https://github.com/turbo998/voice-agent-lab/blob/main/docs/enterprise-voice-ai-2026-platform-model-framework-ccaas-bfsi-ecommerce-master-selection-faq.md) 提出月通话 10 万分钟是「从 Vapi/Retell 套壳迁回自建 LiveKit/Pipecat」的 FinOps 拐点；[Simplismart](https://simplismart.ai/blog/best-ai-voice-agent-platforms) 列 LiveKit Cloud 免费档 + Ship $50/月、Scale $500/月与电话 $0.01/min 计量。以上均属第三方测算，非官方承诺。
- **一手 Issue 揭示的生产毛刺（2026-12）**：[#9404](https://github.com/livekit/agents/issues/9404)「OpenAI Realtime 与 GPT-Live 察觉不到静默断开的 websocket」；[#9412](https://github.com/livekit/agents/issues/9412)「WarmTransferTask 从不关闭 BackgroundAudioPlayer，泄漏 mixer 任务、原生音频句柄与 background_audio track」；[#9380](https://github.com/livekit/agents/issues/9380)「关闭 session 后已取消工具的『result will be delivered』残留历史」；[#9449](https://github.com/livekit/agents/issues/9449)「句中工具调用后 Google Realtime 模型主动生成打断 Agent 自己说话」；[#9213](https://github.com/livekit/agents/issues/9213)「FallbackAdapter 每轮探测恢复且未遵守 Retry-After」；[#9290](https://github.com/livekit/agents/issues/9290)「递归字段带 description 时 strict tool schema 崩溃」；[#9408](https://github.com/livekit/agents/issues/9408)「openai.LLM 仍默认 gpt-4.1」；[#8796](https://github.com/livekit/agents/issues/8796)「OpenAI TTS 默认 gpt-4o-mini-tts 将于 2027-01-06 下线」；[#6956](https://github.com/livekit/agents/issues/6956)「Silero v6.2 误检语音导致 Agent 自我打断」。Issues 集中于**断连感知、资源回收、默认模型过时与中断边界**，比功能列表更能反映生产成熟度。

## 7. 竞品对比 + 核心研判

| 维度 | LiveKit Agents | Pipecat | Vapi / Retell / ElevenLabs | OpenAI Realtime API |
|---|---|---|---|---|
| 形态 | 开源框架 + WebRTC room | 开源 Python 帧级 DAG | 托管 SaaS 编排 | 托管端到端语音模型 |
| 自托管 | 可（LiveKit server + 模型） | 可（媒体栈自理） | 否 | 否 |
| 多模态/视频/多人 | 强（房间原生） | 中 | 弱/电话为主 | 中（无媒体服务器） |
| 模型自由度 | 高（级联+Realtime 双轨） | 高 | 中高（按平台菜单） | 低（绑 OpenAI） |
| 主要成本 | 自建运维 + 底层模型费 | 自建运维 + 底层模型费 | $0.05–0.14/min 平台费 + 模型 | 按量，音频单价高 |
| 主要短板 | 运维门槛、轮次模型专有许可 | 需自建媒体栈 | 闭源锁定、Webhook 折返延迟 | 单厂商、可控性低 |

- **核心研判**：LiveKit Agents 的真实壁垒是「**工业级 WebRTC SFU 房间 + 不绑模型的 Agent 编排**」，在语音+视频+多人+数字人场景几乎没有同等级开源替代；它在多个独立开发者榜单位居第一，属于「自己掌控音频路径」这一档的默认选项。
- **风险**：1,339 个 open issues 与 12 月密集的断连/资源泄漏/默认模型过时 Issue 表明生产上线仍需自建压测与兜底；轮次检测模型专有许可与缺失 approval/prompt-injection 指南是合规与安全的显缺口；`gpt-4o-mini-tts` 等默认值随厂商下线带来破坏性升级。
- **边界纠正**：旧稿称「唯一可完整自托管开源全栈」过于绝对——Pipecat 同样可自托管开源管线，二者差异在房间模型 vs 帧级 DAG，而非「能不能自托管」。

## 8. 应用场景与启发

- **落地建议**：App 内语音/视频助手、多模态同屏、数字人、人工热转接优先选 LiveKit；纯 PSTN 复杂 IVR 流程可评估 Pipecat + SIP；0→1 快速 PoC、没有 WebRTC/SIP 工程师的团队先用 Vapi/Retell。上线前务必压测断连感知、取消工具后的历史清理、背景音频资源回收，并显式锁定 STT/LLM/TTS 模型版本而非依赖默认值。
- **给同类需求的解决思路**：① 把实时会话拆成「传输/会话/业务 Agent」三层，模型与工具可热插拔；② 用「阶段 + 每轮预测」分离的状态机消化语音分类不确定性；③ strict schema 转换与解码侧 sentinel 必须成对设计；④ 模型故障切换要同时覆盖「报错」与「首 token 超时」，并防止恢复探测风暴。

## 9. 关键文件路径速查

| 路径 | 作用 |
|---|---|
| `livekit-agents/livekit/agents/voice/agent_session.py` | 单次会话编排与生命周期 |
| `livekit-agents/livekit/agents/voice/agent_activity.py` | 会话内活动执行与轮次驱动 |
| `livekit-agents/livekit/agents/voice/amd/_fsm.py` | 应答机检测（AMD）分类状态机与 Effect |
| `livekit-agents/livekit/agents/voice/endpointing.py` | 轮次结束/语义断句判定 |
| `livekit-agents/livekit/agents/voice/room_io/` | WebRTC room 输入输出与接通前音频 |
| `livekit-agents/livekit/agents/voice/ivr/` · `background_audio.py` · `avatar/` | IVR、背景音频与数字人扩展 |
| `livekit-agents/livekit/agents/llm/_strict.py` | Pydantic → OpenAI strict JSON schema 转换 |
| `livekit-agents/livekit/agents/llm/fallback_adapter.py` | 多 LLM 故障切换与恢复探测 |
| `livekit-agents/livekit/agents/llm/_realtime/` | OpenAI/GPT-Live/Gemini Live/Meta 等端到端模型实现 |
| `livekit-agents/livekit/agents/llm/mcp.py` · `tool_context.py` | MCP 工具接入与工具声明 |
| `livekit-agents/livekit/agents/telemetry/loop_monitor.py` | 会话循环监控与遥测 |
| `livekit-agents/livekit/agents/job.py` | AgentServer 作业调度入口 |
| `AGENTS.md` · `CLAUDE.md` · `REVIEW.md` · `pyproject.toml` | AI 开发规约与 uv 依赖管理 |
