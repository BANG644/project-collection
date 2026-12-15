# opendatalab/MinerU — 全方位深度调研

> 调研日期：2026-12-16 | 版本：mineru-4.4.6 | Stars: 85,241 ⭐ | Forks: 7,009 | Open Issues: 13 | 语言：Python | 许可证：AGPL 变体（NOASSERTION，见研判）
> GitHub: https://github.com/opendatalab/MinerU

## 📌 一句话定位

上海人工智能实验室（OpenDataLab）开源的高精度文档解析引擎——把 PDF/Office 还原成结构化 Markdown/JSON：版面分析 + OCR + 公式→LaTeX + 表格→HTML，覆盖 109 语言、多档质量（flash→advanced）、10+ 国产算力平台，是 RAG 知识库"资料入口"这一环的中文首选底座。

> **本次重写说明（2026-12-16）**：旧稿（v3.x，Stars ~70,000）把源码章节写成 `demo/demo.py` 的 API 调用示例，停留在"三后端 + UNIPipe"的 v3 叙事。MinerU 4.x 已把包结构整体重构为 `mineru/`（backend/parser/tasks/doclib/render），新增 **tier↔effort 映射**、**共享 Tasks 执行协议**、**MCP first-class 入口需求**。本次实读 `version.py`/`tier.py`/`task_backend.py`（master 分支）替换旧稿，补全一手 Issue 与 2026 第三方横评。

---

## ⭐ 项目亮点（差异化）

1. **把"精度"做成可调档位，而不是单一模型** — flash/basic/standard/advanced 四档映射不同 Hybrid effort（flash→flash、basic→medium、standard→high、advanced→xhigh）。让简单的页不花复杂的钱，且档位端到端贯穿入口校验→资源申请→模型选择→结果保留。
2. **"考试型选手"：专用小模型压过通用大模型** — OmniDocBench 上 1.2B 的 MinerU2.5-Pro 得 95.75 分，高于 GPT-5.2（86.59）与 Gemini 3 Pro（92.91）（GitCode 引述，需交叉核对）。
3. **国产算力全系覆盖是真实护城河** — 昇腾/寒武纪/燧原/沐曦/摩尔线程/昆仑芯/海光等 10+ Dockerfile，信创场景硬需求，海外竞品无一做到。
4. **v4 服务化架构** — 从旧稿的"三后端 + UNIPipe"演进为 `parser/`（API server + task 调度 + 分页 + URL 源 + Windows 进程 Job）+ `backend/`（analysis + postprocess）两层，产物是保留页码/标题层级/表格区域的 blocks，而非仅一段 Markdown。
5. **把部署失败前置成可操作的启动错误** — `TierDependencyError` 直接告诉用户该装哪个 extra（`[torch]`/`[full]`/MLX 版本区间），把"VLM 管线起不来"从 issue 前置到报错。

---

## 🏗️ 项目架构全景

核心目录（`mineru/`，master 分支实读）：

```
mineru/
├── backend/
│   ├── analysis/       # 版面/OCR 分析后端
│   └── postprocess/    # 结果后处理
├── parser/             # v4 核心：统一解析服务层（本次重点）
│   ├── mineru_parser.py        # 解析器主入口
│   ├── task_backend.py         # 共享 Tasks 协议接入（实读，157 行）
│   ├── tier.py                 # tier↔effort 映射（实读，119 行）
│   ├── execution_limits.py     # 执行资源限制
│   ├── pagination.py / page_range.py
│   ├── process_control.py / process_tree.py
│   ├── api_client.py / api_server.py
│   └── writer.py / task_outputs.py / url_source.py
├── tasks/              # v4 新增：任务契约与执行
│   ├── contracts.py            # TaskFileInput/TaskFileItem/UploadTaskOptions
│   ├── execution.py            # TaskExecution/TaskUpload
│   └── service.py              # resolve_task_tier/TERMINAL_TASK_STATUSES
├── model/ / doclib/ / cli/ / config.py / version.py / types.py
├── integrations/       # 第三方集成（MCP 等）
└── render/             # 输出渲染
```

**v3 → v4 的架构跃迁**：旧稿主线是 `magic-pdf` CLI + `UNIPipe` + 三后端（pipeline/vlm/hybrid）。v4.4.6 的核心是**把"解析"从脚本升级为服务**：`tasks/` 定义统一的上传/执行契约，`parser/task_backend.py` 把契约接到 API server 的文件存储与执行存储，`parser/tier.py` 把公开档位翻译成内部 effort。旧稿的 `demo.py` 示例已不能代表架构。

---

## 💡 应用场景与启发（重点章节）

### 典型场景

- **RAG 知识库的"资料入口"**：把扫描合同、财报、论文、双栏排版文档还原成保留标题层级/表格/公式的结构化 blocks，再喂向量库。多家横评一致：解析质量决定 RAG 上限，"垃圾进→模型一本正经胡说"。
- **中文财务/票据场景**：银行流水、对账单、财报表格是主场，但要注意表格合并信息行的已知缺陷（见一手 Issue #5554）。
- **隐私合规的本地化部署**：国产算力 Dockerfile + 自部署，满足数据不出域要求。
- **成本敏感的批量流水线**：tier 分档 + 执行资源限制，实现"简单页快速过、难页上大模型"。

### 给同类需求的解决思路

1. **"按复杂度分档"是文档智能最实用的成本控制范式** — 关键是档位必须端到端贯穿，MinerU v4 用 `resolve_task_tier` + `effort_for_tier` 收敛到一个函数，值得借鉴。
2. **产物协议比榜单分数更重要** — 腾讯云第三方实测指出："找到表格"和"还原表格内容"是两个问题；生产系统要的是可解析 blocks（页码、标题层级、表格区域），不是漂亮 Markdown。设计解析管线应把"输出 schema 稳定"列为一级需求。
3. **生命周期治理写进代码而非文档** — `ApiTaskBackend` 用 `reserve_file_id`/`discard_file_id`/`forget_file_id`/`release_result` 显式管理产物 ID 与保留期，避免任务记录过期后的资源泄漏。

---

## 🧠 核心源码深度解读（实读，代码克制）

### 模块一：`version.py` + `tier.py` — 档位到 effort 的单一收敛点

实读 `mineru/version.py`、`mineru/parser/tier.py`：

```python
__version__ = "4.4.6"

_EFFORT_BY_TIER: Final[dict[str, str]] = {
    "flash": "flash", "basic": "medium",
    "standard": "high", "advanced": "xhigh",
}
def effort_for_tier(tier: str | None) -> str:
    normalized = (tier or "").strip().lower()
    if normalized in _EFFORT_BY_TIER:
        return _EFFORT_BY_TIER[normalized]
    raise ValueError(f"Unsupported tier '{tier}'. Supported: {', '.join(_EFFORT_BY_TIER)}")
```

`resolve_runtime_options()` 统一解析：默认 `standard`，flash 保持 `flash`，其余走映射。洞察：**档位是唯一外部契约，effort 是内部实现细节**，两者通过一张表解耦——加新档位只改映射，不动解析管线。

### 模块二：`TierDependencyError` — 把依赖缺失变成可操作的启动错误

```python
super().__init__(
    f"Parse server cannot start for tier '{tier}'; missing runtime dependencies: {missing}. "
    f"Install the dependencies for the selected backend in the same Python environment: "
    f"{package_name}[torch] for Torch; {package_name}[full] for vLLM/LMDeploy; "
    f"mlx-vlm>=0.7.0,<0.8.0 for explicit MLX; {package_name} for ONNX/llama.cpp."
)
```

洞察：错误信息直接给出每个后端该装哪个 extra 和版本区间，把高频部署痛点从 issue 前置到启动报错。这是依赖多态场景的优秀错误处理范本。

### 模块三：`task_backend.py` — 共享 Tasks 协议接入本地解析服务

实读 `mineru/parser/task_backend.py`（157 行），类注释直言职责："把共享 Tasks 执行协议接入本地解析服务的存储、并发与资源生命周期"：

```python
class ApiTaskBackend:
    def __init__(self, request: Request) -> None:
        self.request = Request(dict(request.scope))   # 不跨请求持有上传主体
        self.files: FileStore = request.app.state.file_store
        self.executions: ExecutionStore = request.app.state.execution_store
        self.owner_scope = "local"
    def fork(self) -> ApiTaskBackend:                 # 为单文件隔离源字节引用
        return ApiTaskBackend(self.request)
    async def release_result(self, task_id: str, finished: float) -> None:
        self.executions.release_task_result(task_id, finished)
```

洞察：`validate()` 复用引擎就绪状态、提前校验显式 tier 与轻量格式能力，把失败拦截在提交阶段而非解析中途。架构已是 `parser/`（API server + task 调度 + 分页 + URL 源 + Windows 进程 Job）与 `backend/`（analysis + postprocess）两层，旧稿的 UNIPipe 主线不复存在。

---

## 🌐 全网口碑画像（2026 年，均标注来源）

1. **[GitCode《MinerU、Docling、Unstructured 三强对峙》](https://blog.gitcode.com/013a26b5b61108ae501d587f43602263.html)** — OmniDocBench 收 1651 页真实 PDF；1.2B 的 MinerU2.5-Pro 得 95.75 分，高于 GPT-5.2（86.59）与 Gemini 3 Pro（92.91）。代价：基础档 CPU 可跑，好效果需 8GB 内存起步，高档 16GB + 显卡；自有协议在 Apache 2.0 基础上附加条件，超大用户/营收公司需谈商业授权。
2. **[CSDN《四款文档解析框架横评》](https://blog.csdn.net/m0_59235945/article/details/169563334)** — 关键提醒：不同 benchmark 测的不是同一种能力，跨表比大小会得错误结论。MinerU pipeline 在 OmniDocBench 86.2 分、学术论文编辑距离 0.025；中文财报实测体感优于 Docling。Docling 表格结构最强、Marker 扫描件/OCR 最强、LlamaParse 字段抽取最强。
3. **[腾讯云开发者《RAG 知识库的文档解析与切分》](https://cloud.tencent.com.cn/developer/article/2778850)** — 2026-06 第三方实测（OmniDocBench 300 页公开样本）：MinerU 文本相似度与批处理吞吐最好（约 0.76 秒/页），Docling 是稳的 CPU 基线（约 6 秒/页）；各工具输出 schema 不同，"Layout F1/Table F1"放一起排名不公平。结论：拿真实最难 50 页跑候选，只比失败率/结构可用性/单位成本。
4. **[今日头条《PDF 做 RAG：解析决定成败》](https://www.toutiao.com/article/7676767279737750059/)** — MinerU 综合准确率约 90.7%（文字 93.2%/公式 87.4%/表格 85.6%/阅读顺序 94.1%，自媒体口径需核对）；知名盲区：脚注文本会丢（法律文书 10 个引用标记留 9 个半、脚注正文全失）、财报目录行被误升为标题。首次加载模型 30–60 秒。
5. **一手 Issue [#5554](https://github.com/opendatalab/MinerU/issues/5554)（open）** — standard/advanced 档（VLM 管线）解析银行流水时，表头行上方的合并信息行（账号/户名/上页余额）整体丢失，basic 档小模型管线反而正常；同一张图四档行为不一致，丢失发生在表格内容生成环节。这是"档位越高不一定越对"的一手证据，极有研判价值。
6. **一手 Issue [#5600](https://github.com/opendatalab/MinerU/issues/5600)（open）** — Feature request：让 MCP 成为 backed by Doclib SDK 的一等入口，印证 v4 文档库抽象正在成为集成基石。

> 说明：所有 benchmark 数字均为第三方测评或厂商/自媒体自报口径，本文标注来源，未视为独立复现结论。

---

## ⚔️ 竞品对比 + 🎯 核心研判

| 维度 | MinerU 4.4.6 | Docling (IBM) | Marker | LlamaParse |
|---|---|---|---|---|
| 核心引擎 | VLM + OCR 双引擎，四档 effort | 版面 + 结构化 chunk | Surya OCR 系 | 云端 Agentic 分档 |
| 中文/公式 | 中文最强，公式识别领先 | 中文一般，公式弱（~58%） | 英文论文为主 | 多语，按量付费 |
| 表格结构 | 强，但高档有合并行丢失 bug (#5554) | TableFormer >91%，最稳 | 开 LLM 后 0.907 | 字段抽取最强 |
| 输出协议 | blocks（页码/标题层级/表格区域）+ Markdown | 语义 chunk 直连 RAG | 干净文本 + LaTeX | 字段抽取 |
| 许可/成本 | AGPL 变体，自部署；大客户需商业授权 | MIT，本地零摩擦 | 开源 | 付费云，数据出域 |
| 选型场景 | 中文论文/研报/财报，精度优先 | 格式混杂 + 隐私合规 + 高下限 | 批量英文学术 | 字段抽取、愿付费 |

**核心研判**：MinerU 是**"考试型选手"**——OmniDocBench 上以专用小模型压过通用大模型，中文与公式解析是真实护城河；但它同时踩中三个工程现实：①自有协议（非纯 Apache）对大客户不友好；②"高档≠更准"（#5554 证明 VLM 管线会在特定结构上输给小模型）；③脚注/目录行等结构性盲区仍在。**榜单第一不等于选型第一**——正确用法是拿自己最难的 50 页跑候选，比失败率而非平均分。

**风险点**：①版本演进极快（v3.1→v4.4.6，架构从 UNIPipe 重构成 parser/task 体系），旧教程与集成代码快速失效；②许可 NOASSERTION（AGPL 变体 + 大客户商业条款）需法务确认；③高档管线在特定票据结构上的回归需人工抽检。

**趋势判断**：文档解析正从"OCR pipeline"迈向"VLM 文档理解"，MinerU 以双引擎 + 分档站在两条路线交界处。真正决定它能否长期领先的不是榜单分数，而是 v4 服务化架构（tier/并发/资源生命周期）在生产的稳定性。**中文复杂文档 + 能自部署 → MinerU 首选；要格式广度与 MIT 零摩擦 → Docling；追求最高表格保真 → 交叉验证后再定。**

---

## 📂 关键文件路径速查

| 文件 | 说明 |
|---|---|
| `mineru/version.py` | 版本号（4.4.6，本次实读）|
| `mineru/parser/tier.py` | tier↔effort 映射、`TierDependencyError`、runtime 选项（本次实读）|
| `mineru/parser/task_backend.py` | 共享 Tasks 协议接入 API server（157 行，本次实读）|
| `mineru/parser/mineru_parser.py` | 解析器主入口 |
| `mineru/parser/execution_limits.py` | 执行资源限制 |
| `mineru/parser/pagination.py` / `page_range.py` | 分页与页码范围 |
| `mineru/tasks/contracts.py` | 任务契约（文件输入/选项）|
| `mineru/tasks/execution.py` | TaskExecution/TaskUpload |
| `mineru/backend/analysis/` / `postprocess/` | 版面分析后端与结果后处理 |
| `mineru/doclib/` | 文档库抽象（MCP 集成基石，见 #5600）|
| `docker/china/*.Dockerfile` | 10+ 国产算力平台镜像 |
| `AGENTS.md` | 贡献规范（Refs 而非 fixes、先审需求再审实现）|
