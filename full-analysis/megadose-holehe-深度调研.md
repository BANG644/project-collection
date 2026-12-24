# megadose/holehe 深度调研

> 重写日期：2026-12-25｜原调研：2026-08-14｜Stars：12,332 → **16,118**（+31%）｜Forks：2,080｜Open Issues：123｜语言：Python｜许可：GPL-3.0｜最后推送：2024-09-10｜创建：2020-06-25
>
> **重写说明**：旧稿源码章节直接贴「# 概念骨架」伪代码（`async def <site>(...)`），全网口碑仅泛谈「Sherlock 作者推荐 / Maltego 官方集成」且 0 条可点击外链；既未实读 `holehe/core.py` 的真实调度与异常路径，也未反映 2026 年实测失效数据与一手 Issue 中的崩溃/兼容性危机。本次通过 GitHub trees/raw API 实读 162 文件树与 `core.py`（233 行）、`snapchat.py`（50 行）、`instruments.py`，结合 2026-11/12 实测评测与 7 条一手 Issue 全文重写。

## 1. 项目定位（一句话）

**holehe 是被动式邮箱账号枚举 CLI**：借各站点的「注册 / 忘记密码」接口，判断一个邮箱是否在 120+ 网站上注册过，并能顺带读出部分站点返回的恢复邮箱、手机号或全名；它不爆破密码、不直接向目标邮箱发信，输出 `[+]` 已用 / `[-]` 未用 / `[x]` 限流 / `[!]` 错误四态，是 OSINT 与自我数字足迹自查的经典工具，但自 2024-09 起停止维护，2026 年多数站点模块已失效。

## 2. 项目亮点（差异化）

1. **「被动不告警」的枚举范式**：用登录/找回密码接口的存在性差异代替主动探测，与 Sherlock（查用户名）、socialscan（主动查邮箱）形成互补；`holehe/core.py` 的 `-NP/--no-password-recovery` 还能显式跳过会触发找回邮件的模块（虽然过滤实现很脆弱，见 5.2）。
2. **动态模块发现 + 统一结果契约**：`import_submodules("holehe.modules")` 用 `pkgutil.walk_packages` 递归扫描按站点类别（cms / crm / forum / social_media / mails…）组织的 120+ 模块，每个模块只需向 `out` 追加同构字典（name/domain/rateLimit/error/exists/emailrecovery/phoneNumber/others），新增站点零核心改动。
3. **Trio 结构化并发 + 进度仪表**：`trio.open_nursery()` 一次并发拉起全部站点，`trio.lowlevel.add_instrument(TrioProgress(len(websites)))` 挂接实时进度条，无需线程池与回调地狱。
4. **零误报的保守判定**：2026-11 第三方阴性对照测试（example.com 保留域名）中 holehe 给出 0 个假阳性；代价是把大量解析失败统一归到 `[x] Rate limit`，形成「静默漏报」（见第 6 节）。
5. **纯本地、GPL-3.0、无账号依赖**：pip 安装后离线执行（理论上），不把目标邮箱交给第三方 SaaS，这是它在商业反查工具围攻下仍保住 16k⭐ 的根本原因。

## 3. 核心架构

- **单包四类文件**：`holehe/core.py`（CLI 参数、模块发现、并发调度、结果渲染、CSV 导出、PyPI 自更新）、`holehe/modules/<category>/<site>.py`（每站点一个 `async def <site>(email, client, out)`）、`holehe/instruments.py`（`TrioProgress`）、`holehe/localuseragent.py`（按浏览器族分组的 UA 池）。
- **共享 `httpx.AsyncClient`**：`maincore()` 创建一个 `httpx.AsyncClient(timeout=args.timeout)`（默认 10s），所有站点模块共享它并在结束时 `await client.aclose()`；`--timeout` 是全局唯一网络旋钮。
- **结果优先级固定**：`print_result()` 按 `rateLimit` > `error` > `exists == False` > `exists == True` 顺序渲染；`--only-used` 会同时隐藏失败行与 `[-]` 行，容易制造「全都没查到」的错觉。
- **双出口**：终端彩色表格（默认 `\033[H\033[J` 清屏刷新）与 `-C/--csv` 时间戳命名 CSV（导出后直接 `exit()`）。
- **无状态、无持久化**：不存缓存、不存历史、不做代理池与速率控制——这也是 2026 年反爬升级后集体失效的结构性原因。

## 4. 应用场景与启发

- **适用**：① 自查自己邮箱的历史注册足迹（在授权与自有地址前提下）；② 授权渗透测试中的账号枚举环节，作为线索源而非身份证据；③ 教学演示「异步并发爬虫 + 动态模块插件化」的最小骨架。
- **可复用架构思路**：① **「统一结果契约 + 动态模块发现」**非常适合多站点/多 provider 的探测类工具，加站点不改核心；② 结果四态（存在 / 不存在 / 限流 / 错误）的设计方向正确，但必须把「HTTP 403/端点下线/解析失败」与「429 真限流」分开，否则错误会被统计成未知；③ 插件化系统的元数据（域名映射）不能靠一份硬编码字典与模块文件并行维护，应从模块自身声明推导。
- **不适用 / 边界**：2026 年不应把它作为生产 OSINT 管线主力（115 站点中 77 个输出「Rate limit」）；严禁用于未授权第三方邮箱——仓库 Issue 区大量 `#279 Robar cuenta`、`#270`、`#262`、`#337` 类求「找回/盗取他人账号」留言，项目 README 明确「Built for educational purposes only」，GPL-3.0 不提供任何法律豁免。

## 5. 源码深度解读（真实片段）

### 5.1 `check_update()`：启动期无超时 PyPI 请求 + 自动 pip 升级（`holehe/core.py:65-86`）

`maincore()` 在 `parser.parse_args()` **之前**先调用 `check_update()`：无条件请求 PyPI JSON 比对 `__version__ = "1.61"`，版本不同就 `Popen(["pip3", "install", "--upgrade", "holehe"])` 并 `exit()`。

```python
def check_update():
    check_version = httpx.get("https://pypi.org/pypi/holehe/json")
    if check_version.json()["info"]["version"] != __version__:
        p = Popen(["pip3", "install", "--upgrade", "holehe"], stdout=PIPE, stderr=PIPE)
        ...
        print("Holehe has just been updated, you can restart it.")
        exit()
```

这一小段同时制造了三类真实故障：离线/`--help` 直接抛未捕获 `httpx` 异常（#340，修复 PR 提出 5s 超时 + 静默容错，截至 12-25 仍未合并）；上游包被劫持时构成自动执行 `pip install` 的供应链风险；以及第三方锁定的旧版环境被突然升级。

### 5.2 `get_functions()` 与 `launch_module()`：双源元数据与 KeyError 雪崩（`holehe/core.py:50-63, 166-178`）

`-NP` 过滤不用模块声明字段，而是把整个模块对象字符串化后做子串匹配；异常处理器又用 `str(module).split('<function ')[1]` 提取函数名，回查一个 2KB 的硬编码 `data = {'aboutme': 'about.me', ...}` 字典：

```python
if args is not None and args.nopasswordrecovery==True:
    if "adobe" not in str(modu.__dict__[site]) and "mail_ru" not in str(...) ...:
        websites.append(modu.__dict__[site])
...
except Exception:
    name = str(module).split('<function ')[1].split(' ')[0]
    out.append({"name": name, "domain": data[name], "error": True, "exists": False, ...})
```

#336 精准指出：后加入的 `duolingo`、`facebook` 等不在 `data` 映射里，于是「异常处理中再抛 KeyError」，而它运行在 Trio nursery 内，一个模块就能拖垮整次扫描；同时 `export_csv()` 用 `data[0].keys()` 推导表头，错误行字段不一致会让 `DictWriter` 抛 `ValueError`。

### 5.3 `snapchat.py`：真实模块写法与隐蔽 bug（`holehe/modules/social_media/snapchat.py:5-50`）

```python
req = await client.get("https://accounts.snapchat.com")
xsrf = req.text.split('data-xsrf="')[1].split('"')[0]
webClientId = req.text.split('ata-web-client-id="')[1].split('"')[0]
data = '{"email":' + email + ',"app":"BITMOJI_APP"}'
response = await client.post(url, data=data, headers=headers)
# 204 -> exists=False；否则取 response.json()["hasSnapchat"]；解析异常 -> rateLimit=True
```

它展示了全仓统一范式：从登录页切分抓 XSRF 与 client id → 构造 JSON POST → 用状态码或响应字段判定。但 `data` 字符串直接拼接**未加引号的邮箱**，JSON 本身不合法；而 `except Exception` 一律置 `rateLimit=True`，把 HTML 变更、端点下线、JSON 解析失败统统伪装成「限流」——这正是 2026-11 实测 77/115 输出 `[x]` 的代码级根因。

## 6. 社区口碑（含立场标注与来源链接）

### 6.1 一手 Issue（最高价值证据）

- **#340（2026-12-22，open）**：「Don't crash when the PyPI update check fails (offline, --help)」——修复 #333，直指 `check_update()` 无超时无容错；作者自述「prepared with AI assistance (Kiro)，仅在 Windows 本地测试」。
- **#338（2026-12-11，closed）**：Holehe 1.61 在 HTTPX 1.0.dev6 下启动报 `AttributeError: module 'httpx' has no attribute 'get'`；提问者同时追问「项目是否仍维护？开发是否转向商业平台 OSINT Industries？」（无维护者答复）。
- **#317（2026-09-05，open）**：一份未合并的修复方案，量化现状为「120+ 个 nursery 任务无约束突发」，拟加入低并发 worker 上限、类人随机抖动、指数退避、HTTP/SOCKS5 代理池轮询、`--only/--exclude/--list-sites` 及 11 个失效模块修复。
- **#336（2026-11-08，open）**：见 5.2，`launch_module` KeyError 与 CSV 字段错位双重崩溃，修复 #330/#331。
- **#12（closed，40 评论）**：「Does any check makes email be sent to target mailbox?」——社区长期关切「被动不告警」承诺的边界；`-NP` 也未能覆盖全部发信模块。
- **#295 / #252 / #292**：用户公开转向 `kaifcodec/user-scanner`，#292 中「Holehe is dead, just go for user-scanner」；#279/#270/#262/#337 等大量非授权「找回/盗号」求助，反映滥用压力。

### 6.2 第三方实测与评价（区分厂商立场）

| 来源 | 关键结论 | 立场 |
|---|---|---|
| [EmailCatfish：9 Best Holehe Alternatives Compared](https://emailcatfish.com/holehe-alternative) | 2026-11-25 实测 115 站点仅 38 个给出 yes/no，**77 个输出 "Rate limit"**；拆解为 2 个真 429、21 个 403、8 个端点下线、13 个其他失败、27 个无法解析响应、6 个无响应；至少 6 个 `[-]` 出现在 HTTP 错误之后；零假阳性；pip 1.61 自 2022-07-21 未发版、最后 commit 2024-09-10 | 竞品厂商实测（有推广动机，但数据粒度可复核） |
| [EmailCatfish：Best 9 Email OSINT Tools](https://emailcatfish.com/best-email-osint-tools) | 替代者 user-scanner（MIT，~220 模块，默认跳过 51 个易告警的密码找回模块）在公开 Gmail 上 86/81 命中、阴性对照 0 假阳性 | 竞品厂商测算 |
| [Max Intel：EmailOSINT Alternatives 2026](https://maxintel.org/emailosint-alternatives-2026.html) | 将 Holehe 列为「免费开源自运行」首选替代之一，说明「120+ 站点、检查是否注册，无凭据/泄露数据」 | 独立 OSINT 站点 |
| [sectools.dev：MailAccess Alternatives](https://sectools.dev/alternatives/mailaccess) | 记录 Holehe 15.8k⭐ / 2024-09 更新 / GPL-3.0；按「3 年无更新才算 Unmaintained」口径标 Active，同时列出 user-scanner（6k⭐，2026-12 更新，MIT） | 工具目录，口径宽松 |
| [dev.to：Holehe is Dead, Sherlock is Outdated](https://dev.to/dope007/holehe-is-dead-sherlock-is-outdated-the-new-era-of-osint-enumeration-with-user-scanner-1obl) | 称 >60% 密码找回端点已坏，现代 WAF 需要 `curl_cffi` TLS 指纹模拟，推崇 `--cross-scan` 与 `--hudson` 集成 | 替代项目推广文，定性带立场 |
| [AlternativeTo：Holehe Alternatives](https://alternativeto.net/software/holehe) | 列出 Blackbird OSINT、Sherlock、Maigret、GHunt、Epieos 等 10+ 替代 | 软件目录 |

**冒名站点警示**：[holeheosint.com](http://holeheosint.com/) 已公告停止运营；[emailcatfish 实测](https://emailcatfish.com/holehe-alternative)指出 `holehe.org` 不披露运营者且结果为搜索引擎 dork 匹配、`holehe.online` 声明与原项目无关；README 的「在线版」链接指向商业平台 OSINT Industries。**16,118⭐ 是 2020–2024 积累的历史遗产，不是 2026 年的可用性背书。**

## 7. 竞品对比 + 核心研判

| 维度 | **holehe 1.61** | **user-scanner** | Sherlock | Maigret | GHunt | OSINT Industries |
|---|---|---|---|---|---|---|
| 输入 / 向量 | 邮箱 / 注册与找回接口 | 邮箱+用户名 / 380+ 向量 | 用户名 / 300+ 站点 | 用户名 / 档案聚合 | 邮箱 / Google 账号深挖 | 邮箱/手机/用户名等 8 类 |
| 协议栈 | `httpx` + `trio`，无 TLS 伪装 | `curl_cffi` TLS 模拟 | HTTP 状态检查 | HTTP + 页面解析 | Google 会话 | 商业 API |
| 失败可观测性 | 差（全归 `[x] Rate limit`） | 较好（明确 Error 标签） | 中 | 中 | 中 | 托管保障 |
| 主动告警风险 | 有（`-NP` 仅部分规避） | 默认跳过 51 个 loud 模块 | 低 | 低 | 中 | 低 |
| 维护状态 | 停更（2024-09） | 活跃（2026-12） | 活跃 | 活跃 | 活跃 | 商业运营 |
| 许可 / 自托管 | GPL-3.0，纯本地 | MIT，纯本地 | MIT，纯本地 | MIT，纯本地 | AGPL-3.0，纯本地 | 闭源 SaaS，£19/月起 |

**研判**：
- **优势**：思路与结果四态契约仍是该品类的教科书；本地可检视、零成本、零假阳性，作为「概念参考」价值高于「运行价值」。
- **风险**：① 维护冻结 + 反爬升级 → 2026 年约 2/3 站点不可用且错误被伪装成限流（静默漏报比报错更危险）；② 启动期无超时 PyPI 请求 + 隐式 pip 自升级（#340）；③ 硬编码 domain 映射与 nursery 无上限导致单点异常雪崩（#336/#317）；④ HTTPX 1.x 不兼容（#338）；⑤ 冒名站点与 Issue 区滥用请求带来法律与声誉风险。
- **趋势**：被动邮箱枚举正从「堆站点脚本」转向「TLS 指纹模拟 + 明确错误分类 + 与泄露库/凭证窃取库正交组合」，holehe 的模块生态已被 user-scanner 等继承。
- **给 AI/读者的启发**：① 做多站点/多 provider 探测系统时，**失败必须与「不存在」严格分离**，并细分 429 / 403 / 端点下线 / 解析失败，否则「未知」会伪装成「未命中」；② 插件化架构的元数据必须单一来源（模块自声明），禁止另维护硬编码映射；③ 任何工具都不要在启动时自动 `pip install --upgrade`；④ 遇到高星但最后推送超过一年的安全/爬虫工具，先看本期实测与 open Issue，再看星标。

## 8. 关键文件路径速查

| 路径 | 作用 |
|---|---|
| `holehe/core.py`（233 行，`__version__ = "1.61"`） | CLI、PyPI 自更新、`pkgutil` 模块发现、`-NP` 过滤、Trio nursery 调度、结果渲染、CSV 导出 |
| `holehe/modules/<category>/<site>.py` | 120+ 站点探测模块，统一 `async def <site>(email, client, out)` 契约 |
| `holehe/modules/social_media/snapchat.py`（50 行） | 典型模块：抓 XSRF/client id → POST `/accounts/merlin/login` → 读 `hasSnapchat` |
| `holehe/instruments.py` | `TrioProgress` 进度仪表 |
| `holehe/localuseragent.py` | 按浏览器族分组的 User-Agent 池 |
| `Dockerfile` / `setup.py` / `LICENSE.md` | 容器构建、安装（依赖未锁版本）与 GPL-3.0 许可 |
| `.github/workflows/codeql-analysis.yml` | 唯一仍在的 CI 工作流 |

*调研方法：GitHub trees/raw API 实读源码与 Issue + WebSearch 多源交叉；全程未执行仓库代码。*
