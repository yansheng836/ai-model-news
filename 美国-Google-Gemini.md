# Google DeepMind

## 公司简介

| 项目 | 内容 |
|------|------|
| 国家 | 美国 |
| 总部 | 加州山景城 |
| 成立时间 | Google DeepMind 于2023年4月由 Google Brain 和 DeepMind 合并而成 |
| 母公司 | Alphabet (Google) |
| 定位 | AI基础研究与产品化 |

> **功能属性图例**：📝 纯文本 | 🌐 多模态（文本+图像+音频+视频） | 🖼️ 文生图 | 🎬 文生视频 | 👁️ 视觉理解 | 🎤 语音 | 🧠 推理 | 💻 代码 | 🖥️ 计算机操作

## 模型总览

| 版本 | 发布时间 | 功能属性 | 参数规模 | 上下文长度 | 主要特点 |
|------|------|------|------|------|------|
| Gemini Helium（gemini-helium）🆕 | 2026年12月18日 | 🌐🧠💻 多模态（文本+图像+音频+视频+文件）+推理+代码 | 未公开（厂商未公开） | 1,048,576（长解码可至1M输出） | Gemini Hydrogen 继任者，面向高吞吐/并行子代理/编码/日常任务，新增 minimal 思考档，$1.50/$7.50 MTok（Batch 半价），Artificial Analysis 智能指数 55（xhigh），Fairwind 白名单的 Gemini Helium for cyber 变体于 2026年12月23日 GA |
| Gemini Live Duplex 1（gemini-live-duplex-1）🆕 | 2026年12月16日 | 🎤🌐 语音+多模态（全双工音频-视频对话） | 未公开（厂商未公开） | 未公开 | 首个可同时看、听、说的全双工模型，共享对话轮次、容忍打断并主动插话，边说话边持续看视频，主要针对英语优化，2,000+音色，AA Speech-to-Speech #1、Full-Duplex-Bench v1.5 88.4% |
| Gemini Live 1（gemini-live-1）🆕 | 2026年12月16日 | 🎤 语音交互（实时对话） | 未公开（厂商未公开） | 未公开 | 生产级实时语音对话模型，基于 Gemini 4 Live 基础升级，70+语言、2,000+音色，支持实时视频与屏幕理解，Sierra Tau-Bench 3.0 Voice 88.0%，AA Speech-to-Speech #3 |
| EmbeddingGemma for Biomedicine 🆕 | 2026年12月17日 | 📝 多模态嵌入 | 270M（文本）/440M（文本+图像）/740M（统一） | 8,192 | 基于 Gemma 4 的开放多模态生物医学嵌入模型，覆盖医学图像/临床文本/单细胞基因表达，768 维共享空间，HAI-DEF 许可 |
| Lyria 4（lyria-4）🆕 | 2026年12月15日（OpenRouter上架日） | 🎵 音乐生成 | — | — | 全长歌曲生成（约45秒-5分钟），48kHz 立体声 MP3/WAV，支持纯器乐参考与多轮编辑（局部重绘/续写/歌词翻译/翻唱），SynthID+C2PA，$0.10/首 |
| Gemini Transcribe Live 1 🆕 | 2026年12月10日 | 🎤 语音识别（流式） | 未公开（厂商未公开） | 未公开 | Gemini Audio 新命名体系，流式实时转写，覆盖88种语言，面向语音Agent与嘈杂8kHz电话音频，强化短句/字母数字识别，流式WER 2.6%（Voice Arena 流式#1） |
| Gemini Transcribe 1 🆕 | 2026年12月10日 | 🎤 语音识别 | 未公开（厂商未公开） | 未公开 | Gemini Audio 新命名体系，批量转写，支持最长8小时音频、词级时间戳、<15分钟录音可分离最多8位说话人、93种语言、1000条自定义词条，非流式WER 2.2% |
| Nano Banana 3 🆕 | 2026年12月8日 | 🖼️ 文生图/图像编辑 | 未公开（厂商未公开） | 131K（65K输出） | 接替 Nano Banana 2.1，精准图像编辑：透明背景、图层分解、对象分割、按hex改色/字体控制，原生1K/2K可放大至4K/8K，多轮与角色一致性增强，API支持SVG可编辑输出，$1.5/$7.5 MTok（图像输出$30/M） |
| Gemini 4 Live 🆕 | 2026年12月2日 | 🎤🧠 语音+推理（音频到音频） | 未公开（厂商未公开） | 未公开 | Gemini 4 实时语音模型（Live API），首音频延迟降至0.39秒（较3.8 Live快3倍以上），新增可调思考档位（高思考档 Tau Voice v2 79.6%），新增自定义音色复刻与主动视频能力，2,000+预置音色 |
| Gemini 4 Live Translate 🆕 | 2026年12月2日 | 🎤 语音翻译 | 未公开（厂商未公开） | 未公开 | Gemini 4 实时语音翻译模型，首段翻译启动时间缩短近一半，覆盖70+语言，翻译准确度提升，新增自动回声降低（扬声器/可穿戴设备） |
| Gemini 4 Neon 🆕 | 2026年11月18日 | 🌐🧠💻 多模态（文本+图像+音频+视频+文件）+推理+代码 | 未公开（厂商未公开） | 1,048,576（长解码经续写可至1M输出） | Gemini 4 中价位高速模型，面向仓库/终端编码、网页构建、多轮工具调用与多模态STEM问题，以更高速度/更低成本追求Carbon级质量，思考深度 low/medium/high/xhigh；$3/$15 MTok |
| Gemini 4 Hydrogen 🆕 | 2026年11月12日 | 🌐🧠💻 多模态（文本+图像+音频+视频+文件）+推理+代码 | 未公开（厂商未公开） | 1,048,576（长解码经续写可至1M输出） | Gemini 4 高能效主力模型，面向高吞吐Agent工作流、编码与多模型路由，成本与延迟低于Carbon，思考深度 low/medium/high/xhigh；$1.50/$7.50 MTok |
| Gemini 4 Carbon 🆕 | 2026年11月10日 | 🌐🧠💻 多模态（文本+图像+音频+视频+文件）+推理+代码 | 未公开（厂商未公开） | 1,048,576 | Gemini 4 前沿模型，面向编码/Agent/复杂推理，支持长解码；$2/$10 MTok |
| Gemini 4 Argon 🆕 | 2026年10月13日 | 🌐🧠💻🖥️ 多模态+推理+代码+代理 | 未公开（厂商未公开） | 1,048,576（默认65,536输出，长解码可至1M） | Google 新一代旗舰推理模型，面向复杂软件工程、数学/科学与自主多步 Agent；输入支持文本/图像/视频/音频/PDF，$2/$10 MTok（优惠至2026-11-30，之后$4/$20） |
| Gemini 3.8 Flash 🆕 | 2026年9月2日 | 🌐👁️🎤 多模态（文本+图像+音频+视频） | 未公开（厂商未公开） | 1M（65K输出） | Google最智能的Flash模型，较3.7 Flash在软件工程/Agent/多步推理显著提升，$0.75/$3.75 MTok（优惠至2026-12-31，之后$1.50/$7.50） |
| Gemini 3.8 Live 🆕 | 2026年9月15日 | 🎤🌐 语音+多模态（音频到音频） | 未公开（厂商未公开） | 未公开 | Live API 默认低延迟语音Agent模型（无推理延迟），交错推理+默认异步函数调用+全会话客户端内容更新 |
| Gemini 3.8 Live Extended Thinking 🆕 | 2026年9月15日 | 🎤🧠 语音+推理（音频到音频） | 未公开（厂商未公开） | 未公开 | 高推理Live API模型，语音交互中支持后台推理 |
| Gemini 3.8 Flash TTS 🆕 | 2026年9月22日 | 🎤 语音合成 | 未公开（厂商未公开） | 未公开 | 旗舰创意TTS（`/v1beta/voices`），录音棚级音质/细腻演绎/方言/长篇多轮稳定，支持Voice design与Voice replication |
| Gemini 3.8 Flash-Lite TTS 🆕 | 2026年9月22日 | 🎤 语音合成 | 未公开（厂商未公开） | 未公开 | 快速低成本TTS，接替gemini-3.1-flash-tts-preview，面向高吞吐生产与实时语音Agent级联 |
| Gemini 3.5 Transcribe 🆕 | 2026年8月26日 | 🎤 语音识别 | 未公开（厂商未公开） | 未公开 | 高精度低延迟非流式转写，85+语言话语级语言检测/说话人分离/词级时间戳/自定义词汇偏置（至1000条） |
| Gemini 3.5 Transcribe Live 🆕 | 2026年8月26日 | 🎤 语音识别（流式） | 未公开（厂商未公开） | 未公开 | WebSocket双向流式转写（Live API），支持中间+最终转写事件/Smart转写模式/多种VAD策略 |
| Gemini Omni 1.2 Flash 🆕 | 2026年11月5日 | 🎬🌐 文生视频+多模态 | 未公开（厂商未公开） | 131,072 | Omni 1.1 Flash 继任者，原生多模态视频生成与编辑，单段最长15秒；$1.50/$9 MTok |
| Gemini Omni Flash 🆕 | 2026年8月27日（GA） | 🎬🌐 文生视频+多模态 | 未公开（厂商未公开） | 未公开 | 高速对话式视频生成与编辑（`gemini-omni-1.1-flash`），视频扩展/首尾帧插值/360p-4K分辨率；⚠️ preview端点2026年9月30日弃用 |
| Gemini 3.7 Flash | 2026年8月14日 | 🌐🧠💻🖥️ 多模态+推理+代码+代理 | 未公开（厂商未公开） | 1M | 快速Agent工作流、编码、多步推理，$0.375/$1.875 MTok |
| Gemini 3.6 Flash | 2026年7月21日 | 🌐🧠💻🎤👁️ 多模态+推理+代码+视频+音频 | 未公开（厂商未公开） | 1M | 快速Agent工作流、编码、多步推理 |
| Computer Use | 2025年10月7日（Preview） | 🖥️ 计算机操作 | — | — | 屏幕理解+UI操作（点击/输入/导航） |
| Deep Research | 2026年4月21日（Preview） | 🧠🌐 推理+研究 | — | — | 自主多步骤研究，引用报告 |
| Deep Research Max | 2026年4月21日（Preview） | 🧠🌐 推理+研究 | — | — | 最大深度研究 |
| Gemini 1.0 Nano（Pro/Nano） | 2023年12月6日 | 📝 纯文本 | 1.8B/3.25B | 32K | 端侧模型 |
| Gemini 1.0 Pro | 2023年12月6日 | 🌐 多模态 | 未公开 | 32K | 中等规模 |
| Gemini 1.0 Ultra | 2023年12月6日 | 🌐 多模态 | 未公开 | 32K | 最大版本，原生多模态 |
| Gemini 1.5 Flash | 2024年5月14日 | 🌐 多模态 | 未公开 | 1M | 轻量快速版 |
| Gemini 1.5 Flash-8B | 2024年8月27日 | 🌐 多模态 | 8B | 1M | 更小更快变体 |
| Gemini 1.5 Pro | 2024年2月15日 | 🌐 多模态 | 未公开（推测MoE） | 1M→2M | 100万token上下文 |
| Gemini 2.0 Flash | 2024年12月11日（实验版；GA 2025年2月5日） | 🌐 多模态 | 未公开 | 1M | 原生工具调用（已关闭） |
| Gemini 2.0 Flash-Lite | 2025年 | 🌐 多模态 | 未公开 | 未公开 | 最快最便宜（已关闭） |
| Gemini 2.0 Pro | 2025年2月5日 | 🌐 多模态 | 未公开 | 2M | 正式版旗舰 |
| Gemini 2.5 Flash | 2025年4月17日 | 🧠🌐 推理+多模态 | 未公开（厂商未公开） | 1M | 最佳性价比推理模型 |
| Gemini 2.5 Flash Image | 2025年10月7日（OpenRouter上架日） | 🖼️ 文生图 | 未公开 | 32K | 基于2.5 Flash的图像生成 |
| Gemini 2.5 Flash Live | 2025年5月20日 | 🎤🌐 语音+多模态 | 未公开 | 未公开 | 实时对话，亚秒级音频流 |
| Gemini 2.5 Flash TTS | 2025年5月20日 | 🎤 语音合成 | 未公开 | 未公开 | 可控文本转语音 |
| Gemini 2.5 Flash-Lite | 2025年7月22日（OpenRouter上架日） | 🌐🧠 多模态+推理 | 未公开 | 未公开 | 2.5系列最快最便宜 |
| Gemini 2.5 Pro | 2025年3月25日 | 🧠🌐 推理+多模态 | 未公开（厂商未公开） | 1M | 推理/思维模型，最先进复杂任务模型 |
| Gemini 2.5 Pro TTS | 2025年5月20日 | 🎤 语音合成 | 未公开 | 未公开 | 高保真播客/有声书语音合成 |
| Gemini 3 Flash | 2025年12月17日（Preview，OpenRouter上架日） | 🌐🧠 多模态+推理 | 未公开 | 1M | 前沿性能，成本更低 |
| Gemini 3 Pro Image | 2026年5月28日（Preview） | 🖼️ 文生图 | 未公开 | 65K | 基于3 Pro的图像生成 |
| Gemini 3 Pro Image Preview | 2026年5月28日（Preview） | 🖼️ 文生图 | 未公开 | 65K | 3 Pro图像生成预览版 |
| Gemini 3.1 Flash Image（Nano Banana 2） | 2026年5月28日（Preview） | 🖼️ 文生图 | 未公开 | 131K | 基于3.1 Flash的图像生成 |
| Gemini 3.1 Flash Image Preview | 2026年5月28日（Preview） | 🖼️ 文生图 | 未公开 | 131K | 3.1 Flash图像生成预览版 |
| Gemini 3.1 Flash Lite Image（Nano Banana 2 Lite） 🆕 | 2026年6月30日 | 🖼️ 文生图 | 未公开 | 65K | 最快最便宜文生图，$0.25/$1.5 per 1M |
| Gemini 3.1 Flash Live | 2026年3月26日（Preview） | 🎤🌐 语音+多模态 | 未公开 | 未公开 | 实时对话和语音优先AI应用 |
| Gemini 3.1 Flash TTS | 2026年4月15日（Preview） | 🎤 语音合成 | 未公开 | 未公开 | 低延迟语音生成 |
| Gemini 3.1 Flash-Lite | 2026年5月19日 | 🌐🧠 多模态+推理 | 未公开 | 1M | 成本优化前沿模型（已关闭Preview） |
| Gemini 3.1 Pro | 2026年5月19日（Preview） | 🌐🧠💻🖥️ 多模态+推理+代码+代理 | 未公开 | 1M | 复杂问题解决、代理编程 |
| Gemini 3.1 Pro Preview | 2026年（Preview） | 🌐🧠 多模态+推理 | 未公开 | 1M | 3.1 Pro预览版 |
| Gemini 3.5 Flash | 2026年5月19日（Stable） | 🌐🧠💻🖥️ 多模态+推理+代码+代理 | 未公开 | 1M | 最智能模型，代理和编程任务 |
| Gemini 3.5 Flash Lite | 2026年7月21日 | 🌐🧠💻 多模态+推理+代码 | 未公开 | 1M | 高效子代理模型，多Agent工作流 |
| Gemini 3.6 Flash 🆕 | 2026年7月21日 | 🌐🧠💻🎤👁️ 多模态+推理+代码+视频+音频 | 未公开 | 1M | 高能效旗舰模型，原生音视频/视频输入，Agent工作流，$0.75/$3.75 MTok（优惠至2026-12-31，之后$1.50/$7.50） |
| Gemini 3.5 Live Translate | 2026年8月（Preview；官方模型页 Version 元数据） | 🎤 语音翻译 | 未公开 | 未公开 | 实时语音翻译，70+语言 |
| Gemini Embedding | 2025年 | 📝 嵌入模型 | — | — | 高维向量，语义搜索/分类/RAG |
| Gemini Embedding 2 | 2026年3月10日（Preview；GA 2026年4月22日） | 📝 嵌入模型 | — | — | 多模态嵌入（文本/图像/视频/音频/PDF） |
| Gemini Robotics-ER 1.6 | 2026年4月14日（Preview） | 🤖 机器人推理 | — | — | 具身推理，物理空间理解 |
| Gemma 2（9B/27B） | 2024年6月 | 📝 纯文本 | 9B/27B | 8K | 开源模型升级 |
| Gemma 3 | 2025年3月 | 🌐 多模态 | 1B/4B/12B/27B | 128K | 开源多模态 |
| Gemma 3n | 2025年6月26日（E4B GA） | 📝 纯文本 | E4B | 32K | 端侧轻量开源模型 |
| Gemma 4 26B-A4B | 2026年4月3日（OpenRouter上架日） | 📝 纯文本 | 26B MoE/4B激活 | 262K | 第四代开源MoE模型 |
| Gemma 4 31B | 2026年4月2日（OpenRouter上架日） | 📝 纯文本 | 31B | 262K | 第四代开源稠密模型 |
| Gemma（2B/7B） | 2024年2月 | 📝 纯文本 | 2B/7B | 8K | 开源模型 |
| Imagen 4 | 2025-2026年 | 🖼️ 文生图 | — | — | 文生图模型（已弃用） |
| Lyria 3 Clip | 2026年（Preview） | 🎵 音乐生成 | — | — | 30秒短音乐片段 |
| Lyria 3 Pro | 2026年3月30日（Preview，OpenRouter上架日） | 🎵 音乐生成 | — | — | 全长歌曲生成 |
| Lyria RealTime | 2026年（Experimental） | 🎵 音乐生成 | — | — | 实时流式音乐生成 |
| Nano Banana 2 | 2026年6月18日（OpenRouter上架日） | 🖼️ 文生图 | — | — | 基于Gemini 3.1 Flash，高速图像生成 |
| Nano Banana 2.1 🆕 | 2026年10月6日 | 🖼️ 文生图 | 未公开 | 65K | Flash层级高效图像生成与编辑，改进视觉质量/排版/多轮一致性，$1.5/$7.5 MTok |
| Nano Banana Pro | 2025年11月20日（OpenRouter上架日） | 🖼️ 文生图 | — | — | 基于Gemini 3 Pro，高质量图像生成 |
| Nano Banana（2.5 Flash Image） | 2025年10月7日（OpenRouter上架日） | 🖼️ 文生图 | — | — | 基于Gemini 2.5 Flash，快速创意图像 |
| PaLM 2 | 2023年5月 | 📝 纯文本 | 未公开 | 8K | 上一代基础模型 |
| Veo 3.1 | 2025年10月15日（Preview） | 🎬 文生视频 | — | — | 电影级视频生成+原生音频同步 |
| Veo 3.1 Lite | 2026年（Preview） | 🎬 文生视频 | — | — | 高效低成本视频生成 |
| Genie 4 🆕 | 2026年11月19日（Gemini API 上线日） | 🎬🌐 文生视频+多模态（世界模型） | 未公开（厂商未公开） | 未公开 | 交互式实时世界模型，文本/参考图输入生成连续720p 24fps世界，同步原生音频，实时键盘控制+文本提示改变天气/光照/物体/事件，Gemini推理维持世界状态一致，SynthID水印（Project Genie 消费者版2026年11月18日） |

## 模型详细介绍

### Gemini 1.0系列

Google首个原生多模态大模型家族，从发布之初就支持文本、图像、音频、视频四种模态的输入理解。Ultra为最大最强版本，Pro为中等规模，Nano为端侧部署版本（搭载于Pixel 8 Pro）。在多项基准测试中超越GPT-4。

### Gemini 1.5系列

采用MoE架构，最大突破是支持100万token上下文窗口（后扩展至200万），可一次性处理长达数小时的视频或数千页文档。Flash版本专为速度和成本优化设计。

### Gemini 2.0系列

下一代模型，支持原生工具调用（Function Calling）、实时多模态流式输入。Flash版本率先推出，Pro版本随后跟进。Gemini 2.0 Flash和Flash-Lite已于2026年关闭。

### Gemini 2.5系列

Google的"思维模型"（Thinking Model），内置推理能力，可在回答前进行深度思考：
- **Gemini 2.5 Pro**（2025年3月25日）：最先进复杂任务模型，深度推理和编程能力
- **Gemini 2.5 Flash**（2025年4月17日）：最佳性价比推理模型，低延迟高吞吐
- **Gemini 2.5 Flash-Lite**：2.5系列最快最便宜
- **Gemini 2.5 Flash Live**（2025年5月20日）：实时对话代理，亚秒级原生音频流
- **Gemini 2.5 Flash TTS**（2025年5月20日）：可控文本转语音
- **Gemini 2.5 Pro TTS**（2025年5月20日）：高保真播客/有声书语音合成

### Gemini 4系列（2026年）

- **Gemini 4 Argon**（`gemini-4-argon`，2026年10月13日）：Google 新一代旗舰推理模型，定位复杂软件工程、深度数学与科学问题求解、自主多步 Agent。支持文本、图像、视频、音频与 PDF 输入，统一上下文 1,048,576 tokens，默认最大输出 65,536，长解码场景可扩展至 1M。定价 $2/$10 MTok（优惠价至 2026年11月30日，2026年12月1日起恢复 $4/$20；Batch 为 $1/$5）
- **Gemini 4 Carbon**（`gemini-4-carbon`，2026年11月10日）：Gemini 4 前沿模型，面向编码、Agent 与复杂推理工作，输入支持文本、图像、音频、视频与文件，统一上下文 1,048,576 tokens，支持长解码。定价 $2/$10 MTok（音频输入 $2，缓存读 $0.10，缓存写 $0.1875；Batch 同价）。日期为 OpenRouter 上架日（created 2026-11-10T16:07:51Z），官方文档尚未单列
- **Gemini 4 Hydrogen**（`gemini-4-hydrogen`，2026年11月12日）：Gemini 4 家族的高能效主力模型，面向高吞吐 Agent 工作流、编码与多模型路由，成本与延迟低于 Gemini 4 Carbon。输入支持文本、图像、音频、视频与文件，上下文 1,048,576 tokens，长解码经续写可至 1M 输出，思考深度支持 low/medium/high/xhigh。定价 $1.50/$7.50 MTok（图像/音频输入 $1.50，缓存读 $0.075）。日期为 OpenRouter 上架日（created 2026-11-12T18:01:00Z），官方文档尚未单列
- **Gemini 4 Neon**（`gemini-4-neon`，2026年11月18日）：Gemini 4 家族的中价位高速模型，能力介于 Hydrogen 与 Carbon 之间，定位以更高速度、更低成本达到 Carbon 级质量。面向仓库与终端编码、网页构建、多轮工具调用及多模态 STEM 问题，输入支持文本、图像、音频、视频与文件，上下文 1,048,576 tokens，长解码经续写可至 1M 输出，思考深度支持 low/medium/high/xhigh。定价 $3/$15 MTok（图像/音频输入 $3，缓存读 $0.15）。日期为 OpenRouter 上架日（created 2026-11-18T13:02:57Z），官方文档尚未单列
- **Gemini Helium**（`gemini-helium`，2026年12月18日）：Gemini Hydrogen 的更快、更便宜继任者，面向高吞吐、延迟与成本敏感的任务、工具密集型工作流、并行子代理、编码与日常任务。1M 上下文，$1.50/$7.50 MTok（Batch 半价），支持 minimal/low/medium/high/xhigh 思考档；默认思考下与 Hydrogen 智能持平但输出 token 减少 40% 以上。Artificial Analysis Intelligence Index v5.1 为 55（xhigh，Hydrogen 为 50），Zapier AutomationBench v1.5 52.0%，HLE-Diamond 64.7%，Agents' Last Exam 74.3%，GraphWalks（256k–1M）86.8%。2026年12月23日新增 **Gemini Helium for cyber**（`gemini-helium-cyber-permissive`）变体，仅向 Fairwind Program 白名单账户开放（global/us 端点）。官方公告：blog.google/innovation-and-ai/models-and-research/gemini-models/introducing-gemini-helium/（2026-12-18）；参数规模未公开
- **Gemini 4 Live / Gemini 4 Live Translate**（2026年12月2日）：Gemini 4 家族的实时语音双模型，分别在 Gemini 3.8 Live 与 Gemini 3.5 Live Translate 基础上迭代。`gemini-4-live` 将首音频延迟由 3.8 Live 的 1 秒以上降至 0.39 秒（快 3 倍以上），新增可调思考档位（高思考档 Tau Voice v2 达 79.6%，较 3.8 Live 的 65.1% 提升），并新增自定义音色复刻与主动视频（proactive video）能力；`gemini-4-live-translate` 将实时翻译启动时间缩短近一半，覆盖 70+ 语言、翻译准确度更高，并新增自动回声降低。两款模型共支持 2,000+ 预置音色，经 Google AI Studio 与 Gemini Live API 提供；Gemini 4 Live 已在 Antigravity 与 Gemini app 可用并逐步上线 Search，Gemini 4 Live Translate 上线 Google Translate 与 Google Meet。上下文长度未公开。官方公告：blog.google/innovation-and-ai/models-and-research/gemini-models/gemini-4-live-gemini-4-live-translate/（2026-12-02）

### Gemini 3系列（2026年）

最新一代模型家族：
- **Gemini 3 Flash**（Preview）：前沿性能，成本更低
- **Gemini 3 Pro Image**（Preview）：基于3 Pro的图像生成，65K上下文，2026年5月28日发布
- **Gemini 3.1 Pro**（Preview）：复杂问题解决、代理编程、vibe coding，1M上下文
- **Gemini 3.1 Pro Preview**（Preview）：3.1 Pro预览版，1M上下文
- **Gemini 3.1 Flash-Lite**（Stable）：成本优化前沿模型
- **Gemini 3.1 Flash Image**（Nano Banana 2，Preview）：基于3.1 Flash的图像生成，131K上下文，2026年5月28日发布
- **Gemini 3.1 Flash Lite Image**（Nano Banana 2 Lite，2026年6月30日发布）：最快最经济的文生图模型，65K上下文，$0.25/$1.5 per 1M
- **Gemini 3.1 Flash Live**（Preview）：实时对话和语音优先AI应用
- **Gemini 3.1 Flash TTS**（Preview）：低延迟语音生成
- **Gemini 3.8 Flash**（2026年9月2日）：Google最新、最智能的Flash系列模型，相较3.7 Flash在软件工程、Agent任务与多步推理上有显著提升。1M上下文，65K最大输出，定价 $0.75/$3.75 MTok（优惠价至2026年12月31日，2027年1月1日起 $1.50/$7.50）
- **Gemini 3.8 Live / Live Extended Thinking**（2026年9月15日 GA）：两款音频到音频实时模型。`gemini-3.8-live` 为多数低延迟语音Agent场景默认选择（交错推理、默认异步函数调用、全会话客户端内容更新）；`gemini-3.8-live-extended-thinking` 支持语音交互中的后台推理，适合需更高背景推理的场景
- **Gemini 3.8 Flash TTS / Flash-Lite TTS**（2026年9月22日 GA）：下一代TTS双模型，同时推出 Gemini API Voices 端点（`/v1beta/voices`）与 Voice design/Voice replication/Extended Voice Library（150+预置与自定义音色）。Flash TTS 面向录音棚级创意TTS；Flash-Lite TTS 替代 `gemini-3.1-flash-tts-preview`，面向高吞吐生产
- **Gemini 3.5 Transcribe / Transcribe Live**（2026年8月26日 GA）：基于 Gemini 音频理解的专用语音转写双模型。Transcribe 非流式高精度（85+语言、话语级语言检测、说话人分离、词级时间戳、自定义词汇偏置至1000条）；Transcribe Live 经 Live API WebSocket 双向流式转写，支持 Smart 转写与多种 VAD 策略
- **Gemini 3.7 Flash**（2026年8月14日）：Google最新Flash系列模型，专为快速Agent工作流、编码和多步推理设计，1M上下文，定价 $0.375/$1.875 MTok（2026年10月8日起弃用，请求自动路由至 gemini-3.8-flash）
- **Gemini 3.6 Flash**（2026年7月21日）：高能效旗舰Flash模型，原生支持视频/音频输入，适合 Agent 工作流，1M上下文，定价 $0.75/$3.75 MTok（优惠价至2026年12月31日，2027年1月1日起 $1.50/$7.50）
- **Gemini 3.5 Flash Lite**（2026年7月21日）：最快最经济的3.5系列模型，成本优化前沿性能，也可作为高效子代理模型用于多Agent工作流，1M上下文，定价 $0.30/$2.50 MTok
- **Gemini 3.5 Flash**（2026年5月19日，Stable）：最智能模型，代理和编程任务的持续前沿性能，1M上下文，定价 $1.50/$9 MTok
- **Gemini 3.5 Live Translate**（Preview，2026年8月）：实时语音翻译，70+语言。官方模型页（docs.cloud.google.com `vertex-ai/generative-ai/docs/models/gemini/3-5-live-translate`）Version 元数据给出发布日期 2026 年 8 月
- **Gemini Transcribe 1 / Gemini Transcribe Live 1**（2026年12月10日）：首批采用「Gemini Audio」新命名体系的语音转写双模型，接续 Gemini 3.5 Transcribe / Transcribe Live。`Gemini Transcribe Live 1` 面向实时流式转写与级联语音Agent、实时电话（8kHz 电话音频），支持 88 种语言，强化短句/嘈杂环境与字母数字识别，流式 WER 2.6%（Voice Arena 流式 WER 与实体准确率 #1）；`Gemini Transcribe 1` 面向批量转写，支持最长 8 小时录音、词级时间戳、15 分钟以内录音分离最多 8 位说话人、93 种语言，非流式 WER 2.2%（较前代 2.6% 下降），处理速度约快 30%。两者均支持最多 1,000 条自定义词汇偏置并自动返回语言标签，经 Google AI Studio 与 Gemini API 提供。上下文长度与定价未公开。官方公告：blog.google/innovation-and-ai/models-and-research/gemini-models/gemini-transcribe-1/（2026-12-10）
- **Gemini Live 1 / Gemini Live Duplex 1**（2026年12月16日）：基于 Gemini 4 Live 升级的实时音视频对话双模型，采用 Gemini Transcribe 1 起的新命名体系。`gemini-live-1` 面向全球规模的生产级语音 Agent，支持 70+ 语言与 2,000+ 音色，改进多语言任务完成度、工具调用时旁白流畅度与长对话音质，Sierra Tau-Bench 3.0 Voice 88.0%（前代 79.2%），Artificial Analysis Speech-to-Speech 指数 #3，并驱动 Gemini app 新版 Gemini Live（支持通话异步任务与通话后操作）；`gemini-live-duplex-1` 为首个可同时看、听、说的全双工模型，支持共享对话轮次、容忍打断、主动插话，并在说话时通过并行音视频流持续看视频，主要针对英语优化，支持 2,000+ 音色，Full-Duplex-Bench v1.5 平均 88.4%，Artificial Analysis Speech-to-Speech 指数 #1。两者支持隐式上下文缓存（缓存输入 95% 折扣）与 SynthID 音频水印。上下文与定价未公开。官方公告：blog.google/innovation-and-ai/models-and-research/gemini-models/gemini-live-duplex-1/（2026-12-16）

### 图像生成系列

Google在图像生成领域推出多个品牌：
- **Nano Banana 2 Lite**（Gemini 3.1 Flash Lite Image）：最快最经济的文生图，$0.25/$1.5 per 1M
- **Nano Banana 2**（Gemini 3.1 Flash Image）：基于3.1 Flash的图像生成/编辑，强调速度
- **Nano Banana 2.1**（gemini-nano-banana-2.1，2026年10月6日）：Flash层级高效图像生成与编辑模型，接替Nano Banana 2和Nano Banana Pro，改进产品重新语境化、视觉质量、排版和多轮一致性，65K上下文，$1.5/$7.5 MTok
- **Nano Banana 3**（`gemini-nano-banana-3`，2026年12月8日）：Google 迄今最精准的图像生成/编辑模型，接替 Nano Banana 2.1。具备更强的图像空间理解：可按点选、涂鸦或提示词隔离单个对象，将平面图像拆分为背景/物体/文字图层并补全遮挡区域，按 hex 色值与字体名精确改色/改字，生成透明背景素材，并可经 API 与 Google Flow 请求 SVG 实现可编辑文字与场景感知特效；改进多轮一致性、角色一致性、文字渲染与本地化、品牌风格控制（多参考图）、真实世界知识检索（结合 Gemini 知识+网页搜索）与构图比例适配。原生 1K/2K 输出，可放大至 4K/8K。经 Gemini app、Google AI Studio / Gemini API、Gemini for business、Google Flow 提供；OpenRouter 定价 $1.5/$7.5 MTok（图像输出 $30/M，网络搜索 $0.014/次）。官方公告：blog.google/innovation-and-ai/models-and-research/gemini-models/nano-banana-3/（2026-12-08）；参数规模未公开
- **Nano Banana Pro**（Gemini 3 Pro Image）：基于Gemini Pro的图像生成，强调质量和上下文
- **Imagen 4**：文生图模型（已弃用）

### 视频生成系列

- **Gemini Omni Flash**（`gemini-omni-1.1-flash`，2026年8月27日 GA）：高速对话式视频生成与编辑模型，经 Interactions API 提供，支持视频扩展（延续片尾）、首尾帧插值（image_to_video，最多2张图）、360p/720p/1080p/4K 分辨率（1080p/4K 为超分生成）
- **Gemini Omni 1.2 Flash**（`gemini-omni-1.2-flash`，2026年11月5日）：Omni 1.1 Flash 的继任者，Google 原生多模态视频生成与编辑模型，单段可生成最长15秒视频，131,072 tokens 上下文，定价 $1.50/$9 MTok。日期为 OpenRouter 上架日（created 2026-11-05T17:16:01Z）。
- **Veo 3.1**（Preview）：电影级视频生成，高级创意控制+原生音频同步
- **Veo 3.1 Lite**（Preview）：高效低成本视频生成/编辑

### 世界模型系列

- **Genie 4**（2026年11月19日 Gemini API 上线）：Google DeepMind 推出的交互式实时世界模型，用于生成并进入可探索的数字世界。经 Gemini API（Interactions API）与 Google AI Studio 提供；从文本提示、参考图像或两者结合出发，可生成连续 720p、24fps 的世界，并同步原生音频（环境音景、音效到角色对话）。配合实时键盘控制与文本提示，可在运行中导航环境并即时改变天气、光照、物体或事件；由 Gemini 推理维持世界状态的一致与连贯。支持交互式体验原型、空间概念设计可视化、机器人与 AI Agent 训练等场景。所有输出均带不可感知的 SynthID 水印。官方公告：Genie 4 于 2026年11月18日向符合条件的 Google AI Ultra 订阅用户上线（Project Genie），2026年11月19日经 Gemini API 面向开发者开放（blog.google/innovation-and-ai/technology/developers-tools/genie-4-in-gemini-api/）。参数规模与上下文长度均未公开

### 音乐生成系列

- **Lyria 4**（`lyria-4`，2026年12月15日 OpenRouter 上架）：新一代音乐生成模型，可生成约 45 秒至 5 分钟的全长歌曲，48 kHz 立体声，默认 192 kbps MP3（可选 16-bit PCM WAV）；支持文本+一段纯器乐音频输入（3 秒至约 307 秒，拒绝含人声/说话的音频）、多轮编辑（局部重绘、续写/前插/插入、歌词编辑/翻译、翻唱与单轨编辑），歌曲结构与歌词随音频一并返回，输出带 SynthID 与 C2PA 元数据；付费层 $0.10/首（每次请求，含编辑轮次，无音频返回不扣费）。⚠️ `lyria-realtime-exp` 与 Live Music API 于 2026年12月15日关停。日期为 OpenRouter 上架日，官方模型页尚未单列
- **Lyria 3.5**（`lyria-3.5`，2026年9月3日 GA）：下一代音乐生成模型，全长歌曲生成，旋律连贯性/自然人声/时长与结构精细控制更佳，支持文本+图像输入，44.1kHz 立体声高质量输出
- **Lyria 3 Pro**（Preview）：全长歌曲生成，复杂结构一致性
- **Lyria 3 Clip**（Preview）：30秒短音乐片段
- **Lyria RealTime**（Experimental）：实时流式音乐生成

### 代理与工具模型

- **Computer Use**（Preview）：屏幕理解+UI操作模型，可点击/输入/导航
- **Deep Research**（Preview）：自主多步骤研究，生成引用报告
- **Deep Research Max**（Preview）：最大深度研究
- **Antigravity Agent**（Preview）：通用代理，自主规划/推理/运行代码/管理文件/浏览网页；2026年9月17日发布 09-2026 版（`antigravity-preview-09-2026`），替换并弃用 05-2026 版
- **Gemini Robotics ER 2**（Preview，2026年7月30日）：具身推理双端点 `gemini-robotics-er-2-preview` / `-streaming-preview`，高级空间推理、Agent化代码执行、多工具编排、视频时刻查找、多机器人协调；⚠️ 旧版 `gemini-robotics-er-1.6-preview` 于2026年8月31日关停
- **Gemini Robotics-ER 1.6**（Preview）：具身推理模型，理解物理空间，⚠️ 2026年8月31日已关停

### Gemma系列

Google的开源模型系列，基于Gemini技术。Gemma 3首次在开源模型中实现原生多模态支持，参数规模从1B到27B，支持128K上下文。
- **Gemma 3n**（2025年6月26日，E4B GA）：端侧轻量开源模型，E4B参数，32K上下文
- **Gemma 4 26B-A4B**：第四代开源MoE模型，26B总参数4B激活，262K上下文
- **Gemma 4 31B**：第四代开源稠密模型，31B参数，262K上下文
- **EmbeddingGemma for Biomedicine**（2026年12月17日）：基于 Gemma 4 的开放轻量多模态生物医学嵌入模型，文本编码器 270M、文本+图像编码器 440M、统一检查点 740M（含保留的 300M 音频编码器），8,192 上下文，投影到 768 维共享空间；覆盖医学图像（放射/皮肤/眼科/病理）、临床文本与单细胞基因表达，支持 Matryoshka 截断至 512/256 维，HAI-DEF 许可；官方称在 33 个生物医学基准中 32 个优于基线，并可在本地/离线通过 LiteRT-LM 部署。官方公告：blog.google/innovation-and-ai/technology/health/embeddinggemma-biomed/（2026-12-17）

### 定价体系（当前主要模型）

| 模型 | 输入价格 ($/MTok) | 输出价格 ($/MTok) | 上下文 |
|------|------|------|------|
| Gemini Helium | $1.50 | $7.50 | 1M |
| Gemini 4 Carbon | $2 | $10 | 1M |
| Gemini 4 Argon | $2（2026-12-01 起 $4） | $10（2026-12-01 起 $20） | 1M |
| Gemini 2.5 Pro | $1.25 | $10 | 1M |
| Gemini 2.5 Flash | $0.30 | $2.50 | 1M |
| Gemini 2.5 Flash-Lite | $0.10 | $0.40 | 1M |
| Gemini 2.5 Flash Image（Nano Banana） | $0.30 | $2.50 | 32K |
| Gemini 3 Flash Preview | $0.50 | $3 | 1M |
| Gemini 3 Pro Image Preview（Nano Banana Pro） | $2 | $12 | 65K |
| Gemini 3.1 Flash Lite | $0.25 | $1.50 | 1M |
| Gemini 3.1 Flash Lite Image（Nano Banana 2 Lite） | $0.25 | $1.50 | 65K |
| Gemini 3.1 Flash Image（Nano Banana 2） | $0.50 | $3 | 131K |
| Nano Banana 3 | $1.5 | $7.5 | 131K |
| Nano Banana 2.1 | $1.5 | $7.5 | 65K |
| Gemini 3.1 Pro Preview | $2 | $12 | 1M |
| Gemini 3.5 Flash Lite | $0.30 | $2.50 | 1M |
| Gemini 3.5 Flash | $1.50 | $9 | 1M |
| Gemini 3.7 Flash | $0.375 | $1.875 | 1M |
| Gemini 3.6 Flash | $0.75（至2026-12-31，之后$1.50） | $3.75（至2026-12-31，之后$7.50） | 1M |

### 模型状态说明

- **Stable**：稳定版，推荐生产使用
- **Preview**：预览版，可用于生产但可能有限制
- **Experimental**：实验版，不适合生产
- **Deprecated**：已弃用，将退役
- **Shut down**：已关闭

### ⚠️ 弃用与退役通知（2026年10月）

- `gemini-3.1-flash-image` 于 2026年10月6日弃用，由 Nano Banana 2.1 接替
- `gemini-3.7-flash` 于 2026年10月8日弃用，迁移至 `gemini-3.8-flash`；`gemini-3.5-flash` 迁移至 `gemini-3.6-flash`
- `deep-research-pro-preview-12-2025` 于 2026年10月23日关停
- `antigravity-preview-05-2026` 于 2026年10月5日关停（由 09-2026 版接替）
- `gemini-robotics-er-1.6-preview` 于 2026年8月31日关停（由 Robotics ER 2 接替）
- `gemini-omni-flash-preview` 于 2026年9月30日弃用（由 `gemini-omni-1.1-flash` 接替）
- `lyria-realtime-exp` 与 Live Music API 于 2026年12月15日关停（无自动路由）
- `gemini-3.1-flash-tts-preview` 于 2026年9月30日仍可用但推荐迁移至 3.8 Flash TTS / Flash-Lite TTS
- Imagen 4、Gemini 3 系列图像模型（`imagen-4.0-*-generate-001`）于 2026年8月17日关停；Veo 旧版（veo-2.0 等）于 2026年6月30日关停
- 2026年9月18日起 Gemini 2.5 系列限制为仅历史活跃用户可访问（未弃用，新项目请使用 3.5 Flash-Lite / 3.8 Flash）
