# hanshuaikang/AI-Media2Doc 深度调研

> 调研/重写日期：2026-12-26 ｜ 数据核验：GitHub API + 全文源码走读 + 一手 Issue + 第三方逐行源码评测
> 许可证：MIT ｜ 形态：Vue 前端 + Python/FastAPI 后端，自部署 Web 工具
>
> **重写说明**：旧稿（2026-09-27）源码解读只贴了 `app.py` 鉴权装配和 `llm.py` 两行调用，并自承「转写与风格化生成的具体 pipeline 本次未展开实现，核心处理细节数据不可用」；社区口碑 0 条外链、无一手 Issue 编号，完全漏掉「音频强制上字节云」「三组云密钥」「代码停更 + 上游 ASR 接口失效」这三个决定可用性的事实。本版实读后端全部 10 个源文件、核 12 条一手 Issue、补 8 条第三方来源，并纠正「本地部署 = 隐私不出机」的隐含误导。

## 一、项目全景

| 项 | 值（2026-12-26 实测） |
|---|---|
| 仓库 | `hanshuaikang/AI-Media2Doc`（`main`，创建 2025-04-12） |
| 星标 / Fork / Open Issues | **4,130 ⭐ / 547 / 14**（旧稿 4,031 ⭐） |
| 最后推送 | **2026-02-05**（约 10 个月无代码提交） |
| 语言 / 许可 | Vue（ffmpeg.wasm）+ Python FastAPI；MIT |
| 作者 | 韩数（公众号/小红书「韩数同学」），另维护敏感词检测工具 Owl |

**一句话**：把音视频转成小红书 / 公众号 / 知识笔记 / 思维导图 / 总结 / 字幕六种文体文档的**自部署 Web 工具**——切片、抽音轨、按字幕时间戳截图在浏览器完成，听写与写作则走用户自己申请的云账号。

## 二、项目亮点（差异化）

1. **智能截图零多模态成本**：预设 prompt 要求模型在正文插入 `#image[秒数]` 标记与 `[分:秒]` 时间范围，前端用浏览器原生视频解码按秒截帧嵌图——不调视觉模型、不烧多模态 token，用便宜的字幕时间戳替代贵的"看懂画面"。
2. **ffmpeg.wasm 前端粗处理**：视频切片、抽 MP3 音轨、截帧全在浏览器，服务端不装 ffmpeg，静态资源自托管不走外部 CDN（默认上传上限 200MB，可调）。
3. **S3 预签名 URL 解耦存储与 ASR**：后端只签 1 小时有效的 `get_object`/`put_object` 临时链接，音轨由用户自己的对象存储桶直传、再由字节语音服务凭 URL 主动拉取，不经过作者的任何服务器。
4. **六文体 prompt 前端可编辑**：模板摊在设置页、存浏览器本地；思维导图带内建查看器，生成后可继续对视频内容追问。
5. **"开源的是工厂，原料全在云端"**：代码 MIT 全开放且无遥测，但真正跑起来必须自备三组云凭证（LLM + S3 兼容存储 + 火山引擎语音识别），换来了成本透明与不经过第三方 SaaS 中间商。

## 三、核心架构

```
浏览器 (Vue + ffmpeg.wasm + 原生 video 解码)
   │ 抽 MP3 音轨 / 按 #image[秒数] 截帧 / 六文体模板
   ▼
FastAPI 后端 (backend/app.py，统一 /api/v1 + Header 密码依赖)
   ├─ /files/upload-urls      → utils/s3.py 签发 TOS S3 预签名 PUT URL
   ├─ /audio/transcription-tasks → 提交 openspeech.bytedance.com + 轮询 query
   └─ /llm/completions | /markdown-generation → OpenAI 兼容端点
   └─ /secrets                → 返回脱敏后的环境变量
   ▼
用户自有云账号：对象存储桶 + 火山引擎 ASR + 任意 OpenAI 兼容 LLM
```

**关键事实**：后端是薄编排层，媒体重活在浏览器、AI 重活在外部云；`backend/` 仅 10 个源文件、无任务队列、无数据库、无本地 ASR。

## 四、应用场景与启发（重点）

- **适用**：素材是自己的（课程录像、部门会议、自有频道旧视频），能接受音频进字节语音服务、愿意花一个下午配齐三组云凭证的个人/小团队知识管理。
- **不适用**：① 底线是"任何内容绝不出本机"的用户（本地 ASR 仍在 README「未来计划」，Issue #101/#111 长期未实现）；② 想"打开网页就能用"的用户（**无官方托管版/在线 demo**）；③ 拿他人视频做小红书/公众号二创（文章嵌的是原视频帧，授权状态不因"AI 选图"改变）。
- **给用户同类需求的两条可迁移思路**：
  1. **用结构化中间标记替代昂贵模态**：让文本模型输出 `#image[20]` 这种可机读时间锚点，再由确定性代码完成截帧/插图，把"图文并茂"的成本压到接近零；这个模式可直接迁移到播客、会议、监控视频摘要。
  2. **预签名 URL + 自持云账号**：让后端只做授权与编排、不做大文件中转，既能避开自建带宽成本，也让用户保留对供应商与账单的控制权（代价是 ASR 端点硬编码时无法真正换供应商）。
- **反面教材**：`allow_origins=["*"]` + `allow_credentials=True` + `/api/v1/secrets` 把环境变量回显给前端，是"自部署工具"上线公网前必须收窄的信任边界。

## 五、源码深度解读（实读后端核心模块）

**1. ASR 硬编码与全局限流（`backend/routers/audio.py`）**

```python
submit_url = "https://openspeech.bytedance.com/api/v1/auc/submit"   # 第 39 行，无环境变量可覆盖
download_url = generate_download_url(request.filename)              # 1 小时预签名 URL
data = {"app": {"appid": env.AUC_APP_ID, "token": env.AUC_ACCESS_TOKEN,
                "cluster": env.AUC_CLUSTER_ID},
        "user": {"uid": generate_local_uuid()},                    # uuid.getnode() MAC 的 MD5
        "audio": {"format": "mp3", "url": download_url},
        "request": {"model_name": "bigmodel", "enable_itn": True}}
with Throttled(key=env.AUC_APP_ID, store=STORE, quota=per_sec(limit=100, burst=100)):
    response = requests.post(submit_url, data=json.dumps(data), headers=headers)
```

三处工程含义：① ASR 端点写死 v1 接口，README 教申请的 `AUC_CLUSTER_ID` 已被上游 v3 淘汰（Issue #114）；② `Throttled` 用进程内 `MemoryStore()`、key 是全局 `AUC_APP_ID` 而非per-user，多用户共享 100 req/s 配额且重启即失效；③ `async def` 里调同步 `requests.post` 会阻塞事件循环；④ `generate_local_uuid()` 由机器 MAC 派生，所有本机用户共用同一 `uid`。

**2. 鉴权表面与凭证回显（`backend/app.py` + `routers/secrets.py` + `utils/env.py`）**

```python
async def verify_web_access_password(request_web_access_password: str | None =
        Header(None, alias="request-web-access-password")):
    if env.WEB_ACCESS_PASSWORD and request_web_access_password != env.WEB_ACCESS_PASSWORD:
        raise HTTPException(status_code=401, detail="Unauthorized: ...")
    return True
app.add_middleware(CORSMiddleware, allow_origins=["*"], allow_credentials=True, ...)
```

`verify_web_access_password` 是可开可关的单 Header 开关（未设 `WEB_ACCESS_PASSWORD` 则完全无鉴权），`docs_url="/docs"` 默认开启。更值得注意的是 `GET /api/v1/secrets`（同样挂在该依赖下）会遍历 `vars(env)` 返回**所有大写变量**：`always_mask` 只对 5 个密钥调用 `mask_middle()`，而 `mask_middle` 前后各保留约 1/3 原文；`WEB_ACCESS_PASSWORD` 本身、LLM BaseURL/ModelID、TOS Endpoint/Region/Bucket 均以明文回显给浏览器。这是"前端要读配置"的便利与凭据暴露之间的直接权衡。

**3. S3 预签名与 OpenAI 兼容层（`backend/utils/s3.py` + `routers/llm.py`）**

```python
config = Config(signature_version="s3v4",
                s3={"addressing_style": "virtual"},   # 火山 TOS 要求 Virtual-Hosted-Style
                retries={"max_attempts": 3, "mode": "standard"})
return s3_client.generate_presigned_url("get_object",
        Params={"Bucket": env.STORAGE_BUCKET, "Key": file_name}, ExpiresIn=3600)
```

`llm.py` 两个端点每次请求新建 `OpenAI(base_url=env.LLM_BASE_URL, api_key=env.LLM_API_KEY)`、非流式、`timeout=120` 或 `request.timeout`、无重试。LLM 确实可换任意 OpenAI 兼容端点（`env.py` 默认 `ark.cn-beijing.volces.com/api/v3`），但 ASR 不可换——两者合起来构成"半开放"的数据流。

## 六、社区口碑（一手 Issue + 第三方实测）

- **第三方逐行源码评测**：TechMoon《開源影片轉圖文工具 AI-Media2Doc，自架前先看清雲端流向》实读源码后给出关键校正——README「隐私保护：无需登录注册，任务记录保存在本地」字面没错，但音频必然送字节 `openspeech.bytedance.com`、逐字稿必然送自配大模型；强调"没有托管版"、部署门槛是三组密钥而非 Docker；指出 CORS 全开 + `/docs` 开放时务必设密码，并提醒二创素材的版权边界。
- **中文社区**：HelloGitHub 推荐、阮一峰周刊等自媒体转发，作者借公众号/小红书运营，口碑偏"个人低成本体验"正面；github.day / starrank 一类聚合站则标"社区较小、star 涨势降温"。
- **一手 Issue（真实故障流，README 完全没有）**：
  - **#119**（2026-11-20，open）：macOS arm64 从源码部署踩到 8 个文档未覆盖问题——内网 npm 镜像 `element-plus` 缺 `es/*.mjs` 导致 Vite 启动失败；方舟控制台显示宣传名而 `MODEL_ID` 必须带版本后缀否则 404；`STORAGE_ENDPOINT` 域名写错导致 boto3 400 `x-tos-ec: 0002-00000002`；语音识别新版控制台适配。这是最完整的端到端部署实证。
  - **#114**（2026-08-11，open）：直接贴火山 oncall 消息——旧 ASR 接口停止维护，新申请不再发 `AUC_CLUSTER_ID`，须迁到 v3 `POST /api/v3/auc/bigmodel/submit` + `Resource ID: volc.seedasr.auc`。与后端硬编码 v1 正面冲突，社区 PR #115 的 ASR v3 适配迟迟未合入。
  - **#109**（2026-04-27）"火山引擎语音识别变化很大"；**#110**（2026-04-28）"原来是使用字节的云服务做语音识别，免费用完以后就要花钱了"——戳破"完全免费"印象（代码免费，ASR 按音频时长、LLM 按 token 计费）。
  - **#101 / #111**：请求 fast-whisper、FunASR/SenseVoice 本地 ASR，均无实现；**#116**：希望支持 B 站等视频 URL 导入；**#112**：上传端点请求头过大（标题误写 413，实测 431）。
  - **#39**（置顶 FAQ，61+ 评论）、#74（15 评论，NAS Docker 上传 50% Network Error）、#75（22 评论 Internal Service Error）、#50（18 评论教程描述错误）、#53（ffmpeg.FS readFile 失败）、#77（100MB 上限对长视频太小）。
- **维护状态**：最后代码推送 2026-02-05，最新 release v0.8.0 停在 2025-11-23，此后仅文档改动；而上游火山 ASR 在 2026 年持续变更，形成"上游在动、代码不动"的可用性风险。
- **证据来源直链**：[TechMoon 逐行源码评测](https://techmoon.xyz/ai-media2doc) ｜ [Issue #119 部署踩坑汇总](https://github.com/hanshuaikang/AI-Media2Doc/issues/119) ｜ [#114 AUC_CLUSTER_ID 过时](https://github.com/hanshuaikang/AI-Media2Doc/issues/114) ｜ [#109 火山语音识别变化](https://github.com/hanshuaikang/AI-Media2Doc/issues/109) ｜ [#110 免费用完需付费](https://github.com/hanshuaikang/AI-Media2Doc/issues/110) ｜ [#111 本地 ASR 请求](https://github.com/hanshuaikang/AI-Media2Doc/issues/111) ｜ [#101 fast-whisper 请求](https://github.com/hanshuaikang/AI-Media2Doc/issues/101) ｜ [#112 上传报错](https://github.com/hanshuaikang/AI-Media2Doc/issues/112) ｜ [#39 部署 FAQ](https://github.com/hanshuaikang/AI-Media2Doc/issues/39) ｜ [#74 NAS Docker 故障](https://github.com/hanshuaikang/AI-Media2Doc/issues/74) ｜ [Issue 列表镜像](https://patch-diff.githubusercontent.com/hanshuaikang/AI-Media2Doc/issues)

## 七、竞品对比

| 维度 | AI-Media2Doc | NoteGPT / 飞书妙记 | Bili2text / AI Video Transcriber | NarratoAI（已入库） |
|---|---|---|---|---|
| 产出 | 六文体图文 + 字幕 + 智能截图 | 摘要/笔记、SaaS 协作 | 纯逐字稿/本地转写 | 影视解说 + 自动剪辑 |
| 数据与部署 | 自部署、音轨必经字节 ASR | 云端 SaaS、需登录 | 本地/自架，可全离线 | 自部署 |
| 成本 | 代码免费，ASR 按时长 + LLM 按 token | 订阅制 | 本地模型零 API 费 | 视模型配置 |
| 低价插图 | `#image[秒]` 字幕对齐，不用视觉模型 | 多数无 | 无 | 剪辑帧 |
| 维护 | 代码停更约 10 个月、上游接口漂移 | 商业持续维护 | 视项目 | 活跃 |

## 八、核心研判

- **定位准确，措辞必须校准**：它是目前"音视频 → 多风格图文"需求里实现最完整的开源选项之一，MIT 可自由改，浏览器无遥测，智能截图机制确实聪明；但必须把它理解为**"自持云账号的编排壳"**而非"全本地隐私工具"。判断一句话：**中间商消失了，云端还在。**
- **采用前提（缺一不可）**：素材为自己所有或已获授权；能接受音频进字节语音服务与逐字稿进自配 LLM；愿意按 Issue #119/#114 对照最新云控制台配置，并在公网部署时设 `WEB_ACCESS_PASSWORD`、收窄 CORS、关闭 `/docs`。
- **风险排序**：① 上游 ASR v3 迁移未合入 + 代码停更（最高）；② "隐私/免费"话术与真实数据流落差；③ `/api/v1/secrets` 明文回显配置与全开 CORS；④ 二创版权与平台搬运规则。
- **适合借鉴的不是代码规模，而是两处设计**：`#image[秒数]` 的确定性插图协议，以及预签名 URL 让后端零媒体中转。

## 九、关键文件路径速查

| 路径 | 作用 |
|---|---|
| `backend/app.py` | FastAPI 装配、CORS `*`、Header 密码依赖、4 组 `/api/v1` 路由、`/health` |
| `backend/routers/audio.py` | 硬编码 `openspeech.bytedance.com` v1 ASR 提交/轮询、100 req/s 限流、MAC 派生 uid |
| `backend/routers/llm.py` | OpenAI 兼容客户端、对话与 Markdown 生成（非流式） |
| `backend/routers/files.py` | 仅签发上传 URL |
| `backend/routers/secrets.py` + `backend/utils/env.py` | 环境变量回显与 `mask_middle` 脱敏（前后各留约 1/3） |
| `backend/utils/s3.py` | boto3 s3v4 virtual-hosted-style，1 小时预签名上传/下载 URL |
| `backend/env.py` | 全部云凭证与开关定义（LLM / TOS / AUC / WEB_ACCESS_PASSWORD） |
| `docker-compose.yaml` / `backend/README.md` | 一键部署与后端配置说明（注意与 Issue #114 对照） |
