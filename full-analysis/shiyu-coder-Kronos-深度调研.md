# 🔬 shiyu-coder/Kronos — 全方位深度调研

> 调研日期：2026-12-20（全文重写自 2026-07-23 旧稿）｜Stars：50,275（旧稿记 32,536，+55%）｜Forks：8,257｜Open Issues：319｜协议：MIT｜默认分支：master｜最近推送：2026-04-13｜创建：2025-07-01｜论文：arXiv:2508.02739（AAAI 2026）
>
> 数据来源：`gh api` 实读 `model/kronos.py`（662 行）、`model/module.py`（570 行）、README（337 行）；一手 Issue #375/#446/#447/#415/#422/#299/#423/#427；外部口碑取自申万宏源金工因子观察第 16 期、Klang 量化论坛、GitCode 深度争议文、腾讯新闻/新浪财经转载。**未执行仓库任何代码、未运行任何回测。**

## 📌 一句话定位

把金融 K 线序列当"语言"来预训练的开源基础模型（论文口径：首个金融 K 线 foundation model）——但真正需要看清的不是"K 线即语言"这个漂亮叙事，而是**它作为一个自回归生成模型，在实盘/截面选股上被多方独立实测证伪了"直接可用"的假设**：单标的择时命中率约 50.9%（抛硬币水平），且仓库自身存在系统性归一化泄露嫌疑。

## ⭐ 项目亮点（差异化）

1. **不是通用时序模型套金融数据，而是为 K 线设计了专用 tokenizer**：`KronosTokenizer` 用 BSQ（Binary Spherical Quantization，二值球面量化）把 6 维 OHLCV+额压成 s1/s2 双子 token，学"形态语义"而非绝对价格——这是它相对 TimesFM/Chronos 的核心差异（申万金工、Klang 论坛均确认）。
2. **s1/s2 双子 token + 依赖感知条件解码，不是简单单层自回归**：源码 `Kronos.forward()` 先用 transformer 预测 s1（粗粒度），再由 `dep_layer`（Dependency Aware Layer）以采样出的 s1 embedding 为条件解码 s2（细粒度）——一个"先定形态骨架、再补细节"的两级方案，README 只说"两阶段框架"却没暴露这个条件依赖结构。
3. **时间 stamp 显式嵌入 + 多变体推理采样**：`time_emb(stamp)` 把时间戳加进 token embedding；`auto_regressive_inference` 用 `torch.clip(x,-5,5)` 归一化、`half=True` 半精度量化、`torch.roll` 滑动窗口、`T/top_p/top_k` 采样 +多样本取均值——工程细节远比 README 的"三行 predict"丰富。
4. **模型族覆盖 4.1M→499.2M，mini 可在笔记本跑**：权重（HuggingFace NeoQuasar）+ 微调脚本 + Qlib 回测 + Gradio Demo 全开源，MIT 协议，是金融 foundation model 方向少有的"可复现基线"。
5. **争议本身构成价值**：从 Github Issue 到券商研报到量化论坛，形成了"论文指标好看 vs 实盘证据不足"的完整对照数据集——用它做教学/研究对象，比把它当交易工具更有价值。

## 🏗️ 项目架构全景

### 目录结构 + 设计哲学

```
Kronos/
├── model/
│   ├── kronos.py          # 🔑 核心：KronosTokenizer / Kronos / KronosPredictor + 自回归推理
│   └── module.py          # BSQuantizer、多头注意力（含 RoPE）、Transformer 层
├── examples/
│   ├── prediction_example.py / prediction_new.py   # 单条/新版预测
│   ├── prediction_batch_example.py                # 批量
│   ├── prediction_cn_markets_day.py / akshare_2024-2025.py  # A 股日线（新增）
│   └── run_backtest_kronos.py                      # 回测 demo（⚠️ 见 Issue #446 缺陷）
├── finetune/              # qlib 数据预处理 → train_tokenizer.py / train_predictor.py → qlib_test.py
├── finetune_csv/          # A 股 5min K 线 CSV 直训（config_ali09988_candle-5min.yaml 等）
├── webui/app.py           # Gradio Web UI
└── tests/test_kronos_regression.py
```

设计哲学：**两阶段解耦**——Tokenizer 负责把连续价格离散化（重建损失），Transformer 负责在离散 token 上学条件概率（下一 token 预测）。好处是价格尺度不再直接进入模型，坏处是"预测形态"与"预测可交易收益"之间隔着一道尚未被证实的鸿沟。

### 技术栈 & 依赖

PyTorch + HuggingFace `PyTorchModelHubMixin`（权重加载）+ NumPy/pandas（数据）+ qlib（微调回测）+ Gradio（Demo）。**关键版本坑**：`requirements.txt` 锁的 `huggingface_hub 0.33.1` 不会自动 `model.eval()`，导致推理时 dropout 开着（Issue #415）——见源码章节。

### 模型族（README 口径）

| 模型 | Tokenizer | 上下文 | 参数量 | 开源 |
|------|-----------|--------|--------|------|
| Kronos-mini | Kronos-Tokenizer-2k | 2048 | 4.1M | ✅ |
| Kronos-small | Kronos-Tokenizer-base | 512 | 24.7M | ✅ |
| Kronos-base | Kronos-Tokenizer-base | 512 | 102.3M | ✅ |
| Kronos-large | Kronos-Tokenizer-base | 512 | 499.2M | ❌ 未公开（Issue #270/#416/#426 大量求而不得） |

## 💡 应用场景与启发（重点章节）

### 典型使用场景（按证据强度排序）

- **① 研究基线 / 对照实验（最稳妥）**：作为"专用 tokenizer + 自回归"范式的可复现实现，适合做消融、跨市场迁移、与 TimesNet/Chronos 对比。申万金工的因子研究正是把它当"信号源"而非"交易系统"。
- **② 因子表征抽取**：把 512 维中间向量抽出做 Ridge 回归得到选股因子——申万实测这类因子 IC 8%+，比直接用预测值更稳健（向量回归因子 ICIR 更高、回撤更小）。**这是被第三方验证过的最有价值用法**。
- **③ 高保真合成 K 线补数据**：论文 TSTR 指标显示合成 K 线能以假乱真，可用于回测数据增强（Klang 论坛推荐）。
- **④ 教学**：BSQ 量化 + 条件解码 + stamp 嵌入是一个完整的"非文本序列建模"案例。

### 可借鉴的解决方案模式

- **模式 A｜把"数值预测"转成"离散形态分类"**：当你的回归目标噪声极大（金融、传感器），可以先量化成离散 token 再分类生成。Kronos 证明这比直接回归更鲁棒，但**申万/Klang 的证据也提醒：形态准 ≠ 收益可用**，落地时必须区分"建模目标"与"业务目标"。
- **模式 B｜粗-细两级 token + 条件依赖层**：`dep_layer` 让 s2 的解码显式依赖 s1 的采样结果，这个"骨架→细节"的解耦可迁移到任何分层生成问题（如先定布局再填内容）。
- **模式 C｜归一化泄露的反面教材**：Issue #422 用受控实验证明——当归一化统计量包含了被预测的未来 bar，模型会把统计量当"未来信息"读，产生系统性均值回归假象。**做时序模型时，归一化窗口必须严格早于每个被预测位置**，这是 Kronos 给整个领域的最有价值警示。

### 同类需求的可参考思路

若要做"某类非自然语言序列的基础模型"：先问三件事——(1) tokenizer 学的是不是业务真正关心的量？(2) 归一化/损失窗口有没有泄露未来？(3) 有没有一个"申万式"的严格截面+成本后检验？Kronos 在 (1)(2) 上有争议、在 (3) 上被证伪，这三问就是它的完整教训。

## 🧠 核心源码解读（克制代码量）

### 1. 双子 token 的条件解码（`model/kronos.py:239-279`）

```python
x = self.embedding([s1_ids, s2_ids])
if stamp is not None:
    x = x + self.time_emb(stamp)          # 时间 stamp 显式嵌入
for layer in self.transformer:
    x = layer(x, key_padding_mask=padding_mask)
s1_logits = self.head(x)                   # 先预测粗粒度 s1
if use_teacher_forcing:
    sibling_embed = self.embedding.emb_s1(s1_targets)
else:
    s1_probs = F.softmax(s1_logits.detach(), -1)
    sample_s1_ids = torch.multinomial(s1_probs.view(-1, self.s1_vocab_size), 1)
    sibling_embed = self.embedding.emb_s1(sample_s1_ids)   # 采样 s1 作为 s2 的条件
x2 = self.dep_layer(x, sibling_embed, key_padding_mask=padding_mask)
s2_logits = self.head.cond_forward(x2)     # 依赖感知层解码细粒度 s2
```

**为什么重要**：README 只说"两阶段框架"，实际是**前向传播内部就完成了 s1→s2 的条件依赖**（`dep_layer`），而非pipeline 两段独立模型。推理时 `decode_s1`/`decode_s2` 拆分复用同一结构。

### 2. 自回归推理的滑动窗口与采样（`model/kronos.py:389-470`）

```python
x = torch.clip(x, -clip, clip)             # clip=5，防极端值
x_token = tokenizer.encode(x, half=True)   # half 量化
...
s1_logits, context = model.decode_s1(input_tokens[0], input_tokens[1], current_stamp)
sample_pre = sample_from_logits(s1_logits[:, -1, :], temperature=T, top_k=top_k, top_p=top_p)
s2_logits = model.decode_s2(context, sample_pre)
sample_post = sample_from_logits(s2_logits[:, -1, :], temperature=T, top_k=top_k, top_p=top_p)
...
pre_buffer.copy_(torch.roll(pre_buffer, shifts=-1, dims=1))  # 超窗口滚动
preds = np.mean(preds, axis=1)              # sample_count 条路径取均值
```

**解读**：`sample_count=5` 默认多路径采样取均值（README predict 示例用的是 `sample_count=1` 且 `T=1.0/top_p=0.9`，与推理函数默认 `top_p=0.99` 不同）——**用户实际拿到的预测对采样参数高度敏感**，这是 Issue #422"预测被拉回均值"现象的机制背景之一。

### 3. 归一化泄露的代码证据（一手 Issue #422/#447）

`predict()` 在截断前对**整段输入**标准化：
```python
x_mean, x_std = np.mean(x, axis=0), np.std(x, axis=0)
x = (x - x_mean) / (x_std + 1e-5)
```
而 Issue #447 指出 tokenizer 也在窗口化前编码全序列——两者叠加导致"改 lookback 长度就改变预测"。Issue #422 更用合成随机游走证明：理论应涨 +2.1%，Kronos-small 却预测 20 根内跌 -10.4%（30 条中 29 条看跌），且只改归一化统计的行就能让预测移动约 10 倍于均值变化——**强烈指向模型把归一化统计量当未来信息**。

### 隐藏功能 & 未文档化特性

- `indices_to_bits(x, half=True)` 用 `codebook_dim // 2` 而非 `s1_bits/s2_bits`（Issue #439 报 bug）——半量化路径的正确性存疑。
- 训练/推理模式取决于 `huggingface_hub` 版本（Issue #415）：< 2.0 时 `from_pretrained` 不 `eval()`，dropout 开着、s2 头因因果 mask 退化到只看最老 token——**同一份代码在不同依赖版本下给出不同预测**。

## 📐 架构决策与设计哲学

- **"预测 K 线形态，不预测价格"是有意设计**：README Disclaimer 明确说原始信号要经组合优化+风险中性化才是纯 alpha，作者不宣称可直接交易。这一点社区普遍认可（GitCode 争议文也承认"作者自己很诚实"）。
- **不公开预训练代码 + large 权重**：闭源了最值钱的部分（Issue #270/#416/#426 反复求 large 访问），可复现性打折——申万只能用 24.7M 的 small 版做验证。
- **回测 demo 是"简化示例"而非生产系统**：README 自承无手续费/滑点/风险模型；但 Issue #446 发现更严重的问题——`run_backtest_kronos.py` 的 actual 与 predicted 序列按构造不重叠，权益曲线根本不是实际收益。

## 🌐 全网口碑画像（每条均有真实链接）

### 权威第三方实测（最高价值）

1. [申万宏源金工因子观察第 16 期（2026-12-04，新浪财经转载）](https://stock.finance.sina.com.cn/stock/go.php/vReport_Show/kind/11/rptid/849717885944/index.phtml)：用 small 版测 A 股——单标的上涨预测命中率 **50.93%**、综合涨跌准确率 **52.73%**（近乎抛硬币）；转成截面选股因子 IC 8%+，但"对指增组合的增量极其有限"，与 ViT 因子信息源相近、二者选其一即可。这是目前最严谨的独立第三方结论。
2. [Klang 量化论坛 — 再谈 Kronos，暴涨 93%！（2026-12）](https://forum.klang.org.cn/topic/374/)：直指论文 +93% RankIC 是"留出数据上的预测相关性，不是投资回报"，并戳破网传"A 股 90% 正超额、信息比率 1.52"等无来源数字；结论"当信号生成引擎用，别当交易圣杯"。
3. [GitCode — 模型火了，争议也来了：Kronos 的预测能力到底被高估没有](https://blog.gitcode.com/0fc2c6655a6e37b0c3b447f3015195e2.html)：拆解"新玩具论"三论据与漏洞，逐行指出 `run_backtest_kronos.py` 全仓交易、无手续费滑点、无风险利率硬编码 3%——但承认作者 README 已诚实标注这是 demo。

### 一手社区信号（GitHub Issues）

4. [Issue #375（open）](https://github.com/shiyu-coder/Kronos/issues/375)：182 只美股、85 个再平衡日、严格在 2024-06 预训练截止后测试——截面 IC +0.022、Newey-West t=1.39（95%CI −0.009~+0.053），**不显著且扣成本后失败**；特别之处：纳入 64 只暴跌/退指数股以抑制幸存者偏差。
5. [Issue #422（open）](https://github.com/shiyu-coder/Kronos/issues/422)：归一化泄露的完整受控实验——随机游走理论 +2.1% 却预测 -10.4%， forecast 输给 flat baseline（MAPE 7.8% vs 3.1%），并给出可复现脚本 `repro_reversion.py`。**这是全仓最重磅的一条**。
6. [Issue #299（open，28 评论）](https://github.com/shiyu-coder/Kronos/issues/299)：中文用户花一个多月多维度调参后 AI 总结"算法不适合预测，适合回顾，用这个预测不如抛硬币"，引发大量共鸣。
7. [Issue #415（open）](https://github.com/shiyu-coder/Kronos/issues/415)：`huggingface_hub < 2.0` 时模型处于 training 模式，dropout 开启且 s2 头退化——同一代码不同依赖给不同结果。
8. [Issue #446 / #447 / #439 / #423 / #427](https://github.com/shiyu-coder/Kronos/issues/446)：一组正确性缺陷——回测用预测价算 P&L、lookback 改变预测、`indices_to_bits` 半量化位宽错误、RoPE 位置塌缩、padding mask 被当 attn_mask 透传。

### 官方与正面信号

9. [README News + 论文](https://github.com/shiyu-coder/Kronos)：AAAI 2026 接收、120 亿条 K 线/45 交易所/7 粒度、合成判别分数 0.288~0.305——**论文口径的能力确实优于 TimesNet/GARCH 等基线**，但"比基线强"与"能交易"是两回事。
10. [腾讯新闻转载申万报告](https://news.qq.com/rain/a/20261210A0E43N00)：券商级传播，说明该模型已进入主流量化研究视野。

### 口碑综合判断

**共识**：作为研究基线和因子表征有价值，作为单标的择时工具被证伪。**争议焦点**：论文 IC 与实际收益的换算、large 不开源、回测 demo 的严谨性。**踩坑高发区**：归一化窗口、依赖版本、采样参数、回测脚本。

## ⚔️ 竞品对比 + 核心研判

| 维度 | Kronos | Chronos (Amazon) | TimesFM (Google) | FinGPT / BloombergGPT |
|------|--------|------------------|------------------|----------------------|
| 数据范式 | K 线专用 BSQ 离散 token | 通用时序数值量化 | 通用 Patch 切分 | 文本/新闻 NLP |
| 金融零样本 | 强（论文口径） | 一般 | 弱 | 非价格序列 |
| 协议/会议 | MIT / AAAI 2026 | Apache-2.0 / ICML 2024 | Apache-2.0 / ICML 2024 | 闭源或不同 |
| 实盘证据 | ⚠️ 多方独立实测不足 | 更少 | 更少 | 不直接可比 |
| 开源 | 权重+微调（large 除外） | 开源 | 开源 | BloombergGPT 闭源 |

**核心研判**

- ✅ **不可替代的价值**：目前唯一"K 线专用 tokenizer + 完整开源基线 + 被券商独立检验"的组合；作为研究对象和因子表征源有真实价值。
- ⚠️ **真实风险**：① 归一化泄露嫌疑（#422 有可复现证据）动摇"预测可信度"根基；② 一批正确性 bug（#415/#439/#423/#427）说明工程成熟度不足；③ large 不开源；④ 最近推送 2026-04，319 open issues 中大量 bug 未修——**维护活跃度是隐忧**。
- 🔮 **趋势判断**：热度上升期、信任重建期。模型范式被认可（AAAI 2026 + 券商研报），但"能不能用"的质疑未消散；后续取决于作者是否修复泄露、公开预训练细节。**选型逻辑：拿它做 baseline/因子，别拿它做下单信号。**

## 📂 关键文件路径速查

| 路径 | 作用 |
|------|------|
| `model/kronos.py` | 核心：`KronosTokenizer`（BSQ s1/s2）、`Kronos`（条件解码）、`auto_regressive_inference`（滑动窗口+采样） |
| `model/module.py` | `BSQuantizer`、多头注意力（含 RoPE）、Transformer 层 |
| `examples/prediction_example.py` / `prediction_new.py` | 单条预测（旧/新版入口） |
| `examples/run_backtest_kronos.py` | ⚠️ 回测 demo（Issue #446 指出 P&L 计算缺陷） |
| `finetune/train_tokenizer.py` / `train_predictor.py` | 两阶段微调 |
| `finetune_csv/finetune_base_model.py` | A 股 5min CSV 直训（Issue #422 指其归一化仍泄露） |
| `webui/app.py` | Gradio Web UI |
| `tests/test_kronos_regression.py` | 回归测试 |

## ⭐ 三条关键发现

1. **架构真相：不是"两阶段 pipeline"而是"前向传播内的 s1→s2 条件解码"**——`dep_layer` 让 s2 显式依赖采样出的 s1，配合 stamp 嵌入、half 量化、torch.roll 滑动窗口、多路径取均值，README 的"三行 predict"掩盖了完整复杂度。
2. **归一化泄露被可复现实验实锤（Issue #422）**：随机游走理论 +2.1% 却预测 -10.4%，改归一化统计行就能让预测移动 10×——这不只是 Kronos 的 bug，而是所有时序模型都应吸取的教训。
3. **"论文强 vs 实盘弱"已被券商和社区双重定量证伪**：申万 A 股命中率 50.93%、Issue #375 截面 IC t=1.39 扣成本失败、Issue #299"不如抛硬币"——把它当信号生成引擎/因子表征，而非交易圣杯。
