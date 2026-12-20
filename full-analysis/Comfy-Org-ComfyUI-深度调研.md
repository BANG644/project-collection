# Comfy-Org/ComfyUI 深度调研

> 调研日期：2026-12-21 ｜ 星标：152,195 ⭐（旧稿 125,347，+21%）｜ 语言：Python ｜ 许可：GPL-3.0 ｜ 默认分支：master ｜ 5,927 open issues
> 重写说明：旧稿（2026-08-10）源码为「精简化骨架」伪代码（把 `is_changed` 写成 `hashlib.sha256(input_data)` 编造实现），架构停留在「核心代码全部在 comfy/ 包内」，口碑 0 外链。本版全部替换为 contents API 实读的真实源码路径与行为、当前多包架构、可点击口碑外链与一手 Issue。

## 一、一句话定位

ComfyUI 是节点式 AI 内容生成引擎——把图像/视频/3D/音频流程表达成可复用、可局部重算、可程序化调用的数据流图；如今它已从「本地推理引擎」扩张为**本地引擎 + 节点 SDK + 资产管理 + 企业治理 + 云端**的完整平台，152k⭐ 使其成为开源视觉生成的事实标准。

## 二、项目亮点（差异化）

1. **声明式节点契约 + 执行引擎彻底解耦**：节点用 `io.ComfyNode` / `INPUT_TYPES` 声明输入输出，引擎只管拓扑、缓存、异常传播；这是它能长出数千社区节点包的根本原因，也是 V4 API（`comfy_api.v4`）正在重构的边界。
2. **输入签名驱动的可插拔缓存**：缓存键从早期单一 hash 演进为 `CacheKeySetID` / `CacheKeySetInputSignature` / `NullCache` / `HierarchicalCache` / `LRUCache` / `RAMPressureCache` 多策略，并支持外部 cache provider（`cache_provider.py`）——「改一个参数只重算受影响节点」是工程实现而非口号。
3. **显存压力自适应**：`RAMPressureCache` 以 `RAM_CACHE_LARGE_INTERMEDIATE = 512MB` 为界，按时间戳与 generation 主动淘汰中间结果，配合 `model_management` / `memory_management` / `model_prefetch` / `cuda_malloc.py`，让消费级显卡跑大模型成为可能。
4. **工作流是 JSON、可 headless 执行**：`/prompt` API + blueprints 目录 120+ 现成 JSON 蓝图，可保存、版本化、无浏览器跑批，这是它从玩具变成生产服务的关键。
5. **企业治理层已成型**：`app/governance.py` 提供节点包 allowlist/blocklist + 签名校验，`--offline` + 完整 API 支撑私有化部署（GPL-3.0 仍是闭源商用的红线）。

## 三、核心架构（当前真实结构）

旧稿所谓「核心代码全部在 comfy/ 包内」已过时。当前顶层执行与扩展被拆成独立包：

- `execution.py`（根目录）—— 图执行主入口，不再位于 `comfy/` 内。
- `comfy_execution/`（13 文件）—— `caching.py` / `graph.py` / `graph_utils.py` / `validation.py` / `progress.py` / `cache_provider.py` / `asset_enrichment.py` / `media_enrichment.py` / `jobs.py` / `server_protocol.py` 等，承担执行语义。
- `comfy_api/` —— 节点 SDK（`latest/io`、`_io_public`、`input/`、`internal/api_registry.py`、`feature_flags.py`）；`comfy_api_nodes/` 为内置 API 节点。
- `app/` + `alembic_db/` + `middleware/` + `api_server/` —— 资产管理、数据库迁移、服务层。
- `comfy/` —— 模型管理、采样、节点定义等推理内核；`comfy_extras/` 内置扩展节点。
- `blueprints/` —— 120+ 可导入 JSON 工作流；`QUANTIZATION.md` 量化指南。

## 四、应用场景与启发

- **可控批量生产**：电商海报、短视频素材、游戏资产——一张图模板 + 参数变量批量出图；工作流 JSON 让配置可版本化、可复现。
- **研究复现**：论文里的多模型管线（SD + ControlNet + IP-Adapter）用节点图表达比脚本更易读易改；局部重算让参数扫描代价可控。
- **生产 API 集成**：`/prompt` + `/history` 轮询，把 ComfyUI 当作「图像生成微服务」嵌入自有产品；注意 `/prompt` 同步阻塞队列，长任务需 headless 部署 + 异步轮询。
- **可借鉴范式**：「声明式节点契约 + 执行引擎解耦」适用于任何「用户可拼装流程」的系统（ETL、Agent 编排、视频剪辑）；「输入签名 + 显存压力淘汰」是增量计算与资源调度的通解。

## 五、源码深度解读（contents API 实读）

**1) `execution.py` 入口 —— 执行语义全权委托给 comfy_execution**
文件头 imports 展示了真实分层（克制摘录）：

```python
from comfy_execution.caching import (
    BasicCache, CacheKeySetID, CacheKeySetInputSignature,
    NullCache, HierarchicalCache, LRUCache, RAMPressureCache,
    RAM_CACHE_LARGE_INTERMEDIATE,
)
from comfy_execution.graph import DynamicPrompt, ExecutionBlocker, ExecutionList
from comfy_execution.validation import LoopValidationError, validate_loops, validate_node_input
from comfy_execution.progress import get_progress_state, add_progress_handler
from comfy_api.latest import io, _io
from app.assets.manager import AssetManager, NoAssets
```

`ExecutionResult` 只有 `SUCCESS / FAILURE / PENDING` 三态，`IsChangedCache` 持有 `prompt_id + dynprompt + outputs_cache` 三字段——旧稿编造的 `hashlib.sha256(input_data)` 在真实源码中不存在。

**2) `comfy_execution/caching.py` —— 缓存策略分层**
`CacheKeySetInputSignature`（L84）按输入签名生成键，`BasicCache`（L152）为基类，`HierarchicalCache`（L392）支持层级缓存；`RAMPressureCache`（L563）是最有借鉴价值的一段：

```python
RAM_CACHE_LARGE_INTERMEDIATE = 512 * 1024 ** 2

class RAMPressureCache(LRUCache):
    def __init__(self, key_class, enable_providers=False):
        super().__init__(key_class, 0, enable_providers=enable_providers)
        self.timestamps = {}
        self.active_evictions = False
        self.full_evictions = False

    def ram_release(self, target, free_active=False, min_entry_size=0):
        if virtual_memory_available() >= target:
            return 0
        active_generation = self.active_generation()
        for key, cache_entry in self.cache.items():
            if not free_active and self.used_generation[key] >= active_generation:
                continue
```

关键纪律：每次 `set/get` 更新 `timestamps`；淘汰时默认跳过当前 generation 的条目（`used_generation[key] >= active_generation`），除非显式 `free_active=True`——避免「正在生成的图被自己淘汰」。

**3) `comfy_execution/validation.py` —— 循环边界的编译期校验**
`validate_loops()` 对 loop start/end 节点做图遍历校验，错误不是普通异常而是结构化 `LoopValidationError`：

```python
class LoopValidationError(Exception):
    def __init__(self, error_type, message, details, node_ids, output_ids):
        self.error = {
            "type": "custom_validation_failed",
            "message": message, "details": details,
            "extra_info": {
                "input_name": "loop boundary",
                "loop_error_type": error_type,
                "node_ids": sorted(node_ids),
                "output_ids": sorted(output_ids),
            },
        }
```

`_walk_graph(start_ids, edges, stop_at, return_stops)` 用显式栈遍历并区分 stop 节点；这是「前端能精确高亮出错节点」的后端契约，README 完全没有。

## 六、社区口碑（一手 Issue + 可点击外链）

- **严重性能回退（2026-11）**：[Issue #17967](https://github.com/Comfy-Org/ComfyUI/issues/17967)「界面和节点越来越卡」——用户报告硬件加速开启即卡、工作 20 分钟后画布几乎冻结；一位资深系统架构师在评论中定位两点：①系统节点全部改为 async 拖慢启动；②`assets` 数据库实现持有锁不放，导致同一端口无法开多个标签页，并直言「过去两个月的更新是灾难」「像是为订阅和合作节点写代码」。这是当前最尖锐的一手负面证据。
- **V4 节点 API 迁移**：[Issue #17647](https://github.com/Comfy-Org/ComfyUI/issues/17647)、[#17746](https://github.com/Comfy-Org/ComfyUI/issues/17746) 均在请求 `comfy_api.v4`——说明节点 SDK 正处于代际交替期，插件作者需关注兼容成本。
- **模型重复加载**：[Issue #14618](https://github.com/Comfy-Org/ComfyUI/issues/14618) 报告每次 prompt 变更都重新加载模型；[Issue #16444](https://github.com/Comfy-Org/ComfyUI/issues/16444) Qwen 图像编辑在 1024px 出现噪声。
- **第三方横评**：[TechSifted 2026 评测](https://www.techsifted.com/reviews/comfyui-review-2026) 给出「最强免费 AI 图像工具——如果你扛得住」的结论，RTX 4090 跑 SDXL 约 10–20 秒/张，3070 8GB 约 30–60 秒；[VectorMatrix](https://vectormatrix.wiki/tools/comfyui) 指出视频模型会占满 12GB 显卡，与 LLM 共机需用 supervisor 做切换（ComfyUI 冷启动约 100 秒），并强调「自定义节点既是生态也是脆弱点，务必 pin 版本」。
- **中文部署实践**：[GitCode 横评](https://blog.gitcode.com/d390f3c2fdec1e4d2966027100c242ef.html) 详述 `app/governance.py` 的 allowlist/blocklist + 签名校验、`--enable-manager` 全链路治理、120+ blueprints 与 4GB 显存 + 流式权重 + 量化的低配路径。[The Neural Base 实战笔记](http://theneuralbase.com/comfyui/learn/intermediate/training-and-using) 补充三个坑：Manager 必须在首次启动后安装、`/prompt` 同步阻塞队列导致长训练超时、工作流 JSON 的 `[node_id, output_index]` 引用在删改节点后失效。

## 七、竞品对比 + 核心研判

| 维度 | ComfyUI | Automatic1111/Forge | InvokeAI | 云端 Midjourney/Runway |
|---|---|---|---|---|
| 范式 | 节点 DAG + SDK | 线性参数面板 | 节点+画布 | 黑盒表单 |
| 自定义生态 | 极大（V4 迁移中） | 大 | 中 | 无 |
| 可私有化/离线 | 是（`--offline`+治理） | 是 | 是 | 否 |
| 许可 | GPL-3.0（闭源商用红线） | AGPL-3.0 | MIT | 专有 |
| 上手成本 | 高 | 低 | 中 | 最低 |
| 新模型适配速度 | 通常当天 | 慢 | 中 | 由厂商决定 |

**研判**：ComfyUI 的护城河是「节点生态网络效应 + 新模型最快适配」，152k⭐ 与 5,927 issue 既是繁荣也是维护压力。当前真正的风险不在功能而在工程治理——#17967 反映的 async 化与 assets 锁回退、V4 API 迁移的插件兼容性、GPL-3.0 对企业闭源产品化的排斥。对团队而言，正确姿势是「pin 节点版本 + 独立 GPU + 工作流 JSON 纳入版本控制 + 关注 V4 迁移节奏」；若只求快速出图，A1111/云端仍更省事。

## 八、关键文件路径速查

- `execution.py` —— 根目录主执行入口（`IsChangedCache`、`ExecutionResult`）
- `comfy_execution/caching.py` —— 多策略缓存与 `RAMPressureCache` 显存淘汰
- `comfy_execution/graph.py` / `graph_utils.py` —— `DynamicPrompt` / `ExecutionList` / `GraphBuilder`
- `comfy_execution/validation.py` —— `validate_loops` 与结构化 `LoopValidationError`
- `comfy_execution/progress.py` / `cache_provider.py` / `asset_enrichment.py` —— 进度、外部缓存、资产输出
- `comfy_api/latest/` / `comfy_api/internal/api_registry.py` —— 节点 SDK 与注册中心
- `app/governance.py` —— 节点包治理（allowlist/blocklist、签名校验）
- `blueprints/` —— 120+ 可导入 JSON 工作流；`QUANTIZATION.md` —— 量化指南
- `comfy/model_management.py` / `memory_management.py` / `model_prefetch.py` —— 显存与加载策略
