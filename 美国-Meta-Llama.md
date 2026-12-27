# Meta

## 公司简介

| 项目 | 内容 |
|------|------|
| 国家 | 美国 |
| 总部 | 加州门洛帕克 |
| 成立时间 | 2004年（原名Facebook，2021年更名为Meta） |
| 创始人 | Mark Zuckerberg |
| 定位 | 社交媒体与元宇宙，积极布局开源AI |

> **功能属性图例**：📝 纯文本 | 🌐 多模态 | 👁️ 视觉理解 | 💻 代码

## 模型总览

| 版本 | 发布时间 | 功能属性 | 参数规模 | 上下文长度 | 主要特点 |
|------|------|------|------|------|------|
| Muse Glimmer 1.5 🆕 | 2026年12月18日 | 🌐🧠💻 多模态（文本+图像+视频）+推理+代码 | 30B（约29.6B稠密，含视觉编码器） | 1M+ | Muse Glimmer 30B 升级版，开放权重（Apache 2.0），面向本地单消费级 GPU 的 Agent/编码工作流，支持 1M+ 上下文与文本/图像/视频输入，OpenRouter 定价 $0.30/$1.20 MTok |
| Muse Realtime Voice 🆕 | 2026年12月17日 | 🎤 语音交互 | 未公开（厂商未公开） | 未公开 | 低延迟语音到语音模型，WebSocket 会话（最长60分钟），200+音色/11种语言，支持客户端与服务端委托，$0.02/分钟 |
| Muse Video 2 🆕 | 2026年12月15日 | 🎬 文生视频/视频编辑 | 未公开（厂商未公开） | 未公开 | 生成 4-30 秒 720p 视频（6种画幅 21:9 至 9:16），支持文本/参考图/视频/音频输入并生成声音，模型 ID `muse-video-2.0` |
| Muse Image 2 🆕 | 2026年12月15日 | 🖼️ 文生图/图像编辑 | 未公开（厂商未公开） | 未公开 | 文生图+多参考图匹配+局部自然语言编辑，支持迭代编辑与一致角色，模型 ID `muse-image-2.0` |
| Llama 1（7B/13B/33B/65B） | 2023年2月24日 | 📝 纯文本 | 7B/13B/33B/65B | 2K | 首个开源版本 |
| Llama 2-Chat | 2023年7月 | 📝 纯文本 | 7B/13B/70B | 4K | 对话微调版本 |
| Llama 2（7B/13B/70B） | 2023年7月18日 | 📝 纯文本 | 7B/13B/70B | 4K | 开放权重，可商用 |
| Llama 3.1（8B/70B/405B） | 2024年7月23日 | 📝 纯文本 | 8B/70B/405B | 128K | 405B为最大开源模型 |
| Llama 3.2 Vision（11B/90B） | 2024年9月25日 | 👁️📝 视觉+文本 | 11B/90B | 128K | 多模态视觉模型 |
| Llama 3.2（1B/3B） | 2024年9月25日 | 📝 纯文本 | 1B/3B | 128K | 轻量端侧模型 |
| Llama 3.3（70B） | 2024年12月6日 | 📝 纯文本 | 70B | 128K | 性能进一步提升 |
| Llama 3（8B/70B） | 2024年4月18日 | 📝 纯文本 | 8B/70B | 8K | 128K词表，性能大幅提升 |
| Llama 4 Behemoth（288B激活/~2T总） | 2025年（训练中） | 🌐 多模态 | ~2T（288B激活） | 未公开 | 前沿模型，训练中 |
| Llama 4 Maverick（17B激活/400B总） | 2025年4月5日 | 🌐 多模态 | 400B（17B激活，128专家） | 1M | MoE架构，$0.15/$0.60 MTok |
| Llama 4 Scout（17B激活/109B总） | 2025年4月5日 | 🌐 多模态 | 109B（17B激活，16专家） | 10M | MoE架构，千万级上下文，$0.10/$0.30 MTok |
| Llama Guard 4 12B | 2025年 | 📝 安全审核 | 12B | 163K | 内容安全审核模型 |
| Muse Ember 1.1 🆕 | 2026年12月8日 | 🌐🧠💻 多模态+推理+代码 | 未公开（厂商未公开） | 1,048,576 | Muse Ember 继任者，轻量执行模型，面向高频编码Agent、文档处理、聊天回复等重复执行步骤，建议与 Muse Wonder/Muse Spark 1.3 搭配承担深度推理；日期为 OpenRouter 上架日 |
| Muse Ember 🆕 | 2026年11月9日 | 🌐🧠💻 多模态+推理+代码 | 未公开（厂商未公开，定位最小最高效） | 1,048,576 | Muse系列最小最高效模型，面向Agent重复性工作（工具调用/编码子任务/路由），$0.10/$0.50 MTok |
| Muse Spark | 2026年4月8日 | 🌐 多模态 | 未公开 | 未公开 | Meta Superintelligence Labs发布，Llama替代品 |
| Muse Spark 1.1 | 2026年7月16日 | 🌐📝👁️🎤 多模态推理 | 未公开 | 1M | 推理增强版，支持文本/图像/视频/音频/PDF输入 |
| Muse Spark Open 🆕 | 2026年10月15日 | 🌐💻 多模态+编码 | 816B MoE（42B激活） | 1M（约943K输出） | 开放权重，面向Agent编码工作流优化，提升首次通过率与工具调用可靠性，$1.25/$4.25 MTok |
| Muse Wonder 🆕 | 2026年10月12日 | 🌐🧠 多模态推理 | 未公开（厂商未公开） | 1M（约943K输出） | 前沿推理模型，面向个人与专业Agent任务，支持文本/图像/视频/音频/PDF输入，$4/$20 MTok |
| Muse Spark 1.3 🆕 | 2026年9月2日 | 🌐👁️🎤🧠 多模态推理 | 未公开 | 1M（900K输出） | 面向长时程Agent/多Agent/编码工作流，扩展任务中信息追踪能力强，$1.25/$4.25 MTok（Contributor版$0.1/$0.2） |
| Muse Spark 1.2 | 2026年8月6日 | 🌐📝👁️🎤 多模态推理 | 未公开 | 1M | 推理模型，Agent任务优化，$1.25/$4.25 MTok |
| Muse Glimmer 30B 🆕 | 2026年8月10日 | 🌐 多模态 | 30B | 131K | 稠密模型，从Muse Spark蒸馏，消费者硬件Agent优化 |

## 模型详细介绍

### Llama 2

Meta首个可商用的开源大模型，发布时包含7B、13B、70B三个规模。与微软合作，通过Azure提供。Chat版本经过RLHF（基于人类反馈的强化学习）微调，在对话任务上表现出色。推动了开源大模型生态的爆发。

### Llama 3系列

重大升级，采用128K词表（支持更多语言），训练数据达15T tokens。405B版本是当时最大的开源模型，性能与GPT-4 Turbo竞争。3.2版本首次引入视觉多模态能力。

### Llama 4系列

Meta首个MoE（混合专家）架构模型，2025年4月5日发布。Scout版本16专家，Maverick版本128专家，均采用17B激活参数设计，大幅降低推理成本。Scout支持1000万token超长上下文。Behemoth是更大规模的前沿模型，仍在训练中。

### Muse Spark（2026年4月8日）

Meta Superintelligence Labs发布的新模型，作为Llama系列的替代品。标志着Meta在大模型战略上的重大转变。

### Muse Spark 1.1（2026年7月16日）

Muse Spark的推理增强版本，面向Agent任务：
- 多模态推理模型，接受文本、图像、视频、音频和PDF文档输入
- 1M tokens上下文窗口，显著扩展了原始版本的能力
- 定价：$1.25/$4.25 MTok（输入/输出）

### Muse Wonder（2026年10月12日）

Meta 前沿推理模型，面向复杂的个人与专业 Agent 任务：
- 接受文本、图像、视频、音频和 PDF 文档输入，返回文本
- 1M tokens 上下文窗口，约 943K 最大输出
- 定价：$4/$20 MTok（输入/输出）；另有网页搜索 $0.0025/次
- 官方公告：about.fb.com/news/2026/10/introducing-muse-wonder-models/

### Muse Spark Open（2026年10月15日）

Meta 开源的编码优化模型，面向 Agent 编码工作流：
- 开放权重，816B MoE 架构，42B 激活参数
- 针对 Agent 编码优化，提升首次尝试准确率、工具调用可靠性与代码库理解能力
- 1M tokens 上下文窗口，约 943K 最大输出
- 接受文本、图像、文件、音频、视频输入
- 定价：$1.25/$4.25 MTok（输入/输出）

### Muse Spark 1.3（2026年9月2日）

Muse Spark系列的最新推理模型，面向长时程与多Agent工作流：
- 多模态推理模型，接受文本、图像、文件、音频、视频输入，返回文本
- 面向长时程Agent、多Agent协作与编码工作流，擅长在扩展任务中追踪信息
- 1M tokens上下文窗口，约900K最大输出
- 定价：$1.25/$4.25 MTok；另有Contributor低成本层 $0.1/$0.2 MTok

### Muse Ember（2026年11月9日）

Meta Muse 系列中最小、最高效的模型，面向 Agent 的重复性执行工作：
- 接受文本、图像、视频、音频和文件输入，返回文本
- 1,048,576 tokens 上下文窗口
- 面向工具调用、编码 Agent 子任务、路由等高频重复工作的复杂推理执行
- 定价：$0.10/$0.50 MTok（输入/输出）；缓存读 $0.004、缓存写 $0.125、网页搜索 $0.0025/次
- 日期为 OpenRouter 上架日（created 2026-11-09T18:07:28Z），官方公告尚未单列

### Muse Glimmer 1.5（2026年12月18日）

Meta Muse 系列开放权重多模态模型的升级版，面向本地 Agent 与编码工作流：
- 约 29.6B 稠密参数（含约 1.8B ViT-G/14 视觉编码器），Apache 2.0 许可，提供 BF16 全精度与 NVFP4/INT4 量化、DFlash-2 草稿模型、GGUF/ExecuTorch 等版本
- 1M+ tokens 上下文，接受文本、图像、视频输入，输出文本（不支持音频输入）；知识截止 2026年2月28日
- 相比 Muse Glimmer 1.0：复杂编码与多步 Agent 任务更可靠，推理链更短、工具调用序列更简洁，上下文扩展至 1M+ 并新增视频输入
- 基准（xhigh）：AA Intelligence Index v5.0.2 34，DeepSWE v1.1 74.1，Terminal-Bench 4.1-AA 34.9，OSWorld v2.1 32.1，MMMU Pro 80，VideoMME v2 66.0，HLE Diamond 24.7，AA-Briefcase v1.1 Elo 1547
- OpenRouter 定价 $0.30/$1.20 MTok（12月18日上架）；HuggingFace 仓库 `meta-models/Muse-Glimmer-1.5-30B` 于 12月18日提交「Muse Glimmer 1.5 release」（仓库创建于 12月10日）
- 数据来源：https://huggingface.co/meta-models/Muse-Glimmer-1.5-30B 、https://dev.meta.ai/models/muse-glimmer 、https://openrouter.ai/meta/muse-glimmer-1.5

### Muse Image 2 / Muse Video 2（2026年12月15日）

Meta 同期发布的图像与视频生成模型，经 Meta Model API 与 Muse Code 提供：
- **Muse Image 2**（`muse-image-2.0`）：文生图模型，支持一张或多张参考图匹配主体/风格/构图，并可用自然语言进行限定范围的局部编辑，保持其余内容不变；支持迭代编辑与一致角色，提升真实感、事实性与信息图生成
- **Muse Video 2**（`muse-video-2.0`）：生成 4-30 秒、720p 视频，支持 21:9 至 9:16 共 6 种画幅；接受文本、参考图、视频与音频输入并生成声音；支持延续已有片段、按参考图重新引入角色，以及编辑现有素材的风格、镜头、运动或声音
- 官方公告：https://dev.meta.ai/resources/blog/build-with-muse-image-2-and-muse-video-2 （2026-12-15）；参数规模与定价未公开

### Muse Realtime Voice（2026年12月17日）

面向 Agent 场景的低延迟语音到语音模型：
- 通过 WebSocket 连接，单个会话最长 60 分钟；端点检测延迟可配置 200-1000 ms；运行于 Meta 实时多模态推理平台 Cosmos
- 支持 200+ 音色、11 种语言（英/法/德/西/葡/意/中文/日/韩/印地/马来语），会话中可切换语言，并提供用户与模型双方转写
- 支持客户端委托（自有 Agent）与服务端委托（通过 Responses API 调用 Muse 模型，可选 Muse Ember 等委托模型），委托行为类似异步工具调用
- 定价：$0.02/分钟会话时长 + 委托产生的推理 token（按秒计费）
- 官方公告：https://dev.meta.ai/resources/blog/introducing-muse-realtime-voice （2026-12-17）；参数规模未公开

### Muse Ember 1.1（2026年12月8日）

Meta Muse 系列轻量执行模型的迭代版，接替 Muse Ember：
- 接受文本、图像、视频、音频和文件输入，返回文本
- 1,048,576 tokens 上下文窗口
- 面向高并发编码与 Agent 工作，如编码子任务、文档处理、聊天回复等 Agent 每日重复执行的步骤，为高效完成这些重复步骤而构建
- 官方建议搭配 Muse Wonder 或 Muse Spark 1.3 承担更深的推理
- 日期为 OpenRouter 上架日（created 2026-12-08T14:53:55Z，以 `meta/muse-ember-1.1:free` 免费档上架），官方公告尚未单列；参数规模与定价待官方公布

### Muse Spark 1.2（2026年8月6日）

Muse Spark系列的最新推理模型，面向复杂Agent任务：
- 推理模型，接受文本、图像、视频、音频和PDF文档输入，返回文本
- 1M tokens上下文窗口
- 定价：$1.25/$4.25 MTok（输入/输出）

### Muse Glimmer 30B（2026年8月10日）

Muse Spark的蒸馏版稠密模型，Meta Superintelligence Labs发布：
- 30B参数开源稠密多模态模型
- 从Muse Spark蒸馏，针对消费者硬件上的自主Agent和长程任务优化
- 131K上下文窗口

### 开源策略

Meta是大模型开源的主要推动者，Llama系列模型在HuggingFace等平台广泛使用，催生了大量微调版本和下游应用。
