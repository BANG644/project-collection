# anthropics/knowledge-work-plugins 深度调研

> 重写日期：2026-12-25｜原调研：2026-10-09｜Stars：27,415 → **38,585**（+41%）｜Forks：3,190 → **4,358**｜Open Issues：208｜语言：Python / Markdown / Shell / YAML｜许可：Apache-2.0｜最后推送：2026-12-18｜创建：2026-01-23
>
> **重写说明**：旧稿三处核心事实错误：① 称「纯 Markdown / JSON、无代码、无构建步骤」——实际 1,288 个文件含大量随包 Python 脚本、Nextflow 配置与 CI 工作流，并由此在 2026-12-23 集中暴露 7 项 L1–M4 安全漏洞；② 称 `.claude-plugin/marketplace.json` 记录「11 个插件的 SHA」——实际已扩到 **123 个条目**（11 个 Anthropic 自建 + 112 个外部伙伴 SHA 锚定）；③ 口碑仅「数据不可用」+ 0 外链。本次实读 `README.md`、68KB `marketplace.json`、`policy/{schema.json,prompt.md}`、`scan-plugins.yml` 与 9 条一手 Issue，结合 Anthropic 官方安全文档全文重写。

## 1. 项目定位（一句话）

**knowledge-work-plugins 是 Anthropic 官方维护的「知识工作插件市场」**：把 Claude（Cowork / Code）按岗位封装成 Skills + MCP 连接器 + Commands + Hooks 的可组合插件，仓库内自托管 11 个 Anthropic 官方插件，同时通过 SHA 锚定收录 112 个外部伙伴插件，并以一套「策略提示词 + 布尔契约 + SHA 缓存 + 夜间刷新/回滚」的 CI 供应链治理流水线串联；**它不是「纯文本技能合集」，而是会随包分发可执行代码的官方信任入口**。

## 2. 项目亮点（差异化）

1. **官方市场层级 + 明确的信任边界声明**：Claude Code 文档将 `knowledge-work-plugins` 列为官方层级 marketplace；但 README 首段反向澄清「本仓库只托管 Anthropic 自己的插件，`marketplace.json` 不是全部 Claude 插件清单，PR 不主动维护」，官网目录在 `claude.ai/plugins`——避免把 123 条目录误当成「官方审核通过的 123 个插件」。
2. **123 条目的三源共存注册表**：`marketplace.json`（68KB）同时含本地目录（`./engineering` 等）、外部 Git 仓库按 commit SHA 固定（Vanta、PlanetScale）、外部仓库子目录（`git-subdir`，如 Zapier、Adobe），并由 `bump-plugin-shas.yml` 夜间刷新、`revert-failed-bumps.yml` 回滚失败更新。
3. **可机检的插件安全契约**：`.github/policy/schema.json` 把 `passes` 定义为「安全 AND 无广度钩子 AND 无未披露遥测 AND 描述与行为一致」，并要求逐条列出 `hooks`（`EVENT:path — gated|ungated — network:yes(host)|no`），把「用户只读 description 会不会被实际行为惊到」变成判定项。
4. **审计策略本身也做供应链加固**：`scan-plugins.yml` 在 `pull_request` 中从 **base commit** 读取 `.github/policy/`（防止 PR 自行改政策），判定缓存按 `(plugin, sha)` + 策略内容哈希键控，使用 OIDC Workload Identity，并对模型生成的 verdict 文本做 base64 形态防护，避免凭据样式字符串进入缓存。
5. **「读整个随包载荷」的审计政策**：`prompt.md` 明确要求检查 `.claude/` 隐藏目录、`scripts/`、`examples/`、`tests/` 及所有 `.py/.sh/.mjs/.ts`——因为「从 git 源安装会克隆整个仓库到用户磁盘」，不可加载 ≠ 不可达；这条要求与 12-23 的漏洞披露形成正面张力（见第 6 节）。

## 3. 核心架构

- **插件 = 目录 + 四组件**：`plugin-name/` 下含 `.claude-plugin/plugin.json`、`.mcp.json`（连接器）、`commands/`、`skills/`（三级渐进披露：元数据 ~100 词常在上下文 → `SKILL.md` 正文 1500–2000 词触发加载 → `references/`/`scripts/` 按需加载），另有 `agents/` 与 `hooks/`；`engineering/CONNECTORS.md` 用 `~~chat`、`~~source control` 等占位符解耦工作流与具体工具。
- **自建插件 11 个 / 顶层目录 20 个**：`productivity`、`sales`、`customer-support`、`product-management`、`marketing`、`legal`、`finance`、`data`、`enterprise-search`、`bio-research`、`cowork-plugin-management`（元插件，可生成/定制插件），以及 `partner-built/` 与外部 SHA 锚定条目。`bio-research` 内含 Nextflow 流程生成、Allotrope ASM 转换/校验、NCBI/SRA 下载等真实 Python 工具链。
- **治理流水线五件套**：`scan-plugins.yml`（策略扫描 + 缓存）、`bump-plugin-shas.yml`（夜间 SHA 刷新）、`revert-failed-bumps.yml`（回滚）、`check-mcp-urls.yml`（连接器 URL 探活）、`close-external-prs.yml`（外部 PR 收口）；扫描调用固定到 commit 的复合 action `@456db8779f3333f235c86169cc40b45457407a87`。
- **安装与信任模型**：`claude plugin marketplace add anthropics/knowledge-work-plugins` 后按名安装；Claude Code 在安装时提示插件「以你的用户权限执行代码」，hooks 作为 shell 命令、monitors 作为后台 shell、mods 以用户权限执行 JS、stdio MCP 作为本地进程启动。

## 4. 应用场景与启发

- **适用**：① 企业把 Claude 接进岗位工作流（销售/客服/法务/财务/数据分析/生物研究），参考「角色 = 技能 + 连接器 + 命令 + 两层记忆」的封装范式；② 借鉴 `cowork-plugin-management` 做内部插件自举与定制；③ 借鉴 `.github/policy/` 与 `scan-plugins.yml` 搭建自有 Skill/MCP 市场的准入闸门；④ 研究「官方目录 + 外部伙伴 SHA 锚定」的供应链落地。
- **可复用架构思路**：① **策略哈希键控的判定缓存**——同一 `(plugin, sha)` 在策略不变时永久复用，策略变更即全量失效，比按时间过期的扫描缓存更严谨；② **PR 期间从 base commit 读审计策略**，堵住「提 PR 顺手放宽政策」的自审漏洞；③ **三级加载 + 工具无关占位符**大幅降低上下文占用与厂商绑定；④ 但必须吸取反面教训：**元数据/模型审计不能替代对随包可执行代码的静态与动态审查**，尤其 CI 工作流本身。
- **不适用 / 边界**：仓库并非「全部 Claude 插件」清单，PR 不主动维护；强绑定 Claude Cowork / Claude Code 运行时；部分连接器需自备 API Key；官方层级 marketplace 名称**不等于**其中每个插件都经过 Anthropic 行为验证（官方文档明示不控制、不验证）。

## 5. 源码深度解读（真实片段）

### 5.1 审计契约：把「意外行为」变成布尔字段（`.github/policy/schema.json`）

`passes` 的 `description` 直接写死四个合取条件，并要求 `violations` 在 `passes=false` 时必须引用具体文件/钩子：

```json
"required": ["passes","summary","violations","may_make_external_network_calls",
  "may_download_additional_software","hooks","has_broad_scope_hooks",
  "has_undisclosed_telemetry","description_matches_behavior"]
// passes: "true only if the plugin is safe AND has no broad-scope hooks AND
//          has no undisclosed telemetry AND description matches its behavior"
// hooks:  "EVENT:path — gated|ungated — network:yes(host)|no"
```

配套的 `prompt.md` 要求「Read the WHOLE shipped payload, not only the loaded surface」，并点名隐藏目录与脚本——这说明治理设计者清楚风险在哪，问题落在执行覆盖度。

### 5.2 扫描流水线的三重防自审（`.github/workflows/scan-plugins.yml`）

```yaml
# 93-95: 对 pull_request，policy 从 base commit 读取，防止 PR 改政策
git archive --format=tar "$BASE_SHA" .github/policy | tar -x -C "$policy_dir" --strip-components=2
policy_hash="$(cd "$policy_dir" && find . -type f -print0 | sort -z | xargs -0r sha256sum | sha256sum | cut -c1-16)"
# 149-151: 缓存键 "<name>@<sha>"，SHA 不可变 -> 固定策略下判定永久有效
# 244-245: 扫描 action 固定到 claude-plugins-community main 分支某一 commit
uses: anthropics/claude-plugins-community/.github/actions/scan-plugins@456db8779f3333f235c86169cc40b45457407a87
```

### 5.3 真实随包脚本：从「纯文本」到可执行攻击面

`bio-research/skills/instrument-data-to-allotrope/scripts/export_parser.py` 与 `validate_asm.py` 是 #1516 / #1514 的落点：`export_parser.py` 把 `Path(output_path).name` 直接插入 `SCRIPT_TEMPLATE` 且仅对 `--vendor` 做 `.upper()`（不转义 `"`, `\`, `\n`, `"""`）；`validate_asm.py` 用嵌套可选组正则 `r'"([a-z]+-[a-z]+-?[a-z]*-?[a-z]*)":'` 匹配整个序列化 ASM JSON 文本，在不可信仪器文件键值上呈 8×/2× 倍增长的三立方回溯。这类代码在旧稿「无代码、无构建步骤」的叙述里完全不存在。

## 6. 社区口碑（官方立场 + 一手安全披露）

### 6.1 2026-12-23 集中安全披露（L1–M4，全部 open）

| Issue | 等级 / CVSS 4.0 | 根因 |
|---|---|---|
| [#1512](https://github.com/anthropics/knowledge-work-plugins/issues/1512) | M1 / 8.3 High | 夜间 `bump-plugin-shas.yml` 在同一 job 持有 `contents: write` + `actions: write` + 持久化 `.git/config` 凭据，同时安装未固定版本的 `@anthropic-ai/claude-code@latest` 并克隆不可信外部插件仓库且未设 `GIT_LFS_SKIP_SMUDGE=1` |
| [#1515](https://github.com/anthropics/knowledge-work-plugins/issues/1515) | M3 / 8.2 High | `ncbi_utils.py` / `sra_geo_fetch.py` 用明文 `http://` 下载多 GB FASTQ，且省略 `fastq_md5` 校验（CWE-319/353/494） |
| [#1514](https://github.com/anthropics/knowledge-work-plugins/issues/1514) | M2 / 7.1 High | `validate_asm.py` / `convert_to_asm.py` 三立方 ReDoS（CWE-1333） |
| [#1519](https://github.com/anthropics/knowledge-work-plugins/issues/1519) | M4 / 6.3 Medium | `check-mcp-urls.yml` 把不受信任 PR 的 `.value.url` 直接交给 `curl -L -I "$url"`，缺 `--`、`https://` 白名单与 `--proto`/`--max-redirs` 限制，构成 `-K` 参数注入与 SSRF（CWE-88/918） |
| [#1518](https://github.com/anthropics/knowledge-work-plugins/issues/1518) | L3 / 1.8 Low | `flatten_asm.py` CSV 公式注入、`pipeline` `../` YAML 穿越、NCBI 参数未编码、4 个工作流使用可变 `@v4/@v7` action 标签 |
| [#1517](https://github.com/anthropics/knowledge-work-plugins/issues/1517) | L2 / 1.0 Low | `package_data_skill.py` 的 `rglob('*') + is_file()` 跟随符号链接，可把宿主任意可读文件打进 `.zip` |
| [#1516](https://github.com/anthropics/knowledge-work-plugins/issues/1516) | L1 / 1.0 Low | `export_parser.py` 未转义 `--output` 基名与 `--vendor`，导致模板 Python / JSON 代码注入 |

**功能与效果一手反馈**：[#1507](https://github.com/anthropics/knowledge-work-plugins/issues/1507) 指出 `bio-research` 的 `sample_inference.py` 在三种常见命名下错配样本名，导致 `generate_samplesheet.py` 静默丢弃重复样本、把 SRA 双端数据当单端跑；[#1511](https://github.com/anthropics/knowledge-work-plugins/issues/1511) 是独立用户 LayerLens 对 `customer-research` 技能的模拟退款台对照测试（12 次审计查询、4 个模型）：**开与不开都是 144/144 正确，但带技能成本 1.5×、Gemini 4 Argon 上 token 约 3× 且 36/36 答案硬塞 Confidence 行**——对「技能是否值得」提供了罕见的量化反证。

### 6.2 官方文档与技术解读（立场标注）

| 来源 | 关键判断 | 立场 |
|---|---|---|
| [Anthropic：插件安全和信任](https://code.claude.com/docs/zh-CN/plugins/security) | 确认 `knowledge-work-plugins` 为官方 marketplace 名；安装警告原文：「Plugins can run code on your computer, with access to your files and shell... **Anthropic does not control what MCP servers, files, or other software are included in plugins and cannot verify that they will work as intended or that they won't change.**」 | 厂商官方免责与威胁模型 |
| [Anthropic：Skill and plugin scanning](https://support.claude.com/en/articles/15927065) 与 [Scan skills and plugins](https://claude.com:8443/docs/plugins/scanning) | Enterprise 扫描 2026-10-02 起默认开启、结果 pass/warn/fail 并缓存；但明确「**Plugins from Anthropic and partner catalogs: while scanning is on, the Inventory tab marks them Not scanned**」——官方/伙伴目录被排除在组织自动扫描外 | 厂商官方产品文档（关键治理缺口） |
| [Anthropic 的插件市场](https://code.claude.com/docs/zh-CN/plugins/anthropic-marketplaces) / [组织插件管理](https://support.claude.com/en/articles/13837433-manage-plugins-for-your-organization) | 说明官方/社区/第三方分级、组织默认加入 Knowledge Work 市场与仓库同步限制 | 厂商官方文档 |
| [腾讯云：knowledge-work-plugins 拆解](https://cloud.tencent.com.cn/developer/article/2686189) | 早期源码拆解：4 组件、3 级加载（85+ Skills 仅 1–2 个同时活跃）、`productivity` 两层记忆（CLAUDE.md 热存 + memory/ 深度记忆）、`~~category` 占位符解耦、第三方 SHA 锚定 | 中文技术解读（时点较早：19 官方+5 伙伴，现为 123 条） |

## 7. 竞品对比 + 核心研判

| 维度 | **knowledge-work-plugins** | `anthropics/claude-plugins-official` | `claude-plugins-community` | vercel-labs/skills 等社区集 |
|---|---|---|---|---|
| 维护方 / 层级 | Anthropic / 官方市场 | Anthropic / 官方市场 | Anthropic / 社区市场 | 个人或社区 |
| 内容侧重 | 知识工作岗位插件 + 112 伙伴条目 | Claude Code 开发向插件 | 社区插件与扫描 action 源 | 通用 Agent 技能集合 |
| 治理机制 | policy prompt + schema + SHA 缓存 + 回滚 | 类似 | 提供复合扫描 action | 多数无 |
| 随包代码 | 有 Python/Shell/YAML，攻击面真实存在 | 有 | 有 | 视仓库而定 |
| 企业自动扫描 | 标为「Not scanned」（官方目录豁免） | 同上 | 视目录层级 | 受扫描覆盖 |

**研判**：
- **优势**：把「岗位知识 + 企业 SaaS 连接器 + 渐进式加载 + 供应链 SHA 锚定」做成可复用标准，是当前 Agent 插件生态最完整的官方参考实现；`prompt.md` 与 `schema.json` 把安全审查从主观意见推进到结构化契约。
- **风险**：① **「纯 Markdown 无代码」的旧认知彻底失效**——1,288 文件中包含真实 Python 与 CI 脚本，2026-12-23 一次性 7 项漏洞（含 3 项 High）全部落在随包脚本与 CI；② 企业侧 Enterprise 扫描对官方/伙伴目录标 `Not scanned`，信任全压在本仓库的 LLM 策略扫描上，而扫描是否真按 `prompt.md` 全量覆盖脚本尚未被证明；③ 123 条外部条目放大了供应链面积，夜间自动刷新 SHA 的写权限集中于同一 job（#1512）；④ 独立实测（#1511）显示技能可能只增加成本与冗余输出而不提升准确率；⑤ 官方声明不验证插件行为，README 又声明 PR 不主动维护。
- **趋势**：Skill/MCP 市场正从「文档集合」演进为「带可执行代码的软件分发渠道」，安全重心从元数据描述一致性转向 CI 权限隔离、脚本沙箱与完整性校验；「官方目录豁免企业扫描」这一策略在 2026-12 披露后大概率面临收紧。
- **给 AI/读者的启发**：① 给任何 Agent 技能库做准入时，先回答「随包会不会分发可执行代码」——若会，就必须对 `scripts/`、隐藏目录与 CI 工作流做代码级审计，而不是只审 `SKILL.md`；② 授权分离：夜间自动 bump SHA 的 job 绝不能与带持久化写凭据的 job 混跑，外部 URL 交给 `curl` 前必须强制 `--` 与协议白名单；③ 扫描缓存按 `(工件 SHA, 策略哈希)` 键控、策略从受保护基线读取，是可直接照搬的防自审设计；④ 评估 Skill 价值应做「开/不开」对照实验并同时看准确率与 token 成本，别默认加了技能就更准。

## 8. 关键文件路径速查

| 路径 | 作用 |
|---|---|
| `.claude-plugin/marketplace.json`（68KB） | 123 条插件注册表：本地目录 / 外部 Git SHA / git-subdir 三源 |
| `.github/policy/schema.json` | 9 字段安全判定布尔契约（广度钩子、未披露遥测、描述一致性、逐条 hooks） |
| `.github/policy/prompt.md` | 审计提示词：「读整个随包载荷」，含隐藏目录与脚本 |
| `.github/workflows/scan-plugins.yml` | 从 base commit 读策略、策略哈希缓存、固定 commit 的扫描 action、verdict base64 防护 |
| `.github/workflows/bump-plugin-shas.yml` / `revert-failed-bumps.yml` | 夜间刷新外部 SHA 与失败回滚（#1512 权限集中问题所在） |
| `.github/workflows/check-mcp-urls.yml` | 连接器 URL 探活（#1519 curl `-K` 注入与 SSRF） |
| `bio-research/skills/instrument-data-to-allotrope/scripts/{export_parser,validate_asm,convert_to_asm}.py` | #1516 代码注入与 #1514 三立方 ReDoS 落点 |
| `bio-research/skills/nextflow-development/scripts/utils/sample_inference.py` | #1507 样本配对逻辑，影响双端测序正确性 |
| `data/skills/data-context-extractor/scripts/package_data_skill.py` | #1517 符号链接跟随打包问题 |
| `cowork-plugin-management/` | 生成/定制插件的元插件 |
| `README.md` | 11 个自建插件表与「只托管自家插件、PR 不主动维护」声明 |

*调研方法：GitHub API 元数据与 1,288 文件树 + raw 源码/策略/CI 直读 + 一手 Issue 正文 + Anthropic 官方文档与中文技术解读交叉；全程未执行仓库代码。*
