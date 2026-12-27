# NVIDIA

## 公司简介

| 项目 | 内容 |
|------|------|
| 国家 | 美国 |
| 总部 | 加州圣克拉拉 |
| 成立时间 | 1993年 |
| 创始人 | 黄仁勋（Jensen Huang）、Chris Malachowsky、Curtis Priem |
| 定位 | GPU和AI芯片巨头，同时布局大模型和AI平台 |

> **功能属性图例**：📝 纯文本 | 🌐 多模态 | 👁️ 视觉理解 | 🎤 语音 | 🧠 推理 | 💻 代码 | 🤖 机器人

## 模型总览

### Nemotron 3 系列（语言与推理）

| 版本 | 发布时间 | 功能属性 | 参数规模 | 激活参数 | 上下文长度 | 主要特点 |
|------|------|------|------|------|------|------|
| Nemotron 3 Nano | 2025年12月14日（OpenRouter上架日） | 📝🧠 纯文本+推理 | 30B MoE | 3B | 1M | 混合Mamba-2+Transformer架构，端侧推理 |
| Nemotron 3 Nano 4B | 2026年3月7日（HF权重上传日） | 📝🧠 纯文本+推理 | 4B | 4B | 未公开 | 紧凑型高效本地AI |
| Nemotron 3 Super | 2026年3月10日（HF权重上传日） | 📝🧠 纯文本+推理 | 120B MoE | 12B | 1M | 多代理应用，5x吞吐提升 |
| Nemotron 3 Ultra | 2026年6月4日 | 📝🧠 纯文本+推理 | 550B MoE | 55B | 1M | 前沿规模，复杂推理和代码 |

### Nemotron 3.5 系列（安全与多模态）

| 版本 | 发布时间 | 功能属性 | 参数规模 | 上下文长度 | 主要特点 |
|------|------|------|------|------|------|
| Nemotron 3.5 Super VL 🆕 | 2026年10月15日 | 🌐👁️ 多模态（文本+图像+视频）+推理 | 120B MoE/12B激活 | 1M（262K输出） | 开放多模态MoE，支持文本/图像/文档/GUI截图/视频输入，$0.15/$0.50 MTok |
| Nemotron 3.5 Bolt 74B-A9B 24GB 🆕 | 2026年10月15日 | 🌐👁️🧠 多模态（文本+图像+视频）+推理 | 74B MoE/9B激活 | 256K | 面向单张24GB GPU本地部署的高吞吐推理模型（IQ2量化），支持视觉输入 |
| Nemotron 3.5 Rerank-8B 🆕 | 2026年10月15日 | 📝 重排序（多语言+多模态） | 8B | 未公开 | 跨编码器重排序模型，文本+页面图像检索（34语言文本/18语言图像），基于Ministral 3 8B，OpenMDW-1.1 |
| Nemotron-Labs Dory 1.0-4B 🆕 | 2026年10月16日 | 📝🧠 纯文本+推理 | 4B | 256K | 循环（latent-recurrent）架构小型推理模型，共享层重复应用扩展智能，OpenMDW-1.1 |
| Nemotron 3.5 Lightning 🆕 | 2026年8月11日 | 📝🧠 纯文本+推理 | 30B MoE/3B激活 | 1M | 开放MoE，高吞吐Agent工作负载，$0.10/$0.25 MTok |
| Nemotron 3.5 Content Safety | 2026年6月4日（OpenRouter上架日） | 📝🌐 多模态安全审核 | 4B | 未公开 | 多模态、多语言内容安全审核 |
| Nemotron 3.5 ASR | 2026年5月15日（HF权重上传日） | 🎤 语音识别 | 未公开 | 未公开 | 可定制语音识别模型 |
| Nemotron 3 Nano Omni | 2026年4月20日（HF权重上传日） | 🌐🎤 多模态+语音 | 30B MoE/3B激活 | 256K | 长上下文多模态智能，文档/音频/视频代理 |
| Nemotron 3 Nano Omni Reasoning | 2026年 | 🌐🎤🧠 多模态+语音+推理 | 30B MoE/3B激活 | 256K | 推理增强版Omni |

### Llama Nemotron 系列

| 版本 | 发布时间 | 功能属性 | 参数规模 | 上下文长度 | 主要特点 |
|------|------|------|------|------|------|
| Llama Nemotron Nano 4B | 2025年5月3日（HF权重上传日） | 📝🧠 纯文本+推理 | 4B | 未公开 | 端侧高精度推理 |
| Llama Nemotron Nano VLM | 2025年6月3日（HF权重上传日） | 👁️📝 视觉+文本 | 未公开 | 未公开 | 视觉语言模型 |
| Nemotron Nano 12B V2 VL | 2026年 | 👁️📝 视觉+文本 | 12B | 128K | 视觉语言模型 |
| Nemotron Nano 9B V2 | 2026年 | 📝 纯文本 | 9B | 128K | 轻量文本模型 |
| Llama Nemotron Embed VL 1B v2（llama-nemotron-embed-vl-1b-v2） | 2026年2月10日（build.nvidia.com Release Date；HF 权重 2025-12-18） | 📝 多模态向量 | 1B | — | RAG 多模态（图文）嵌入 |
| Llama Nemotron Rerank VL 1B v2（llama-nemotron-rerank-vl-1b-v2） | 2026年3月13日（build.nvidia.com Release Date；HF 权重 2025-12-18） | 📝 多模态重排序 | 1B | — | RAG 多模态（图文）重排序 |
| Llama Nemotron Embed 1B v2（llama-nemotron-embed-1b-v2） | 2026年2月27日（build.nvidia.com Release Date） | 📝 文本向量 | 1B | — | RAG 文本嵌入 |
| Llama Nemotron Rerank 1B v2（llama-nemotron-rerank-1b-v2） | 2026年2月27日（build.nvidia.com Release Date） | 📝 文本重排序 | 1B | — | RAG 文本重排序 |
| Llama-Embed-Nemotron-8B | 2025年10月7日（HF权重上传日） | 📝 嵌入模型 | 8B | — | 多语言MTEB排行榜第一 |

### OpenReasoning-Nemotron 系列

| 版本 | 发布时间 | 功能属性 | 参数规模 | 上下文长度 | 主要特点 |
|------|------|------|------|------|------|
| OpenReasoning-Nemotron | 2025年7月15日（HF权重上传日） | 🧠 推理 | 未公开 | 未公开 | 蒸馏推理模型家族 |

### Cosmos 系列（物理AI）

| 版本 | 发布时间 | 功能属性 | 参数规模 | 上下文长度 | 主要特点 |
|------|------|------|------|------|------|
| Cosmos 3 | 2026年3月10日（HF权重上传日） | 🌐🤖 多模态+机器人 | 未公开 | 未公开 | 首个开放全模态物理AI推理模型 |
| Cosmos Predict 2.5 | 2025年7月23日（HF权重上传日） | 🌐🤖 多模态+机器人 | 未公开 | 未公开 | 世界基础模型 |
| Cosmos Transfer 2.5 | 2025年7月18日（HF权重上传日） | 🌐🤖 多模态+机器人 | 未公开 | 未公开 | 世界基础模型 |
| Cosmos Reason 2 | 2025年12月12日（HF权重上传日） | 🧠🤖 推理+机器人 | 未公开 | 未公开 | 物理AI高级推理 |
| Cosmos Policy | 2025年12月14日（HF权重上传日） | 🤖 机器人 | 未公开 | 未公开 | 高级机器人控制 |

### Isaac GR00T 系列（机器人）

| 版本 | 发布时间 | 功能属性 | 参数规模 | 上下文长度 | 主要特点 |
|------|------|------|------|------|------|
| Isaac GR00T N1.7 | 2026年2月25日（HF权重上传日） | 🤖 机器人 | 未公开 | 未公开 | 人形机器人开放推理VLA模型 |
| Isaac GR00T N1.5 | 2025年6月 | 🤖 机器人 | 未公开 | 未公开 | 机器人策略后训练 |

### Earth-2 系列（气象AI）

| 版本 | 发布时间 | 功能属性 | 参数规模 | 上下文长度 | 主要特点 |
|------|------|------|------|------|------|
| Earth-2 | 2026年1月16日（HF权重上传日） | 🌐 多模态 | 未公开 | 未公开 | 气象预测全栈开放模型 |

### Nemotron-Labs 系列

| 版本 | 发布时间 | 功能属性 | 参数规模 | 上下文长度 | 主要特点 |
|------|------|------|------|------|------|
| Nemotron-Labs Dory 2.0 4B 🆕 | 2026年12月22日 | 📝🧠 纯文本+推理 | 4B | 256K | 循环混合 Gated DeltaProduct + Attention 架构（Elastic Latent Recurrence，共享块最多重复4次），7T 预训练 tokens，AIME25 74.8→94.6、SWE-bench Verified 47.1→65.5，OpenMDW-1.1 |
| Nemotron-Labs Cascade-3-30B-A3B 🆕 | 2026年12月18日（HF 发布） | 📝🧠 纯文本+推理（Agentic 编码） | 30B MoE（约31.6B，3B激活） | 1,048,576 | 基于 Nemotron 3 Nano 30B-A3B 后训练，Cascade RL + MOPD，SWE Verified 75.7、Terminal Bench 2.1 85.3，OpenMDW-1.1 |
| Nemotron 3.5 Rerank-1B 🆕 | 2026年11月30日 | 📝 重排序（多语言+多模态） | 1.55B | 32K（含文本+图像token） | 基于 Ministral 3 3B 的轻量视觉文档跨编码器重排序模型，面向视觉 RAG（文本+页面图像相关性打分），OpenMDW-1.1 |
| Alpamayo 2 Edge for Robotics 🆕 | 2026年12月1日 | 🌐🤖 多模态+机器人（视觉-语言-动作） | 2.6B（2.44B 主干 + 0.2B 动作专家） | 未公开 | 基于 Cosmos 3 Edge 的室内外嵌入式导航 VLA 模型，根据相机帧+目标预测 8 个路点；仅限非商业研究 |
| Nemotron 3.5 Bolt E2B 2GB 🆕 | 2026年12月4日 | 📝🧠 纯文本+推理 | 5B（2B有效参数）+2GB NVFP4 | 64K（输入/输出） | Nemotron 3.5 Bolt 系列最小规模版本，基于 Gemma 4 E2B-it 后训练，面向本地语音/设备助手与嵌入式边缘场景，低显存、低首 token 延迟；含 BF16 与 2GB NVFP4 两个仓库，OpenMDW-1.1 |
| Nemotron-Labs Sigma 3B/8B 🆕 | 2026年11月12日 | 📝🧠 纯文本+并行解码 | 3B/8B | 4K（base）/8K（instruct） | 连续扩散语言模型，32-token并行块解码，含base/instruct与distill蒸馏变体 |
| Diffusion Language Models | 2026年3月18日（HF权重上传日，Nemotron-Labs-Diffusion-8B） | 📝 纯文本 | 未公开 | 未公开 | 扩散语言模型，接近光速文本生成 |

## 模型详细介绍

### Nemotron 3 系列

NVIDIA的核心大语言模型家族，采用混合架构设计：

**Nemotron 3 Nano**（30B/3B激活）
- 基于Mamba-2 + Transformer MoE混合架构
- 1M token上下文窗口
- 支持推理ON/OFF模式，可配置思考预算
- 比前代快4倍推理速度
- 适合端侧和边缘设备部署

**Nemotron 3 Super**（120B/12B激活）
- 混合Mamba-Transformer MoE架构
- 集成LatentMoE、Multi-Token Prediction（MTP）层
- 原生NVFP4预训练
- 1M token上下文窗口
- 比前代Super吞吐量高5倍

**Nemotron 3 Ultra**（550B/55B激活）
- 前沿规模大语言模型
- 混合LatentMoE架构 + MTP层
- 适合最复杂的工作负载
- 强大的代理、推理和对话能力

### Nemotron 3.5 系列

面向企业级安全和多模态场景：
- **Nemotron 3.5 Super VL**（2026年10月15日）：开放多模态 MoE 模型，120B 总参数、12B 激活。接受文本、图像、文档、GUI 截图与视频输入，1M 上下文。API 定价 $0.15/$0.50 MTok（OpenRouter 上架价，缓存读取 $0.02；NVIDIA 官方按用量积分计费，未单独公示每百万 token 单价）
- **Nemotron 3.5 Bolt 74B-A9B 24GB**（2026年10月15日）：74B MoE（9B 激活），采用 Mamba-2–Transformer 混合 LatentMoE + C-RADIO v4-H 视觉编码器，IQ2 量化，支持文本/图像/视频输入、256K 上下文，专为单张 24GB GPU 本地部署优化；同系列 Bolt E4B 4GB 已于 2026年10月5日开源
- **Nemotron 3.5 Rerank-8B**（2026年10月15日）：多语言+多模态跨编码器重排序模型，可为文本、页面图像（含图表/表格/信息图）与查询的相关性打分，适用于视觉 RAG 流程；文本检索覆盖 34 种语言、图像检索 18 种语言，基于 Ministral 3 8B，OpenMDW-1.1 许可
- **Nemotron-Labs Dory 1.0-4B**（2026年10月16日）：NVIDIA Nemotron-Labs 推出的 4B 循环（latent-recurrent）语言模型，采用归一化 GPT 架构与交错滑动窗口/全注意力层，通过重复应用共享层块在每 token 上投入更多算力以扩展智能，256K 上下文，仅英语，OpenMDW-1.1 许可
- **Content Safety**：多模态、多语言内容安全审核模型，支持标准分类和自定义策略
- **ASR**：可定制的语音识别模型，支持多语言、多领域
- **Nano Omni**：长上下文多模态智能模型，支持文档、音频、视频代理

### Nemotron-Labs Sigma（2026年11月12日）

NVIDIA Nemotron-Labs 推出的连续扩散（continuous diffusion）语言模型家族，对应论文《Large Language Continuous Diffusion Models》（arXiv:2610.02665）：
- 基于 Ministral 风格的 decoder-only Transformer（GQA、SwiGLU、RoPE），加装连续扩散生成头（16 维连续 token 嵌入空间），以并行块方式一次解码多个 token
- 提供 3B 与 8B 两个规模，各有 **base**（预训练）与 **instruct**（指令微调）版本：
  - Sigma-8B / Sigma-3B：base 版本，面向并行解码、蒸馏、轨迹引导等研究，最大上下文 4,096 tokens
  - Sigma-8B-instruct / Sigma-3B-instruct：对话与指令跟随版本，最大上下文 8,192 tokens，使用自带 chat template
- **distill 蒸馏变体**（2026年11月9日 HF 权重上传，官方模型卡发布日期为 2026年11月12日）：`Nemotron-Labs-Sigma-distill-{3B,8B}-nfe{2,4,8,16}`，以 Phased Distribution Matching Distillation（Phased DMD）从同一架构的 MS-SUSReg 教师模型蒸馏，每种变体固定训练 NFE 步数，支持配套的 `-spec` 投机解码版本
- 生成方式：推荐 `ddim` 采样器 + `log_snr` 噪声调度，base 模式每块默认并行解码 32（8B）/64（3B）个 token
- 仅支持英语，授权为 NVIDIA Nemotron Open Model License，支持 Ampere/Blackwell/Hopper/Lovelace 架构
- 官方权重：`nvidia/Nemotron-Labs-Sigma-8B`、`nvidia/Nemotron-Labs-Sigma-8B-instruct`、`nvidia/Nemotron-Labs-Sigma-3B`、`nvidia/Nemotron-Labs-Sigma-3B-instruct` 及 `nvidia/Nemotron-Labs-Sigma-distill-*` 系列

### Nemotron-Labs Cascade-3 / Dory 2.0（2026年12月）🆕

- **Nemotron-Labs Cascade-3-30B-A3B**（`nvidia/Nemotron-Labs-Cascade-3-30B-A3B`，2026年12月18日 HF 发布，仓库初始提交于 12月18日）：约 30B 的 NemotronH MoE 模型（31.58B 总参数、约 3B 激活），52 层（23 Mamba、23 MoE、6 Attention），128 个路由专家 + 1 个共享专家，词表 131,072，配置上下文上限 1,048,576 tokens。基于 `NVIDIA-Nemotron-3-Nano-30B-A3B-Base-BF16` 后训练，采用 Cascade RL 与多领域 on-policy 蒸馏（MOPD），训练环境覆盖近 100 万个软件工程、终端、前端编码、网络安全与 3D 创作任务；支持思考/指令模式，默认在多轮对话中保留此前推理（可截断），适配 mini-swe-agent、Claude Code、OpenCode、OpenHands。基准：SWE Verified 75.7、SWE Multilingual 73.1、SWE Pro V1 59.4、SWE Pro V2 95.3、Terminal Bench 2.1 85.3、CyberGym 74.5、BrowseComp 70.5、Tau3 72.9、AIME26 93.8、LiveCodeBench v6 84.2、GPQA-Diamond 84.8。OpenMDW-1.1 许可。来源：https://huggingface.co/nvidia/Nemotron-Labs-Cascade-3-30B-A3B
- **NVIDIA-Nemotron-Labs-Dory2.0-4B**（`nvidia/NVIDIA-Nemotron-Labs-Dory2.0-4B-BF16` 等，官方模型卡发布日期 2026年12月22日）：4B 循环混合 Gated DeltaProduct（GDP）+ Attention 语言模型（14 输入层、24 循环层、14 输出层），采用 Elastic Latent Recurrence，单个请求可将共享块重复运行最多 4 次以换取更高精度，并支持末轮 KV 缓存与自推测解码。上下文最长 256K（仅英语），预训练 7T tokens（8K 上下文）+ 50B tokens 上下文扩展（256K），SFT 使用 81 个数据集共 4,494,540 条样本与 23 个 RL 环境。基准（K=1 → K=4）：AIME25 74.8→94.6、AIME26 72.8→93.4、SWE-bench Verified 47.1→65.5、GPQA 65.7→75.6、HLE 8.5→15.8、AA-LCR 57.0→73.0、Terminal-Bench 2.1 14.5→30.1、GDPval 651→943。提供 BF16、NVFP4 与 GGUF 版本，OpenMDW-1.1 许可。来源：https://huggingface.co/nvidia/NVIDIA-Nemotron-Labs-Dory2.0-4B-BF16

### Nemotron 3.5 Rerank-1B / Bolt E2B / Alpamayo 2 Edge for Robotics（2026年11月30日 - 12月4日）🆕

- **Nemotron 3.5 Rerank-1B**（`nvidia/Nemotron-3.5-Rerank-1B-BF16`，2026年11月30日 HF 发布，HF 仓库创建于 2026-11-13；2026年11月18日另发布 NVFP4 量化版）：1.55B 多语言+多模态重排序模型，是 Rerank-8B 的轻量版。架构为 Pixtral 视觉编码器 + 双向 Ministral3 语言塔 + 线性打分头，语言模型由 Nemotron-3.5-Rerank-8B 教师蒸馏、再做图文联合训练；文档可为文本、页面图像或两者混合（含图表/表格/信息图），适用于经典 RAG 与 Agentic 视觉 RAG；文本检索覆盖 34 种语言、图像检索 18 种语言，最大上下文 32,768 tokens；OpenMDW-1.1 许可，技术报告 arXiv:2612.02850
- **Nemotron 3.5 Bolt E2B 2GB**（`nvidia/NVIDIA-Nemotron-3.5-Bolt-E2B-BF16` + `-E2B-2GB`，2026年12月4日 HF 发布）：Nemotron 3.5 Bolt 系列最小规模成员，由 Gemma-4-E2B-it 后训练而来。总参数 5B（有效 2B），输入/输出最大 64K tokens，支持思考/非思考（`enable_thinking`）与运行时思考预算；主要面向英语与编程语言（另支持西/法/德/意/日），定位本地语音或设备助手、交互式角色与嵌入式边缘界面；低显存、低首 token 延迟；提供 BF16 全精度与 2GB NVFP4 量化版本，OpenMDW-1.1 许可
- **Alpamayo 2 Edge for Robotics**（`nvidia/Alpamayo2-Edge-Robotics`，官方模型卡发布日期 2026年12月1日）：2.6B 视觉-语言-动作（VLA）模型，用于室内外环境中的具身导航。主干 2.44B（1.95B 语言模型+0.41B 视觉编码器+0.08B 投影器）基于 Cosmos 3 Edge，动作专家 0.2B 采用扩散式动作解码器；输入为相机帧历史与目标（文字指令或目标位置，越野场景另需位姿历史），输出机器人本体坐标系下的 8 个路点，供运动控制器执行，也可用文本回答相机图像相关问题。可作为按具体 embodiment 微调的预训练检查点（仓库含 Habitat 中 R2R-CE/RxR-CE 闭环评测及 Unitree G1 人形机器人微调示例）；代码 Apache 2.0，权重 NVIDIA 非商业研究许可
- 同期未收录的 NVIDIA-Labs 研究资产（`EgoHand-v2-EA`、`NV-KERMT-70M-v2-1`、`asenavln-4b`/ASENA-VLN-4B、`failure-gen-yam-bimanual-inference`，2026年12月2-11日 HF 上传）属于研究/内部组件，非对外发布的独立模型

基于Meta Llama模型优化的版本：
- **Nano 4B**：端侧高精度推理模型
- **Nano VLM**：视觉语言模型
- **RAG**：检索增强生成模型
- **Embed-8B**：多语言嵌入模型，在MTEB排行榜排名第一

### Cosmos 系列

面向物理AI的世界基础模型：
- **Cosmos 3**：首个开放全模态物理AI推理和行动模型
- **Cosmos Predict/Transfer 2.5**：世界基础模型
- **Cosmos Reason 2**：高级物理AI推理
- **Cosmos Policy**：高级机器人控制策略

### Isaac GR00T 系列

人形机器人专用模型：
- **GR00T N1.7**：开放推理VLA（Vision-Language-Action）模型
- 支持从仿真到部署的完整机器人开发流程

### 核心技术特点

1. **混合架构**：Mamba-2 + Transformer MoE，兼顾效率和性能
2. **LatentMoE**：潜在混合专家，最大化计算效率
3. **Multi-Token Prediction**：多token预测，提升推理速度
4. **NVFP4预训练**：原生4位浮点预训练，降低计算成本
5. **开放权重**：所有模型均提供开放权重、开放数据集和可复现训练配方

### 开源策略

NVIDIA采用全面开源策略，提供：
- 模型权重（HuggingFace）
- 训练数据集
- 训练配方和教程
- 交互式演示（Spaces）
- 企业级支持（NVIDIA NIM）
