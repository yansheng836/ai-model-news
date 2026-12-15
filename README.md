# ai-model-news

该项目用于整理现在市面上的流行的各个厂家的大模型产品，进行对比。

每个厂家一个md介绍文件，需要介绍公司、及对应的大模型，大模型需要有各版本发布时间、版本特点等。

同时将所有厂家的大模型的发版时间整理到README.md文档中，一览无遗，需要包括公司所在国家、公司名、大模型名称、版本、发版时间。

> ⚠️ **数据说明**：本项目数据截止至 **2026年12月15日**，通过OpenRouter API、各厂商官方文档/GitHub/HuggingFace 与产品官网更新。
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

## 功能属性图例

| 图例 | 含义 |
|------|------|
| 📝 | 纯文本模型 |
| 🌐 | 多模态模型（文本+图像+音频+视频等） |
| 🖼️ | 文生图模型 |
| 🎬 | 文生视频模型 |
| 👁️ | 视觉理解模型 |
| 🎤 | 语音模型（语音识别/合成） |
| 🧠 | 推理模型（链式思维/深度推理） |
| 💻 | 代码模型 |
| 🖥️ | 计算机操作（Computer Use） |
| 🧊 | 3D生成模型 |

## 各厂家介绍文件

| 厂家 | 文件 | 国家 |
|------|------|------|
| OpenAI | [美国-OpenAI-GPT.md](美国-OpenAI-GPT.md) | 美国 |
| Google DeepMind | [美国-Google-Gemini.md](美国-Google-Gemini.md) | 美国 |
| Anthropic | [美国-Anthropic-Claude.md](美国-Anthropic-Claude.md) | 美国 |
| Meta | [美国-Meta-Llama.md](美国-Meta-Llama.md) | 美国 |
| Mistral AI | [法国-Mistral-Mistral.md](法国-Mistral-Mistral.md) | 法国 |
| xAI | [美国-xAI-Grok.md](美国-xAI-Grok.md) | 美国 |
| NVIDIA | [美国-NVIDIA-Nemotron.md](美国-NVIDIA-Nemotron.md) | 美国 |
| 百度 | [中国-百度-文心.md](中国-百度-文心.md) | 中国 |
| 阿里巴巴 | [中国-阿里巴巴-通义千问.md](中国-阿里巴巴-通义千问.md) | 中国 |
| 字节跳动 | [中国-字节跳动-豆包.md](中国-字节跳动-豆包.md) | 中国 |
| 腾讯 | [中国-腾讯-混元.md](中国-腾讯-混元.md) | 中国 |
| 华为 | [中国-华为-盘古.md](中国-华为-盘古.md) | 中国 |
| 小米 | [中国-小米-MiMo.md](中国-小米-MiMo.md) | 中国 |
| 科大讯飞 | [中国-科大讯飞-星火.md](中国-科大讯飞-星火.md) | 中国 |
| DeepSeek（深度求索） | [中国-深度求索-DeepSeek.md](中国-深度求索-DeepSeek.md) | 中国 |
| 智谱AI | [中国-智谱AI-GLM.md](中国-智谱AI-GLM.md) | 中国 |
| 月之暗面 | [中国-月之暗面-Kimi.md](中国-月之暗面-Kimi.md) | 中国 |
| 零一万物 | [中国-零一万物-Yi.md](中国-零一万物-Yi.md) | 中国 |
| MiniMax | [中国-MiniMax-abab.md](中国-MiniMax-abab.md) | 中国 |
| 百川智能 | [中国-百川智能-Baichuan.md](中国-百川智能-Baichuan.md) | 中国 |
| 商汤科技 | [中国-商汤科技-日日新.md](中国-商汤科技-日日新.md) | 中国 |
| 阶跃星辰 | [中国-阶跃星辰-Step.md](中国-阶跃星辰-Step.md) | 中国 |
| 美团 | [中国-美团-LongCat.md](中国-美团-LongCat.md) | 中国 |
| 蚂蚁集团 | [中国-蚂蚁集团-Ling.md](中国-蚂蚁集团-Ling.md) | 中国 |
| 快手 | [中国-快手-KAT.md](中国-快手-KAT.md) | 中国 |
| 小红书 | [中国-小红书-dots.md](中国-小红书-dots.md) | 中国 |

## 大模型发版时间线总览

> 按发版时间倒序排列，涵盖各厂商主要模型版本。数据来源：各厂商产品官方文档和GitHub/HuggingFace。
>
> **参数规模说明**：OpenAI、Anthropic、Google、xAI、Mistral等主要厂商均未公开模型参数规模，标注为"未公开（厂商未公开）"。已公开参数的模型包括：DeepSeek、阿里巴巴Qwen、NVIDIA Nemotron等。

| 国家 | 公司名 | 大模型名称 | 版本 | 功能属性 | 参数规模 | 上下文 | 发版时间 |
|------|------|------|------|------|------|------|------|
| 中国 | DeepSeek | DeepSeek | DeepSeek-V4.1-Flash-1214（deepseek-v4.1-flash-1214）🆕 | 🌐🧠🖥️ 多模态（图像理解）+推理+电脑操作 | 未公开 | 1M（384K输出） | 2026年12月14日 |
| 中国 | MiniMax | MiniMax | MiniMax-Internal-Model（MIM）🆕 | 🧠 推理（受控访问） | 未公开 | 未公开 | 2026年12月11日 |
| 中国 | 商汤科技 | SenseNova | SenseNova-Realita V1.0（sensenova/SenseNova-Realita-V1.0）🆕 | 🎬🎤 数字人视频生成 | 未公开 | — | 2026年12月11日 |
| 中国 | 商汤科技 | SenseNova | MT-Forcing（sensenova/MT-Forcing）🆕 | 🖼️ 多轮图像编辑 | 18B MoE | 未公开 | 2026年12月11日 |
| 美国 | OpenAI | GPT-6 | GPT-6.3 Astra（gpt-6.3-astra）🆕 | 🌐🧠 多模态+推理 | 未公开（厂商未公开） | 1050K（128K输出） | 2026年12月11日 |
| 美国 | Google | Gemini | Gemini Transcribe Live 1 🆕 | 🎤 语音识别（流式） | 未公开（厂商未公开） | 未公开 | 2026年12月10日 |
| 美国 | Google | Gemini | Gemini Transcribe 1 🆕 | 🎤 语音识别 | 未公开（厂商未公开） | 未公开 | 2026年12月10日 |
| 中国 | 美团 | LongCat | LongCat-AudioDiT2（AR 2.5B / NAR 3.5B）🆕 | 🎤 文生语音 | 2.5B（AR）/ 3.5B（NAR） | — | 2026年12月9日 |
| 美国 | Google | Gemini | Nano Banana 3（gemini-nano-banana-3）🆕 | 🖼️ 文生图/图像编辑 | 未公开（厂商未公开） | 131K | 2026年12月8日 |
| 美国 | Meta | Muse | Muse Ember 1.1 🆕 | 🌐🧠💻 多模态+推理+代码 | 未公开（厂商未公开） | 1,048,576 | 2026年12月8日 |
| 美国 | NVIDIA | Nemotron | Nemotron 3.5 Bolt E2B 2GB 🆕 | 📝🧠 纯文本+推理 | 5B（2B有效）+2GB NVFP4 | 64K | 2026年12月4日 |
| 中国 | 阿里巴巴 | 通义千问 | Qwen4-35B-A3B（qwen4-35b-a3b）🆕 | 🌐🧠💻 多模态+推理+代码 | 35B MoE/3B激活 | 1M（128K输出） | 2026年12月4日 |
| 中国 | MiniMax | MiniMax | MiniMax-M4 🆕 | 🌐🧠💻🖥️ 多模态+推理+代码+计算机操作 | 2.74T MoE（66B激活） | 1M | 2026年12月3日 |
| 法国 | Mistral AI | Crashtral | Crashtral（Mistral Crash Dynamics）🆕 | 🔮 物理基础模型（碰撞动力学） | 未公开 | — | 2026年12月3日 |
| 美国 | Google | Gemini | Gemini 4 Live 🆕 | 🎤🧠 语音+推理 | 未公开（厂商未公开） | 未公开 | 2026年12月2日 |
| 美国 | Google | Gemini | Gemini 4 Live Translate 🆕 | 🎤 语音翻译 | 未公开（厂商未公开） | 未公开 | 2026年12月2日 |
| 美国 | NVIDIA | Alpamayo | Alpamayo 2 Edge for Robotics 🆕 | 🌐🤖 视觉-语言-动作 | 2.6B | 未公开 | 2026年12月1日 |
| 中国 | 商汤科技 | SenseNova | SenseNova-RoboRSI-9B（sensenova/SenseNova-RoboRSI-9B）🆕 | 👁️🧠 视觉理解+具身推理 | 9B（基于Qwen3.5） | 未公开 | 2026年11月30日 |
| 中国 | 阶跃星辰 | Step | Step 5（step-5）🆕 | 🌐🧠💻 多模态+推理+代码 | 600B MoE/27B激活 | 1M（64K输出） | 2026年11月30日 |
| 美国 | NVIDIA | Nemotron | Nemotron 3.5 Rerank-1B 🆕 | 📝 重排序（多语言+多模态） | 1.55B | 32K | 2026年11月30日 |
| 法国 | Mistral AI | Clipstral | Clipstral（Mistral Multimodal Embed）🆕 | 👁️📝 多模态嵌入 | 1.24B | 未公开 | 2026年11月30日 |
| 中国 | 字节跳动 | 豆包 | Doubao-Seed-Audio-1.5（doubao-seed-audio-1-5-261128）🆕 | 🎤 音频生成 | 未公开 | 未公开 | 2026年11月28日 |
| 中国 | 腾讯 | 混元 | HY-3D-3.6（hy-3d-3.6）🆕 | 🧊 3D生成 | — | — | 2026年11月27日（TokenHub 产品动态） |
| 中国 | 蚂蚁集团 | LingSante | LingSante 3.1 Air VL（inclusionai/lingsante-3.1-air-vl）🆕 | 👁️🌐🧠 医学视觉语言+推理 MoE | 124B（5.5B 激活） | 131K | 2026年11月26日 |
| 中国 | 商汤科技 | 日日新 | SenseNova-RoboRSI-27B（sensenova/SenseNova-RoboRSI-27B）🆕 | 👁️🧠 视觉理解+具身推理 | 27B（基于Qwen3.8-27B） | 未公开 | 2026年11月25日 |
| 中国 | 腾讯 | 混元 | Hy-MT3-Pro（hy-mt3-pro）🆕 | 📝 翻译 | 未公开 | 8K（4K输入/4K输出） | 2026年11月25日（TokenHub 产品动态：Hy-MT2 更名 Hy-MT3） |
| 中国 | 商汤科技 | 日日新 | SenseNova-U1.6-8B-MoT（sensenova/SenseNova-U1.6-8B-MoT）🆕 | 🌐🖼️ 多模态+图像生成/编辑/自修正 | 18B MoE | 未公开 | 2026年11月24日 |
| 中国 | 智谱AI | GLM | GLM-5.4 🆕 | 🌐🧠💻 多模态+推理+代码 | 750B级 | 1M（128K输出） | 2026年11月23日 |
| 中国 | 阿里巴巴 | 通义千问 | Qwen-Audio-3.1-Live（qwen-audio-3.1-live）🆕 | 🎤 语音 | 未公开 | — | 2026年11月23日 |
| 中国 | 阿里巴巴 | 通义千问 | Qwen-Audio-3.1-Captioner（qwen-audio-3.1-captioner）🆕 | 🎤 语音 | 未公开 | — | 2026年11月23日 |
| 美国 | Google | Gemini | Genie 4 🆕 | 🎬🌐 文生视频+多模态（世界模型） | 未公开（厂商未公开） | 未公开 | 2026年11月19日 |
| 美国 | Google | Gemini | Gemini 4 Neon（gemini-4-neon）🆕 | 🌐🧠💻 多模态+推理+代码 | 未公开（厂商未公开） | 1,048,576 | 2026年11月18日 |
| 美国 | OpenAI | GPT | GPT-6.2 Astra（gpt-6.2-astra）🆕 | 🌐🧠 多模态+推理 | 未公开（厂商未公开） | 1050K（128K输出） | 2026年11月17日 |
| 美国 | OpenAI | GPT | GPT-6.2 Astra Pro（gpt-6.2-astra-pro）🆕 | 🌐🧠 多模态+推理 | 未公开（厂商未公开） | 1050K（128K输出） | 2026年11月17日 |
| 美国 | OpenAI | GPT | GPT-6.2 Sol（gpt-6.2-sol）🆕 | 🌐🧠 多模态+推理 | 未公开（厂商未公开） | 1050K（128K输出） | 2026年11月17日 |
| 美国 | OpenAI | GPT | GPT-6.2 Sol Pro（gpt-6.2-sol-pro）🆕 | 🌐🧠 多模态+推理 | 未公开（厂商未公开） | 1050K（128K输出） | 2026年11月17日 |
| 中国 | 阿里巴巴 | 通义千问 | Qwen4-Max（qwen4-max）🆕 | 🌐🧠💻🖥️ 多模态（文本+图像+视频）+推理+代码 | 未公开 | 1M（128K输出） | 2026年11月16日 |
| 中国 | 腾讯 | 混元 | Tencent Hy4 flash（hy4-flash）🆕 | 👁️🌐🧠 文本+图像+推理 | 220B（155.5B 主干 + 63.5B Engram） | 1,048,576 | 2026年11月16日 |
| 中国 | 腾讯 | 混元 | MovieRoll（混元+北大）🆕 | 🎬 长视频生成 | 未公开 | — | 2026年11月16日 |
| 中国 | 字节跳动 | 豆包 | Doubao Seedance 2.5-flash（doubao-seedance-2-5-flash-261115）🆕 | 🎬 文生视频 | — | — | 2026年11月15日 |
| 中国 | 美团 | LongCat | LongCat-Video-Avatar 1.6 🆕 | 🎬🎤 音频驱动数字人视频生成 | 未公开 | — | 2026年11月15日 |
| 美国 | NVIDIA | Nemotron | Nemotron-Labs Sigma 3B/8B 🆕 | 📝🧠 纯文本+并行解码 | 3B/8B | 4K（base）/8K（instruct） | 2026年11月12日 |
| 美国 | Google | Gemini | Gemini 4 Hydrogen（gemini-4-hydrogen）🆕 | 🌐🧠💻 多模态+推理+代码 | 未公开（厂商未公开） | 1,048,576 | 2026年11月12日 |
| 中国 | 蚂蚁集团 | Ling | ZoomGain-4B / 9B（inclusionAI/ZoomGain-4B、ZoomGain-9B）🆕 | 👁️🧠 视觉理解+推理 | 4B / 9B（基于Qwen3.5） | 未公开 | 2026年11月11日 |
| 美国 | Google | Gemini | Gemini 4 Carbon（gemini-4-carbon）🆕 | 🌐🧠💻 多模态+推理+代码 | 未公开（厂商未公开） | 1,048,576 | 2026年11月10日 |
| 中国 | 科大讯飞 | 星火 | Spark-X2.6-1.7B（spark-x2.6-1.7b）🆕 | 📝 纯文本 | 1.7B（Dense） | 1M | 2026年11月10日 |
| 中国 | 百度 | 文心 | ERNIE-5.5-Flash-Preview（ernie-5.5-flash-preview）🆕 | 📝🧠 文本+推理 | 280B（激活未公开） | 1M | 2026年11月10日 |
| 中国 | 百度 | 文心 | ERNIE-Light-DT-1.0-Intl（ernie-light-dt-1.0-intl）🆕 | 📝🧠 文本+推理 | 未公开（基于开源GLM） | 1M | 2026年11月10日 |
| 中国 | MiniMax | M系列 | MiniMax H3-Image（MiniMax-H3-Image）🆕 | 🖼️ 文生图+图片编辑 | 未公开（开源，衍生自H3） | — | 2026年11月10日 |
| 美国 | Anthropic | Claude | Claude Fable 5.2（claude-fable-5.2）🆕 | 🌐🧠💻🖥️ 多模态+推理+代码+计算机操作 | 未公开（厂商未公开） | 1M（128K输出） | 2026年11月9日 |
| 美国 | Meta | Muse | Muse Ember（meta/muse-ember）🆕 | 🌐🧠💻 多模态+推理+代码 | 未公开（厂商未公开） | 1,048,576 | 2026年11月9日 |
| 美国 | Anthropic | Claude | Claude Mythos 5.2（claude-mythos-5-2）🆕 | 🌐🖥️🧠 多模态+计算机操作+推理 | 未公开（厂商未公开） | 1M（128K输出） | 2026年11月9日（官方模型页：与 Fable 5.2 同日、同一底层模型） |
| 美国 | Google | Gemini | Gemini Omni 1.2 Flash（gemini-omni-1.2-flash）🆕 | 🎬🌐 文生视频+多模态 | 未公开（厂商未公开） | 131,072 | 2026年11月5日 |
| 中国 | 蚂蚁集团 | Ling | Ling 3.2 Flash（ling-3.2-flash）🆕 | 👁️🌐🧠 原生多模态+推理 MoE | 560B（25B 激活） | 1M | 2026年11月5日 |
| 中国 | 腾讯 | 混元 | Tencent HY4（tencent/hy4）🆕 | 🌐🧠💻 多模态（文本+图像）+推理+代码 | 未公开（预览版 770B MoE/49B 激活） | 1M（64K输出） | 2026年11月4日 |
| 中国 | 商汤科技 | 日日新 | SenseNova-Loop-9B-Preview（sensenova/SenseNova-Loop-9B-Preview）🆕 | 🌐👁️🧠💻 多模态+视觉+推理+代码 | ~9B（推理时~14.6B） | 256K | 2026年10月30日 |
| 法国 | Mistral AI | Le Chonk | Le Chonk 🆕 | 💻🧠 代码+安全（开放权重） | 未公开 | 未公开 | 2026年10月29日 |
| 中国 | 字节跳动 | 豆包 | Doubao Seedream 5.5（doubao-seedream-5-5-261028）🆕 | 🖼️ 文生图+图片编辑 | — | — | 2026年10月28日 |
| 美国 | OpenAI | GPT | GPT-6.1 Terra（gpt-6.1-terra）🆕 | 🌐🧠💻 多模态+推理+代码 | 未公开（厂商未公开） | 1050K（128K输出） | 2026年10月26日 |
| 美国 | OpenAI | GPT | GPT-6.1 Terra Pro（gpt-6.1-terra-pro）🆕 | 🌐🧠💻 多模态+推理+代码 | 未公开（厂商未公开） | 1050K（128K输出） | 2026年10月26日 |
| 中国 | 月之暗面 | Kimi | Kimi K3.1 Pro（kimi-k3.1-pro）🆕 | 🌐🧠💻 多模态+推理+代码 | 3T级（开放权重） | 1M | 2026年10月24日 |
| 中国 | 腾讯 | 混元 | WeVisOne-VL-4B / 2B 🆕 | 👁️ 视觉感知（检测/OCR/分割/抠图） | 4B / 2B | 未公开 | 2026年10月22日 |
| 中国 | 腾讯 | 混元 | Hy-Nomas 🆕 | 🎬 交互式世界/视频生成 | 未公开 | — | 2026年10月21日 |
| 中国 | 科大讯飞 | 星火 | Spark-X2.6-4B（spark-x2.6-4b）🆕 | 📝 纯文本 | 4B Dense | 1M | 2026年10月21日 |
| 中国 | 科大讯飞 | 星火 | Spark-X2.6（spark-x2.6）🆕 | 📝🧠💻 文本+推理+代码 | 293B MoE/30B激活 | 1M | 2026年10月20日 |
| 法国 | Mistral AI | Voxtral | Voxtral 3 系列（Transcribe/Realtime/TTS）🆕 | 🎤 语音识别+合成 | Mini Transcribe 3: 4B | 未公开 | 2026年10月20日 |
| 中国 | MiniMax | M系列 | MiniMax-M3.1-Flash（minimax/minimax-m3.1-flash）🆕 | 📝🌐💻🖥️ 文本+多模态+代码+计算机操作 | 未公开 | 1M | 2026年10月19日 |
| 中国 | 商汤科技 | 日日新 | SenseNova-RoboRSI-27B-Preview（sensenova/sensenova-roborsi-27b-preview）🆕 | 👁️🧠 视觉理解+具身推理 | 27B | 未公开 | 2026年10月19日 |
| 中国 | DeepSeek | DeepSeek | DeepSeek-V4.1-Flash-1017（deepseek-v4.1-flash-1017）🆕 | 🌐🧠 多模态（图像理解）+推理 | 官方未公开 | 1M（384K输出） | 2026年10月17日 |
| 中国 | 腾讯 | 混元 | Qwen3-8B-DSpine-b16 🆕 | 💻 推理加速（投机解码草稿） | 8B（草稿） | 同目标模型 | 2026年10月16日 |
| 中国 | 腾讯 | 混元 | Hy-Memory-30B-A3B 🆕 | 📝 纯文本（记忆读写） | 30B MoE/3B激活 | 未公开 | 2026年10月16日 |
| 美国 | NVIDIA | Nemotron | Nemotron-Labs Dory 1.0-4B 🆕 | 📝🧠 纯文本+推理 | 4B | 256K | 2026年10月16日 |
| 法国 | Mistral AI | Mistral | Timestral 1.0 🆕 | 📝 时序预测（TSFM） | 5M/28M/123M/209M | 32,768时间步 | 2026年10月15日 |
| 美国 | Meta | Muse | Muse Spark Open（muse-spark-open）🆕 | 🌐💻 多模态+编码 | 816B MoE/42B激活 | 1M（约943K输出） | 2026年10月15日 |
| 美国 | NVIDIA | Nemotron | Nemotron 3.5 Super VL（nemotron-3.5-super-vl）🆕 | 🌐👁️ 多模态（文本+图像+视频）+推理 | 120B MoE/12B激活 | 1M（262K输出） | 2026年10月15日 |
| 美国 | NVIDIA | Nemotron | Nemotron 3.5 Rerank-8B 🆕 | 📝 重排序（多语言+多模态） | 8B | 未公开 | 2026年10月15日 |
| 美国 | NVIDIA | Nemotron | Nemotron 3.5 Bolt 74B-A9B 24GB 🆕 | 🌐👁️🧠 多模态（文本+图像+视频）+推理 | 74B MoE/9B激活 | 256K | 2026年10月15日 |
| 中国 | 蚂蚁集团 | Ming | Ming-3.0-asr-tiny（inclusionAI/Ming-3.0-asr-tiny）🆕 | 🎤 语音识别 | 未公开 | 未公开 | 2026年10月14日（HF权重） |
| 中国 | 蚂蚁集团 | Ling | Ling-3.0-flash-UBTree（inclusionAI/Ling-3.0-flash-UBTree）🆕 | 📝 推理加速（投机解码草稿） | 482M | 262K | 2026年10月14日 |
| 中国 | 阶跃星辰 | Step | Step-5-Preview-NVFP4（stepfun-ai/Step-5-Preview-NVFP4）🆕 | 🌐🧠💻 多模态+推理+代码 | 600B MoE/27B激活 | 1M | 2026年10月14日 |
| 中国 | 腾讯 | 混元 | HYDRA-1.5B / 7B 🆕 | 🌐🖼️ 多模态理解+文生图 | 1.5B / 7B | 未公开 | 2026年10月13日（HF权重） |
| 中国 | 科大讯飞 | 星火 | Spark-X2.6-Preview（spark-x2.6-preview）🆕 | 📝💻 文本+代码 | 未公开 | 256K | 2026年10月13日 |
| 美国 | Google | Gemini | Gemini 4 Argon（gemini-4-argon）🆕 | 🌐🧠💻🖥️ 多模态+推理+代码+代理 | 未公开（厂商未公开） | 1,048,576（默认65,536输出） | 2026年10月13日 |
| 美国 | Meta | Muse | Muse Wonder（muse-wonder）🆕 | 🌐🧠 多模态推理 | 未公开（厂商未公开） | 1M（约943K输出） | 2026年10月12日 |
| 中国 | 阿里巴巴 | 通义千问 | Qwen-Audio-3.1-TTS-Flash（qwen-audio-3.1-tts-flash）🆕 | 🎤 语音合成 | 未公开 | — | 2026年10月12日 |
| 中国 | 阿里巴巴 | 通义千问 | Qwen-Image-2.1-Turbo 🆕 | 🖼️ 文生图+图像编辑 | 7B | — | 2026年10月9日 |
| 中国 | 阶跃星辰 | Step | Step 5 Preview（stepfun/step-5-preview）🆕 | 🌐🧠💻 多模态+推理+代码 | 600B MoE/27B激活 | 1M（64K输出） | 2026年10月8日 |
| 美国 | Anthropic | Claude | Claude Haiku 5.5（claude-haiku-5-5）🆕 | 🌐🖥️🧠 多模态+计算机操作+推理 | 未公开（厂商未公开） | 1M（128K输出） | 2026年10月7日 |
| 美国 | Google | Gemini | Nano Banana 2.1（gemini-nano-banana-2.1）🆕 | 🖼️ 文生图 | 未公开（厂商未公开） | 65K | 2026年10月6日 |
| 法国 | Mistral AI | Mistral | Mistral Large 4（mistral-large-4-0）🆕 | 🌐🧠💻 多模态+推理+代码 | 未公开（开放权重） | 1M（256K输出） | 2026年10月6日 |
| 美国 | OpenAI | GPT | GPT-6 Luna Decisions（gpt-6-luna-decisions）🆕 | 🌐 多模态（输出为决策概率） | 未公开（厂商未公开） | 1050K | 2026年10月6日 |
| 中国 | 蚂蚁集团 | Ling | Ling 3.1 Flash（inclusionai/ling-3.1-flash）🆕 | 📝🧠 文本+推理MoE | 560B MoE/25B激活 | 1M | 2026年10月2日（开源权重10月13日） |
| 中国 | 商汤科技 | 日日新 | Looped-DiT-B16 / B32 🆕 | 🖼️ 文生图 | 260M 去噪骨干 | 未公开 | 2026年9月30日 |
| 美国 | OpenAI | GPT | GPT-6.1 Sol / Sol Pro（gpt-6.1-sol / gpt-6.1-sol-pro）🆕 | 🌐🧠💻🖥️ 多模态+推理+代码 | 未公开（厂商未公开） | 1050K（128K输出） | 2026年9月29日 |
| 中国 | 美团 | LongCat | LongCat-DeepResearch 🆕 | 🧠💻 深度研究智能体 | 未公开 | 未公开 | 2026年9月28日（技术报告提交） |
| 中国 | MiniMax | M系列 | MiniMax-M3.1-Flash-Preview 🆕 | 📝🌐💻 文本+多模态+代码 | 未公开 | 1M | 2026年9月27日 |
| 中国 | 智谱AI | GLM | GLM-5.3-Prime（z-ai/glm-5.3-prime）🆕 | 🧠💻 推理+代码 | 未公开 | 1M（128K输出） | 2026年9月23日（⚠️ 仅OpenRouter收录，官方页未列出） |
| 中国 | 阿里巴巴 | 通义千问 | Qwen3.8-Max-Prime（qwen3.8-max-prime）🆕 | 🌐🧠💻 多模态+推理+代码 | 未公开 | 1M | 2026年9月23日 |
| 美国 | Anthropic | Claude | Claude Opus 5.5（claude-opus-5-5）🆕 | 🌐🖥️🧠 多模态+计算机操作+推理 | 未公开（厂商未公开） | 1M（128K输出） | 2026年9月22日 |
| 美国 | OpenAI | GPT | GPT-6 Sol / Sol Pro（gpt-6-sol / gpt-6-sol-pro）🆕 | 🌐🧠💻🖥️ 多模态+推理+代码 | 未公开（厂商未公开） | 1050K（128K输出） | 2026年9月22日 |
| 美国 | OpenAI | GPT | GPT-6 Luna / Luna Pro（gpt-6-luna / gpt-6-luna-pro）🆕 | 🌐🧠🖥️ 多模态+推理 | 未公开（厂商未公开） | 1050K（128K输出） | 2026年9月22日 |
| 美国 | Google | Gemini | Gemini 3.8 Flash TTS / Flash-Lite TTS（gemini-3.8-flash-tts / -lite-tts）🆕 | 🎤 语音合成 | 未公开（厂商未公开） | 未公开 | 2026年9月22日（GA） |
| 中国 | 腾讯 | 混元 | Hy-Image-3.5-preview（hy-image-v3.5-preview）🆕 | 🖼️ 文生图 | — | — | 2026年9月22日 |
| 中国 | 阿里巴巴 | 通义千问 | Qwen3.8-Omni-Flash（qwen3.8-omni-flash）🆕 | 🌐🎤🧠 全模态+推理 | 未公开 | 1M | 2026年9月21日 |
| 中国 | 小米 | MiMo | MiMo-V2.6-Pro（xiaomi/mimo-v2.6-pro）🆕 | 🌐🧠💻 多模态+推理+代码 | 1.02T MoE/42B激活 | 1M | 2026年9月21日 |
| 中国 | 小米 | MiMo | MiMo-V2.6-Flash（xiaomi/mimo-v2.6-flash）🆕 | 🌐🧠💻 多模态+推理+代码 | 309B MoE/15B激活 | 1M | 2026年9月21日 |
| 中国 | 小米 | MiMo | MiMo-V2.6-Pro-UltraSpeed（xiaomi/mimo-v2.6-pro-ultraspeed）🆕 | 🌐🧠💻 多模态+推理+代码 | 1T | 1M | 2026年9月21日 |
| 美国 | xAI | Grok | Grok-4.7（grok-4.7）🆕 | 🌐🧠💻 多模态+推理+代码 | 未公开（厂商未公开） | 500K | 2026年9月21日 |
| 中国 | 阿里巴巴 | 通义千问 | Qwen3.8-Omni-Flash-Realtime（qwen3.8-omni-flash-realtime）🆕 | 🌐🎤 实时全模态 | 未公开 | 未公开 | 2026年9月21日 |
| 中国 | 阿里巴巴 | 通义千问 | Qwen-Audio-3.1-ASR-Flash（qwen-audio-3.1-asr-flash）🆕 | 🎤 语音识别 | 未公开 | — | 2026年9月21日 |
| 中国 | 阿里巴巴 | 通义千问 | Qwen-Image-2.1-PE 🆕 | 🖼️ 文生图+图像编辑 | 7B | — | 2026年9月20日 |
| 中国 | 智谱AI | GLM | GLM-5.3-FlashX（z-ai/glm-5.3-flashx）🆕 | 🌐🧠💻🖥️ 多模态+推理+代码 | 320B MoE/18B激活 | 1M（128K输出） | 2026年9月18日 |
| 中国 | 字节跳动 | 豆包 | Doubao-Seed-2.1-pro（doubao-seed-2-1-pro-260915）🆕 | 🌐🧠💻 多模态+推理+代码 | 未公开 | 1M | 2026年9月15日 |
| 中国 | 字节跳动 | 豆包 | Doubao-Seed-2.1-lite（doubao-seed-2-1-lite-260915）🆕 | 🌐🧠💻 多模态+推理+代码 | 未公开 | 1M | 2026年9月15日 |
| 中国 | 字节跳动 | 豆包 | Seedream 5.0-flash（doubao-seedream-5-0-flash-260915）🆕 | 🖼️ 文生图 | — | — | 2026年9月15日 |
| 美国 | Google | Gemini | Gemini 3.8 Live / Live Extended Thinking（gemini-3.8-live[-extended-thinking]）🆕 | 🎤🌐 语音+多模态（音频到音频） | 未公开（厂商未公开） | 未公开 | 2026年9月15日（GA） |
| 中国 | 阿里巴巴 | 通义千问 | Qwen-Image-2.1 🆕 | 🖼️ 文生图+图像编辑 | 7B | — | 2026年9月14日 |
| 中国 | DeepSeek | DeepSeek | DeepSeek-V4.1-Flash（deepseek-v4.1-flash）🆕 | 🌐🧠 多模态（图像理解）+推理 | 官方未公开 | 1M（384K输出） | 2026年9月10日 |
| 美国 | OpenAI | GPT | GPT-Live 1（gpt-live-1）🆕 | 🎤 语音交互（全双工） | 未公开（厂商未公开） | — | 2026年9月10日（GA） |
| 中国 | 商汤科技 | 日日新 | SenseNova-U1.5-8B-MoT 🆕 | 🌐 多模态 | 18B MoE | 4K（原生） | 2026年9月10日（arXiv提交） |
| 中国 | 腾讯 | 混元 | AuK / AuK-Flash 🆕 | 🎤 语音生成与编辑 | 1.5B | — | 2026年9月9日 |
| 美国 | OpenAI | GPT | GPT-Image-2.5 Sunburst / Flare（gpt-image-2.5-sunburst / -flare）🆕 | 🖼️ 文生图/图像编辑 | 未公开（厂商未公开） | 未公开 | 2026年9月8日 |
| 美国 | OpenAI | GPT | GPT-Rosalind（gpt-rosalind-research）🆕 | 🧠 推理（生命科学） | 未公开（厂商未公开） | 未公开 | 2026年9月8日 |
| 中国 | 科大讯飞 | 星火 | Spark-X2.5 🆕 | 📝🧠💻 文本+推理+代码 | 293B MoE/30B激活 | 256K | 2026年9月7日 |
| 中国 | 科大讯飞 | 星火 | Spark-X2.5-4B 🆕 | 📝 纯文本 | 4B（Dense） | 1M | 2026年9月7日 |
| 中国 | 科大讯飞 | 星火 | Spark-X2.5-1.7B 🆕 | 📝 纯文本 | 1.7B（Dense） | 1M | 2026年9月4日 |
| 中国 | 科大讯飞 | 星火 | Spark-X2-Flash 🆕 | 📝🧠💻 文本+推理+代码 | 30B | 256K | 2026年9月4日 |
| 美国 | OpenAI | GPT | GPT-6 Astra（gpt-6-astra）🆕 | 🌐 多模态 | 未公开（厂商未公开） | 1050K | 2026年9月3日 |
| 美国 | OpenAI | GPT | GPT-6 Astra Pro（gpt-6-astra-pro）🆕 | 🌐🧠 多模态+推理 | 未公开（厂商未公开） | 1050K | 2026年9月3日 |
| 美国 | Google | Gemini | Lyria 3.5（lyria-3.5）🆕 | 🎵 音乐生成 | 未公开（厂商未公开） | — | 2026年9月3日（GA） |
| 美国 | Google | Gemini | Gemini 3.8 Flash（gemini-3.8-flash）🆕 | 🌐👁️🎤 多模态 | 未公开（厂商未公开） | 1M | 2026年9月2日 |
| 美国 | Meta | Muse | Muse Spark 1.3（muse-spark-1.3）🆕 | 🌐👁️🎤🧠 多模态推理 | 未公开 | 1M | 2026年9月2日 |
| 中国 | 阿里巴巴 | 通义千问 | Qwen3.8-Max-0902（qwen3.8-max-0902）🆕 | 🌐🧠 多模态+推理 | 2.4T MoE/95B激活 | 1M | 2026年9月2日 |
| 美国 | Anthropic | Claude | Claude Mythos 5.1（claude-mythos-5-1）🆕 | 🌐🖥️🧠 多模态+计算机操作+推理 | 未公开（厂商未公开） | 1M（128K输出） | 2026年9月1日 |
| 美国 | Anthropic | Claude | Claude Fable 5.1（claude-fable-5.1）🆕 | 🌐🖥️🧠 多模态+计算机操作+推理 | 未公开（厂商未公开） | 1M（128K输出） | 2026年9月1日 |
| 中国 | 腾讯 | 混元 | 混元 HY4 Preview（hy4-preview）🆕 | 📝💻🖥️ 文本+代码+工具调用 | 770B MoE/49B激活 | 1M | 2026年8月28日 |
| 美国 | Google | Gemini | Gemini Omni Flash（gemini-omni-1.1-flash）🆕 | 🎬🌐 文生视频+多模态 | 未公开（厂商未公开） | 未公开 | 2026年8月27日（GA） |
| 中国 | 智谱AI | GLM | GLM-5.3-Flash 🆕 | 🌐🧠💻🖥️ 多模态+推理+代码+代理 | 320B MoE/18B激活 | 1M | 2026年8月26日 |
| 美国 | Google | Gemini | Gemini 3.5 Transcribe / Transcribe Live（gemini-3.5-transcribe[-live]）🆕 | 🎤 语音识别（非流式+流式） | 未公开（厂商未公开） | 未公开 | 2026年8月26日（GA） |
| 中国 | 阿里巴巴 | 通义千问 | Qwen3.8-Flash（qwen3.8-flash）🆕 | 🌐🧠💻🖥️ 多模态+推理+代码 | 未公开 | 1M | 2026年8月26日 |
| 中国 | 阿里巴巴 | 通义千问 | Qwen3.8-Flash-Next（Qwen/Qwen3.8-Flash-Next）🆕 | 👁️🌐 视觉+多模态（Qwen4架构预览） | 未公开 | 未公开 | 2026年8月24日（HF开源） |
| 中国 | 阿里巴巴 | 通义千问 | Wan3.0-Video-Prime 🆕 | 🎬 文生视频 | — | — | 2026年8月20日 |
| 中国 | 智谱AI | GLM | GLM-5.3 🆕 | 🧠💻 推理+代码 | 未公开 | 1M | 2026年8月18日 |
| 美国 | Google | Gemini | Gemini 3.5 Live Translate（Preview） | 🎤 | 未公开 | 未公开 | 2026年8月（官方模型页 Version 元数据） |
| 中国 | 阿里巴巴 | 通义千问 | Qwen3.8-27B 🆕 | 👁️🌐 视觉+多模态 | 27B | 262K | 2026年8月14日 |
| 美国 | Google | Gemini | Gemini 3.7 Flash 🆕 | 🌐🧠💻🖥️ 多模态+推理+代码+代理 | 未公开（厂商未公开） | 1M | 2026年8月14日 |
| 中国 | 阿里巴巴 | 通义千问 | Qwen3.8-2.4T-A95B 🆕 | 🌐🧠💻 多模态+推理+代码 | 2.4T MoE/95B激活 | 1M | 2026年8月13日 |
| 中国 | DeepSeek | DeepSeek | DeepSeek-V4-Pro-0813（deepseek-v4-pro-0813）🆕 | 📝 纯文本 | 862B MoE | 1M（384K输出） | 2026年8月12日（⚠️ 9月14日退役计划已被官方撤回，继续提供服务） |
| 美国 | xAI | Grok | Grok-4.6 🆕 | 🌐🧠💻 多模态+推理+代码 | 未公开（厂商未公开） | 500K | 2026年8月12日 |
| 美国 | NVIDIA | Nemotron | Nemotron 3.5 Lightning 🆕 | 📝🧠 纯文本+推理 | 30B MoE/3B激活 | 1M | 2026年8月11日 |
| 美国 | Meta | Muse | Muse Glimmer 30B 🆕 | 🌐 多模态 | 30B | 131K | 2026年8月10日 |
| 中国 | 小红书 | dots | dots3-note-preview 🆕 | 📝🧠 文本+推理MoE | 280B MoE/16B激活 | 512K | 2026年8月9日 |
| 中国 | 商汤科技 | 日日新 | SenseNova 6.8 Flash-Lite 🆕 | 🌐 多模态智能体 | 未公开 | 未公开 | 2026年8月9日 |
| 美国 | OpenAI | GPT | GPT-5.6 Cyber（gpt-5.6-cyber）🆕 | 🧠 推理（网络安全/红队） | 未公开（厂商未公开） | 未公开 | 2026年8月7日 |
| 美国 | Meta | Muse | Muse Spark 1.2 🆕 | 🌐📝👁️🎤 多模态推理 | 未公开 | 1M | 2026年8月6日 |
| 中国 | 阿里巴巴 | 通义千问 | Wan3.0-Video（wan3.0-video）🆕 | 🎬 文生视频 | — | — | 2026年8月6日 |
| 法国 | Mistral AI | Mistral | Shieldstral 1.0 🆕 | 👁️📝 内容安全+文本 | 3B | 未公开 | 2026年8月4日 |
| 中国 | 阿里巴巴 | 通义千问 | Qwen-Image-3.0（qwen-image-3）🆕 | 🖼️ 文生图 | — | — | 2026年8月4日 |
| 中国 | 腾讯 | 混元 | Hy-ASR-3.0-Preview（hy-asr-3.0-preview）🆕 | 🎤 语音识别 | — | — | 2026年8月4日 |
| 中国 | 阿里巴巴 | 通义千问 | Qwen3.8-Max 🆕 | 🌐🧠💻 多模态+推理+代码 | 未公开 | 1M | 2026年8月3日 |
| 中国 | MiniMax | M系列 | MiniMax H3 🆕 | 🎬🌐 全模态视频 | 33B | — | 2026年7月31日 |
| 中国 | DeepSeek | DeepSeek | DeepSeek-V4-Flash-0731 🆕 | 📝 纯文本 | 158B MoE | 1M（384K输出） | 2026年7月31日 |
| 中国 | 美团 | LongCat | LongCat-Flash-Lite-Sparse 🆕 | 📝 纯文本 | 69B MoE/约3B激活 | 1M | 2026年7月31日 |
| 美国 | OpenAI | GPT | GPT-Transcribe / GPT-Live-Transcribe（gpt-transcribe / gpt-live-transcribe）🆕 | 🎤 语音识别（文件+实时流式） | — | — | 2026年7月28日 |
| 美国 | Anthropic | Claude | Claude Opus 5（claude-opus-5）🆕 | 🌐🖥️🧠 多模态+计算机操作+推理 | 未公开（厂商未公开） | 1M | 2026年7月24日 |
| 美国 | Anthropic | Claude | Claude Opus 5 Fast（claude-opus-5-fast-20260723）🆕 | 🌐🖥️🧠 多模态+推理 | 未公开 | 1M（128K输出） | 2026年7月24日（⚠️ 2x定价版） |
| 中国 | 快手 | KAT | KAT-Coder-V2.5-Dev 🆕 | 💻🧠 代码+推理MoE | MoE（开源版） | 256K | 2026年7月23日 |
| 美国 | Anthropic | Claude | Claude Opus 5（claude-opus-5-20260723）🆕 | 🌐🖥️🧠 多模态+推理+代码 | 未公开（厂商未公开） | 1M（128K输出） | 2026年7月23日 |
| 中国 | 蚂蚁集团 | Ling | Ling 3.0 Flash（inclusionai/ling-3.0-flash）🆕 | 📝 纯文本MoE | 124B MoE/5.1B激活 | 262K | 2026年7月23日 |
| 美国 | Google | Gemini | Gemini 3.6 Flash 🆕 | 🌐🧠💻 多模态+推理+代码 | 未公开 | 1M | 2026年7月21日 |
| 美国 | Google | Gemini | Gemini 3.5 Flash Lite 🆕 | 🌐🧠💻 多模态+推理+代码 | 未公开 | 1M | 2026年7月21日 |
| 中国 | 阿里巴巴 | 通义千问 | Qwen 3.7 Flash 🆕 | 👁️🌐 视觉理解+多模态 | 未公开 | 1M | 2026年7月21日 |
| 中国 | 字节跳动 | 豆包 | Doubao-音频生成-1.0（doubao-seed-audio-1-0） | 🎤 | — | — | 2026年7月20日（Seed 官方博客） |
| 法国 | Mistral AI | OCR | OCR 4.1（v4.1）🆕 | 👁️ 文档OCR | 未公开 | 未公开 | 2026年7月16日 |
| 中国 | MiniMax | music | MiniMax-Music3 🆕 | 🎵 音乐生成 | 2B | — | 2026年7月16日 |
| 中国 | 月之暗面 | Kimi | Kimi K3 🆕 | 🌐🧠💻 多模态+推理+代码 | 2.8T（开源权重） | 1M | 2026年7月16日 |
| 美国 | Meta | Muse | Muse Spark 1.1 🆕 | 🌐📝👁️🎤 多模态推理 | 未公开 | 1M | 2026年7月16日 |
| 中国 | 快手 | KAT | KAT-Coder-Pro V2.5 🆕 | 💻🧠🖥️ 代码+推理+智能体 | 未公开（MoE） | 256K | 2026年7月10日 |
| 美国 | OpenAI | GPT | GPT-5.6 Sol / Sol Pro 🆕 | 🌐🧠💻 多模态+推理+代码 | 未公开 | 1050K | 2026年7月9日 |
| 美国 | OpenAI | GPT | GPT-5.6 Terra / Terra Pro 🆕 | 🌐🧠💻 多模态+推理+代码 | 未公开 | 1050K | 2026年7月9日 |
| 美国 | OpenAI | GPT | GPT-5.6 Luna / Luna Pro 🆕 | 🌐🧠 多模态+推理 | 未公开 | 1050K | 2026年7月9日 |
| 美国 | xAI | Grok | Grok-4.5 🆕 | 🌐🧠💻 多模态+推理+代码 | 未公开（厂商未公开） | 500K | 2026年7月8日 |
| 中国 | 腾讯 | 混元 | HunyuanOCR-1.5 🆕 | 👁️ 文档OCR | 未公开 | 128K | 2026年7月7日 |
| 中国 | 腾讯 | 混元 | HY3 🆕 | 🌐🧠💻 多模态+推理+代码 | 295B MoE/21B激活 | 262K | 2026年7月6日 |
| 美国 | OpenAI | GPT | GPT-Realtime-2.1 / 2.1 Mini（gpt-realtime-2.1[-mini]）🆕 | 🎤🧠 语音+推理 | 未公开 | 未公开 | 2026年7月6日 |
| 法国 | Mistral AI | Leanstral | Leanstral 1.5（labs-leanstral-1-5）🆕 | 📝 文本 | 未公开 | 未公开 | 2026年7月2日 |
| 中国 | 美团 | LongCat | LongCat-2.0 🆕 | 📝🧠💻 文本+推理+代码 | 1.6T MoE/48B激活 | 1M（256K输出） | 2026年6月30日（⚠️ 2026年7月20日上线OpenRouter） |
| 美国 | Anthropic | Claude | Claude Sonnet 5（claude-sonnet-5）🆕 | 🌐🖥️🧠 | 未公开 | 1M | 2026年6月30日 |
| 美国 | Google | Gemini | Gemini 3.1 Flash Lite Image（Nano Banana 2 Lite）🆕 | 🖼️ | 未公开 | 65K | 2026年6月30日 |
| 中国 | 字节跳动 | 豆包 | Seedance 2.5（doubao-seedance-2-5-260628）🆕 | 🎬 文生视频 | — | — | 2026年6月28日 |
| 中国 | 字节跳动 | 豆包 | Seedream 5.0-pro（doubao-seedream-5-0-pro-260628）🆕 | 🖼️ 文生图 | — | — | 2026年6月28日 |
| 中国 | 字节跳动 | 豆包 | Doubao-Seed-2.1-turbo（doubao-seed-2-1-turbo-260628） | 🌐🧠💻 多模态+推理+代码 | 未公开 | 未公开 | 2026年6月28日（模型ID后缀260628） |
| 中国 | 字节跳动 | 豆包 | Doubao-Seed-Character | 📝 | 未公开 | 未公开 | 2026年6月28日 |
| 法国 | Mistral AI | OCR | OCR 4 | 👁️ | — | — | 2026年6月23日（⚠️ 2026年9月30日已退役，替代为OCR 4.1） |
| 中国 | 字节跳动 | 豆包 | Doubao-Seed-Evolving | 🧠💻 | 未公开 | 1M | 2026年6月23日（火山方舟版本动态「全新 Seed 模型首发」） |
| 中国 | 智谱AI | GLM | GLM-5.2 | 📝 | 未公开 | 1M（128K输出） | 2026年6月16日 |
| 中国 | 月之暗面 | Kimi | Kimi K2.7 Code HighSpeed | 💻🧠 | 未公开 | 256K | 2026年6月16日 |
| 中国 | 月之暗面 | Kimi | Kimi K2.7 Code | 💻🧠 | 未公开 | 256K | 2026年6月16日 |
| 美国 | xAI | Grok | grok-imagine-video-1.5 | 🎬 | — | — | 2026年6月16日 |
| 中国 | 商汤科技 | 日日新 | SenseNova-U1-8B-MoT-Interleaved | 🌐 | 18B MoE | 未公开 | 2026年6月10日 |
| 美国 | Anthropic | Claude | Claude Fable 5（claude-fable-5） | 🌐🖥️ | 未公开 | 1M | 2026年6月9日（⚠️ 6月12日曾短暂暂停，已恢复） |
| 美国 | Anthropic | Claude | Claude Mythos 5（claude-mythos-5） | 🌐🖥️ | 未公开 | 1M | 2026年6月9日（⚠️ 6月12日曾短暂暂停，已恢复） |
| 中国 | 小米 | MiMo | MiMo-V2.5-Pro-UltraSpeed | 📝🧠 | 1T | 未公开 | 2026年6月8日 |
| 美国 | NVIDIA | Nemotron | Nemotron 3.5 Content Safety | 📝🌐 | 4B | 未公开 | 2026年6月4日（OpenRouter上架日） |
| 美国 | NVIDIA | Nemotron | Nemotron 3 Ultra（550B/55B） | 📝🧠 | 550B MoE/55B激活 | 1M | 2026年6月4日 |
| 中国 | 阿里巴巴 | 通义千问 | qwen3.7-plus | 🌐🧠 | 未公开 | 1M | 2026年6月3日 |
| 中国 | MiniMax | M系列 | MiniMax-M3.0 | 📝🌐💻 | 427B MoE/23B激活 | 1M | 2026年5月31日 |
| 美国 | Anthropic | Claude | Claude Opus 4.8（claude-opus-4-8） | 🌐🖥️ | 未公开 | 1M | 2026年5月28日 |
| 中国 | 阶跃星辰 | Step | Step 3.7 Flash | 🌐🧠💻 | 196B MoE/11B激活 | 256K | 2026年5月28日 |
| 美国 | Google | Gemini | Gemini 3 Pro Image / 3.1 Flash Image | 🖼️ | — | 65K/131K | 2026年5月28日 |
| 中国 | 阿里巴巴 | 通义千问 | qwen3.7-max | 🌐🧠💻 | 未公开 | 1M | 2026年5月21日 |
| 中国 | 阿里巴巴 | 通义千问 | Qwen-Image-Bench | 👁️📝 | 27B | 未公开 | 2026年5月21日（HF权重上传日） |
| 美国 | xAI | Grok | Grok Build 0.1 | 💻🧠 | 未公开 | 256K | 2026年5月20日（⚠️ 2026年11月19日 EOL 停止 API 服务） |
| 美国 | Google | Gemini | Gemini 3.5 Flash（Stable） | 🌐🧠💻🖥️ | 未公开 | 未公开 | 2026年5月19日 |
| 美国 | Google | Gemini | Gemini 3.1 Pro（Preview） | 🌐🧠💻🖥️ | 未公开 | 未公开 | 2026年5月19日 |
| 中国 | 腾讯 | 混元 | Hy-MT2-7B | 📝 翻译 | 7B | 4K | 2026年5月19日 |
| 中国 | 腾讯 | 混元 | Hy-MT2-1.8B | 📝 翻译 | 1.8B | 4K | 2026年5月19日 |
| 美国 | Google | Gemini | Gemini 3.1 Flash-Lite（Stable） | 🌐🧠 | 未公开 | 未公开 | 2026年5月19日 |
| 中国 | 阿里巴巴 | 通义千问 | Qwen3.5-LiveTranslate | 🎤 | — | — | 2026年5月19日 |
| 美国 | Google | Gemini | Antigravity Agent（Preview） | 🧠💻🌐 | 未公开 | 未公开 | 2026年5月19日 |
| 美国 | NVIDIA | Nemotron | Nemotron 3.5 ASR | 🎤 | 未公开 | 未公开 | 2026年5月15日（HF权重上传日） |
| 美国 | xAI | Grok | 旧版Grok模型 | 📝 | — | — | 🔄 2026年5月15日退役 |
| 中国 | 腾讯 | 混元 | Hy-MT2-30B-A3B | 📝 翻译 | 30B MoE/3B激活 | 4K | 2026年5月14日 |
| 中国 | 商汤科技 | 日日新 | SenseNova-U1-A3B-MoT | 🌐 | 39B MoE | 未公开 | 2026年5月10日 |
| 中国 | 百度 | 文心一言 | ERNIE 5.1 | 📝 | 未公开 | 32K/128K | 2026年5月9日 |
| 中国 | 商汤科技 | 日日新 | SenseNova U1 Fast | 🌐 多模态理解+生成 | 未公开 | 未公开 | 2026年5月8日 |
| 中国 | 商汤科技 | 日日新 | SenseNova-U1-8B-MoT-LoRAs | 🌐 | 18B MoE | 未公开 | 2026年5月6日 |
| 美国 | OpenAI | GPT-Realtime | GPT-Realtime-2 / 1.5 / Translate / mini | 🎤 | — | — | 2026年5月6日 |
| 美国 | OpenAI | GPT-Realtime | GPT-Realtime-Whisper | 🎤 | — | — | 2026年5月6日 |
| 法国 | Mistral AI | Mistral | Mistral Medium 3.5 | 🌐🧠💻🖥️ | 未公开 | 未公开 | 2026年4月30日（OpenRouter上架日） |
| 中国 | 蚂蚁集团 | Ling | Ling-2.6-1T（inclusionAI/Ling-2.6-1T）🆕 | 📝🧠 文本+推理MoE | 1T MoE | 262K | 2026年4月29日 |
| 中国 | 腾讯 | 混元 | HY Image 3.0 Plus | 🖼️ | — | — | 2026年4月29日 |
| 中国 | 蚂蚁集团 | Ling | Ling-2.6-flash（inclusionAI/Ling-2.6-flash）🆕 | 📝🧠 文本+推理MoE | 104B MoE/7.4B激活 | 262K | 2026年4月28日 |
| 中国 | 小米 | MiMo | MiMo-V2.5-Pro | 📝🧠 | 1.02T MoE/42B激活 | 1M | 2026年4月27日 |
| 中国 | 小米 | MiMo | MiMo-V2.5-Pro-Base | 📝 | 1.02T MoE | 256K | 2026年4月27日 |
| 中国 | 小米 | MiMo | MiMo-V2.5-Base | 📝 | 310B MoE | 1M | 2026年4月27日 |
| 中国 | 小米 | MiMo | MiMo-V2.5 | 📝🧠 | 310B MoE/15B激活 | 1M | 2026年4月27日 |
| 中国 | 阿里巴巴 | 通义千问 | qwen3.6-max-preview | 🌐🧠 | 未公开 | 262K | 2026年4月27日 |
| 中国 | 阿里巴巴 | 通义千问 | qwen3.6-flash | 🌐🧠 | 未公开 | 1M | 2026年4月27日 |
| 中国 | 商汤科技 | 日日新 | SenseNova-U1-8B-MoT | 🌐 | 18B MoE | 未公开 | 2026年4月27日 |
| 美国 | OpenAI | GPT | GPT-5.5-pro | 🌐🧠🖥️ | 未公开 | 1050K | 2026年4月24日 |
| 美国 | OpenAI | GPT | GPT-5.5（gpt-5.5） | 🌐🧠🖥️ | 未公开 | 1050K | 2026年4月23日 |
| 中国 | 腾讯 | 混元 | HY3-Preview | 🌐🧠💻 | 295B MoE/21B激活 | 192K输入/128K输出 | 2026年4月23日 |
| 中国 | DeepSeek | DeepSeek | DeepSeek-V4-Pro | 📝 | 862B MoE | 1M（384K输出） | 2026年4月23日 |
| 中国 | DeepSeek | DeepSeek | DeepSeek-V4-Flash | 📝 | 158B MoE | 1M（384K输出） | 2026年4月23日 |
| 中国 | 阿里巴巴 | 通义千问 | qwen-image-2.0-pro | 🖼️ | — | — | 2026年4月23日 |
| 中国 | 商汤科技 | 日日新 | SenseNova 6.7 Flash-Lite | 🌐 智能体 | 未公开 | 未公开 | 2026年4月23日 |
| 中国 | DeepSeek | DeepSeek | DeepSeek-V4-Pro-Base | 📝 | 1.6T MoE | 未公开 | 2026年4月22日（HF权重上传日） |
| 中国 | DeepSeek | DeepSeek | DeepSeek-V4-Flash-Base | 📝 | 292B MoE | 未公开 | 2026年4月22日（HF权重上传日） |
| 美国 | OpenAI | GPT | GPT-5.4-image-2 | 🌐🖼️ | 未公开 | 272K | 2026年4月21日 |
| 美国 | Google | Gemini | Deep Research（Preview） | 🧠🌐 | 未公开 | 未公开 | 2026年4月21日 |
| 美国 | Google | Gemini | Deep Research Max（Preview） | 🧠🌐 | — | — | 2026年4月21日 |
| 美国 | NVIDIA | Nemotron | Nemotron 3 Nano Omni | 🌐🎤 | 未公开 | 1M | 2026年4月20日（HF权重上传日） |
| 中国 | 月之暗面 | Kimi | Kimi K2.6 | 📝🧠 | 未公开 | 256K | 2026年4月20日 |
| 美国 | xAI | Grok | Grok-4.3 | 🌐🧠💻 | 未公开 | 1M | 2026年4月17日 |
| 美国 | Anthropic | Claude | Claude Opus 4.7（claude-opus-4-7） | 🌐🖥️ | 未公开 | 1M | 2026年4月16日 |
| 美国 | Google | Gemini | Gemini 3.1 Flash TTS（Preview） | 🎤 | 未公开 | 未公开 | 2026年4月15日 |
| 中国 | 华为 | 盘古 | 盘古NLP-NKY-N2-128K（V3.1.35.1） | 📝 纯文本 | 百亿级（N2系列） | 128K | 2026年4月 |
| 中国 | 华为 | 盘古 | 盘古NLP-NKY-N2-Reasoner-128K（V3.0.1.1.1） | 📝🧠 文本+推理 | 百亿级（N2系列） | 128K | 2026年4月 |
| 美国 | Google | Gemini | Gemini Robotics-ER 1.6（Preview） | 🤖 | — | — | 2026年4月14日 |
| 中国 | MiniMax | music | music-2.6 | 🎵 | — | — | 2026年4月10日 |
| 中国 | 商汤科技 | 日日新 | SenseNova-SI-1.3-Qwen3-VL-8B | 👁️📝 | 9B | 未公开 | 2026年4月10日 |
| 中国 | MiniMax | music | music-cover | 🎵 | — | — | 2026年4月10日 |
| 美国 | Meta | Muse | Muse Spark | 🌐 | 未公开 | 未公开 | 2026年4月8日 |
| 中国 | 智谱AI | GLM | GLM-5.1 | 📝 | 未公开 | 200K（128K输出） | 2026年4月7日 |
| 美国 | Anthropic | Claude | Claude Mythos Preview | 🌐🖥️ | 未公开 | 200K | 2026年4月7日（⚠️ **2026年6月30日已退役**） |
| 美国 | Google | Gemma | Gemma 4（26B-A4B / 31B） | 📝 | 26B MoE/31B | 262K | 2026年4月3日 / 4月2日（OpenRouter上架日） |
| 中国 | 阿里巴巴 | 万相 | Wan2.7-I2V | 🎬 | — | — | 2026年4月3日 |
| 中国 | 阿里巴巴 | 万相 | Wan2.7-R2V | 🎬 | — | — | 2026年4月3日 |
| 中国 | 阿里巴巴 | 通义千问 | qwen3.6-plus | 🌐🧠 | 未公开 | 1M | 2026年4月2日 |
| 中国 | 智谱AI | GLM | GLM-5V-Turbo | 👁️📝 | 未公开 | 200K | 2026年4月1日 |
| 中国 | 阿里巴巴 | 万相 | Wan2.7-Image | 🖼️ | — | — | 2026年4月1日 |
| 美国 | xAI | Grok | Grok-4.20 Beta | 🌐🧠💻 | 未公开 | 2M | 2026年3月31日（OpenRouter上架日） |
| 美国 | xAI | Grok | Grok-4.20 Multi-Agent | 🌐🧠💻🖥️ | 未公开 | 2M | 2026年3月31日（OpenRouter上架日） |
| 美国 | Google | Lyria | Lyria 3 Pro（Preview） | 🎵 | — | — | 2026年3月30日（OpenRouter上架日） |
| 中国 | 美团 | LongCat | LongCat-AudioDiT（1B / 3.5B）🆕 | 🎤 文生语音（TTS） | 1B / 3.5B | — | 2026年3月30日 |
| 中国 | 阿里巴巴 | 通义千问 | Qwen3.5-Omni-Flash | 🌐🎤 | 未公开 | 未公开 | 2026年3月30日 |
| 中国 | 字节跳动 | 豆包 | Seed3D-2.0 | 🧊 3D生成 | — | — | 2026年3月28日 |
| 中国 | 快手 | KAT | KAT-Coder-Pro V2 🆕 | 💻🧠🖥️ 代码+推理+智能体 | 未公开（MoE） | 256K | 2026年3月27日 |
| 美国 | Google | Gemini | Gemini 3.1 Flash Live（Preview） | 🎤🌐 | 未公开 | 未公开 | 2026年3月26日 |
| 中国 | 阿里巴巴 | 通义千问 | qwen3.5-omni-plus | 🌐🎤 | 未公开 | 未公开 | 2026年3月26日 |
| 中国 | 商汤科技 | 日日新 | SenseNova-SI-1.5-8B | 👁️📝 | 8B | 未公开 | 2026年3月26日 |
| 中国 | 商汤科技 | 日日新 | SenseNova-SI-1.5-InternVL3-8B | 👁️📝 视觉+文本 | 8B | 未公开 | 2026年3月26日 |
| 中国 | 商汤科技 | 日日新 | SenseNova-SI-1.4-InternVL3-8B | 👁️📝 视觉+文本 | 8B | 未公开 | 2026年3月24日 |
| 法国 | Mistral AI | Voxtral | Voxtral TTS | 🎤 | 未公开 | 未公开 | 2026年3月23日 |
| 中国 | 小红书 | dots | dots.mocr 🆕 | 👁️ 多语言文档OCR | 未公开 | 未公开 | 2026年3月19日 |
| 美国 | NVIDIA | Nemotron | Diffusion Language Models | 📝 | 未公开 | 未公开 | 2026年3月18日（HF权重上传日，Nemotron-Labs-Diffusion-8B） |
| 中国 | MiniMax | M系列 | MiniMax-M2.7 | 📝 | 未公开 | 未公开 | 2026年3月18日 |
| 中国 | MiniMax | M系列 | MiniMax-M2.7-highspeed | 📝 | 未公开 | 未公开 | 2026年3月18日 |
| 中国 | 小米 | MiMo | MiMo-V2-Omni | 🌐 | 未公开 | 未公开 | 2026年3月18日（小米 MiMo 官网博客） |
| 美国 | OpenAI | GPT | GPT-5.4 mini（gpt-5.4-mini） | 🌐🧠🖥️ | 未公开 | 400K | 2026年3月17日 |
| 美国 | OpenAI | GPT | GPT-5.4 nano | 🌐 | 未公开 | 未公开 | 2026年3月17日 |
| 法国 | Mistral AI | Mistral | Mistral Small 4 | 📝🧠💻 | 未公开 | 未公开 | 2026年3月16日（OpenRouter上架日） |
| 法国 | Mistral AI | Leanstral | Leanstral | 📝 | 未公开 | 未公开 | 2026年3月16日（⚠️ 2026年6月30日已退役） |
| 中国 | 智谱AI | GLM | GLM-5-Turbo | 📝 | 未公开 | 262K（128K输出） | 2026年3月15日 |
| 美国 | NVIDIA | Nemotron | Llama Nemotron Rerank VL 1B v2（llama-nemotron-rerank-vl-1b-v2） | 📝 多模态重排序（RAG） | 1B | — | 2026年3月13日（build.nvidia.com Release Date；HF 权重 2025-12-18） |
| 法国 | Mistral AI | Mistral | Mistral Moderation 2 | 📝 | 未公开 | 128K | 2026年3月12日 |
| 美国 | Google | Gemini | Gemini Embedding 2 | 📝 | — | — | 2026年3月10日 |
| 美国 | NVIDIA | Nemotron | Cosmos 3 | 🌐🤖 | 未公开 | 未公开 | 2026年3月10日（HF权重上传日） |
| 美国 | NVIDIA | Nemotron | Nemotron 3 Super（120B/12B） | 📝🧠 | 120B MoE/12B激活 | 1M | 2026年3月10日（HF权重上传日） |
| 中国 | 阿里巴巴 | 通义千问 | Qwen3.5-9B | 📝 | 9B | 262K | 2026年3月10日 |
| 美国 | NVIDIA | Nemotron | Nemotron 3 Nano 4B | 📝🧠 | 4B | 未公开 | 2026年3月7日（HF权重上传日） |
| 美国 | OpenAI | GPT | GPT-5.4-pro | 🌐🧠🖥️ | 未公开 | 1050K | 2026年3月5日 |
| 美国 | OpenAI | GPT | GPT-5.4（gpt-5.4） | 🌐🧠🖥️ | 未公开 | 1050K | 2026年3月5日 |
| 中国 | 阿里巴巴 | 通义千问 | Fun-ASR-Realtime | 🎤 | 未公开 | — | 2026年3月5日 |
| 中国 | 阿里巴巴 | 通义千问 | Qwen3.5-2B | 📝 纯文本 | 2B | 262K | 2026年2月28日（HF权重上传日） |
| 美国 | NVIDIA | Nemotron | Llama Nemotron Embed 1B v2（llama-nemotron-embed-1b-v2） | 📝 文本向量（RAG） | 1B | — | 2026年2月27日（build.nvidia.com Release Date） |
| 美国 | NVIDIA | Nemotron | Llama Nemotron Rerank 1B v2（llama-nemotron-rerank-1b-v2） | 📝 文本重排序（RAG） | 1B | — | 2026年2月27日（build.nvidia.com Release Date） |
| 美国 | NVIDIA | Nemotron | Isaac GR00T N1.7 | 🤖 | 未公开 | 未公开 | 2026年2月25日（HF权重上传日） |
| 中国 | 商汤科技 | 日日新 | ConsistCompose-BAGEL-7B-MoT | 🌐 | 15B MoE | 未公开 | 2026年2月25日 |
| 中国 | 阿里巴巴 | 通义千问 | Qwen3.5-122b-a10b | 📝 | 122B MoE/10B激活 | 262K | 2026年2月25日 |
| 中国 | 阿里巴巴 | 通义千问 | Qwen3.5-27B | 📝 | 27B | 262K | 2026年2月25日 |
| 中国 | 阿里巴巴 | 通义千问 | Qwen3.5-35B-A3B | 📝 | 35B MoE/3B激活 | 262K | 2026年2月25日 |
| 美国 | OpenAI | GPT | GPT-5.3-chat / GPT-5.3-codex | 🌐🧠💻 | 未公开 | 128K/400K | 2026年2月24日 |
| 美国 | Anthropic | Claude | Claude Sonnet 4.6（claude-sonnet-4-6） | 🌐🧠🖥️ | 未公开 | 1M | 2026年2月17日 |
| 中国 | 阿里巴巴 | 通义千问 | Qwen3.5-397b-a17b | 📝 | 397B MoE/17B激活 | 256K | 2026年2月16日 |
| 中国 | 字节跳动 | 豆包 | Doubao Seed 2.0 | 🌐🧠 | 未公开 | 未公开 | 2026年2月14日 |
| 中国 | 阿里巴巴 | 通义千问 | WebWorld-32B | 📝 | 32B | 未公开 | 2026年2月13日（HF权重上传日） |
| 中国 | 阿里巴巴 | 通义千问 | WebWorld-14B | 📝 纯文本 | 14B | 未公开 | 2026年2月13日（HF权重上传日） |
| 中国 | MiniMax | M系列 | MiniMax-M2.5 / M2.5-Lightning | 📝 | 未公开 | 未公开 | 2026年2月12日（OpenRouter上架日） |
| 中国 | 智谱AI | GLM | GLM-5 | 📝 | 未公开 | 200K（128K输出） | 2026年2月12日 |
| 中国 | 蚂蚁集团 | Ling | Ling-2.5-1T 🆕 | 📝🧠💻 文本+推理+代码MoE | 1T MoE/63B激活 | 256K→1M | 2026年2月11日 |
| 中国 | 腾讯 | 混元 | HY-Vision-2.0-instruct | 👁️📝 | 406B MoE/32B激活 | 28K输入/16K输出 | 2026年2月11日 |
| 中国 | 科大讯飞 | 星火 | 星火深度推理X2 | 🧠 | 未公开 | 未公开 | 2026年2月11日 |
| 中国 | 阿里巴巴 | 通义千问 | Qwen3-TTS | 🎤 | — | — | 2026年2月10日 |
| 美国 | NVIDIA | Nemotron | Llama Nemotron Embed VL 1B v2（llama-nemotron-embed-vl-1b-v2） | 📝 多模态向量（RAG） | 1B | — | 2026年2月10日（build.nvidia.com Release Date；HF 权重 2025-12-18） |
| 中国 | 百川智能 | Baichuan | Baichuan-M3-235B | 📝 | 235B | 32K | 2026年2月9日 |
| 法国 | Mistral AI | Voxtral | Voxtral Mini Transcribe 2 | 🎤 | 未公开 | 未公开 | 2026年2月4日 |
| 法国 | Mistral AI | Voxtral | Voxtral Mini Transcribe Realtime | 🎤 | 未公开 | 未公开 | 2026年2月4日 |
| 美国 | Anthropic | Claude | Claude Opus 4.6（claude-opus-4-6） | 🌐🧠🖥️ | 未公开 | 1M | 2026年2月4日 |
| 美国 | Anthropic | Claude | Claude Opus 4.6/4.7/4.8 Fast | 🌐🧠🖥️ | 未公开 | 1M | 2026年2月4日 |
| 中国 | 智谱AI | GLM | GLM-OCR | 👁️ | 未公开 | — | 2026年2月3日 |
| 中国 | 字节跳动 | 豆包 | Seedream 5.0-lite | 🖼️ | — | — | 2026年1月28日 |
| 中国 | 字节跳动 | 豆包 | Seedance 2.0 系列 | 🎬 | — | — | 2026年1月28日 |
| 美国 | xAI | Grok | grok-imagine-image / video | 🖼️🎬 | — | — | 2026年1月28日 |
| 中国 | DeepSeek | DeepSeek | DeepSeek-OCR-2 | 👁️📝 | 3B | — | 2026年1月27日 |
| 中国 | 月之暗面 | Kimi | Kimi K2.5 | 📝🧠👁️ | 1T MoE/32B激活 | 256K | 2026年1月27日 |
| 中国 | 腾讯 | 混元 | HY Image 3.0 Instruct | 🖼️ | — | — | 2026年1月26日 |
| 中国 | 阿里巴巴 | 通义千问 | Qwen3-VL-Plus | 👁️🧠 | 未公开 | 未公开 | 2026年1月26日 |
| 中国 | MiniMax | Speech | Speech-2.8-HD | 🎤 | — | — | 2026年1月23日 |
| 中国 | MiniMax | Speech | Speech-2.8-Turbo | 🎤 | — | — | 2026年1月23日 |
| 中国 | 百川智能 | Baichuan | M3Plus 🆕 | 📝 循证医疗 | 未公开 | 未公开 | 2026年1月22日 |
| 中国 | 百川智能 | Baichuan | M3Plus | 📝 | 未公开 | 未公开 | 2026年1月22日 |
| 中国 | 智谱AI | GLM | GLM-4.7-Flash | 📝 | 未公开 | 200K（128K输出） | 2026年1月19日 |
| 美国 | OpenAI | GPT | GPT-Audio / GPT-Audio-mini | 🎤 | — | 128K | 2026年1月19日 |
| 美国 | NVIDIA | Nemotron | Earth-2 | 🌐 | 未公开 | 未公开 | 2026年1月16日（HF权重上传日） |
| 中国 | 腾讯 | 混元 | HY-3D-3.1 🆕 | 🧊 3D生成 | — | — | 2026年1月16日（混元生3D 产品动态） |
| 中国 | 智谱AI | GLM | GLM-4.7-FlashX | 📝 | 未公开 | 200K（128K输出） | 2026年1月（官方未公布精确日） |
| 中国 | 智谱AI | GLM | GLM-Image | 🖼️ | — | — | 2026年1月14日 |
| 中国 | 商汤科技 | 日日新 | SenseNova-SI-1.3-InternVL3-8B | 👁️📝 视觉+文本 | 8B | 未公开 | 2026年1月8日 |
| 中国 | 智谱AI | GLM | GLM-4.7 | 📝 | 未公开 | 200K（128K输出） | 2025年12月22日 |
| 中国 | MiniMax | M系列 | MiniMax-M2.1 / M2.1-highspeed | 📝 | 未公开 | 未公开 | 2025年12月22日 |
| 法国 | Mistral AI | OCR | OCR 3 | 👁️ | 未公开 | 未公开 | 2025年12月18日 |
| 美国 | Google | Gemini | Gemini 3 Flash（Preview） | 🌐🧠 | 未公开 | 未公开 | 2025年12月17日（OpenRouter上架日） |
| 中国 | 腾讯 | 混元 | Tencent HY Vision 1.5 Instruct | 👁️📝 | 未公开 | 未公开 | 2025年12月17日（腾讯云官方） |
| 中国 | 阿里巴巴 | 万相 | Wan2.6-T2I | 🖼️ | — | — | 2025年12月15日 |
| 美国 | NVIDIA | Nemotron | Cosmos Policy | 🤖 | 未公开 | 未公开 | 2025年12月14日（HF权重上传日） |
| 美国 | NVIDIA | Nemotron | Nemotron 3 Nano（30B/3B） | 📝🧠 | 30B MoE/3B激活 | 1M | 2025年12月14日（OpenRouter上架日） |
| 美国 | NVIDIA | Nemotron | Cosmos Reason 2 | 🧠🤖 | 未公开 | 未公开 | 2025年12月12日（HF权重上传日） |
| 中国 | 智谱AI | GLM | GLM-TTS | 🎤 | — | — | 2025年12月11日 |
| 中国 | 智谱AI | GLM | GLM-TTS-Clone | 🎤 | — | — | 2025年12月11日 |
| 美国 | OpenAI | GPT | GPT-5.2 / GPT-5.2-pro / GPT-5.2-codex | 🌐🧠🖥️ | 未公开 | 400K | 2025年12月10日 |
| 中国 | 智谱AI | GLM | GLM-ASR-2512 | 🎤 | — | — | 2025年12月10日 |
| 法国 | Mistral AI | Mistral | Devstral 2 | 💻 | 未公开 | 未公开 | 2025年12月9日（OpenRouter上架日） |
| 中国 | 智谱AI | GLM | GLM-4.6V | 👁️📝 | 未公开 | 128K | 2025年12月8日 |
| 中国 | 智谱AI | GLM | GLM-4.6V-Flash | 👁️📝 | 未公开 | 未公开 | 2025年12月8日 |
| 中国 | 腾讯 | 混元 | Tencent HY 2.0 Think | 🧠 | 未公开 | 128K | 2025年12月5日 |
| 中国 | 腾讯 | 混元 | Tencent HY 2.0 Instruct | 📝 | 未公开 | 128K | 2025年12月5日 |
| 法国 | Mistral AI | Mistral | Ministral 3（3B/8B/14B） | 📝🌐 | 3B/8B/14B | 未公开 | 2025年12月2日（OpenRouter上架日） |
| 法国 | Mistral AI | Mistral | Mistral Large 3 | 🌐 | 未公开 | 未公开 | 2025年12月1日（OpenRouter上架日） |
| 中国 | DeepSeek | DeepSeek | DeepSeek-V3.2 | 📝 | 685B MoE | 160K | 2025年12月1日 |
| 中国 | DeepSeek | DeepSeek | DeepSeek-V3.2-Speciale | 📝 | 685B MoE | 未公开 | 2025年12月1日 |
| 中国 | 字节跳动 | 豆包 | Seedream 4.0-5.0 | 🖼️ | — | — | 2025年11月28日 |
| 中国 | 阿里巴巴 | 通义千问 | Qwen3-TTS-Flash | 🎤 | — | — | 2025年11月27日 |
| 中国 | DeepSeek | DeepSeek | DeepSeek-Math-V2 | 📝🧠 | 685B MoE | 未公开 | 2025年11月27日 |
| 中国 | 腾讯 | 混元 | HY-OCR | 👁️ | 1B | 16K | 2025年11月25日 |
| 中国 | 腾讯 | 混元 | HY Video 1.5 I2V | 🎬 | — | — | 2025年11月20日（GitHub 开源发布；API/TokenHub 上架 11月21日） |
| 中国 | 腾讯 | 混元 | HY Video 1.5 T2V | 🎬 | 8.3B | — | 2025年11月20日（GitHub 开源发布；API/TokenHub 上架 11月21日） |
| 美国 | xAI | Grok | Grok-4.1 / 4.1 Fast | 🌐🧠 | 未公开 | 1M/2M | 2025年11月17日（4.1 Fast 为 11月19日） |
| 中国 | 百度 | 文心一言 | ERNIE-5.0 | 🌐🧠 | 未公开 | 119K（64K输入+64K输出） | 2025年11月13日 |
| 美国 | OpenAI | GPT | GPT-5.1 / GPT-5.1-codex / GPT-5.1-codex-max | 🌐🧠🖥️ | 未公开 | 400K | 2025年11月13日 |
| 中国 | 百度 | 文心一言 | ERNIE-5.0-Thinking-Preview | 🌐🧠 | 未公开 | 119K（64K输出） | 2025年11月13日 |
| 中国 | 阿里巴巴 | 通义千问 | Qwen-MT-Flash | 📝 | 未公开 | 未公开 | 2025年11月6日 |
| 中国 | 月之暗面 | Kimi | Kimi-K2-Thinking | 🧠 | 未公开 | 256K | 2025年11月6日 |
| 中国 | 月之暗面 | Kimi | K2 Thinking | 🧠 | 未公开 | 256K | 2025年11月6日 |
| 美国 | Anthropic | Claude | Claude Opus 4.5（claude-opus-4-5-20251101） | 🌐🧠🖥️ | 未公开 | 200K | 2025年11月1日 |
| 中国 | 月之暗面 | Kimi | Kimi-Linear | 📝 | 48B MoE/3B激活 | 未公开 | 2025年10月29日 |
| 中国 | MiniMax | Speech | Speech-2.6-HD / Speech-2.6-Turbo | 🎤 | — | — | 2025年10月29日 |
| 美国 | OpenAI | GPT-OSS | GPT-OSS-Safeguard-20B | 📝 | 20B | 131K | 2025年10月29日 |
| 中国 | MiniMax | Hailuo | Hailuo 2.3 / 2.3 Fast | 🎬 | — | — | 2025年10月28日 |
| 中国 | MiniMax | M系列 | MiniMax-M2 | 📝 | 未公开 | 未公开 | 2025年10月27日 |
| 中国 | 阿里巴巴 | 通义千问 | qwen3-vl-32b-instruct / 30b-a3b / 8b | 👁️📝 | 32B/30B MoE/8B | 262K/256K | 2025年10月21日 |
| 中国 | DeepSeek | DeepSeek | DeepSeek-OCR | 👁️📝 | 3B | — | 2025年10月17日 |
| 美国 | Google | Veo | Veo 3.1（Preview） | 🎬 | — | — | 2025年10月15日 |
| 美国 | OpenAI | GPT Image | GPT Image 2 | 🖼️ | — | — | 2025年10月14日 |
| 美国 | OpenAI | GPT | GPT-5-codex / GPT-5-image / GPT-5-image-mini | 🌐🧠🖥️ | 未公开 | 400K | 2025年10月14日 |
| 中国 | 腾讯 | 混元 | Hunyuan-translation | 📝 纯文本（翻译） | 未公开 | 未公开 | 2025年10月14日（腾讯云官方） |
| 中国 | 快手 | KAT | KAT-Dev-72B-Exp 🆕 | 💻🧠 代码+推理 | 72B（Dense） | 128K | 2025年10月10日 |
| 美国 | Google | Gemini | Computer Use（Preview） | 🖥️ | 未公开 | 未公开 | 2025年10月7日 |
| 美国 | Google | Imagen | Nano Banana / Nano Banana Pro | 🖼️ | — | — | 2025年10月7日 / 2025年11月20日（OpenRouter上架日） |
| 美国 | Google | Gemini | Gemini 2.5 Flash Image | 🖼️ | — | 32K | 2025年10月7日（OpenRouter上架日） |
| 美国 | NVIDIA | Nemotron | Llama-Embed-Nemotron-8B | 📝 | 8B | — | 2025年10月7日（HF权重上传日） |
| 美国 | Anthropic | Claude | Claude Haiku 4.5（claude-haiku-4-5-20251001） | 🌐🧠 | 未公开 | 200K | 2025年10月1日 |
| 中国 | 智谱AI | GLM | GLM-4.6 | 📝 纯文本 | 未公开 | 200K（128K输出） | 2025年9月30日 |
| 美国 | Anthropic | Claude | Claude Sonnet 4.5（claude-sonnet-4-5-20250929） | 🌐🧠🖥️ | 未公开 | 1M | 2025年9月29日 |
| 中国 | 腾讯 | 混元 | Hunyuan-role-latest | 📝 | 未公开 | 未公开 | 2025年9月24日（腾讯云官方） |
| 中国 | 阿里巴巴 | 通义千问 | qwen3-vl-235b-a22b-instruct | 👁️📝 | 235B MoE/22B激活 | 262K | 2025年9月23日 |
| 中国 | 小米 | MiMo | MiMo-Audio-7B | 🎤 | 8B | 未公开 | 2025年9月19日 |
| 美国 | xAI | Grok | Grok-4 Fast | 🌐🧠 | 未公开 | 2M | 2025年9月19日 |
| 中国 | 腾讯 | 混元 | Hunyuan-t1-vision | 👁️📝 | 未公开 | 未公开 | 2025年9月16日（腾讯云官方） |
| 中国 | 腾讯 | 混元 | HY-Vision1.5-Thinking | 👁️🧠 | 560B MoE/56B激活 | 16K输入/24K输出 | 2025年9月16日 |
| 中国 | 腾讯 | 混元 | Hunyuan-3D v3.0 系列 | 🧊 3D生成 | — | — | 2025年9月16日 |
| 中国 | 快手 | KAT | KAT-Dev 🆕 | 💻🧠 代码+推理 | 32B（Dense） | 128K | 2025年9月15日 |
| 法国 | Mistral AI | Magistral | Magistral Medium 1.2 / Small 1.2 | 🧠 | 未公开 | 未公开 | 2025年9月12日（HF权重上传日） |
| 中国 | 百度 | 文心一言 | ERNIE X1.1 Preview | 🧠 | 未公开 | 64K | 2025年9月9日 |
| 中国 | 月之暗面 | Kimi | Kimi-K2-Instruct-0905 | 🧠 | 1T MoE/32B激活 | 256K | 2025年9月9日 |
| 美国 | xAI | Grok | Grok Code Fast 1 | 💻🧠 | 未公开 | 未公开 | 2025年8月28日 |
| 中国 | 腾讯 | 混元 | Hunyuan-large-role | 📝 纯文本（角色扮演） | 未公开 | 未公开 | 2025年8月22日 |
| 中国 | DeepSeek | DeepSeek | DeepSeek-V3.1 / V3.1-Terminus | 📝 | 未公开 | 160K | 2025年8月21日 |
| 法国 | Mistral AI | Mistral | Mistral Medium 3.1 | 🌐🧠💻 | 未公开 | 未公开 | 2025年8月13日（OpenRouter上架日） |
| 中国 | 百川智能 | Baichuan | Baichuan-M2-32B | 📝 | 33B | 未公开 | 2025年8月11日 |
| 美国 | OpenAI | GPT | GPT-5-pro / GPT-5-mini / GPT-5-nano | 🌐🧠🖥️ | 未公开 | 400K | 2025年8月7日 |
| 美国 | OpenAI | GPT | GPT-5 | 🌐🧠🖥️ | 未公开 | 未公开 | 2025年8月7日 |
| 中国 | 阿里巴巴 | 通义千问 | Qwen3-4B-Instruct-2507 | 📝 纯文本（非思考） | 4B | 128K | 2025年8月6日 |
| 中国 | 阿里巴巴 | 通义千问 | Qwen3-4B-Thinking-2507 | 🧠 推理（思考） | 4B | 128K | 2025年8月6日 |
| 中国 | 小红书 | dots | dots.vlm1 🆕 | 🌐👁️ 多模态视觉语言 | MoE | 160K | 2025年8月5日 |
| 美国 | Anthropic | Claude | Claude Opus 4.1（claude-opus-4-1-20250805） | 🌐🧠🖥️ | 未公开 | 200K | 2025年8月5日（⏰ **2026年8月5日退役 - 仅剩11天**，⚠️ 已弃用） |
| 美国 | OpenAI | GPT-OSS | GPT-OSS-120B / GPT-OSS-20B | 📝 | 120B/20B | 131K | 2025年8月5日 |
| 法国 | Mistral AI | Codestral | Codestral（代码补全） | 💻 | 未公开 | 未公开 | 2025年8月1日（OpenRouter上架日） |
| 中国 | 阿里巴巴 | 通义千问 | Qwen3-30B-A3B-Thinking-2507 | 🧠 推理（思考） | 30B MoE/3B激活 | 256K（可扩展至1M） | 2025年7月31日 |
| 中国 | 小红书 | dots | dots.ocr 🆕 | 👁️ 文档OCR/版面解析 | 1.7B | 未公开 | 2025年7月30日 |
| 中国 | 阿里巴巴 | 通义千问 | Qwen3-30B-A3B-Instruct-2507 / Thinking-2507 | 📝🧠 | 30B MoE/3B激活 | 256K | 2025年7月29日 |
| 中国 | 腾讯 | 混元 | Hunyuan-turbos-vision-video | 👁️📝 视觉+文本（视频输入） | 未公开 | 未公开 | 2025年7月28日（腾讯云官方） |
| 中国 | 智谱AI | GLM | GLM-4.5-AirX | 📝 | 未公开 | 128K（96K输出） | 2025年7月28日 |
| 中国 | 智谱AI | GLM | GLM-4.5-Air | 📝 纯文本 | 未公开 | 128K（96K输出） | 2025年7月28日 |
| 中国 | 智谱AI | GLM | GLM-4.5-Flash | 📝🧠 | 未公开 | 未公开 | 2025年7月28日 |
| 中国 | 阿里巴巴 | 通义千问 | Qwen3-235B-A22B-Thinking-2507 | 🧠 | 235B MoE/22B激活 | 256K | 2025年7月25日 |
| 美国 | NVIDIA | Nemotron | Cosmos Predict 2.5 / Transfer 2.5 | 🌐🤖 | 未公开 | 未公开 | 2025年7月23日（Predict 2.5）/ 7月18日（Transfer 2.5）（HF权重上传日） |
| 中国 | 阿里巴巴 | 通义千问 | qwen3-coder / qwen3-coder-plus / flash / next | 💻 | 未公开 | 1M/262K | 2025年7月23日（qwen3-coder 首发） |
| 美国 | Google | Gemini | Gemini 2.5 Flash-Lite | 🌐🧠 | 未公开 | 未公开 | 2025年7月22日（OpenRouter上架日） |
| 中国 | 阿里巴巴 | 通义千问 | Qwen3-235B-A22B-Instruct-2507 | 📝 | 235B MoE/22B激活 | 256K | 2025年7月21日 |
| 中国 | 快手 | KAT | KAT-V1-40B 🆕 | 💻🧠 代码+推理 | 40B（Dense） | 128K | 2025年7月20日 |
| 法国 | Mistral AI | Magistral | Magistral Medium 1.1 / Small 1.1 | 🧠 | 未公开 | 未公开 | 2025年7月18日（HF权重上传日） |
| 中国 | 智谱AI | GLM | CogVideoX-3 | 🎬 | — | — | 2025年7月15日 |
| 美国 | NVIDIA | Nemotron | OpenReasoning-Nemotron | 🧠 | 未公开 | 未公开 | 2025年7月15日（HF权重上传日） |
| 中国 | 月之暗面 | Kimi | Kimi k2 | 🧠 | 1T MoE/32B激活 | 未公开 | 2025年7月11日 |
| 美国 | xAI | Grok | Grok-4 / 4 Heavy | 🌐🧠💻 | 未公开 | 1M | 2025年7月9日 |
| 中国 | 智谱AI | GLM | GLM-4.1V-Thinking-FlashX | 👁️🧠 | 未公开 | 64K | 2025年7月2日 |
| 中国 | 智谱AI | GLM | GLM-4.1V-9B-Thinking | 👁️🧠 | 9B | 未公开 | 2025年7月2日 |
| 中国 | 智谱AI | GLM | GLM-4.1V-Thinking-Flash | 👁️🧠 | 未公开 | 64K | 2025年7月2日 |
| 法国 | Mistral AI | Voxtral | Voxtral Small / Mini Transcribe / Mini | 🎤 | 未公开 | 未公开 | 2025年7月1日（HF权重上传日） |
| 中国 | 百度 | 文心一言 | ERNIE-4.5-VL-424B-A47B | 👁️📝 | 424B MoE/47B激活 | 131K | 2025年6月30日 |
| 中国 | 百度 | 文心一言 | ERNIE-4.5-VL-28B-A3B | 👁️🧠 视觉+推理 | 28B MoE/3B激活 | 32K | 2025年6月29日 |
| 中国 | 百度 | 文心一言 | ERNIE-4.5-0.3B | 📝 | 0.3B | 未公开 | 2025年6月29日 |
| 美国 | Google | Gemma | Gemma 3n（E4B） | 📝 | 4B | 32K | 2025年6月26日 |
| 美国 | OpenAI | o系列 | o3-deep-research / o4-mini-deep-research | 🧠 | 未公开 | 200K | 2025年6月26日 |
| 中国 | 腾讯 | 混元 | Hunyuan-A13B | 📝 | 80B MoE/13B激活 | 224K输入/32K输出 | 2025年6月25日 |
| 中国 | 月之暗面 | Kimi | Kimi-VL-A3B-Thinking-2506 | 👁️🧠 | 16B MoE/3B激活 | 128K | 2025年6月21日 |
| 中国 | 月之暗面 | Kimi | Kimi-Researcher | 🧠 | 未公开 | 未公开 | 2025年6月20日 |
| 法国 | Mistral AI | Mistral | Mistral Small 3.2 | 📝 | 未公开 | 未公开 | 2025年6月20日（OpenRouter上架日） |
| 中国 | 华为 | 盘古 | 盘古大模型5.5 | 🌐🧠🔮🔬 | 未公开 | 未公开 | 2025年6月20日 |
| 中国 | 华为 | 盘古NLP | 盘古NLP-N4（718B MoE） | 📝🧠 | 718B MoE | 4K/32K/128K | 2025年6月20日 |
| 中国 | 智谱AI | GLM | Vidu 2 | 🎬 | — | — | 2025年6月18日 |
| 中国 | 智谱AI | GLM | Vidu Q1 | 🎬 | — | — | 2025年6月18日 |
| 中国 | 月之暗面 | Kimi | Kimi-Dev | 💻 | 72B | 未公开 | 2025年6月16日 |
| 中国 | MiniMax | M系列 | MiniMax-M1 | 📝 | 未公开 | 未公开 | 2025年6月16日 |
| 中国 | 字节跳动 | 豆包 | Doubao-Seed-1.6（doubao-seed-1-6-250615） | 🌐🧠 | 未公开 | 262K | 2025年6月（模型 ID 日期码 250615；火山方舟 202506 公告「新发布」） |
| 中国 | 字节跳动 | 豆包 | Doubao-Seed-1.6-flash（doubao-seed-1-6-flash-250615） | 🌐🧠 | 未公开 | 262K | 2025年6月（同上） |
| 中国 | 字节跳动 | 豆包 | Seedance 1.0 | 🎬 | — | — | 2025年6月11日（官方发布） |
| 美国 | OpenAI | o系列 | o3-pro | 🧠 | 未公开 | 200K | 2025年6月10日 |
| 中国 | 腾讯 | 混元 | Hunyuan-translation-lite | 📝 | 未公开 | 未公开 | 2025年6月6日（腾讯云官方） |
| 法国 | Mistral AI | Magistral | Magistral Medium 1.0 / Small 1.0 | 🧠 | 未公开 | 未公开 | 2025年6月4日（HF权重上传日） |
| 美国 | NVIDIA | Nemotron | Llama Nemotron Nano VLM | 👁️📝 | 未公开 | 未公开 | 2025年6月3日（HF权重上传日） |
| 中国 | DeepSeek | DeepSeek | R1-0528 | 🧠 | 671B MoE/37B激活 | 160K | 2025年5月28日 |
| 法国 | Mistral AI | Codestral | Codestral Embed | 💻 | 未公开 | 未公开 | 2025年5月28日 |
| 法国 | Mistral AI | OCR | OCR 2 | 👁️ | — | — | 2025年5月22日 |
| 美国 | Google | Gemini | Gemini 2.5 Flash Live | 🎤🌐 | 未公开 | 未公开 | 2025年5月20日 |
| 美国 | Google | Gemini | Gemini 2.5 Flash TTS | 🎤 | 未公开 | 未公开 | 2025年5月20日 |
| 美国 | Google | Gemini | Gemini 2.5 Pro TTS | 🎤 | 未公开 | 未公开 | 2025年5月20日 |
| 中国 | MiniMax | Speech | Speech-02-HD / Speech-02-Turbo | 🎤 | — | — | 2025年5月15日 |
| 中国 | MiniMax | Speech | Speech-02 | 🎤 语音合成 | — | 未公开 | 2025年5月15日 |
| 中国 | 小红书 | dots | dots.llm1 🆕 | 📝 文本MoE（无合成数据） | 142B MoE/14B激活 | 32K | 2025年5月14日 |
| 法国 | Mistral AI | Devstral | Devstral | 💻 | 未公开 | 未公开 | 2025年5月12日（HF权重上传日） |
| 法国 | Mistral AI | Mistral | Mistral Medium 3 | 🌐🧠💻 | 未公开 | 未公开 | 2025年5月7日（OpenRouter上架日） |
| 美国 | NVIDIA | Nemotron | Llama Nemotron Nano 4B | 📝🧠 | 4B | 未公开 | 2025年5月3日（HF权重上传日） |
| 中国 | 阿里巴巴 | 通义千问 | Qwen3系列（0.6B~235B） | 🧠📝 | 0.6B~235B MoE | 128K | 2025年4月29日 |
| 中国 | 阿里巴巴 | 通义千问 | Qwen3-4B | 🧠📝 | 4B | 128K | 2025年4月29日 |
| 中国 | 阿里巴巴 | 通义千问 | Qwen3-14B | 🧠📝 | 14B | 128K | 2025年4月29日 |
| 中国 | 阿里巴巴 | 通义千问 | Qwen3-32B | 🧠📝 | 32B | 128K | 2025年4月29日 |
| 中国 | 阿里巴巴 | 通义千问 | Qwen3-30B-A3B | 🧠📝 | 30B MoE/3B激活 | 128K | 2025年4月29日 |
| 中国 | 阿里巴巴 | 通义千问 | Qwen3-235B-A22B | 🧠📝 | 235B MoE/22B激活 | 128K | 2025年4月29日 |
| 中国 | 阿里巴巴 | 通义千问 | Qwen3-0.6B | 🧠📝 推理+文本 | 0.6B | 128K | 2025年4月29日 |
| 中国 | 阿里巴巴 | 通义千问 | Qwen3-1.7B | 🧠📝 推理+文本 | 1.7B | 128K | 2025年4月29日 |
| 中国 | 阿里巴巴 | 通义千问 | Qwen3-8B | 🧠📝 推理+文本 | 8B | 131K | 2025年4月29日 |
| 中国 | 百度 | 文心一言 | 文心4.5 Turbo / X1 Turbo | 🌐🧠 | 未公开 | 128K | 2025年4月25日 |
| 中国 | 百度 | 文心一言 | 文心4.5 / X1 / 4.5 Turbo / X1 Turbo | 🌐🧠 | 未公开 | 128K | 2025年4月25日 |
| 中国 | 小米 | MiMo | MiMo-7B-RL | 🧠 | 8B | 未公开 | 2025年4月25日 |
| 中国 | 小米 | MiMo | MiMo-7B-SFT | 📝🧠 | 8B | 未公开 | 2025年4月25日 |
| 中国 | 百度 | 文心一言 | 文心大模型4.5 | 🌐🧠 多模态+推理 | 未公开 | 128K | 2025年4月25日 |
| 中国 | 百度 | 文心一言 | 文心大模型X1 | 🧠 推理 | 未公开 | 128K | 2025年4月25日 |
| 中国 | 小米 | MiMo | MiMo-7B-Base | 📝 纯文本 | 8B | 未公开 | 2025年4月25日 |
| 中国 | 百度 | 文心一言 | ERNIE 4.5 Turbo | 📝 | 未公开 | 32K/128K | 2025年4月24日 |
| 中国 | 百度 | 文心一言 | ERNIE 4.5 Turbo VL | 👁️📝 | 未公开 | 128K | 2025年4月24日 |
| 中国 | 小米 | MiMo | MiMo-V2.5-ASR | 🎤 | 8B | 未公开 | 2025年4月24日 |
| 中国 | 小米 | MiMo | MiMo-V2-Flash | 📝 | 309B MoE/15B激活 | 256K | 2025年4月20日 |
| 中国 | 小米 | MiMo | MiMo-V2-Flash-Base | 📝 | 309B MoE | 256K | 2025年4月20日 |
| 美国 | Google | Gemini | Gemini 2.5 Flash | 🧠🌐 | 未公开 | 1M | 2025年4月17日 |
| 美国 | OpenAI | o系列 | o4-mini-high | 🧠💻 | 未公开 | 200K | 2025年4月16日 |
| 美国 | OpenAI | o系列 | o3（o3-2025-04-16） | 🧠 | 未公开 | 200K | 2025年4月16日 |
| 美国 | OpenAI | o系列 | o4-mini | 🧠💻 | 未公开 | 200K | 2025年4月16日 |
| 美国 | OpenAI | GPT | GPT-4.1-nano | 🌐 | 未公开 | 1M | 2025年4月14日 |
| 美国 | OpenAI | GPT | GPT-4.1 | 🌐 | 未公开 | 1M | 2025年4月14日 |
| 美国 | OpenAI | GPT | GPT-4.1 mini | 🌐 | 未公开 | 1M | 2025年4月14日 |
| 中国 | 智谱AI | GLM | GLM-Z1-FlashX | 🧠 推理 | 未公开 | 128K | 2025年4月14日 |
| 中国 | 智谱AI | GLM | GLM-Z1-Flash | 🧠 推理 | 未公开 | 128K | 2025年4月14日 |
| 中国 | 智谱AI | GLM | GLM-Z1-Rumination-32B | 🧠 | 32B | 128K | 2025年4月14日 |
| 中国 | 智谱AI | GLM | GLM-4-32B-0414 / GLM-Z1-32B-0414 | 📝🧠 | 32B | 128K | 2025年4月14日 |
| 中国 | 智谱AI | GLM | GLM-4-9B-0414 / GLM-Z1-9B-0414 | 📝🧠 | 9B | 32K→128K（YaRN） | 2025年4月14日 |
| 中国 | 智谱AI | GLM | GLM-4-Air-250414 / GLM-4-FlashX-250414 / GLM-4-Flash-250414 | 📝 | 未公开 | 128K | 2025年4月14日 |
| 中国 | 智谱AI | GLM | GLM-4-32B-Base-0414 | 📝 纯文本 | 32B | 32K→128K（YaRN） | 2025年4月14日 |
| 中国 | 智谱AI | GLM | GLM-Z1-Air | 🧠 推理 | 未公开 | 128K | 2025年4月14日 |
| 中国 | 智谱AI | GLM | GLM-Z1-AirX | 🧠 推理 | 未公开 | 32K | 2025年4月14日 |
| 中国 | 智谱AI | GLM | GLM-Z1 | 🧠 | 未公开 | 128K | 2025年4月14日 |
| 中国 | 月之暗面 | Kimi | Kimi-VL-A3B-Instruct | 👁️📝 | 16B MoE/3B激活 | 128K | 2025年4月9日 |
| 中国 | 月之暗面 | Kimi | Kimi-VL-A3B-Thinking | 👁️🧠 | 16B MoE/3B激活 | 128K | 2025年4月9日 |
| 中国 | 腾讯 | 混元 | Hunyuan-turbos-vision | 👁️📝 视觉+文本 | 未公开 | 未公开 | 2025年4月7日（腾讯云产品动态） |
| 中国 | 百川智能 | Baichuan | BaichuanMed-OCR-7B/72B | 👁️📝 | 8B/73B | 未公开 | 2025年4月7日 |
| 美国 | Meta | Llama | Llama 4 Maverick（17B/400B MoE） | 🌐 | 400B/17B激活 | 1M | 2025年4月5日 |
| 美国 | Meta | Llama | Llama 4 Scout（17B/109B MoE） | 🌐 | 109B/17B激活 | 10M | 2025年4月5日 |
| 美国 | Google | Gemini | Gemini 2.5 Pro | 🧠🌐 | 未公开 | 1M | 2025年3月25日 |
| 中国 | DeepSeek | DeepSeek | V3-0324 | 📝 | 671B MoE/37B激活 | 160K | 2025年3月24日 |
| 中国 | 腾讯 | 混元 | 混元 T1 | 🧠 | 未公开 | 128K | 2025年3月21日 |
| 美国 | OpenAI | GPT-4o | GPT-4o Transcribe / mini Transcribe | 🎤 | — | — | 2025年3月20日 |
| 美国 | OpenAI | o系列 | o1-pro | 🧠 | 未公开 | 200K | 2025年3月19日 |
| 法国 | Mistral AI | Mistral | Mistral Small 3.1 | 📝 | 未公开 | 未公开 | 2025年3月17日（OpenRouter上架日） |
| 美国 | OpenAI | GPT | GPT-4o search preview / mini | 🌐 | 未公开 | 128K | 2025年3月11日 |
| 法国 | Mistral AI | OCR | OCR | 👁️ | — | — | 2025年3月6日 |
| 中国 | 智谱AI | GLM | CogView-4 | 🖼️ 文生图 | 未公开 | — | 2025年3月4日（模型 ID CogView-4-250304；HF 2025-03-03） |
| 中国 | 腾讯 | 混元 | 混元 Turbo S | 📝 | 560B MoE | 128K | 2025年2月27日 |
| 美国 | OpenAI | GPT | GPT-4.5（Orion） | 🌐 | 未公开 | 128K | 2025年2月27日 |
| 中国 | 百川智能 | Baichuan | Baichuan-Audio-Base | 🎤 | 10B | — | 2025年2月24日 |
| 美国 | Anthropic | Claude | Claude 3.7 Sonnet（claude-3-7-sonnet-20250219） | 🌐🖥️ | 未公开 | 200K | 2025年2月19日 |
| 美国 | xAI | Grok | Grok-3 | 🧠🌐 | 未公开 | 128K | 2025年2月17日 |
| 中国 | 百度 | 文心一言 | 深度搜索（Deep Search） | 📝 | — | — | 2025年2月13日（文心一言 V3.4.0 发版说明） |
| 美国 | Google | Gemini | Gemini 2.0 Pro | 🌐 | 未公开 | 2M | 2025年2月5日 |
| 美国 | Google | Gemini | Gemini 2.0 Flash（GA） | 🌐 | 未公开 | 1M | 2025年2月5日 |
| 美国 | OpenAI | o系列 | o3-mini（o3-mini-2025-01-31） | 🧠💻 | 未公开 | 200K | 2025年1月31日 |
| 法国 | Mistral AI | Mistral | Mistral Small 3（24B） | 📝 | 24B | 128K | 2025年1月30日（OpenRouter上架日） |
| 中国 | 阿里巴巴 | 通义千问 | Qwen2.5-Max | 📝 | 未公开 MoE | 1M | 2025年1月29日 |
| 中国 | 阿里巴巴 | 通义千问 | Qwen2.5-VL（7B/72B） | 👁️📝 | 7B/72B | 128K | 2025年1月29日 |
| 中国 | DeepSeek | DeepSeek | R1-Zero | 🧠 | 671B MoE/37B激活 | 160K | 2025年1月28日 |
| 中国 | DeepSeek | DeepSeek | R1蒸馏模型（1.5B~70B） | 🧠 | 1.5B~70B | 160K | 2025年1月28日 |
| 中国 | 阿里巴巴 | 通义千问 | Qwen2.5-1M | 📝 | 72B | 1M | 2025年1月23日（HF权重上传日） |
| 中国 | 百川智能 | Baichuan | Baichuan-Omni-1.5 | 🌐🎤 | 7B | 未公开 | 2025年1月23日 |
| 中国 | 字节跳动 | 豆包 | Doubao-1.5-pro | 📝 | 未公开 | 128K | 2025年1月22日（官方发布） |
| 中国 | 字节跳动 | 豆包 | Doubao-1.5-lite | 📝 | 未公开 | 128K | 2025年1月22日（官方发布） |
| 中国 | 字节跳动 | 豆包 | Doubao-pro 1.5 | 📝 纯文本 | 未公开 | 128K | 2025年1月22日（官方发布，即 Doubao-1.5-pro） |
| 中国 | 字节跳动 | 豆包 | Doubao-实时语音交互（doubao-realtime） | 🎤 | — | — | 2025年1月20日（Seed 官方博客） |
| 中国 | DeepSeek | DeepSeek | R1 | 🧠 | 671B MoE/37B激活 | 160K | 2025年1月20日 |
| 中国 | DeepSeek | DeepSeek | deepseek-reasoner | 🧠 | — | — | 🔄 2025年1月20日（随 DeepSeek-R1 上线）（⚠️ **2026年7月24日已弃用，迁移至 deepseek-v4-flash 思考模式**） |
| 中国 | 月之暗面 | Kimi | k1.5 | 🧠 | 未公开 | 200万字 | 2025年1月20日（官方研究博客；原记 1月19日为 GitHub 仓库创建时间） |
| 中国 | 科大讯飞 | 星火 | 星火深度推理模型（星火X1） | 🧠 | 未公开 | 未公开 | 2025年1月15日 |
| 中国 | MiniMax | MiniMax-01 | MiniMax-01（456B MoE） | 📝 | 456B MoE/45.9B激活 | 4M | 2025年1月15日 |
| 中国 | 智谱AI | GLM | GLM-Realtime | 🌐🎤 | — | — | 2025年（官方未公布精确日，官方发版记录无该条目；官方 Realtime SDK 首次提交 2025-01-26，佐证功能此前已上线） |
| 中国 | MiniMax | image | image-01-live | 🖼️ | — | — | 2025年（官方未公布精确日；无官方发布条目，Image-01 官方日期中英不一致：2025-04-02 / Feb. 15, 2025） |
| 中国 | DeepSeek | DeepSeek | V3（671B/37B MoE） | 📝 | 671B MoE/37B激活 | 128K | 2024年12月26日 |
| 中国 | DeepSeek | DeepSeek | deepseek-chat | 📝 | — | — | 2024年12月26日（API别名，指向 DeepSeek-V3）（⚠️ **2026年7月24日已弃用，迁移至 deepseek-v4-flash 非思考模式**） |
| 中国 | 阿里巴巴 | 通义千问 | QVQ-72B | 👁️🧠 | 72B | 128K | 2024年12月24日 |
| 美国 | OpenAI | o系列 | o1（o1-2024-12-17） | 🧠 | 未公开 | 200K | 2024年12月17日 |
| 中国 | 月之暗面 | Kimi | Kimi k1 系列（视觉思考模型） | 🧠👁️ 推理+视觉 | 未公开 | 未公开 | 2024年12月16日（官方公众号通稿；原记 2024年11月为 k0-math 的月份） |
| 中国 | 智谱AI | GLM | CogView-3-Flash | 🖼️ | — | — | 2024年12月（官方文档截图时间戳 2024-12-25/26 推断） |
| 中国 | 智谱AI | GLM | CogVideoX-Flash | 🎬 | — | — | 2024年12月（官方文档 CDN 图片时间戳 2024-12-25 推断） |
| 美国 | Google | Gemini | Gemini 2.0 Flash（实验版） | 🌐 | 未公开 | 1M | 2024年12月11日 |
| 美国 | OpenAI | Sora | Sora | 🎬 | — | — | 2024年12月9日 |
| 中国 | 智谱AI | GLM | GLM-4V-Flash | 👁️ | 未公开 | 16K | 2024年12月9日（IT之家等媒体报道；官方稿未收录） |
| 美国 | Meta | Llama | Llama 3.3（70B） | 📝 | 70B | 128K | 2024年12月6日 |
| 中国 | 腾讯 | 混元 | Hunyuan-Video | 🎬 | — | — | 2024年12月3日（开源发布，GitHub 仓库 2024-11-28 创建） |
| 中国 | 阿里巴巴 | 通义千问 | QwQ-32B | 🧠 | 32B | 128K | 2024年11月28日 |
| 中国 | DeepSeek | DeepSeek | R1-Lite | 🧠 | 未公开 | 128K | 2024年11月20日 |
| 法国 | Mistral AI | Pixtral | Pixtral Large（124B） | 👁️📝 | 124B | 128K | 2024年11月14日（HF权重上传日） |
| 法国 | Mistral AI | Mistral | Mistral Large 2.1 | 📝 | 未公开 | 未公开 | 2024年11月14日（HF权重上传日） |
| 中国 | 腾讯 | 混元 | Hunyuan-Large（389B MoE） | 📝 | 389B MoE/52B激活 | 256K | 2024年11月5日 |
| 中国 | 百川智能 | Baichuan | Baichuan-4-Turbo | 📝 | 未公开 | 128K | 2024年10月31日 |
| 中国 | 科大讯飞 | 星火 | 科技文献大模型（2.0） | 📝 | 未公开 | 未公开 | 2024年10月24日 |
| 中国 | 智谱AI | GLM | GLM-4-Voice | 🎤 | — | — | 2024年10月24日 |
| 中国 | 科大讯飞 | 星火 | V4.0 Ultra | 🌐🧠 | 未公开 | 32K | 2024年10月24日 |
| 美国 | Anthropic | Claude | Claude 3.5 Haiku（claude-3-5-haiku-20241022） | 🌐 | 未公开 | 200K | 2024年10月22日 |
| 美国 | Anthropic | Claude | Claude 3.5 Sonnet v2（claude-3-5-sonnet-20241022） | 🌐🖥️ | 未公开 | 200K | 2024年10月22日 |
| 中国 | 零一万物 | Yi | Yi-Lightning | 📝 | 未公开 | 128K | 2024年10月16日 |
| 美国 | Meta | Llama | Llama 3.2 Vision（11B/90B） | 👁️📝 | 11B/90B | 128K | 2024年9月25日 |
| 美国 | Meta | Llama | Llama 3.2（1B/3B） | 📝 | 1B/3B | 128K | 2024年9月25日 |
| 中国 | 阿里巴巴 | 通义千问 | Qwen2.5系列 | 📝 | 0.5B~72B | 128K | 2024年9月19日 |
| 美国 | OpenAI | o系列 | o1-preview | 🧠 | 未公开 | 128K | 2024年9月12日 |
| 美国 | OpenAI | o系列 | o1-mini | 🧠💻 | 未公开 | 128K | 2024年9月12日 |
| 法国 | Mistral AI | Pixtral | Pixtral 12B | 👁️📝 | 12B | 128K | 2024年9月11日（HF权重上传日） |
| 中国 | 腾讯 | 混元 | 混元 Turbo | 📝 | 未公开 | 32K | 2024年9月5日 |
| 中国 | DeepSeek | DeepSeek | V2.5 | 📝💻 | 236B MoE/21B激活 | 128K | 2024年9月5日（HF权重上传日） |
| 中国 | 零一万物 | Yi | Yi-Coder（1.5B/9B） | 💻 代码 | 1.5B/9B | 128K | 2024年9月5日 |
| 中国 | 腾讯 | 混元 | 混元-MoE | 📝 | MoE | 32K | 2024年9月5日（腾讯云产品动态：hunyuan-turbo） |
| 中国 | MiniMax | video-01 | video-01 | 🎬 | — | — | 2024年8月31日 |
| 中国 | MiniMax | Speech | Speech-01 | 🎤 | — | — | 2024年8月31日 |
| 美国 | Google | Gemini | Gemini 1.5 Flash-8B | 🌐 | 8B | 1M | 2024年8月27日 |
| 中国 | 智谱AI | GLM | GLM-4-Plus | 📝 纯文本 | 未公开 | 128K | 2024年8月（官方新闻稿批次，视频通话 8月30日上线） |
| 美国 | xAI | Grok | Grok-2 | 🌐🖼️ | 未公开 | 128K | 2024年8月14日 |
| 美国 | xAI | Grok | Grok-2 mini | 📝 | 未公开 | 128K | 2024年8月14日 |
| 美国 | OpenAI | GPT | GPT-4o（2024-08-06） | 🌐 | 未公开 | 128K | 2024年8月6日 |
| 中国 | 智谱AI | GLM | CogVideoX | 🎬 文生视频 | 未公开 | — | 2024年8月5日（HF权重建库日） |
| 法国 | Mistral AI | Mistral | Mistral Large 2（123B） | 📝 | 123B | 128K | 2024年7月24日（HF权重上传日） |
| 美国 | Meta | Llama | Llama 3.1（8B/70B/405B） | 📝 | 8B/70B/405B | 128K | 2024年7月23日 |
| 美国 | OpenAI | GPT | GPT-4o mini | 🌐 | 未公开（推测8B） | 128K | 2024年7月18日 |
| 中国 | 科大讯飞 | 星火 | 星火Pro-128K | 📝 | 未公开 | 131K | 2024年7月18日（官宣长上下文 API 开放） |
| 法国 | Mistral AI | Mistral | Mistral Nemo 12B | 📝 | 12B | 未公开 | 2024年7月17日（HF权重上传日） |
| 中国 | 智谱AI | GLM | CogView-3（API） | 🖼️ 文生图 | 未公开 | — | ≤2024年7月（官方 7月新闻稿已列为在售） |
| 中国 | 商汤科技 | 日日新 | SenseNova 5.5（日日新5.5） | 🌐 | 未公开 | 未公开 | 2024年7月5日 |
| 中国 | 智谱AI | GLM | CodeGeeX-4 | 💻 | 未公开 | 128K | 2024年7月3日 |
| 中国 | 百度 | 文心一言 | 文心4.0 Turbo | 🌐 | 未公开 | 128K | 2024年6月28日（千帆更新记录明确首次发布） |
| 中国 | 科大讯飞 | 星火 | V4.0 | 🌐 | 未公开 | 128K | 2024年6月27日 |
| 美国 | Google | Gemini | Gemini 1.5 Pro（200万token） | 🌐 | 未公开 MoE | 2M | 2024年6月27日 |
| 中国 | 华为 | 盘古 | 盘古大模型5.0 | 🌐🧠🔮🔬 | 未公开 | 未公开 | 2024年6月21日 |
| 美国 | Anthropic | Claude | Claude 3.5 Sonnet（claude-3-5-sonnet-20240620） | 🌐 | 未公开 | 200K | 2024年6月20日 |
| 中国 | DeepSeek | DeepSeek | Coder V2 | 💻📝 | 236B MoE/21B激活 | 128K | 2024年6月17日（官方发布，GitHub仓库创建于2024-06-14） |
| 中国 | 阿里巴巴 | 通义千问 | Qwen2-72B | 📝 | 72B | 128K | 2024年6月6日 |
| 中国 | 阿里巴巴 | 通义千问 | Qwen2系列 | 📝 | 0.5B~72B | 128K | 2024年6月6日 |
| 中国 | 智谱AI | GLM | GLM-4-9B | 📝 纯文本 | 9B | 8K/128K/1M | 2024年6月5日 |
| 中国 | 智谱AI | GLM | GLM-4V-9B | 👁️📝 视觉+文本 | 9B | 8K | 2024年6月5日 |
| 法国 | Mistral AI | Codestral | Codestral（22B） | 💻📝 | 22B | 32K | 2024年5月29日（HF权重上传日） |
| 中国 | 百川智能 | Baichuan | Baichuan 4 | 🌐 | 未公开 | 128K | 2024年5月22日 |
| 中国 | 科大讯飞 | 星火 | 讯飞星火Lite | 📝 纯文本 | 未公开 | 未公开 | 2024年5月22日（Lite API 永久免费开放；上线日期未单列） |
| 美国 | xAI | Grok | Grok-1.5 | 📝 | 未公开 | 128K | 2024年5月15日 |
| 中国 | 字节跳动 | 豆包 | 豆包大模型系列（pro/lite/embedding/视觉） | 📝👁️ | 未公开 | 128K | 2024年5月15日 |
| 中国 | 字节跳动 | 豆包 | Doubao-pro | 📝 纯文本 | 未公开 | 128K | 2024年5月15日 |
| 中国 | 字节跳动 | 豆包 | Doubao-embedding | 📝 纯文本（向量） | 未公开 | — | 2024年5月15日 |
| 中国 | 字节跳动 | 豆包 | Doubao-lite | 📝 纯文本 | 未公开 | 128K | 2024年5月15日 |
| 中国 | 字节跳动 | 豆包 | Doubao-视觉理解模型 | 👁️ 视觉理解 | 未公开 | 128K | 2024年5月15日 |
| 中国 | DeepSeek | DeepSeek | V2-Lite | 📝 | 15.7B MoE/2.4B激活 | 32K | 2024年5月15日（HF权重上传日） |
| 中国 | 字节跳动 | 豆包 | Doubao-pro 128k | 📝 纯文本 | 未公开 | 128K | 2024年5月15日（火山引擎FORCE发布） |
| 中国 | 腾讯 | 混元 | Hunyuan-DiT | 🖼️ | — | — | 2024年5月（GitHub 仓库 2024-05-10 创建，官方发布日未单列） |
| 美国 | Google | Gemini | Gemini 1.5 Flash | 🌐 | 未公开 | 1M | 2024年5月14日 |
| 中国 | 零一万物 | Yi | Yi-Large | 📝 | 未公开 | 128K | 2024年5月13日 |
| 中国 | 零一万物 | Yi | Yi-1.5系列（6B/9B/34B） | 📝 | 6B/9B/34B | 4K（200K为单独变体） | 2024年5月13日 |
| 美国 | OpenAI | GPT | GPT-4o（2024-05-13） | 🌐 | 未公开 | 128K | 2024年5月13日 |
| 中国 | 零一万物 | Yi | Yi-Large-Turbo | 📝 | 未公开 | 128K | 2024年5月13日 |
| 中国 | 零一万物 | Yi | Yi-Spark | 📝 | 未公开 | 未公开 | 2024年5月13日 |
| 中国 | 字节跳动 | 豆包 | 即梦（Jimeng） | 🖼️🎬 文生图+视频 | — | AI图像/视频生成 | 2024年5月9日 |
| 中国 | DeepSeek | DeepSeek | V2（236B/21B MoE） | 📝 | 236B MoE/21B激活 | 128K | 2024年5月6日 |
| 中国 | 腾讯 | 混元 | Hunyuan-lite | 📝 | 未公开 | 256K（2024-05-22 起） | 2024年4月25日（腾讯云产品动态） |
| 中国 | 商汤科技 | 日日新 | SenseNova 5.0（日日新5.0） | 🌐 | 未公开 | 未公开 | 2024年4月23日 |
| 中国 | 腾讯 | 混元 | 混元升级版 | 📝 | 未公开 | 32K | 2024年4月22日（腾讯云产品动态：hunyuan-pro 上下文 16K→32K） |
| 美国 | Meta | Llama | Llama 3（8B/70B） | 📝 | 8B/70B | 8K | 2024年4月18日 |
| 中国 | MiniMax | abab | abab 6.5系列 | 📝 | 未公开 | 128K | 2024年4月17日 |
| 中国 | MiniMax | abab | abab 6.5 / 6.5s / 6.5t | 📝 纯文本 | 未公开 | 128K | 2024年4月17日 |
| 法国 | Mistral AI | Mistral | Mixtral 8x22B（176B/39B MoE） | 📝 | 176B MoE/39B激活 | 64K | 2024年4月16日（HF权重上传日） |
| 美国 | xAI | Grok | Grok-1.5 Vision | 👁️📝 | 未公开 | 128K | 2024年4月12日（未公开发布） |
| 中国 | 百度 | 文心一言 | ERNIE Character（ernie-char-8k） | 📝 | 未公开 | 8K | 2024年4月1日（千帆「上新」记录） |
| 中国 | 月之暗面 | Kimi | Kimi升级（200万字上下文） | 📝 | 未公开 | 200万字 | 2024年3月18日 |
| 美国 | xAI | Grok | Grok-1（开源，314B MoE） | 📝 | 314B MoE/86B激活 | 31K | 2024年3月17日 |
| 中国 | 百度 | 文心一言 | ERNIE Speed / Lite | 📝 | 未公开 | 128K | 2024年3月14日（Speed）/ 3月8日（Lite）（千帆「上新」记录） |
| 中国 | 百度 | 文心一言 | ERNIE Lite | 📝 纯文本 | 未公开 | 128K | 2024年3月8日（千帆「上新」记录） |
| 中国 | DeepSeek | DeepSeek | VL | 👁️📝 | 未公开 | 未公开 | 2024年3月7日（GitHub仓库创建/模型卡） |
| 美国 | Anthropic | Claude | Claude 3 Opus（claude-3-opus-20240229） | 🌐 | 未公开 | 200K | 2024年3月4日 |
| 美国 | Anthropic | Claude | Claude 3 Sonnet（claude-3-sonnet-20240229） | 🌐 | 未公开 | 200K | 2024年3月4日 |
| 美国 | Anthropic | Claude | Claude 3 Haiku（claude-3-haiku-20240307） | 🌐 | 未公开 | 200K | 2024年3月4日 |
| 美国 | Google | Gemini | Gemini 1.5 Pro（100万token） | 🌐 | 未公开 MoE | 1M | 2024年2月15日 |
| 中国 | 阿里巴巴 | 通义千问 | Qwen1.5系列（0.5B~110B） | 📝 | 0.5B~110B | 32K | 2024年2月4日 |
| 中国 | 科大讯飞 | 星火 | V3.5 | 🌐 | 未公开 | 64K | 2024年1月30日 |
| 中国 | 科大讯飞 | 星火 | 星火Max（v3.5） | 📝 | 未公开 | 未公开 | 2024年1月30日（⚠️ 2026年3月10日下线） |
| 中国 | 百川智能 | Baichuan | Baichuan 3 | 📝 | 未公开 | 未公开 | 2024年1月29日 |
| 中国 | 零一万物 | Yi | Yi-VL（6B/34B） | 👁️📝 视觉+文本 | 6B/34B | 未公开 | 2024年1月23日 |
| 中国 | 智谱AI | GLM | GLM-4 / GLM-4V / GLM-4-AllTools | 📝 / 👁️📝 | 未公开 | 128K | 2024年1月16日 |
| 中国 | 智谱AI | GLM | GLM-4V | 👁️📝 视觉+文本 | 未公开 | 未公开 | 2024年1月16日（与 GLM-4 同批发布） |
| 中国 | 百川智能 | Baichuan | Baichuan-NPC | 📝 | 未公开 | 未公开 | 2024年1月9日 |
| 中国 | 腾讯 | 混元 | Hunyuan-embedding | 📝 | — | — | 2024年1月5日（腾讯云产品动态「腾讯混元-Embedding 上线」；2025年7月无官方记录） |
| 中国 | DeepSeek | DeepSeek | LLM 67B | 📝 | 67B | 4K | 2024年1月5日 |
| 中国 | MiniMax | MiniMax | Hailuo AI | 🌐 多模态 | — | 未公开 | 2024年（官方未公布精确日；助手 App 存档 2024-04-13 已上线，视觉生成平台为 2024年8月） |
| 中国 | 智谱AI | GLM | Embedding-3 | 📝 | — | — | 2024年（官方无发布日；晚于 2024年7月 的 Embedding-2） |
| 中国 | 智谱AI | GLM | Rerank | 📝 | — | — | 2024年（官方无发布日，仅价目表在列） |
| 中国 | 智谱AI | GLM | GLM-4-Long | 📝 纯文本 | 未公开 | 1M（4K输出） | 2024年（官方文档 2025年1月已列，无发布日） |
| 中国 | 智谱AI | GLM | GLM-4V-Plus | 🌐 多模态 | 未公开 | 未公开 | 2024年（8月29日官方稿称「将上线」；0111 版为 2025-01-11） |
| 中国 | 智谱AI | GLM | GLM-4-AirX | 📝 纯文本 | 未公开 | 8K | 2024年（官方文档 2025年1月已列，无发布日） |
| 法国 | Mistral AI | Mistral | Mistral Small / Medium | 📝 | 未公开 | 32K | 2023年12月11日 |
| 法国 | Mistral AI | Mistral | Mistral Embed | 📝 | 未公开 | 未公开 | 2023年12月11日 |
| 法国 | Mistral AI | Mixtral | Mixtral 8x7B（47B/13B MoE） | 📝 | 47B MoE/13B激活 | 32K | 2023年12月10日（HF权重上传日） |
| 美国 | Google | Gemini | Gemini 1.0 Ultra | 🌐 | 未公开 | 32K | 2023年12月6日 |
| 美国 | Google | Gemini | Gemini 1.0 Pro | 🌐 | 未公开 | 32K | 2023年12月6日 |
| 美国 | Google | Gemini | Gemini 1.0 Nano | 📝 | 1.8B/3.25B | 32K | 2023年12月6日 |
| 中国 | 阿里巴巴 | 通义千问 | Qwen-Audio | 🎤📝 | 7B | 32K | 2023年11月30日 |
| 中国 | 阿里巴巴 | 通义千问 | Qwen-72B | 📝 | 72B | 32K | 2023年11月29日 |
| 中国 | 零一万物 | Yi | Yi-34B-Chat / Yi-6B-Chat | 📝 纯文本 | 6B/34B | 4K（200K为单独变体） | 2023年11月23日 |
| 美国 | OpenAI | GPT | GPT-4 Turbo（1106/0125） | 🌐 | 同GPT-4 | 128K | 2023年11月6日 |
| 美国 | OpenAI | Whisper | Whisper（large-v3） | 🎤 | 1.55B | — | 2023年11月6日 |
| 美国 | OpenAI | TTS | TTS-1-HD | 🎤 | — | — | 2023年11月6日 |
| 美国 | xAI | Grok | Grok-1 | 📝 | 314B MoE/86B激活 | 31K | 2023年11月3日 |
| 中国 | DeepSeek | DeepSeek | Coder V1 | 💻 | 未公开 | 16K | 2023年11月2日（官方发布，GitHub仓库创建于2023-10-20） |
| 中国 | 零一万物 | Yi | Yi-6B / Yi-34B | 📝 | 6B/34B | 4K（200K为单独变体） | 2023年11月2日 |
| 中国 | 阿里巴巴 | 通义千问 | 通义千问2.0 | 📝 | 未公开 | 32K | 2023年10月31日 |
| 中国 | 百川智能 | Baichuan | Baichuan2-192K | 📝 | 13B | 192K | 2023年10月30日 |
| 中国 | 智谱AI | ChatGLM | ChatGLM3 | 📝💻 | 6B | 128K | 2023年10月27日 |
| 中国 | 科大讯飞 | 星火 | 科技文献大模型（kjwx，1.0） | 📝 | 未公开 | 未公开 | 2023年10月24日（随星火V3.0发布） |
| 中国 | 科大讯飞 | 星火 | V3.0 | 🌐 | 未公开 | 32K | 2023年10月24日 |
| 美国 | OpenAI | DALL·E | DALL·E 3 | 🖼️ | — | — | 2023年10月19日 |
| 中国 | 百度 | 文心一言 | 文心大模型4.0 | 🌐 多模态 | 未公开 | 128K | 2023年10月17日 |
| 中国 | 月之暗面 | Kimi | Kimi Chat | 📝 | 未公开 | 20万字 | 2023年10月9日 |
| 法国 | Mistral AI | Mistral | Mistral 7B | 📝 | 7B | 8K | 2023年9月27日（HF权重上传日） |
| 中国 | 百川智能 | Baichuan | Baichuan2-7B / Baichuan2-13B | 📝 | 7B/13B | 4K | 2023年9月25日 |
| 中国 | 腾讯 | 混元 | 混元大模型 | 📝 | 千亿级 | 4K | 2023年9月7日 |
| 中国 | 百度 | 文心一言 | 文心一言全面开放 | 📝 | 未公开 | 8K | 2023年8月31日 |
| 中国 | 科大讯飞 | 星火 | V2.0 | 📝💻 | 未公开 | 8K | 2023年8月15日 |
| 中国 | 百川智能 | Baichuan | Baichuan-53B | 📝 | 53B | 4K | 2023年8月8日 |
| 中国 | 阿里巴巴 | 通义千问 | Qwen-7B / Qwen-14B | 📝 | 7B/14B | 8K | 2023年8月3日 |
| 美国 | Meta | Llama | Llama 2（7B/13B/70B） | 📝 | 7B/13B/70B | 4K | 2023年7月18日 |
| 美国 | Anthropic | Claude | Claude 2（claude-2.0/2.1） | 📝 | 未公开 | 100K/200K | 2023年7月11日 |
| 中国 | 华为 | 盘古 | 盘古大模型3.0 | 🌐🔮🔬 | 未公开 | — | 2023年7月7日 |
| 中国 | 华为 | 盘古 | PanGu-Weather（盘古气象大模型） | 🌐 | 未公开 | — | 2023年7月5日 |
| 中国 | 智谱AI | ChatGLM | ChatGLM2-6B | 📝 | 6B | 32K | 2023年6月25日 |
| 中国 | 百川智能 | Baichuan | Baichuan-7B / Baichuan-13B | 📝 | 7B/13B | 4K | 2023年6月15日 |
| 中国 | 科大讯飞 | 星火 | V1.5 | 📝 | 未公开 | 8K | 2023年6月9日 |
| 中国 | MiniMax | abab | abab 5.5 | 📝 | 未公开 | 未公开 | 2023年5月（港交所招股书：与首家 API 客户签约同月上线） |
| 中国 | 科大讯飞 | 星火 | V1.0 | 📝 | 未公开 | 4K | 2023年5月6日 |
| 中国 | 阿里巴巴 | 通义千问 | 通义千问1.0 | 📝 | 未公开 | 8K | 2023年4月7日 |
| 中国 | 百度 | 文心一言 | 文心一言 / 文心3.5 | 📝 | 未公开 | 4K | 2023年3月16日 |
| 中国 | 百度 | 文心一言 | 文心大模型3.5（ERNIE Bot） | 📝 纯文本 | 未公开 | 4K | 2023年3月16日 |
| 美国 | Anthropic | Claude | Claude 1（claude-1.0） | 📝 | 未公开 | 9K | 2023年3月14日 |
| 美国 | OpenAI | GPT | GPT-4（0613） | 🌐 | ~1.8T MoE（推测） | 8K/32K | 2023年3月14日 |
| 中国 | 智谱AI | ChatGLM | ChatGLM-6B | 📝 | 6B | 2K | 2023年3月14日 |
| 美国 | Meta | Llama | Llama 1（7B/13B/33B/65B） | 📝 | 7B/13B/33B/65B | 2K | 2023年2月24日 |
| 美国 | OpenAI | GPT | ChatGPT / GPT-3.5 Turbo | 📝 | ~20B（推测） | 4K/16K | 2022年11月30日 |
| 中国 | MiniMax | abab | abab 3 | 📝 | 未公开 | 未公开 | 2022年10月（招股书：当月完成训练） |
| 中国 | MiniMax | abab | abab 2 | 📝 | 未公开 | 未公开 | 2022年6月（招股书：当月完成训练） |
| 中国 | MiniMax | abab | abab 1 | 📝 | 未公开 | 未公开 | 2022年4月（港交所招股书：当月上线供内部使用） |
| 美国 | OpenAI | DALL·E | DALL·E 2 | 🖼️ | — | — | 2022年4月13日 |
| 中国 | 华为 | 盘古 | PanGu-α（盘古α） | 📝 | 200B | — | 2021年4月26日 |
| 中国 | 华为 | 盘古 | 盘古大模型1.0 | 📝👁️ | 未公开 | — | 2021年4月25日 |
| 美国 | OpenAI | GPT | GPT-3（davinci-003等） | 📝 | 175B | 4K | 2020年6月11日 |
| 中国 | 科大讯飞 | 星火 | 星火V5.0 | 🌐🧠💻 | 未公开 | 未公开 | 未发布（截至2026年12月15日：讯飞官网新闻/API文档/星辰MaaS均无V5.0，产品线已转为X系列命名） |
