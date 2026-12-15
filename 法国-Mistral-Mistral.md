# Mistral AI

## 公司简介

| 项目 | 内容 |
|------|------|
| 国家 | 法国 |
| 总部 | 巴黎 |
| 成立时间 | 2023年4月 |
| 创始人 | Arthur Mensch、Guillaume Lample、Timothée Lacroix（前Meta/Google DeepMind成员） |
| 定位 | 欧洲领先的开源AI公司 |

> **功能属性图例**：📝 纯文本 | 🌐 多模态 | 👁️ 视觉理解 | 💻 代码 | 🎤 语音 | 🧠 推理 | 🖥️ 计算机操作

## 模型总览

| 版本 | 发布时间 | 功能属性 | 参数规模 | 上下文长度 | 主要特点 |
|------|------|------|------|------|------|
| Clipstral（Mistral Multimodal Embed）🆕 | 2026年11月30日 | 👁️📝 多模态嵌入（图像/视频/多语言文本） | 1.24B（视觉 ViT 409M + 视频时空编码器 50M + 文本编码器 783M） | 未公开 | 开源权重（Apache 2.0），把图像、视频与多语言文本嵌入同一空间；原生分辨率/宽高比与任意长度文本，零样本图文与视频检索、分类在 ≤4B 开源模型中领先 |
| Codestral 2508 | 2025年8月1日 | 💻 代码 | 未公开 | 256K | 代码补全，$0.30/$0.90 MTok |
| Codestral Embed | 2025年5月28日 | 💻 代码嵌入 | 未公开 | 未公开 | 代码表示提取 |
| Codestral（22B） | 2024年5月29日（HF权重上传日） | 💻📝 代码+文本 | 22B | 32K | 编程专用模型 |
| Crashtral（Mistral Crash Dynamics）🆕 | 2026年12月3日 | 🔮 物理 foundation model（车辆碰撞动力学） | 未公开 | — | Forged 家族首个物理基础模型（早期预览），秒级预测正面碰撞下整车结构形变轨迹，跨车型泛化碰撞物理，毫米级精度；权重计划 2027年1月 开放发布（HuggingFace） |
| Devstral | 2025年5月12日（HF权重上传日） | 💻 代码 | 未公开 | 未公开 | 编程Agent专用 |
| Devstral 2 | 2025年12月9日 | 💻 代码 | 未公开 | 未公开 | 软件工程任务 |
| Le Chonk 🆕 | 2026年10月29日 | 💻🧠 代码+安全（Agentic Coding / Cybersecurity） | 未公开 | 未公开 | 开放权重模型，面向智能体编程与网络安全防御场景，官方称将开放模型前沿推进到 agentic coding 与 cybersecurity；配套产品为 Le Chonk Studio |
| Leanstral | 2026年3月16日 | 📝 实验模型 | 未公开 | 未公开 | Labs实验模型，⏰ 2026年6月30日退役，替代 Leanstral 1.5 |
| Leanstral 1.5 | 2026年7月2日 | 📝 实验模型 | 未公开 | 未公开 | Labs实验模型（定理证明），⏰ 2026年9月30日退役 |
| Magistral Medium 1.0 | 2025年6月4日（HF权重上传日） | 🧠 推理 | 未公开 | 未公开 | 推理模型 |
| Magistral Medium 1.1 | 2025年7月18日（HF权重上传日） | 🧠 推理 | 未公开 | 未公开 | 推理模型升级 |
| Magistral Medium 1.2 | 2025年9月12日（HF权重上传日） | 🧠 推理 | 未公开 | 未公开 | 推理模型最新版 |
| Magistral Small 1.0 | 2025年6月4日（HF权重上传日） | 🧠 推理 | 未公开 | 未公开 | 轻量推理模型 |
| Magistral Small 1.1 | 2025年7月18日（HF权重上传日） | 🧠 推理 | 未公开 | 未公开 | 轻量推理升级 |
| Magistral Small 1.2 | 2025年9月12日（HF权重上传日） | 🧠 推理 | 未公开 | 未公开 | 轻量推理最新版 |
| Ministral 3 14B | 2025年12月2日 | 📝🌐 纯文本+多模态 | 14B | 262K | 文本和视觉 |
| Ministral 3 3B | 2025年12月2日 | 📝🌐 纯文本+多模态 | 3B | 131K | 文本和视觉 |
| Ministral 3 8B | 2025年12月2日 | 📝🌐 纯文本+多模态 | 8B | 262K | 文本和视觉 |
| Mistral 7B（v0.1） | 2023年9月27日（HF权重上传日） | 📝 纯文本 | 7B | 8K | 首个开源模型，超越Llama 2 13B |
| Mistral Embed | 2023年12月11日 | 📝 嵌入模型 | 未公开 | 未公开 | 语义嵌入 |
| Mistral Large 2.1 | 2024年11月14日（HF权重上传日） | 📝 纯文本 | 未公开 | 未公开 | Large 2升级版 |
| Mistral Large 2（123B） | 2024年7月24日（HF权重上传日） | 📝 纯文本 | 123B | 128K | 旗舰模型，开放权重 |
| Mistral Large 3 | 2025年12月1日 | 🌐 多模态 | 未公开 | 未公开 | 开放权重通用多模态 |
| Mistral Large 4 🆕 | 2026年10月6日 | 🌐🧠💻 多模态+推理+代码 | 未公开（开放权重） | 1M | 前沿开放权重通用多模态，1M上下文/256K输出，支持工具调用与结构化输出，$0.68/$2.09 MTok |
| Mistral Medium | 2023年12月11日 | 📝 纯文本 | 未公开 | 32K | API专用中等模型 |
| Mistral Medium 3 | 2025年5月7日 | 🌐🧠💻 多模态+推理+代码 | 未公开 | 131K | 中等规模升级版 |
| Mistral Medium 3.1 | 2025年8月13日 | 🌐🧠💻 多模态+推理+代码 | 未公开 | 131K | Medium 3升级版 |
| Mistral Medium 3.5 | 2026年4月30日 | 🌐🧠💻🖥️ 多模态+推理+代码+计算机操作 | 未公开（厂商未公开） | 262K | 前沿多模态代理模型，$1.50/$7.50 MTok |
| Mistral Moderation 2 | 2026年3月12日 | 📝 安全审核 | 未公开 | 128K | 内容审核/越狱检测 |
| Mistral Nemo 12B | 2024年7月17日（HF权重上传日） | 📝 纯文本 | 12B | 未公开 | 与NVIDIA合作 |
| Mistral Saba | 2025年2月 | 🌐 多模态 | 未公开 | 32K | 多语言支持，$0.20/$0.60 MTok，⏰ 2025年9月30日退役，替代 Mistral Small 4 |
| Mistral Small 2603 | 2026年3月16日 | 📝 纯文本 | 未公开 | 262K | Small系列最新版，$0.15/$0.60 MTok |
| Mistral Small 3.1 | 2025年3月17日 | 📝 纯文本 | 未公开 | 128K | Small 3升级版 |
| Mistral Small 3.2 | 2025年6月20日 | 📝 纯文本 | 未公开 | 128K | Small 3.1升级版 |
| Mistral Small 3（24B） | 2025年1月30日 | 📝 纯文本 | 24B | 128K | 轻量高效模型 |
| Mistral Small 4 | 2026年3月16日 | 📝🧠💻 纯文本+推理+代码 | 未公开 | 未公开 | 混合指令/推理/代码 |
| Mistral Small（24B） | 2023年12月11日 | 📝 纯文本 | 24B | 32K | API专用轻量模型 |
| Mixtral 8x22B | 2024年4月16日（HF权重上传日） | 📝 纯文本 | 176B MoE/39B激活 | 64K | 更大MoE模型 |
| Mixtral 8x7B | 2023年12月10日（HF权重上传日） | 📝 纯文本 | 47B MoE/13B激活 | 32K | 稀疏MoE架构 |
| OCR | 2025年3月6日 | 👁️ 文档理解 | — | — | 文档OCR |
| OCR 2 | 2025年5月22日 | 👁️ 文档理解 | — | — | OCR升级版 |
| OCR 3 | 2025年12月18日 | 👁️ 文档理解 | — | — | 最新文档AI/OCR |
| OCR 4 | 2026年6月23日 | 👁️ 文档理解 | — | — | 段落级边界框+结构化标签，⏰ 2026年9月30日退役，替代 OCR 4.1 |
| OCR 4.1 🆕 | 2026年7月16日 | 👁️ 文档理解 | — | — | 段落级边界框+结构块标签+块级置信度分数 |
| Pixtral 12B | 2024年9月11日（HF权重上传日） | 👁️📝 视觉+文本 | 12B | 128K | 多模态视觉模型 |
| Pixtral Large（124B） | 2024年11月14日（HF权重上传日） | 👁️📝 视觉+文本 | 124B | 128K | 大规模多模态 |
| Shieldstral 1.0 🆕 | 2026年8月4日 | 👁️📝 多模态安全审核 | 3B | 未公开 | 文本+图像安全分类，Apache 2.0 开放权重，支持12种语言，单卡16GB可运行 |
| Timestral 1.0 🆕 | 2026年10月15日 | 📝 时序预测（TSFM） | 5M/28M/123M/209M | 32,768时间步 | 首个时间序列基础模型家族，零样本概率预测，209M旗舰登顶GIFT-Eval/TIME/fev-bench，Modified MIT |
| Voxtral Mini | 2025年7月1日（HF权重上传日） | 🎤 语音 | 未公开 | 未公开 | 轻量语音模型，⏰ 2026年5月31日退役，替代 Voxtral Mini Transcribe 2 |
| Voxtral Mini Transcribe | 2025年7月1日（HF权重上传日） | 🎤 语音识别 | 未公开 | 未公开 | 音频转录 |
| Voxtral Mini Transcribe 2 | 2026年2月4日 | 🎤 语音识别 | 未公开 | 未公开 | 音频转录升级版 |
| Voxtral Mini Transcribe 3 🆕 | 2026年10月20日 | 🎤 语音识别 | 4B | 未公开 | 批量转录，50+语言（含24种欧盟官方语言），$0.0035/分钟 |
| Voxtral Small Transcribe 3 🆕 | 2026年10月20日 | 🎤 语音识别 | 未公开 | 未公开 | 旗舰转录+说话人分离（diarization），FLEURS 45 4.0-4.1% WER，$0.0040/分钟 |
| Voxtral Mini Transcribe Realtime | 2026年2月4日 | 🎤 语音识别 | 未公开 | 未公开 | 实时转录 |
| Voxtral Mini Transcribe Realtime 3 🆕 | 2026年10月20日 | 🎤 实时语音识别 | 未公开 | 未公开 | 流式实时转录，延迟<500ms，40+语言，$0.008/分钟 |
| Voxtral Mini TTS 3 🆕 | 2026年10月20日 | 🎤 语音合成 | 未公开 | 未公开 | 文本转语音（批量+实时），35+语言50+方言，情感/语速/重音控制，约30分钟音频即可专业声音克隆（Pro Voice），$13/百万字符 |
| Voxtral Small 24B | 2025年7月1日（HF权重上传日） | 🎤🌐 语音+多模态 | 24B | 32K | 音频输入指令模型，$0.10/$0.30 MTok |
| Voxtral TTS | 2026年3月23日 | 🎤 语音合成 | 未公开 | 未公开 | 零样本语音克隆+多语言 |

## 模型详细介绍

### Mistral 7B

Mistral AI的首个模型，仅7B参数但在多项基准上超越了13B的Llama 2。采用分组查询注意力（GQA）和滑动窗口注意力（SWA），效率极高。奠定了Mistral在开源AI领域的地位。

### Mixtral 8x7B/8x22B

稀疏混合专家（SMoE）架构的先驱。8x7B有8个专家，每次推理仅激活2个（13B激活参数），性能接近70B稠密模型。8x22B进一步扩大规模，39B激活参数。

### Mistral Large系列

- **Large 2**（123B，2024年7月）：旗舰模型，支持128K上下文，精通数十种语言
- **Large 2.1**（2024年11月）：升级版
- **Large 3**（2025年12月1日）：开放权重通用多模态模型
- **Large 4**（v26.10，2026年10月6日）：新一代前沿开放权重通用多模态模型，面向推理、编码和代理工作负载。支持文本+图像输入、文本输出，1M上下文窗口、最长256K输出token，支持工具调用（tool calling）与结构化输出。定价 $0.68/$2.09 MTok（OpenRouter 上架价，含限时5折优惠，原价 $1.36/$4.18；Cache Read $0.07/MTok），参数规模未公开

### Mistral Medium系列

- **Medium 3**（2025年5月7日）：中等规模多模态模型
- **Medium 3.1**（2025年8月13日）：升级版
- **Medium 3.5**（2026年4月30日）：最新旗舰，多模态+代理能力

### Mistral Small系列

- **Small 3**（24B，2025年1月30日）：轻量高效模型
- **Small 3.1/3.2**：迭代升级
- **Small 4**（2026年3月16日）：混合指令/推理/代码模型

### Ministral 3系列

轻量级模型家族，3B/8B/14B三个规模，支持文本和视觉。适合端侧部署和高并发场景。

### Magistral系列（推理模型）

Mistral的推理模型家族：
- **Magistral Medium 1.0/1.1/1.2**：中等规模推理模型
- **Magistral Small 1.0/1.1/1.2**：轻量推理模型

### Pixtral系列

Mistral的多模态视觉模型：
- **Pixtral 12B**（2024年9月）：首个支持图像理解的Mistral模型
- **Pixtral Large**（124B，2024年11月）：大规模多模态

### Codestral系列

编程专用模型：
- **Codestral**（22B，2024年5月）：首个编程专用模型
- **Codestral**（2025年8月1日）：代码补全模型
- **Codestral Embed**（2025年5月28日）：代码表示提取
- **Devstral/Devstral 2**：软件工程任务专用

### Voxtral系列（语音模型）

Mistral在语音领域的新布局：
- **Voxtral Small**（2025年7月，待确认）：音频输入指令模型
- **Voxtral Mini Transcribe**系列：音频转录（含实时版本）
- **Voxtral TTS**（2026年3月23日）：零样本语音克隆+多语言TTS

### Voxtral 3系列（2026年10月20日）

语音模型家族的全面升级，覆盖识别与合成全链路，配合基于 LiveKit 的语音 Agent SDK（听感、推理、工具调用与语音合一的流式管线）：
- **Voxtral Small Transcribe 3**：旗舰转录+说话人分离（diarization），FLEURS 45 语言 4.1%（强制）/4.0%（推断）WER，cpWER 18.4%，超越 Whisper、Scribe v2 与 Gemini 3.5 Transcribe；$0.0040/分钟
- **Voxtral Mini Transcribe 3**（4B）：批量转录，50+ 语言（含 24 种欧盟官方语言），支持上下文偏置（Earnings 22 关键词召回 94.6%）与原生结束检测；$0.0035/分钟
- **Voxtral Mini Transcribe Realtime 3**：流式实时转录，延迟低于 500ms，40+ 语言，可配置延迟与轮次检测；$0.008/分钟
- **Voxtral Mini TTS 3**：文本转语音（批量+实时），35+ 语言、50+ 方言，支持情感、语速与重音控制；Pro Voice 约需 30 分钟音频即可专业声音克隆；$13/百万字符
- 语音 Agent API：Mistral Small 4 推理 $0.04/分钟，更大模型 $0.08/分钟
- 提供 API（欧洲/美国/全球端点）与本地/私有云部署；未开放权重

### Timestral 1.0（2026年10月15日）

Mistral首个时间序列基础模型（TSFM）家族，四个规模：5M/28M/123M/209M参数：
- 概率式多变量预测，32,768时间步上下文，21分位数输出，零样本预测未见数据
- 支持 past-only、known-future 与分类协变量输入；核心技术包括 Decoupled Horizon Forecasting（DHF）、协变量感知注意力（防目标-未来泄漏）、多数合成数据预训练与两阶段训练
- 209M 旗舰以三分之二的参数量登顶 GIFT-Eval、TIME、fev-bench（此前SOTA），单检查点无集成
- CPU 即可推理：5M 约 10ms，209M 约 140ms（提前一天预测）
- Modified MIT 许可，GitHub/HuggingFace 开放，Mistral Forge 零样本开箱推理，支持本地/VPC/气隙部署

### Clipstral / Mistral Multimodal Embed（2026年11月30日）🆕

Mistral Multimodal Embed（昵称 **Clipstral**）：1.24B 参数（409M 视觉 Transformer + 50M 视频时空编码器 + 783M 文本编码器）的开放权重多模态嵌入模型，把图像、视频与多语言文本嵌入同一向量空间（来源：`mistral.ai/news/mistral-multimodal-embed`，2026年11月30日）：
- 以原生分辨率与宽高比处理图像和视频，支持任意长度多语言文本；在 ≤4B 开源多模态模型中图像与视频检索、分类最强
- 统一协议下与 14 个开源编码器对比（37 项基准：图像检索/图像分类/视频检索/视频分类）；更大模型中仅 Qwen3-VL-Embedding（8B）与 PE-Core-G（图像分类）超过它
- 权重与推理代码以 Apache 2.0 发布在 HuggingFace，附技术报告；面向搜索、分类、去重与数据集策展
- 与 Timestral（时序）、Crashtral（碰撞物理）同属 Mistral 面向企业专业领域的模型家族

### Le Chonk（2026年10月29日）🆕

开放权重模型，面向 **agentic coding 与网络安全防御**（"Built for Coders, Trusted by Defenders"，来源：`mistral.ai/news` 列表页，2026年10月29日）：官方称该模型将开放模型的前沿推进到智能体编程与网络安全场景；配套产品 **Le Chonk Studio** 见另一篇博文《Le Chonk brings the brains. Studio puts it to work.》（11月5日），用于更快构建和部署企业级 Agent、工作流与应用。

### Crashtral / Mistral Crash Dynamics（2026年12月3日）🆕

Mistral 首个**物理基础模型**，Forged 模型家族（与 Timestral、Clipstral 并列）的新成员（来源：`mistral.ai/news/mistral-crash-dynamics`，2026年12月3日）：
- 预测正面碰撞场景下**整车碰撞轨迹**与结构形变，可跨车型泛化碰撞物理，形变预测达到毫米级精度
- 把 LLM 式的 scaling law 引入整车碰撞仿真：单一预训练模型可跨车型、跨仿真保真度泛化，且能力随规模提升
- 秒级给出碰撞预测，工程师可从一个预训练模型出发探索更多设计，再进入高保真仿真与物理样机验证
- 当前为早期预览（Early Preview），客户与合作伙伴已开始用自有碰撞数据评估；**开放权重计划 2027年1月发布**（HuggingFace），发布后可通过 Mistral Forge 微调
- 论文《为整车碰撞仿真引入 scaling law》同步公开

### OCR系列（文档理解）

- **OCR/OCR 2/OCR 3**：文档AI/OCR模型，用于文档理解和提取
- **OCR 4**（2026年6月23日）：新一代OCR服务，支持段落级边界框和结构化标签，⏰ 2026年9月30日退役，替代 OCR 4.1
- **OCR 4.1**（2026年7月16日）：最新OCR服务，在OCR 4基础上新增结构块标签（structural block labels）和块级置信度分数（block-level confidence scores）

### Shieldstral（安全审核模型）

- **Shieldstral 1.0**（2026年8月4日）：紧凑型多模态内容审核模型，3B参数，支持文本和图像安全分类，采用自然语言规则（policy-adaptive）判定，Apache 2.0 开放权重，支持12种语言，单张16GB GPU即可运行，号称开源SOTA

### MoE架构

Mistral是MoE架构的主要推动者之一，通过稀疏激活大幅降低推理成本，同时保持模型容量。

### 模型生命周期管理

Mistral采用版本化命名（如v26.04表示2026年4月版本），并明确标注：
- **API Tier**：Open（开放）/ Premier（高级）/ Legacy（遗留）
- **Deprecation date**：弃用日期
- **Retirement date**：退役日期
- **Replacement**：推荐替代模型

### ⚠️ 模型弃用/退役通知（2026年）

| 模型 | 弃用日期 | 退役日期 | 替代模型 |
|------|------|------|------|
| Z.ai GLM 5.2（Mistral托管） 🆕 | 2026/9/29 | 2026/10/31 | Z.ai GLM 5.3 |
| OCR 4.0 (v4.0) 🆕 | 2026/9/29 | 2026/9/30 ✅已退役 | OCR 4.1 |
| Leanstral 1.5 (v1.5) 🆕 | 2026/9/29 | 2026/9/30 ✅已退役 | — |
| Leanstral (v26.03) | 2026/5/22 | 2026/6/30 | Leanstral 1.5 |
| Mistral Medium 3.1 (v25.08) | 2026/5/22 | 2026/8/31 | Mistral Medium 3.5 |
| Mistral Medium 3 (v25.05) | 2026/5/22 | 2026/8/31 | Mistral Medium 3.5 |
| Mistral Small 3.2 (v25.06) | 2026/4/30 | 2026/7/31 | Mistral Small 4 |
| Devstral 2 (v25.12) | 2026/5/22 | 2026/7/31 | Mistral Medium 3.5 |
| Magistral Medium 1.2 (v25.09) | 2026/5/22 | 2026/7/31 | Mistral Medium 3.5 |
| Magistral Small 1.2 (v25.09) | 2026/4/30 | 2026/7/31 | Mistral Small 4 |
| Mistral Nemo 12B (v24.07) | 2026/5/22 | 2026/7/31 | Ministral 3 8B |
| Mistral Large 2.1 (v24.11) | 2026/2/27 | 2026/5/31 ✅已退役 | Mistral Medium 3.5 |
| Pixtral Large (v24.11) | 2026/2/27 | 2026/5/31 ✅已退役 | Mistral Medium 3.5 |
