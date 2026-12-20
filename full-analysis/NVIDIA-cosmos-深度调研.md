# NVIDIA/cosmos 深度调研

> 调研日期：2026-12-21 ｜ 星标：12,654 ⭐（旧稿 10,733，+18%）｜ 许可：OpenMDW-1.1（LICENSE 实读确认，非编造）｜ 默认分支：main ｜ 25 open issues
> 重写说明：旧稿（2026-07-01）源码为「简化示意」伪代码（`DiffusersPipeline` 示例），口碑只有来源名无链接、竞品表全是 ❌ 空话，并把仓库定位成「cookbook 示范集合」。本版纠正：本仓库是 Cosmos 3 的 **landing repo + Agent 可执行 skills + evaluation 配方 + toolkit**，真实源码与架构以 contents API 实读为准。

## 一、一句话定位

NVIDIA Cosmos 是 Physical AI（机器人/自动驾驶/智慧基础设施）的开放世界模型平台——Cosmos 3 用 MoT（Mixture-of-Transformers）在单一架构内统一视觉理解、世界生成与动作预测；本仓库是「入口 + 可执行配方 + 评测 + 工具」层，模型权重在 HuggingFace、训练框架在独立仓库。

## 二、项目亮点（差异化）

1. **全球首个完全开放的全模态世界模型**：Cosmos 3 原生理解/生成文本、图像、视频、环境音与机器人动作；官方新闻稿称其为 "world's first fully open omnimodel"，权重、代码、数据集、评测基准开放（GTC Taipei 2026-06-01 发布）。
2. **MoT 双塔共享权重**：一个自回归 Reasoner（causal self-attention/next-token）+ 一个 Diffusion Generator（full attention over noisy tokens），共享 transformer 权重与多模态注意力，统一 3D mRoPE 编码时空结构——一个模型两种模式，无需切换架构。
3. **三尺寸 + 4-step 加速版本**：Edge 4B（端侧，Jetson Orin/Thor/RTX Pro 6000，旧稿误写「TBD 即将上线」，实际 2026-07 已发布）、Nano 16B（单卡全模态）、Super 64B（前沿）；Text2Image/Image2Video 有 4-step 版本，官方称 17–25× 加速。
4. **Agent 可执行 skills 交付**：`skills/` 下每个能力一个 `SKILL.md`，frontmatter 写明触发条件、5 条推理路径（diffusers in-process / vLLM-Omni / SGLang / TensorRT-Edge-LLM / Cosmos Framework policy server），并通过 `.agents/skills/` 与 `.claude/skills/` 相对符号链接对 Codex/Claude Code 生效——这是 README 完全没写的工程创新。
5. **评测即代码**：`evaluation/cosmos3/` 内置 PAI-Bench、R-Bench 等配方，含 metric alignment patch、覆盖率/分割校验测试，把「榜单第一」变成可复现脚本。

## 三、核心架构

真实顶层结构（contents API 实读）：`README.md` / `COOKBOOK.md` / `DEVELOPER_INDEX.md` / `AGENTS.md` / `docs/reference/models.md` / `docs/reference/inference_benchmarks/` / `skills/` / `evaluation/cosmos3/` / `toolkit/` / `assets/`。

- **本仓库职责**：模型参考文档（尺寸/输入输出/生成设置）+ 配方索引 + 可执行 skills + 评测配方 + toolkit；核心训练/微调与运行时在 cosmos-framework（独立仓库）。
- **模型家族**：三个 base（Edge 4B / Nano 16B / Super 64B）+ 后训练示例 checkpoint（Nano-Sim-Auto 闭环驾驶含 LiDAR、Nano-Transfer-Auto 11 相机、Nano-Sim-Bimanual 双手仿真、Super-Text2Image/Image2Video 及 4-step、Nano/Edge-Policy-DROID）+ FP8 静态量化版本。
- **两种模式**：Reasoner（输入 text+vision → 输出 text，用于世界理解/grounding/任务规划/具身推理）；Generator（输入 text+vision+audio+action → 输出 vision/audio/action，用于世界仿真/未来预测/合成数据/策略学习）。

## 四、应用场景与启发

- **机器人策略学习**：Policy 版本（Nano-Policy-DROID / Edge-Policy-DROID）直接预测机器人动作 chunk；SKILL.md 给出 640×540 concat_view（腕部+两个外置相机）输入、16-step 输出（TensorRT-Edge-LLM 变体返回 32-step）、17 帧 15fps rollout 的完整可执行路径。
- **自动驾驶世界仿真**：从控制布局/多相机视频生成未来交通场景，做闭环仿真与边缘场景测试（Nano-Sim-Auto、Transfer-Auto 11 相机 + LiDAR）。
- **合成数据生成**：用图像/视频生成解决 Physical AI 数据稀缺；4-step 版本把生成延迟压到可交互区间。
- **可借鉴范式**：把「模型能力」包装成带 frontmatter 触发条件、多后端参考实现、固定 revision 校验的 Agent skill（`skills/<name>/SKILL.md` + `references/` + `eval/eval.config`），是「AI 原生文档」的样板——把 notebook 1:1 迁移成可被 Agent 逐步执行的参考文件，并明确标注「非来源文本标 skill note」。

## 五、源码深度解读（contents API 实读）

**1) `AGENTS.md` —— 仓库治理与「可复现纪律」**
这份文件是本仓库真正的架构约束，README 没有：

```markdown
For file-based Cosmos Framework inference, use a clean checkout at the revision
in framework-env.sh. Give each sample a unique name. A rerun regenerates outputs
by default. To continue an unchanged run, use --resume with the same output directory.
Omit timing and profiling flags when reusing outputs. Benchmark and profiling runs
always execute every pass. Use a fresh directory for comparisons and scoring so
older files stay out of the evaluation.
```

关键纪律：①固定 framework revision 防漂移；②`--resume` 仅在同名 output 目录续跑；③复用输出时必须去掉计时/profiling flag 防污染；④benchmark 永远执行全部 pass；⑤比较/打分用全新目录——这套规则直接对应「评测结果可复现」痛点。

**2) `skills/cosmos3-inference-action-policy/SKILL.md` —— Agent skill 的实际形态**
frontmatter 用自然语言声明触发场景（"predict the robot's next actions from this observation"）与排除场景（不做 forward/inverse dynamics、audiovisual generation、post-training），正文声明 5 条推理路径与硬件前提。其严格执行度值得借鉴：

```bash
export SKILL_DIR="$(pwd -P)"
export COSMOS_FRAMEWORK_ROOT="${COSMOS_FRAMEWORK_ROOT:-${COSMOS3_REPO:-$HOME/cosmos-framework}}"
# 沙盒内固定到已验证 revision
git clone --filter=blob:none https://github.com/NVIDIA/cosmos-framework.git "$COSMOS_FRAMEWORK_ROOT" \
  && git -C "$COSMOS_FRAMEWORK_ROOT" checkout de91a58ba61eaf70d8d6ea5889c4b1ca6cc42a84
```

并且明确「reference files 是 notebook 1:1 迁移（含每个 markdown/code cell），不要去找原 notebook」——把文档变成 Agent 可确定性执行的脚本，而非给人看的说明。

**3) `docs/reference/models.md` —— 模型矩阵与 FP8 导出策略**
三个 base 模型 + 后训练 checkpoint 表格；FP8 段落揭示一个反直觉细节：静态 FP8 权重保留导出时的激活策略——generator 在 boundary denoising steps 及其 reasoner 用 A16，而独立 reasoner 推理遵循自己的后端策略。这类「量化与激活精度耦合」的信息只在源码文档里，README 不展开。

## 六、社区口碑（一手 Issue + 可点击外链）

- **榜单第一的「考官」出自北大团队**：[电子工程世界/QbitAI](https://news.eeworld.com.cn/mp/QbitAI/a430506.jspx) 指出让 Cosmos 3 霸榜的 R-Bench 来自北京大学、字节跳动 Seed 的 ICML 2026 工作《Rethinking Video Generation Model for the Embodied World》（R-Bench+RoVid-X，字节 Seedance 2.0 预训练负责人曾妍在列），核心是「把视频生成模型从视觉生成器放到物理世界模拟器语境下评估」——这条信息纠正了「榜单都是 NVIDIA 自说自话」的误解。
- **官方一手口径**：[NVIDIA 投资者关系新闻稿](https://investor.nvidia.com/news/press-release-details/2026/NVIDIA-Launches-Cosmos-3-the-Open-Frontier-Foundation-Model-for-Physical-AI)列出 Artificial Analysis / Physics-IQ / PAI-Bench / R-Bench（世界生成）、RoboLab / RoboArena（动作策略）、VANTAGE-Bench / TAR（视觉理解）均列开源第一；Cosmos Coalition 创始成员含 Agile Robots、Black Forest Labs、Generalist、LTX、Runway、Skild AI。
- **量化评分与批评**：[AI Dash 深度评测](https://aidashxp.com/?p=284)给综合 7.8/10（功能 9.0、输出质量 8.5、性价比 8.0、易用性 6.5、中文 7.0），直言「开发者工具而非消费产品」「硬件投入仍不小」；[技术报告 Table 1](https://research.nvidia.com/labs/cosmos-lab/cosmos3/technical-report.pdf) 显示 Cosmos3-Super 在 General/Robotics/Driving 等列 73.7/57.8/62.6/79.3，与 Gemini 3.1 Pro、Qwen3-VL-32B 等对比——但注意 † 标记闭源模型、✱ 标记为后训练变体，口径需交叉核对。
- **一手 Issue 主题**：[#418](https://github.com/NVIDIA/cosmos/issues/418) 提议 toolkit 加可选视频插件（chat/inspect/clip/chunk）、[#459](https://github.com/NVIDIA/cosmos/issues/459) 请求支持 UMI/Bridge forward dynamics、[#456](https://github.com/NVIDIA/cosmos/issues/456) 渐进式工具发现、[#298](https://github.com/NVIDIA/cosmos/issues/298) FP8 量化 cookbook——反映仓库正处于「工具层快速扩张、模型层已稳定」阶段。

## 七、竞品对比 + 核心研判

| 维度 | NVIDIA Cosmos 3 | Google Gemini World Model | OpenAI Sora | Physical Intelligence π0 |
|---|---|---|---|---|
| 开源程度 | 权重/代码/数据/基准（OpenMDW-1.1） | 闭源 API | 闭源 | 部分研究开放 |
| 全模态推理+生成 | ✅ 单一 MoT 双塔 | 多模态理解/生成分离 | 仅生成 | 动作+视觉 |
| 机器人动作策略 | ✅ Policy-DROID | ❌ | ❌ | ✅ |
| 边缘端 | ✅ Edge 4B（Jetson/RTX Pro） | ❌ | ❌ | 未公开 |
| 部署门槛 | 高（Linux+NVIDIA GPU） | 低（API） | 低（API） | 中 |

**研判**：Cosmos 3 的真正差异不是「又一个视频生成器」，而是把 VLM + 世界模型 + 策略模型 + 前后动力学统一到单一骨干，并用 skills/evaluation 把研究能力变成可执行配方。风险有三：①OpenMDW-1.1 非 Apache/MIT，商用边界需法务核对；②硬件门槛高（Super 64B 多卡），社区普及受限于算力；③「世界模型」范式整体仍在早期，R-Bench 这类评测刚被 ICML 接收，指标口径未稳定。对机器人/自动驾驶团队，价值在于「用开源底座 + 后训练替代从零搭碎片管线」；对普通开发者，先用 build.nvidia.com 的 Nano Reasoner 试水即可。

## 八、关键文件路径速查

- `README.md` / `COOKBOOK.md` / `DEVELOPER_INDEX.md` —— 入口、配方索引、工具/数据/研究导航
- `AGENTS.md` / `CLAUDE.md` —— 仓库治理与可复现纪律（固定 revision、resume、benchmark 全 pass）
- `docs/reference/models.md` —— 模型家族、后训练 checkpoint、FP8 量化与激活策略
- `docs/reference/inference_benchmarks/` —— 各尺寸/精度/模式的推理基准与方法学
- `skills/cosmos3-inference-action-policy/SKILL.md` —— DROID 策略推理 skill（5 条路径、固定 revision）
- `skills/cosmos3-inference-action-forward-dynamics/` `…inverse-dynamics/` —— 前/逆动力学 skill
- `evaluation/cosmos3/generator/paibench_c/` / `paibench_g/` —— PAI-Bench 评测配方与 metric alignment patch
- `toolkit/` —— 工具层（chat/inspect/clip、Action 插件等在 Issue 中推进）
