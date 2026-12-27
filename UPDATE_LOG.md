# ai-model-news

该项目用于整理现在市面上的流行的各个厂家的大模型产品，进行对比。

每个厂家一个md介绍文件，需要介绍公司、及对应的大模型，大模型需要有各版本发布时间、版本特点等。

同时将所有厂家的大模型的发版时间整理到README.md文档中，一览无遗，需要包括公司所在国家、公司名、大模型名称、版本、发版时间。

> ⚠️ **数据说明**：本项目数据截止至 **2026年12月27日**，通过OpenRouter API、各厂商官方文档/GitHub/HuggingFace 与产品官网更新。
>
> **本次更新（12月25日 → 12月27日）新增模型**：
> - **Anthropic**：Claude Opus 5.6 / Claude Sonnet 5.6（12月21日，1M 上下文/128K 输出，知识截止 2026年10月；Opus 5.6 $4/$20、Sonnet 5.6 $2/$10，Adaptive Thinking 始终开启）
> - **OpenAI**：GPT-6.2 Cyber（12月21日，Daybreak Red 授权的网络安全推理模型，1050K，$40/$200）、GPT-Live-1.2（12月18日，全双工语音+实时视频输入，音频 $0.05/分钟、视频 $0.07/分钟）；补录 GPT-6 Cyber（11月5日）、GPT-Image-2.6 Sunburst/Flare（11月4日）、GPT-Live-1.1（11月19日）
> - **Google**：Gemini Helium（12月18日，Hydrogen 继任者，1M，$1.50/$7.50）、Gemini Live 1 / Gemini Live Duplex 1（12月16日，实时音视频对话双模型）、Lyria 4（12月15日 OpenRouter 上架，全长歌曲生成，$0.10/首）、EmbeddingGemma for Biomedicine（12月17日，开放多模态生物医学嵌入模型）；Gemini Helium for cyber 变体于 12月23日 GA（Fairwind 白名单）
> - **Meta**：Muse Glimmer 1.5（12月18日，30B 开放权重多模态，1M+ 上下文，Apache 2.0）、Muse Image 2 / Muse Video 2（12月15日，图像/视频生成）、Muse Realtime Voice（12月17日，低延迟语音到语音，$0.02/分钟）
> - **NVIDIA**：Nemotron-Labs Cascade-3-30B-A3B（12月18日，30B MoE/3B 激活，Agentic 编码，SWE Verified 75.7）、Nemotron-Labs Dory 2.0 4B（12月22日，循环混合 GDP+Attention，256K 上下文）
>
> **状态与退役变更**：
> - **Anthropic**：Claude Opus 4.5（claude-opus-4-5-20251101）于 2026年11月23日弃用，2027年1月22日退役，推荐替代 Opus 5.6 / Opus 5.5；Claude Sonnet 4.5 已于 11月30日退役（推荐替代更新为 Sonnet 5.6）
> - **OpenAI**：GPT-6.3 Astra 知识截止确认为 2026年5月18日（官方模型页）
> - **Google**：Lyria RealTime（lyria-realtime-exp）与 Live Music API 于 2026年12月15日关停
>
> **校验结果**（12月27日复核）：xAI（docs.grok.com 模型与发版日志最新仍为 Grok 4.7，12月无新模型）经复核无新模型。
>
> **本次更新（12月24日 → 12月25日）新增模型**：
> - **小红书**：dots.scribe（12月17日，30B MoE/3B 激活多说话人 ASR + 说话人分离，基于 Qwen3-Omni-30B-A3B-Instruct 微调，Apache 2.0，含 BF16/FP8 权重）、dots.scribe-mini（12月23日，约 2.35B，基于 Qwen3-ASR-1.7B 蒸馏，Apache 2.0）
> - **月之暗面**：Kimi K3.2 Flash（发布日期待确认，官方文档已上线，Kimi 首个 Flash 模型，1M 上下文，原生图像/视频输入，$0.30/$1.20 MTok；API 开放平台暂未开放，需联系销售）
>
> **校验结果**（12月25日复核）：智谱AI（BigModel 发布记录最新仍为 12月2日 GLM-5.4 API 上线）、MiniMax（发版日志最新为 12月11日 MIM）、小米（官网/HuggingFace 仍为 MiMo-V2.6 系列）、百川（开放平台仍主推 M3Plus）经复核无新模型；科大讯飞 WebSocket 文档未变化，星辰 MaaS 模型广场为 JS 渲染未能直连。
>
> **本次更新（12月15日 → 12月24日）新增模型**：
> - **字节跳动**：Doubao-Seedance-2.6 / Doubao-Seedance-2.6-flash（12月15日，Seedance 新一代视频生成模型及轻量版）、Doubao-Seed-2.2-Turbo（12月15日，Seed 系列新一代，通用 Agent/办公/多模态升级）、Doubao-Seed-World-1.0-Preview（12月15日，实时交互世界模型，邀测）、Coze-2.2-Turbo（12月15日，Coze 系列首款企业生产场景模型）；Doubao-Seed-Evolving 于 2026年12月更新新增音频输入（官方未公布精确日）
> - **腾讯混元**：Hy4.1 flash（12月22日，开源权重 220B/11.3B 激活，1M，OSWorld 2.1 74.9%，维持 Hy4 flash 定价 $0.035/$0.1405）、Hy-Image-3.5 正式版（12月17日 TokenHub 新增支持，文生图/图生图标准图+透明图）
>
> **状态与退役变更**：
> - **腾讯混元**：Hy4 随 Hy4.1 flash 发布同步静默更新，缓解过度思考问题并提升 token 效率（价格不变）
>
> **校验结果**（12月24日复核）：DeepSeek（官方更新日志最新仍为 12月14日 V4.1-Flash-1214）、阿里巴巴 Qwen（模型列表/GitHub/HuggingFace/OpenRouter 最新为 12月4日 Qwen4-35B-A3B）、百度千帆（模型列表与模型更新记录均更新至 12月14日）、华为盘古（盘古NLP 产品页仍为 N1/N2/N4 三系列）经复核无新模型。
>
> **本次更新（12月14日 → 12月15日）新增模型**：
> - **DeepSeek**：DeepSeek-V4.1-Flash-1214（12月14日，性能–耗时帕累托改进，并行工具调用缩短端到端耗时，重点强化 Computer Use 长程任务：Terminal Bench 4.1 61.1、OSWorld V2.1 83.3；API 仍为 `deepseek-flash`，价格不变；NVIDIA GPU 与昇腾 950DT 联合训练）
> - **Mistral**：Crashtral（Mistral Crash Dynamics，12月3日，Forged 家族首个物理基础模型，秒级预测整车碰撞结构形变，权重计划 2027年1月开放）、Clipstral（Mistral Multimodal Embed，11月30日，1.24B 开源多模态嵌入，Apache 2.0）、Le Chonk（10月29日，开放权重，agentic coding + 网络安全）
>
> **状态与退役变更**：
> - **xAI**：`grok-build-0.1` 已于 **2026年11月19日** EOL 停止 API 服务（官方 release notes 确认），编程任务改用 Grok 4.7
> - **Mistral**：GLM-5.4 已于 12月2日 day-zero 上架 Mistral Cloud（托管第三方模型，非自研）
>
> **校验结果**（12月15日复核）：OpenAI（12月11日后无新模型，12月14日发布 Skydive 界面为产品非模型）、Anthropic（最新仍为 Fable 5.2，平台更新截至 12月14日，11月30日 Sonnet 4.5 已按计划退役）、Google（12月14日 Gemini Live 升级为产品功能非新模型）、Meta（Muse 系列无新增）、小米、商汤（官网仍为 6.8 Flash Lite / U1.5 Lite）、Kimi（K3.1 Pro）、智谱（GLM-5.4 为最新）、MiniMax（M4/MIM 为最新）、华为盘古、科大讯飞、腾讯混元（TokenHub 12月14日复核 Hy4 preview 已下线）、零一万物、快手经复核无新模型；字节豆包（方舟 12月公告仍为 glm-5-4-261123 / seed-audio-1.5 / seedance-2.5-flash 等，均已收录）。
>
> **本次更新（11月27日 → 12月14日）新增模型**：
> - **OpenAI**：GPT-6.3 Astra（12月11日，首次原生理解音频/视频，持久模式 Persistent mode，1050K/128K，$8/$40）
> - **Google**：Gemini Transcribe Live 1 / Gemini Transcribe 1（12月10日，Gemini Audio 新命名体系语音转写）、Nano Banana 3（12月8日，接替 Nano Banana 2.1，精准图像编辑）、Gemini 4 Live / Gemini 4 Live Translate（12月2日，实时语音，首音频延迟 0.39 秒）
> - **Meta**：Muse Ember 1.1（12月8日，OpenRouter 上架，轻量执行模型，1M 上下文）
> - **NVIDIA**：Nemotron 3.5 Bolt E2B 2GB（12月4日）、Alpamayo 2 Edge for Robotics（12月1日，具身导航 VLA）、Nemotron 3.5 Rerank-1B（11月30日，视觉文档重排序）
> - **阿里巴巴**：Qwen4-35B-A3B（12月4日，Qwen4 首个开源权重，35B/3B 激活，1M 上下文，Apache 2.0）
> - **MiniMax**：MiniMax-M4（12月3日，2.74T/66B 激活开源旗舰，MSA2 稀疏注意力，1M）、MiniMax-Internal-Model（MIM，12月11日，受控访问内部模型）
> - **商汤科技**：SenseNova-Realita V1.0（12月11日，开源实时交互数字人）、MT-Forcing（12月11日，多轮图像编辑）、SenseNova-RoboRSI-9B（11月30日，9B 具身大脑）
> - **美团**：LongCat-AudioDiT2（12月9日，AR 2.5B / NAR 3.5B 扩散 TTS，MIT 开源）
> - **阶跃星辰**：Step 5（11月30日，600B MoE/27B 激活正式版，1M，文本+图片+视频输入）
> - **字节跳动**：Doubao-Seed-Audio-1.5（11月28日，多模态音频生成）
>
> **状态与退役变更**：
> - **智谱AI**：GLM-5.4 模型 API 于 12月2日正式上线（8 元/28 元每百万 tokens）；**蚂蚁集团**：Ling 3.2 Flash 开源权重于 12月7日上传 HuggingFace（MIT）；**Kimi**：OpenRouter `kimi-pro-latest` 为家族别名，非新模型
> - **腾讯混元**：TokenHub 新收录 Hy-MT3-Pro/Plus/Lite（2026年11月25日，Hy-MT2 底层升级更名）、Hy ASR 3.0、Hy-World-2.1、Hy SimulMT（后者几项官方未公布发布日期，仅记入厂商文件）；Hy4 preview 已于 12月7日下线
> - **百度千帆**：12月3日登记 GLM-5.2/5.1、Qwen3.5-397B-A17B/122B-A10B/27B/35B-A3B 将于 12月31日退役；DeepSeek-V4-Flash-0731 已于 12月4日退役
> - **字节豆包**：Seed-Evolving 11月升级；`doubao-seed-2-0-pro-260215` EOS 更正为 2027-01-22
>
> **校验结果**：Anthropic（最新仍为 Fable 5.2 / Mythos 5.2）、DeepSeek、小米、百川、小红书、零一万物、华为盘古、科大讯飞经复核无新模型。xAI（docs.x.ai/x.ai 网络不可达）与 Mistral（官网被屏蔽）本轮未能完成官方复核，列为待确认。
>
> **本次更新（11月19日 → 11月27日）新增模型**：
> - **智谱AI**：GLM-5.4（11月23日，首款 Loop Transformer 架构旗舰，750B 级基座/智能达 2-3T 级，1M 上下文，新增视觉理解与「泛 Coding」，仅向 GLM Coding Plan 开放，API 待安全评估）
> - **阿里巴巴**：Qwen-Audio-3.1-Live / Qwen-Audio-3.1-Captioner（11月23日，实时双工语音对话/新一代音频打标）
> - **商汤科技**：SenseNova-U1.6-8B-MoT（11月24日，18B MoE 开源，原生图像自修正）、SenseNova-RoboRSI-27B 正式版（11月25日，VLA+Code as Policy 双路径，RoboDojo 34.7 超 GPT-6-Astra）
> - **蚂蚁集团**：LingSante 3.1 Air VL（11月26日，百灵医疗视觉语言模型，124B/5.5B 激活，131K，$0.06/$0.18）
> - **Google**：Genie 4（11月19日，Gemini API 交互式实时世界模型，720p 24fps，原生音频，SynthID 水印）
> - **Anthropic**：Claude Mythos 5.2（Fable 5.2 安全验证版，仅限验证计划组织使用，规格定价同 Fable 5.2；发版日期经官方模型页确认为 2026年11月9日，与 Fable 5.2 同日）
> - **腾讯混元**：Hy-MT3-Pro（2026年11月25日，翻译系列升级，8K，定价不变）、HY-3D-3.6（2026年11月27日，3D 生成最新版）
>
> **校验结果**：OpenAI、Meta、xAI、NVIDIA、DeepSeek、月之暗面、MiniMax、字节豆包、华为盘古、科大讯飞、百川、小红书、零一万物、美团、阶跃星辰、快手、Mistral 经复核无新模型；小米 `mimo-v2.6-flash-mopd` 经核实为既有 MOPD 检查点的 API 重新托管，非新发布。
>
> **本次更新（11月11日 → 11月19日）新增模型**：
> - **OpenAI**：GPT-6.2 Astra / Astra Pro / Sol / Sol Pro（11月17日，1050K 上下文/128K 输出，Astra $8/$40、Sol $2/$10，旗舰视觉推理增强）
> - **Google**：Gemini 4 Neon（11月18日，中价位高速模型，1M 上下文，$3/$15）、Gemini 4 Hydrogen（11月12日，高能效主力，$1.50/$7.50）
> - **阿里巴巴**：Qwen4-Max（11月16日，Qwen4 旗舰正式版，文本+图像+视频输入，1M 上下文，$1.425/$4.275）
> - **腾讯混元**：Hy4 flash（11月16日，220B/11.3B 激活，1M 上下文，LatentMoE + N-gram Engram，$0.035/$0.1405）、MovieRoll（11月16日，与北大联合开源的长视频生成框架）
> - **字节跳动**：Seedance 2.5-flash（11月15日，文生视频/多模态参考生视频）、Seedream 5.5（10月28日，文生图，多轮精准编辑 + 原生 RGBA）
> - **美团**：LongCat-Video-Avatar 1.6（11月15日，音频驱动数字人生成，支持 10 分钟以上长视频）
> - **NVIDIA**：Nemotron-Labs Sigma 3B/8B（11月12日，连续扩散语言模型）
> - **科大讯飞**：Spark-X2.6-1.7B（11月10日，1.7B 端侧稠密模型，1M 上下文）
> - **蚂蚁集团**：Ling 3.2 Flash（11月5日，560B/25B 激活原生多模态，1M 上下文）
>
> **本次补录（此前遗漏）**：华为 盘古NLP-NKY-N2-128K / NKY-N2-Reasoner-128K（2026年4月，128K 序列长度）。
>
> **校验结果**：Anthropic、Meta、xAI、DeepSeek、智谱、月之暗面、MiniMax、百度、小米、百川、零一万物、阶跃 经复核无新模型；小红书仅新增 dots.llm1.base 的二次托管（非新模型）；商汤、快手、Mistral 因网络限制本轮未能完全核实，文件保持原样。
>
> **说明**：本轮发版日期优先取自厂商官方文档/发版日志与 GitHub/HuggingFace（OpenRouter 上架日仅作交叉验证）；部分条目（OpenAI GPT-6.2、Google Gemini 4 Hydrogen/Neon）官方文档在本环境被拦截，日期引自 OpenRouter `created` 字段，已在厂商文件中注明。
>
> **本次更新（11月5日 → 11月11日）新增模型**：
> - **蚂蚁集团**：ZoomGain-4B / 9B（11月11日，细粒度视觉感知 VLM，基于 Qwen3.5-4B/9B，附 ZoomGainBench，Apache 2.0）
> - **Google**：Gemini 4 Carbon（11月10日，1M 上下文，$2/$10）、Gemini Omni 1.2 Flash（11月5日，文生视频，$1.50/$9）
> - **百度**：ERNIE-5.5-Flash-Preview（11月10日，280B 基础模型预览版，编码/智能体/深度研究改进）、ERNIE-Light-DT-1.0-Intl（11月10日，基于 GLM+百度稀疏注意力 BSA，$1.13/$3.94）
> - **MiniMax**：H3-Image（11月10日，开源文生图+图片编辑，10 秒生成 4096×4096，Highspeed 变体）
> - **Anthropic**：Claude Fable 5.2（11月9日，1M/128K输出，$8/$40，较 Fable 5.1 降约20%）
> - **Meta**：Muse Ember（11月9日，多模态+推理+代码，1M 上下文，$0.10/$0.50）
>
> **说明**：本轮发版日期取自 OpenRouter `created` 字段与厂商官方博客/发版日志（官方文档 platform.claude.com / ai.google.dev 等被网络策略拦截无法直连）。
>
> **本次更新（10月24日 → 11月5日）新增模型**：
> - **OpenAI**：GPT-6.1 Terra / Terra Pro（10月26日，GPT-6.1 中端档，1050K，$1/$5）
> - **腾讯混元**：Tencent HY4 正式版（11月4日，首次引入视觉理解，1M，$0.417/$1.2505）
> - **商汤科技**：SenseNova-Loop-9B-Preview（10月30日，~9B 循环 Transformer，256K，Apache 2.0）
> - **阿里巴巴**：Wan3.0-Video / Wan3.0-Video-Prime、Qwen-Image-3.0、Qwen3.8-Omni-Flash-Realtime、Qwen-Audio-3.1-TTS-Flash / ASR-Flash（官网在售，发布日期已核实见时间线）
>
> **本次补录（此前遗漏，非本窗口新发布）**：
> - **美团**：LongCat-AudioDiT（2026年3月，1B/3.5B 波形潜空间扩散 TTS，零样本克隆，MIT）
> - **智谱**：GLM-5.3-FlashX-Legal 于 2026-11-02 上架 OpenRouter（1M，$0.37/$1.25），官方发布日仍未单列
>
> **本次日期精确化（2026-11-05，三轮）**：对时间线中未精确到日的条目分三轮核实。第一轮覆盖 2025–2026 年 251 条（151 条确认到日）；第二轮覆盖剩余 198 条（100 条确认到日）；第三轮覆盖剩余 101 条（54 条确认到日）。合计 550 条中 305 条补出具体日期，部分来源为 OpenRouter 上架日、HuggingFace 权重上传日、arXiv 提交日或媒体报道，已在厂商文件中注明；时间线当前 673 条中 627 条精确到日，其余 46 条官方未公布精确日，已标注「（官方未公布精确日）」。第三轮同时更正若干既有错误：Veo 3.1（2026年5月→2025年10月15日）、Gemini Computer Use（2025年12月→2025年10月7日）、Claude Mythos Preview（2025年→2026年4月7日）、Mistral Small/Medium（2024年1月→2023年12月11日）、Baichuan2-192K（2024年1月→2023年10月30日）、SenseNova 5.0（2023年8月→2024年4月23日）、混元 Turbo S（2025年3月→2025年2月27日）；并据官方序列更正华为版本号（未发布盘古4.0，实际为 1.0→2.0→3.0→5.0→5.5）。
>
> **本次日期精确化（2026-12-14）**：对时间线中剩余的 48 条「官方未公布精确日 / 待确认」条目逐条复核官方来源（腾讯云产品动态、火山方舟版本动态、字节 Seed 官方博客、讯飞与百度官方发版说明、build.nvidia.com、mimo.xiaomi.com、docs.cloud.google.com 等）：**23 条补出日期**（其中 14 条纠正了原有错误或矛盾的年份/月份；NVIDIA 的笼统「Llama Nemotron RAG」条目拆分为 4 个具体模型），**剩余 25 条仍无官方精确日期**（另有 Claude Mythos 5.2 发布日期待确认；2026-12-15 网络恢复后再次复查，见下一段）。腾讯 HY-3D-3.1（2026-01-16）、HY-3D-3.6（2026-11-27）、Hy-MT3 系列（2026-11-25）、Hunyuan-lite（2024-04-25）、Hunyuan-Video（2024-12-03，原记 2025年6月）、混元-MoE（2024-09-05，原记 7 月）、混元升级版（2024-04-22）、Hunyuan-turbos-vision（2025-04-07）；字节 Seed-Evolving（2026-06-23）、音频生成 1.0（2026-07-20）、实时语音交互（2025-01-20，原记 2026年）、Doubao-pro 1.5（2025-01-22，原记 2024年12月）；讯飞星火 Pro-128K（2024-07-18）、星火深度推理模型/星火X1（2025-01-15）、星火深度推理X2（2026-02-11，原记 2025年）、科技文献大模型 1.0/2.0（2023-10-24 / 2024-10-24）、讯飞星火Lite（2024-05-22 免费开放）；百度深度搜索（2025-02-13，原记 3月）；小米 MiMo-V2-Omni（2026-03-18，原记 2025年10月）；Google Gemini 3.5 Live Translate（2026年8月，原记 2026年5月）；NVIDIA Llama Nemotron RAG 由笼统系列条目拆为 4 个具体模型并补日期（2026-02-10 / 03-13 / 02-27）；月之暗面 Kimi k1 系列（2024-12-16，原记 2024年11月实为 k0-math 的月份）、Kimi k1.5（2025-01-20，原记 1月19日为仓库创建时间）。同时修正智谱 GLM-Realtime 与文件内不一致的 2026年3月说法（官方发版记录无该条目，保留 2025 年粒度）。
>
> **本次补录（2026-12-15，代理可用后复查）**：网络恢复后新增可用源（HuggingFace、Wikipedia、web.archive.org、platform.claude.com），对 12-14 轮遗留的 27 条再核一遍：
> - **智谱**：GLM-4V-Flash（2024-12-09）、GLM-4-Plus（2024年8月官方稿批次）、GLM-4V（2024-01-16，与 GLM-4 同批）、CogView-4（2025-03-04，模型 ID `CogView-4-250304`）、CogView-3-Flash / CogVideoX-Flash（2024年12月，据官方文档截图/CDN 时间戳推断）、Embedding-3 / Rerank / GLM-4-Long / GLM-4-AirX / GLM-4V-Plus 补充官方可界定范围
> - **MiniMax**：abab 1/2/3/5.5 改用港交所招股书里程碑（2022-04 / 2022-06 完成训练 / 2022-10 完成训练 / 2023-05 上线），Hailuo AI 厘清「助手 App ≤2024-04-13」与「视觉生成平台 2024年8月」两个产品
> - **Anthropic**：Claude Mythos 5.2 官方模型页确认 2026年11月9日（与 Fable 5.2 同一底层模型）
> - **事实性修正**：腾讯「Hunyuan-Video 2.0」经 GitHub/HF/TokenHub 三方复核**不存在**（实为 HunyuanVideo-1.5，2025-11-20 开源），已删除该条目并并入 HY Video 1.5；讯飞**星火V5.0 至今未发布**（官网新闻/接口文档/星辰MaaS 三处均无），条目改为「未发布」占位；豆包「Doubao-pro 2.0」不存在，已替换为官方 `doubao-seed-1-6-250615`（2025年6月）；混元文件内 Seed-1.6 误记的 2025年12月一并更正；Hunyuan-embedding 改记 2024-01-05 官方上线日（2025年7月无任何官方记录）。
>
> **待核对（复核后仍无法确认）**：智谱（GLM-Realtime 无发版条目，仅 SDK 首次提交 2025-01-26 佐证；GLM-4.7-FlashX 无单独发版条目；CogView-3 API 仅知 ≤2024年7月；GLM-4V-Plus 仅知晚于 2024年8月；GLM-4-Long / GLM-4-AirX 仅知 ≤2025年1月；Embedding-3 / Rerank 无发布日）、MiniMax（image-01-live 无官方条目，且 Image-01 官方中英文日期不一致；Hailuo AI 助手 App 无官方日期）。以上保留原粒度并已加注说明。
>
> **经官方渠道确认的退役/下线通知**：
> - **月之暗面**：K2 系列（K2.6 / K2.7 Code 等）自 **2026年10月31日** 起不再向新注册用户提供，计划 **2026年12月底前** 全部退役，迁移至 K3.1 Pro
> - **腾讯 TokenHub**：`hy-image-v3`（Hy-Image-3.0）于 **2026年11月12日** 下线，迁移至 `hy-image-v3.5-preview`；MiMo-V2.5-Pro（10月20日）、GLM-5v-Turbo（10月30日）、DeepSeek-V4-Flash 0731（10月31日）、MiniMax-M2.7（11月17日）
> - **蚂蚁百灵**：Ling-2.6-1T、Ring-2.6-1T、Ling-2.6-flash 于 **2026年11月15日 00:00** 下线，迁移至 Ling-3.1-flash；Ling-2.5-1T / Ring-2.5-1T 已于 9月30日 下线
> - **百度千帆**：2026年10月22日新登记一批 OCR/视觉模型（PaddleOCR-VL、PP-StructureV3、DeepSeek-OCR、Qianfan-OCR、InternVL3-38B、Qwen-Image、Qwen-Image-Edit）于 **2026年11月23日** 退役；ERNIE 3.5 / 4.0 / 4.5-Turbo / 5.0 全系于 **10月29日** 退役
> - **腾讯 TokenHub**：`hy4-preview`（HY4 Preview）于 **2026年12月7日** 下线，迁移至 `hy4`；翻译系列升级为 Hy-MT3-Pro/Plus/Lite（旧参数 hy-mt2-* 仍可调用）
> - **百度千帆**：DeepSeek-V4-Flash-0731 于 **2026年12月4日** 退役，平台推荐替换 DeepSeek-V4.1-Flash-1017
> - **阿里巴巴**：`qwen4-max-preview` 于 **2026年11月25日** 下线，请求自动路由至 Qwen4-Max
> - **科大讯飞星辰MaaS**：1009 批次（10月9日生效）下线 GLM 4.7、Qwen3-235B-A22B、Kimi-K2 系列等第三方模型；DeepSeek-V4-Flash-0731 于 9月30日 调价
> - **MiniMax**：M2.5 / M2.7 系列自 **2026年10月19日** 停止新用户服务，**11月18日** 下线，请求路由至 M3.1-Flash
> - **Mistral**：Voxtral Mini（2025年7月版）于 2026年5月31日 退役；托管的 Z.ai GLM 5.2 于 2026年10月31日 退役；OCR 4.0 / Leanstral 1.5 已于 9月30日 退役
> - **火山方舟第十批**：doubao-seed-2-0-lite/mini-260215 于 **2026年10月22日 14:00** 下线；其余（Seed 2.0 pro、Seedream 4.x 等）11月24日下线
> - **OpenAI**：Whisper / gpt-4o-transcribe 系列于 2027年2月26日关停；gpt-realtime 于 2027年1月20日关停；GPT-4o / 4o mini / 4.1 / 4.1 mini 于 2027年1月14日关停；GPT-5.3-Codex、GPT-5.1、GPT-5.4-Nano 于 2027年4月1日关停
> - **Google**：gemini-3.7-flash → 3.8-flash、gemini-3.5-flash → 3.6-flash；deep-research-pro-preview 于 10月23日关停；gemini-robotics-er-1.6-preview 于 8月31日关停；antigravity-preview-05-2026 于 10月5日关停
> - **DeepSeek**：Search / Fetch API 自 **2026年11月1日** 起计费（每千次5元）
>
> **核查说明**：本轮按美国大厂、中国云厂商、中国新势力、其他厂商四组并行复核（数据源：OpenRouter、各厂商官方文档/GitHub/HuggingFace/发版日志）。10月24日 之后新增上述模型；Anthropic、Google、Meta、xAI、NVIDIA、DeepSeek、百度文心、字节豆包、华为盘古、月之暗面、MiniMax、小米、科大讯飞、百川、小红书、零一万物、阶跃、快手、蚂蚁、Mistral 经复核无新模型。
>
> 部分厂商数据可能仍有遗漏，欢迎补充更新。

## 问题

我发现了一些问题：

1.消息严重滞后，今天是 2026年6月25日，但是最新版的大模型时间是
  2025年5-6月，需要搜索新闻进行内容更新，大模型迭代非常快。

2.需要精确到 具体模型的版本，比如
  Claude 4 Opus，这个就太笼统了，需要精确到 Claude 4 Opus 4.7
  这样。

3.需要特别注明模型的功能属性，比如
  多模型、纯文本模型、文生图、文生视屏、试图、语音模型等。

4.需要注明 模型的参数，启动参数，上下文长度。

5.文档命名规则：国家-公司-该公司经典大模型名称.md，例如：中国-深度求索-DeepSeek.md

6.各个文档里面，除了总览，还需要有该模型的具体的介绍。

7.**发布时间必须精确到天或月**，不能只标注年份或时间范围。
  格式：`YYYY年MM月DD日` 或 `YYYY年MM月`
  正确示例：`2025年8月7日`、`2026年3月`
  错误示例：`2025年`、`2025-2026年`、`2024年下半年`

## 数据更新策略

### 工具限制说明

- `WebSearch` 工具不可靠 — 返回的是模型生成的文本，而非真实搜索结果
- `WebFetch` 工具部分可用 — 访问官方 API 文档通常有效，但很多网站会返回 403 或需要认证
- Fetch MCP 提供的工具进行搜索。
- **解决方案**：优先使用 `WebFetch` 访问各厂商官方 API 文档页面

### 各厂商官方文档地址

| 厂商 | 文档地址 | 状态 |
|------|------|------|
| Anthropic | `platform.claude.com/docs/zh-CN/models/overview` · 英文 `…/docs/en/models/overview` | ✅ 可用，含模型列表/定价/上下文；弃用时间表 `…/docs/zh-CN/about-claude/model-deprecations` |
| OpenAI | `developers.openai.com/api/docs/models` | ✅ 可用，含 GPT-6 系列（`platform.openai.com/docs/models` 已 302 至此） |
| Google Gemini | `docs.cloud.google.com/gemini/platform/models/google-models` | ✅ 可用，含 Gemini 4 Neon/Hydrogen/Carbon/Argon 等型号导航与各型号子页 |
| Meta Llama | `dev.meta.ai/docs/models` | ✅ 可用，含 Muse Wonder 系列、上下文与定价（`llama.com` / `llama.meta.com` 均 302 至此） |
| xAI Grok | `docs.grok.com/developers/models` · 纯文本版 `…/models.md` | ✅ 可用，含 Grok 4.x 上下文/定价/别名规则（`docs.x.ai` 已迁移至此） |
| Mistral | `docs.mistral.ai/models` | ✅ 可用，含模型列表与弃用/退役生命周期 |
| DeepSeek | `api-docs.deepseek.com/zh-cn/quick_start/pricing` · 更新日志 `…/zh-cn/updates` | ✅ 可用，含 DeepSeek-V4.1-Flash-1214 等当前模型 |
| 阿里通义千问 | `help.aliyun.com/zh/model-studio/models` | ✅ 可用，须带浏览器 UA；含 Qwen4-Max / Qwen3.8-Omni-Flash 等 |
| 百度文心 | `cloud.baidu.com/doc/qianfan/s/rmh4stp0j` | ✅ 可用，模型列表含 ERNIE 5.5-Flash-Preview / ERNIE 5.1（页内更新 2026-12-14） |
| 智谱AI | `docs.bigmodel.cn/cn/guide/start/model-overview` · 发版记录 `docs.z.ai/release-notes/new-released` | ✅ 可用，含 GLM 系列全量模型与上线日期 |

> 上表全部地址于 **2026年12月15日** 逐一直连验证（200 且有正文）。其余厂商（腾讯、字节、华为、小米、MiniMax、月之暗面、科大讯飞、百川、零一万物、商汤等）的已验证数据源见 [CLAUDE.md](CLAUDE.md) 的「Official Documentation URLs」表。

### 更新流程

1. 使用 `WebFetch` 访问厂商官方文档
2. 解析模型列表，提取：模型名称、API ID、发布时间、上下文长度、定价、能力
3. 更新对应厂商的 markdown 文件
4. 将新条目添加到 README.md 时间线表
5. 更新本文件顶部的 ⚠️ 数据截止提示
6. 若 `WebFetch` 失败，尝试备选地址（GitHub、Wikipedia、科技新闻网站）
