# ResearAI/AutoFigure-Edit 深度调研

> 调研日期：2026-12-17 ｜ 数据来源：GitHub API 实时抓取（`gh api`，2026-12-17）+ `autofigure2.py` 源码原文（3,747 行）+ 源码树（463 路径）+ 近期 Issue
> 星标 **4,459** ｜ Fork 289 ｜ Open Issues 17 ｜ MIT ｜ Python 3.10+ ｜ 创建 2026-02-03 ｜ 最近推送 2026-11-16 ｜ 论文血统：AutoFigure（ICLR 2026）

## 1. 项目定位（一句话）

把论文的**方法（Method）文本**一键变成**可直接编辑的 SVG 科研示意图**——输出是结构化矢量而非位图，文字/形状/布局均可无损修改，并能把参考图风格迁移过来；是 AutoFigure（ICLR 2026）的可编辑升级版。

## 2. 项目亮点（差异化）

- **可编辑矢量输出是核心差异**：多数"AI 科研作图"产出位图，改一个字要重画；本项目产出结构化 SVG，配合内置 SVG-Edit 编辑器（`web/vendor/svg-edit/`）可在浏览器里逐元素改，解决"AI 出图不能改"的真实痛点。
- **的真实管线比 README 更细**：源码 docstring 显示是 **5 段 + 3 个增强步**（生成 → SAM3 分割 → 裁切+RMBG 去背景 → LLM 生成占位符 SVG → **4.5 lxml 语法验证 + LLM 修复** → **4.6 LLM 迭代优化** → **4.7 坐标对齐** → 图标替换），比旧版认知的"四阶段"更完整。
- **5 种 Provider 可切换**：源码明确支持 `openrouter` / `bianxie`（便携 AI 聚合）/ `custom`（OpenAI 兼容自定义 base_url）/ `gemini` / `openai`（生图 override）+ `openai_response`（Responses API 重建 SVG）——国内用户可走兼容路由，降低访问门槛。
- **SAM3 多 prompt + Box 合并**：`--sam_prompt` 支持逗号分隔多提示词（默认 `icon,robot,animal,person`），逐 prompt 检测后合并去重；`--merge_threshold` 按重叠比例（交集/较小框面积）合并重叠框，默认 0.9。
- **占位符三模式**：`--placeholder_mode` 的 `none/box/label` 三态，label 模式用 `<AF>01` 序号标签 + 灰填充黑边框，让 LLM 生成的 SVG 占位符与分割图严格对齐，是"图像区域 → SVG 槽位"映射的关键设计。

## 3. 核心架构

单文件编排器 + 薄 Web 层：`autofigure2.py`（3,747 行，含全部 LLM/SAM/RMBG/SVG 逻辑）为绝对核心；`server.py` 提供 Web 服务；`web/` 是前端（含 SVG-Edit 编辑器）；`Dockerfile` + `docker-compose.yml` 一键部署。

- **Provider 适配层**：`call_llm_text` / `call_llm_multimodal` / `call_llm_image_generation` 三个统一入口，下面分别接 OpenAI-compatible、OpenRouter、Gemini、OpenAI Responses/Images 的实现（`_call_openrouter_*`、`_call_gemini_*`、`_call_openai_*`）。
- **分割与框处理**：`_call_sam3_api`（支持 SAM3 API 与 Roboflow 后端）、`_extract_sam3_detections` / `_extract_roboflow_detections`、`_cxcywh_norm_to_xyxy` / `_polygon_to_bbox` 归一化坐标转换、`calculate_overlap_ratio` / `merge_overlapping_boxes` 重叠框合并。
- **SVG 生成与修复**：多模态 LLM 生成占位符 SVG → lxml 语法验证 → LLM 修复 → 迭代优化（`--optimize_iterations`）→ `_upscale_image_to_4k_if_needed` 与坐标缩放对齐 → 按 `<AF>xx` 序号注入去背景图标 → `final.svg`。

## 4. 应用场景与启发（重点章节）

- **科研作图自动化**：写论文方法小节时要画 pipeline 图，本项目从文本直接产出"可改的"矢量图，比截图/PPT 手画高效且可迭代——尤其适合需要反复改图的投稿场景。
- **"文本 → 可编辑图"范式可迁移**：把方法文本渲染成可编辑 SVG 的思路，可直接搬到**错题归因报告自动配图**（把归因链路文本画成可编辑示意图）、教学图解、API 文档配图等任何"结构化文本 → 图形"的需求。
- **给同类需求的思路**：它的 **"分割出区域 → 编号占位符 → LLM 画带槽位的模板 → 按编号回填真实素材"** 是一条通用管线。任何"AI 生成内容 + 保留人工可编辑性"的场景（海报、幻灯片、UI 稿）都可借鉴——关键是让 LLM 只负责"布局和槽位"，真实素材用确定性代码回填，兼顾生成智能与可改可控。
- **部署注意**：强依赖外部多模态模型 + SAM3 + RMBG-2.0 去背景，本地部署需 `HF_TOKEN` 拉模型，算力/网络有门槛；单机离线体验受限。

## 5. 源码深度解读（真实源码，克制代码量）

**① 编排主流程（源码 `autofigure2.py` docstring 原文提炼，非伪代码）**

```
1. 输入 method 文本 → 图像模型生成学术论文风图片 figure.png
2. SAM3 分割 → samed.png（灰填充+黑边框+序号）+ boxlib.json（坐标/来源prompt）
3. 裁切分割区 + RMBG2 去背景 → icons/icon_AF01_nobg.png ...
4. 多模态 LLM 生成占位符 SVG（样式与 samed.png 一致）→ template.svg
4.5 lxml SVG 语法验证 + LLM 修复
4.6 LLM 优化模板（位置/样式对齐，--optimize_iterations 控制，0 跳过）
4.7 坐标对齐：比较 figure.png 与 SVG 尺寸算缩放因子
5. 按序号匹配，把透明图标替换进 SVG 占位符 → final.svg
```

**② 框合并算法（`calculate_overlap_ratio` / `merge_overlapping_boxes`，真实函数）**

重叠比例定义为 `交集面积 / 较小 box 面积`（不是并集 IoU），`merge_threshold` 默认 0.9；跨 prompt 检测结果自动去重——这是多 prompt 分割后"同一图标被检测多次"问题的确定性收口。

**③ 多 Provider 统一入口（`call_llm_text` / `call_llm_multimodal` / `call_llm_image_generation`）**

三个高层函数根据 provider 名分派到 `_call_openrouter_*` / `_call_gemini_*` / `_call_openai_compatible_*` / `_call_openai_response_*` 等实现；`_normalize_provider_name` 统一别名，`_argparse_provider` / `_argparse_image_provider` 做 CLI 参数校验——文本、多模态、生图三条链路各自可换后端。

## 6. 社区口碑

- **学术背书**：AutoFigure 中稿 ICLR 2026，配套 HF 数据集 `FigureBench`，HF Daily Papers 推荐；4.4k⭐、增长平稳（2026-02 创建）。
- **一手 Issue 画像**（`gh api` 拉取的真实 issue）：
  - `#36 / #35 [open]` "OpenAI Responses SVG generation fails when model does not accept temperature" / "retry Responses requests if model does not accept temperature"——不同模型对 temperature 参数兼容性不一致，是真实接入坑，社区已提修复；
  - `#32 [open]` "图片直接转为 svg"——用户希望跳过生图步直接把已有图片转 SVG，反映对"输入即图"的需求；
  - `#29 [open]` "豆包可以胜任吗"——国产模型可用性询问，说明国内用户是重要群体；
  - `#30 [open]` "Automatically publish Docker image to GHCR"——部署便利性的社区诉求。
- **局限**：重依赖外部模型与 SAM3/RMBG，离线体验受限；核心 `autofigure2.py` 单文件 3,747 行，模块化可读性一般（源码实测）。

## 7. 竞品对比 + 核心研判

| 项目 | 输出 | 可编辑性 | 差异 |
|------|------|---------|------|
| AutoFigure-Edit | **可编辑 SVG** + 风格迁移 + 浏览器内 SVG-Edit | 最强 | 本作，ICLR 血统 |
| AutoFigure（v1） | 初代示意图 | 较弱 | 前身，偏位图/固定 |
| Excalidraw / tldraw | 手绘白板 | 手动可编辑 | 需人画，非 AI 生成 |
| 通用文生图（Midjourney 等） | 位图 | 不可无损改 | 画质高但不可编辑 |

**研判**：在"科研配图"赛道凭**可编辑矢量 + 风格迁移 + 浏览器内编辑**建立了清晰差异点；`--placeholder_mode` 与"LLM 只画槽位、代码回填素材"的架构，是"生成智能 + 人工可控"平衡的优秀范例。**风险**是重外部依赖、单文件较大、部分模型参数兼容需按 provider 调参（Issue #35/#36 可证）。对需要反复改图的论文作者价值显著，建议作为科研作图管线一环试用，并评估多模型调用成本。

## 8. 关键文件路径速查

- `autofigure2.py` — 3,747 行编排主干（5 段管线 + 3 增强步 + 5 provider 适配，本报告的源码依据）
- `server.py` — Web 服务入口
- `web/index.html` · `web/canvas.html` · `web/vendor/svg-edit/` — 前端与内置 SVG-Edit 编辑器
- `README.md` / `README_ZH.md` — 管线与技术细节、参数说明
- `releases/v1.1.md` · `releases/v1.1.zh-CN.md` — 版本说明
- `Dockerfile` · `docker-compose.yml` · `.env.example` — 部署与配置模板
- `CITATION.cff` · `CITATION_AND_ATTRIBUTION.md` — 引用与署名
- `img/pipeline.png` · `img/method.png` · `img/case/*` — 管线图与样例
