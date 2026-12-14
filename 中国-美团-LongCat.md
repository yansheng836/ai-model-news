# 美团 - LongCat

## 公司简介

| 项目 | 内容 |
|------|------|
| 国家 | 中国 |
| 总部 | 北京 |
| 成立时间 | 2010年 |
| 创始人 | 王兴 |
| 定位 | 生活服务领域头部平台，聚焦"零售+科技"战略，深耕本地生活服务与即时配送 |

> **功能属性图例**：📝 纯文本 | 🌐 多模态 | 🧠 推理 | 💻 代码 | 🖼️ 文生图 | 🎤 语音 | 👁️ 视觉理解 | 🖥️ 计算机操作

## 模型总览

### LongCat 系列（2025年-2026年）

| 版本 | 发布时间 | 功能属性 | 参数规模 | 激活参数 | 上下文长度 | 主要特点 |
|------|------|------|------|------|------|------|
| LongCat-AudioDiT2（AR 2.5B / NAR 3.5B）🆕 | 2026年12月9日 | 🎤 文生语音（TTS） | 2.5B（AR）/ 3.5B（NAR） | — | — | 在 AudioDiT 基础上引入块自回归变体，统一 AR/NAR 扩散 TTS 后训练框架（DMD + NFT），少步蒸馏提速 7–20 倍，MIT 开源 |
| LongCat-Flash-Lite-MoE | 2025年（推测） | 📝 | 68.5B | 3B | 未公开 | 轻量级MoE基座，用于LongCat-Next |
| LongCat-Flash-Thinking | 2025年（推测） | 📝🧠 | 未公开 | 未公开 | 未公开 | 推理模型，Flash-Thinking-2601基座 |
| LongCat-Flash-Thinking-2601 | 2026年1月20日 | 📝🧠💻 | 未公开 | 未公开 | 未公开 | 工具调用能力登顶开源SOTA，"重思考"模式 |
| LongCat-AudioDiT（1B / 3.5B）🆕 | 2026年3月30日（arXiv:2603.29339） | 🎤 文生语音（TTS） | 1B / 3.5B | — | — | 波形潜空间扩散 TTS，Wav-VAE+扩散骨干，零样本音色克隆，Seed-ZH SIM 0.818（SOTA），MIT 开源 |
| LongCat-Next | 2026年4月2日 | 🌐👁️🎤🖼️ | 68.5B（基于Flash-Lite MoE） | 3B | 未公开 | 原生多模态（视觉+语音+文本），DiNA架构，全开源 |
| LongCat-2.0 | 2026年6月30日 | 📝🧠💻 | 1.6T | 平均48B（动态33B~56B） | 1M | 万亿参数MoE，五万卡国产算力训练，MOPD架构，开源 |
| LongCat-Flash-Lite-Sparse 🆕 | 2026年7月31日 | 📝 纯文本 | 69B MoE | ~3B | 1M | 在 Flash-Lite 基础上以 LongCat Sparse Attention（LSA）替换稠密 MLA，原生支持 1M 上下文，MIT 开源（arXiv:2608.01662） |
| LongCat-DeepResearch 🆕 | 2026年9月28日 | 🧠💻 | 未公开（增强版LongCat-2.0） | 未公开 | 未公开 | 深度研究智能体系统，多智能体工作流，DeepResearchBench得分领先，开源研究框架 |
| LongCat-Video-Avatar 1.6 🆕 | 2026年11月15日 | 🎬🎤 音频驱动数字人视频生成 | 未公开（沿用 Avatar 1.5 架构 + DMD/OPSD 双 LoRA） | — | — | 基于 Avatar 1.5 升级，口型更自然、面部/头部/肢体动作更丰富，减少长视频误差累积；RL + 改进 CFG + 长视频 rollout + on-policy 蒸馏后训练，支持 10 分钟以上长视频；8 步蒸馏推理，支持 FP8/INT8；开源 |

> **注**：LongCat-2.0 预览版在正式发布前已通过 OpenRouter 平台和 longcat.ai 面向全球开发者开放调用，曾跻身 OpenRouter 全球大模型调用量前三。

## 模型详细介绍

### LongCat-AudioDiT2（2026年12月9日）🆕

美团 LongCat 团队在 LongCat-AudioDiT（波形潜空间扩散 TTS）基础上的第二代模型，HuggingFace 仓库 `meituan-longcat/LongCat-AudioDiT2-AR-2.5B`、`meituan-longcat/LongCat-AudioDiT2-NAR-3.5B` 及 GitHub `meituan-longcat/LongCat-AudioDiT2` 均创建于 2026年12月9日（日期依据 HuggingFace/GitHub 仓库创建时间推断，官方公告未单独核实）。

- **两个变体**：块自回归（block-autoregressive，AR）2.5B 与非自回归（non-autoregressive，NAR）3.5B
- **统一后训练框架**：同时覆盖 AR 与 NAR 扩散 TTS，结合少步蒸馏与强化学习——NFT（Negative-aware Fine-Tuning）用语音奖励提升生成鲁棒性与音质；DMD（Distribution Matching Distillation）将教师蒸馏为少步生成器；DMDR 在一次训练中联合 DMD 与 NFT
- **效果**：简单的语音奖励即可改善鲁棒性与音质；少步蒸馏使推理提速 7–20 倍；蒸馏过程中加入 RL 可减少性能损失；完整后训练流程无需配对语音监督。消融实验显示"先强化教师再蒸馏"的收益大于"在学生蒸馏阶段加入 RL"，即教师质量是蒸馏的主要瓶颈
- **检查点**：各仓库含 `nft/`（奖励微调，AR 每个块 16 步去噪 + APG；NAR 16 步）与 `dmdr/`（蒸馏，2 步去噪）两个子目录
- **开源**：MIT 许可，HuggingFace 兼容权重 + 统一推理 API + PEFT LoRA 训练代码；技术报告尚未发布
- **来源**：<https://huggingface.co/meituan-longcat/LongCat-AudioDiT2-AR-2.5B>、<https://huggingface.co/meituan-longcat/LongCat-AudioDiT2-NAR-3.5B>、<https://github.com/meituan-longcat/LongCat-AudioDiT2>

### LongCat-Flash-Lite-MoE（2025年）

LongCat-Flash-Lite-MoE 是美团 LongCat 团队的轻量级 MoE 基座模型，总参数量 68.5B，激活参数仅 3B，采用稀疏混合专家架构设计。该模型作为 LongCat-Next 原生多模态模型的基座，验证了 MoE 路由在训练中逐渐出现模态专精化的特性。

### LongCat-Flash-Lite-Sparse（2026年7月31日）

在 LongCat-Flash-Lite 基础上的非思考（non-thinking）MoE 升级版，HuggingFace 权重于 2026年7月31日上传（`meituan-longcat/LongCat-Flash-Lite-Sparse`，MIT 许可）。

- **规模**：69B 总参数，每 token 约激活 3B
- **核心改造**：以 **LongCat Sparse Attention（LSA）** 替换稠密 MLA。LSA 在 DeepSeek Sparse Attention（DSA）基础上扩展三种索引机制——流式感知索引（SI）把部分 token 选择预算分配给固定 sink 与本地滑窗，将碎片化 KV 访问转为可预测的连续读取，提升 HBM 利用率
- **上下文**：长上下文扩展阶段语料增强并按渐进式调度扩展至 1,024K，原生支持最长 1M tokens
- **收益**：相比稠密前代提升长上下文推理效率与 agentic 能力，同时保持推理与通用知识表现
- **技术报告**：arXiv:2608.01662《LongCat Sparse Attention: Taming the Lightning via Streaming-aware Hierarchical Cross-Layer Indexing》（2026年8月3日提交）

### LongCat-Flash-Thinking（2025年）

LongCat 团队的首款推理模型，作为 LongCat-Flash-Thinking-2601 的前身。具体技术细节和参数规模尚未公开。

### LongCat-Flash-Thinking-2601（2026年1月20日）

2026年1月20日，美团 LongCat 团队正式发布并开源 LongCat-Flash-Thinking-2601，作为 LongCat-Flash-Thinking 的升级版。该模型在智能体工具调用、智能体搜索等核心评测基准上达到开源模型 SOTA 水平。

**核心技术：**

1. **「重思考」模式（Deep Thinking）**：模型将思考过程拆分为并行思考和总结归纳两步。并行思考阶段同时梳理多条推理路径，保证思路多样性；总结归纳阶段对多条路径进行梳理、优化与合成，形成闭环迭代推理。额外设计强化学习环节，针对性打磨模型的总结归纳能力。

2. **环境扩展与多环境强化学习（DORA）**：构建多套高质量训练环境，每套集成 60 余种工具形成密集依赖关系图谱，支撑高度复杂的任务场景。自研强化学习基础设施 DORA 实现大规模多环境智能体的稳定并行训练，按难度与训练进度智能分配算力。

3. **噪声环境下的稳健训练**：在训练数据中主动注入多类噪声，模拟 API 调用失败、返回错误信息、数据缺失等场景，采用课程学习方式循序渐进训练，使模型在复杂不理想场景中也能稳定发挥。

**基准测试成绩：**

| 评测集 | 分数 | 说明 |
|------|------|------|
| AIME-25 | 100.0 | 数学推理（开启重思考模式），满分 |
| IMO-AnswerBench | 86.8 | 数学推理，达到 SOTA |
| τ²-Bench | 88.2 | 工具调用，开源 SOTA |
| VitaBench | 29.3 | 工具调用，开源 SOTA |
| BrowseComp | 73.1 | 智能体搜索，全模型最优 |
| RW Search | 79.5 | 智能体搜索，开源领先 |
| LCB | 82.8 | 编程能力 |
| OIBench EN | 47.7 | 编程能力 |

**开源与部署：**

- GitHub：<https://github.com/meituan-longcat/LongCat-Flash-Thinking-2601>
- HuggingFace：<https://huggingface.co/meituan-longcat/LongCat-Flash-Thinking-2601>
- ModelScope：<https://www.modelscope.cn/models/meituan-longcat/LongCat-Flash-Thinking-2601>
- 官网体验：<https://longcat.ai>
- API 开放平台：<https://longcat.chat/platform/usage>

### LongCat-Next（2026年4月2日）

2026年4月2日，美团发布原生多模态模型 LongCat-Next，基于 LongCat-Flash-Lite MoE（68.5B 总参数，3B 激活参数）构建。LongCat-Next 采用全新的离散原生自回归架构，将视觉、语音与文本统一映射为同源的离散 Token，实现以"NTP（Next Token Prediction）"范式统一建模所有模态。

**核心技术架构：**

1. **DiNA（Discrete Native Autoregressive）离散原生自回归架构**：将所有模态统一为离散 Token，用同一个自回归模型进行建模，实现视觉、语音、文本多模态的底层建模统一。理解与生成共享同一套参数，数学形式完全一致。

2. **dNaViT 离散原生分辨率视觉分词器**：首创的视觉分词器，将图像拆解为有意义的"视觉词汇"。支持原生任意分辨率（不缩放、不裁剪、不填充），8层残差向量量化（RVQ）实现高达 28 倍极致像素空间压缩，解耦的双轨生成解码器保证文本渲染无损清晰。

3. **SAE（Semantic-and-Aligned Encoder）语义对齐完备编码器**：通过大规模视觉-语言监督学习高信息密度、多属性的表征，解决"离散化必然损失信息"的难题，在抽象语义中保留细粒度信息。

**关键发现：**

- 离散视觉没有天花板：OmniDocBench 超越 Qwen3-Omni 和 Qwen3-VL
- 理解与生成可以协同：统一模型理解损失仅比纯理解模型高 0.006，生成损失比纯生成模型低 0.02
- 统一框架不折损语言能力，在智能体与音频交互上形成跨模态协同

**基准测试成绩：**

| 评测集 | 分数 | 说明 |
|------|------|------|
| MMLU-Pro | 77.02 | 语言理解 |
| C-Eval | 86.80 | 中文语言理解 |
| MathVista | 83.1 | 视觉数学推理 |
| OmniDocBench | 0.152/0.226 | 文档理解 |
| τ²-Bench（零售） | 73.68 | 工具调用 |
| SWE-Bench | 43.0 | 代码工程 |
| MMAU | 76.40 | 音频理解 |
| TUT2017 | 43.09 | 音频场景分类 |
| TTS 中文 WER | 1.90 | 语音合成 |
| TTS 英文 WER | 1.89 | 语音合成 |
| LongText-Bench（英文） | 93.15 | 图像生成 |

**开源与部署：**

- GitHub：<https://github.com/meituan-longcat/LongCat-Next>
- HuggingFace：<https://huggingface.co/meituan-longcat/LongCat-Next>
- 技术报告：<https://github.com/meituan-longcat/LongCat-Next/blob/main/tech_report.pdf>
- Demo：<https://longcat.chat/longcat-next>

### LongCat-2.0（2026年6月30日）

2026年6月30日，美团正式发布新一代万亿参数大模型 LongCat-2.0，并对外开源。作为**业界首个在五万卡国产算力集群上完成全流程训练与推理的万亿参数模型**，LongCat-2.0 从零开始预训练，原生支持 1M 超长上下文。

**核心参数：**

- 总参数：1.6T（万亿级）
- 激活参数：平均约 48B，动态范围 33B~56B（token 级动态激活）
- 架构：MoE（混合专家模型）
- 上下文长度：原生 1M
- 预训练数据：超过 30T tokens（中文、英文、多语言、代码）
- 训练算力：五万卡国产算力集群

**架构创新：**

1. **LongCat Sparse Attention（LSA）稀疏注意力机制**：在处理长文本时智能筛选关键信息，将计算量从平方级降至线性级，在 100 万 Token 的超长上下文中保持精准的信息定位与理解能力。

2. **零计算专家 + ScMoE**：通过零计算专家实现 token 级动态激活（33B~56B），简单 token 不消耗算力，复杂 token 自动获得更多计算资源，实现算力按需分配。

3. **MOPD（Multi-Expert for Different Domains）多专家融合架构**：融合三种专家能力——
   - **Agent Experts**：专攻工具调用与自主纠错
   - **Reasoning Experts**：深耕数学与 STEM 推理
   - **Interaction Experts**：优化指令遵循与交互体验
   推理时由门控网络根据任务类型动态调度最擅长的专家。

**国产算力突破：**

- 自 2023 年起探索国产算力，从千卡起步逐步攻克算子适配、通信优化、分布式稳定性等难题
- **稳定性**：卡间通信异常处理、弹性扩缩卡和自动故障恢复，月均日故障率降低 70% 以上
- **正确性**：自研设计确定性算子、Bitwise 一致性验证和参数检测
- **效率**：流水线调度、显存优化和算子级控核，训练 MFU 提升 1.5 倍
- **稳态日吞吐**：超过 1T tokens/day

**推理优化：**

- 大规模专家并行聚合访存带宽，支撑万亿参数 MoE 模型的低延迟解码
- 零计算专家机制融入专家并行通信流程，避免不必要的传输与计算
- 通信、Attention、GEMM 等核心算子优化调度，结合提前下发与权重预取

**基准测试成绩：**

| 评测集 | 分数 | 对比 |
|------|------|------|
| **SWE-bench Pro** | 59.5 | 领先 Gemini 3.1 Pro（54.2）、GPT-5.5（58.6）、Claude Opus 4.6（57.3） |
| **SWE-bench Multilingual** | 77.3 | 与 Claude Opus 4.6（77.8）同一水位 |
| **Terminal-Bench 2.1** | 70.8 | 真实运维与开发终端任务 |
| **RWSearch** | 78.8 | 搜索智能体评测 |
| **FORTE** | 73.2 | 生产力场景评测 |
| **BrowseComp** | 79.9 | 浏览能力评测 |

**应用场景：**

- **Agent 搭建**：AI SQL Agent，自然语言查询数据，自动完成全链路闭环
- **代码库迁移**：自行分析整体架构、梳理核心逻辑，重构为符合新API的实现
- **完整应用开发**：从一句话创意到可运行产品，包含技术选型、页面架构、游戏逻辑
- **3D 交互演示**：一句话生成完整 Three.js 3D 演示
- **AI 小说工厂**：多 Agent 编排，从创意到自动化内容流水线

**访问方式：**

- API 开放平台：<https://longcat.chat/platform/product>
- 官网：<https://longcat.ai>

### LongCat-DeepResearch 🆕（2026年9月28日技术报告 / 2026年2月11日产品上线）

美团 LongCat 团队的原生"深度研究"（Deep Research）智能体系统，将增强版 LongCat 模型与多智能体工作流结合，用于生成全面、有证据支撑的研究报告。产品于 2026年2月11日 在 LongCat 网页免费上线；其 arXiv 技术报告（arXiv:2609.36071）于 2026年9月28日 提交，开源研究框架（harness）于 2026年10月初 在 GitHub 开放。

**核心架构（三层智能体闭环）：**

1. **探索与规划**：多个规划 Agent 检查问题与早期来源，由裁判合并提案、批评者识别缺口、修订者生成可执行的 ResearchSpec（研究规格）
2. **分节调研**：独立的调研 Agent 在各自上下文中并行调研并撰写所负责的章节，同时保留完整规格
3. **组装与编辑**：章节直接组装，全局编辑器识别归属与一致性问题，局部编辑器应用章节级修订，避免反复全文重写

**基准测试成绩（完整系统对比，含原生工具与预算）：**

| 评测集 | LongCat-DeepResearch | ChatGPT-DeepResearch | Claude-DeepResearch | Gemini-DeepResearch |
|------|------|------|------|------|
| DeepResearchBench | 55.25 | 54.95 | 53.43 | 50.21 |
| DeepResearchBench II | 51.35 | 47.16 | 48.18 | 46.72 |
| ResearchRubrics | 79.83 | 74.21 | 72.91 | 64.92 |

在三项评测中均为四个对比系统中综合总分最高；内部基准得分为 76.04。产品上线时用户盲测显示攻略"整体可用率"达 61.1%，优于 ChatGPT 的 42.8%。

**开源与部署：**

- GitHub（研究框架）：<https://github.com/meituan-longcat/LongCat-DeepResearch>
- 技术报告：arXiv:2609.36071（<https://arxiv.org/abs/2609.36071>）
- 官网体验：<https://longcat.ai>
- 框架仅依赖 Python 标准库（Python 3.10+），用户需自行实现 llm、web_search、web_fetch 三个后端方法接入自有模型与工具服务

### LongCat-AudioDiT（2026年3月30日）🆕

美团 LongCat 团队的非自回归扩散式文本转语音（TTS）模型，论文称 LongCat-TTS。核心创新是**直接在波形潜空间（waveform latent space）建模**，不再依赖 mel 频谱等中间声学表示，从而减少误差累积并把管线简化为「波形 VAE（Wav-VAE）+ 扩散骨干」两部分；权重的模型 ID 命名沿用 LongCat-AudioDiT。

- **规模**：1B / 3.5B 两个版本
- **能力**：零样本音色克隆，中英文语音合成，24kHz 采样率输出
- **基准**：3.5B 版在 Seed-TTS 基准上超过此前 SOTA——Seed-ZH 说话人相似度 SIM 由 0.809 提升至 0.818，Seed-Hard 由 0.776 提升至 0.797；1B 版 SIM 为 0.812 / 0.787
- **开源**：MIT 许可，权重见 HuggingFace `meituan-longcat/LongCat-AudioDiT-1B`、`meituan-longcat/LongCat-AudioDiT-3.5B`
- **更新**：2026年10月15日修复 `utils.py` 中音量归一化缺失导致的训练-推理不一致问题
- **来源**：<https://github.com/meituan-longcat/LongCat-AudioDiT>；论文 arXiv:2603.29339

### LongCat-Video-Avatar 1.6（2026年11月15日）🆕

美团 LongCat 团队开源框架 LongCat-Video 中的音频驱动人物视频生成模型，2026年11月15日随 GitHub `meituan-longcat/LongCat-Video` 同步发布（此前系列中 Avatar 1.0 于 2025年12月16日、1.5 于 2026年5月21日发布）。

- **升级点**（相对 Avatar 1.5）：口型与语音同步更自然，面部表情、头部与肢体动作更丰富；显著减少长视频生成中的误差累积；支持超过 10 分钟的长视频，视觉质量与时序一致性更佳
- **后训练管线**：强化学习 + 面向 DMD 少步蒸馏的改进无分类器引导（CFG）+ 长视频 rollout + on-policy 蒸馏（OPSD）
- **架构与权重**：沿用 Avatar 1.5 架构（Whisper-large-v3 音频编码器），新增 DMD LoRA 与 OPSD LoRA 两个 LoRA；默认 8 步蒸馏推理，`--mix_steps` 控制 DMD/OPSD 混合；可选 FP8（需 Transformer Engine）或权重级 INT8 DiT（二者互斥）
- **任务**：支持音频-文本-视频（AT2V）、音频-文本-图像-视频（AI2V）与视频续写，单流/多流音频输入（双人对话可合并或拼接）
- **开源**：权重见 HuggingFace `meituan-longcat/LongCat-Video-Avatar-1.6` 与 ModelScope；附技术报告 PDF
- **来源**：<https://github.com/meituan-longcat/LongCat-Video>、<https://meigen-ai.github.io/LongCat-Video-Avatar-1.6-Page/>

## 访问链接

| 平台 | URL |
|------|------|
| 美团技术博客 | <https://tech.meituan.com> |
| LongCat 官网 | <https://longcat.ai> |
| LongCat API 平台 | <https://longcat.chat/platform/product> |
| GitHub（LongCat 团队） | <https://github.com/meituan-longcat> |
| HuggingFace（LongCat 团队） | <https://huggingface.co/meituan-longcat> |
