# OpenAI

## 公司简介

| 项目 | 内容 |
|------|------|
| 国家 | 美国 |
| 总部 | 旧金山 |
| 成立时间 | 2015年12月 |
| 创始人 | Sam Altman、Greg Brockman、Ilya Sutskever、Elon Musk 等 |
| 定位 | 通用人工智能（AGI）研究与商业化 |

> **功能属性图例**：📝 纯文本 | 🌐 多模态（文本+图像+音频） | 🖼️ 文生图 | 🎬 文生视频 | 👁️ 视觉理解 | 🎤 语音 | 🧠 推理 | 💻 代码 | 🖥️ 计算机操作

## 模型总览

| 版本 | 发布时间 | 功能属性 | 参数规模 | 上下文长度 | 主要特点 |
|------|------|------|------|------|------|
| DALL·E 2 | 2022年4月13日（论文；beta 2022年7月20日） | 🖼️ 文生图 | — | — | 扩散模型 |
| DALL·E 3 | 2023年10月19日（ChatGPT Plus/Enterprise；API 2023年11月6日） | 🖼️ 文生图 | — | — | 内置ChatGPT提示词优化 |
| GPT Image 2 | 2025-2026年 | 🖼️ 文生图 | — | — | 最新图像生成模型 |
| GPT-3.5 Turbo | 2022年11月30日 | 📝 纯文本 | ~20B（推测） | 4K/16K | ChatGPT首发，指令微调 |
| GPT-3.5 Turbo Instruct | 2023年 | 📝 纯文本 | ~20B（推测） | 4K | 指令跟随版本，兼容Completions API |
| GPT-3（davinci-003等） | 2020年6月11日（GPT-3 API；davinci-003 为 2022年11月28日） | 📝 纯文本 | 175B | 4K | 自回归语言模型 |
| GPT-4 Turbo（1106/0125） | 2023年11月6日（0125版为2024年1月25日） | 🌐 多模态 | 同GPT-4 | 128K | JSON模式，成本降3倍 |
| GPT-4.1 | 2025年4月14日 | 🌐 多模态 | 未公开 | 1M | 编程和指令遵循提升 |
| GPT-4.1 mini | 2025年4月14日 | 🌐 多模态 | 未公开 | 1M | 轻量版 |
| GPT-4.1 nano | 2025年4月14日 | 🌐 多模态 | 未公开 | 1M | 最小版本，$0.10/$0.40 MTok |
| GPT-4.5（Orion） | 2025年2月27日 | 🌐 多模态 | 未公开（推测极大） | 128K | 最大非推理模型 |
| GPT-4（0613） | 2023年3月14日 | 🌐 多模态 | ~1.8T MoE（推测） | 8K/32K | 图像输入，推理大幅提升 |
| GPT-4o mini | 2024年7月18日 | 🌐 多模态 | 未公开（推测8B） | 128K | 成本为4o的1/10 |
| GPT-4o mini search preview | 2025年3月11日 | 🌐🔍 多模态+搜索 | 未公开 | 128K | 搜索增强轻量预览版 |
| GPT-4o mini Transcribe | 2025年3月20日 | 🎤 语音识别 | — | — | 基于GPT-4o mini的语音转文本 |
| GPT-4o search preview | 2025年3月11日 | 🌐🔍 多模态+搜索 | 未公开 | 128K | 搜索增强预览版 |
| GPT-4o Transcribe | 2025年3月20日 | 🎤 语音识别 | — | — | 基于GPT-4o的语音转文本 |
| GPT-4o（2024-05-13） | 2024年5月13日 | 🌐 多模态 | 未公开 | 128K | Omni全模态，音频+视觉 |
| GPT-4o（2024-08-06） | 2024年8月6日 | 🌐 多模态 | 未公开 | 128K | 结构化输出增强 |
| GPT-4o（2024-11-20） | 2024年11月20日 | 🌐 多模态 | 未公开 | 128K | GPT-4o更新版 |
| GPT-4 Turbo | 2024年 | 🌐 多模态 | 未公开 | 128K | 统一版GPT-4 Turbo，$10/$30 MTok |
| GPT-5 | 2025年8月7日 | 🌐🧠🖥️ 多模态+推理+计算机操作 | 未公开 | 400K | GPT-5系列首发 |
| GPT-5-chat（gpt-5-chat） | 2026年 | 📝 纯文本 | 未公开 | 128K | GPT-5聊天优化版，$1.25/$10 MTok |
| GPT-5-codex（gpt-5-codex） | 2026年 | 💻🧠 代码+推理 | 未公开 | 400K | 代码专用模型 |
| GPT-5-image-mini（gpt-5-image-mini） | 2025年10月16日 | 🖼️ 文生图 | 未公开 | 400K | 图像生成轻量版 |
| GPT-5-image（gpt-5-image） | 2025年10月14日 | 🖼️🧠 文生图+推理 | 未公开 | 400K | 图像生成+推理，$10/$10 MTok |
| GPT-5-mini（gpt-5-mini） | 2025年8月7日 | 🌐🧠🖥️ 多模态+推理+计算机操作 | 未公开 | 400K | 轻量版 |
| GPT-5-nano（gpt-5-nano） | 2025年8月7日 | 🌐 多模态 | 未公开 | 400K | 最小版本 |
| GPT-5-pro（gpt-5-pro） | 2025年10月6日 | 🌐🧠🖥️ 多模态+推理+计算机操作 | 未公开 | 400K | GPT-5增强版，$15/$120 MTok |
| GPT-5.1-chat（gpt-5.1-chat） | 2026年 | 📝 纯文本 | 未公开 | 128K | 5.1聊天优化版，$1.25/$10 MTok |
| GPT-5.1-codex-max（gpt-5.1-codex-max） | 2025年12月4日 | 💻 代码 | 未公开 | 400K | 5.1代码增强版，$1.25/$10 MTok |
| GPT-5.1-codex-mini（gpt-5.1-codex-mini） | 2025年11月13日 | 💻 代码 | 未公开 | 400K | 5.1代码轻量版，$0.25/$2 MTok |
| GPT-5.1-codex（gpt-5.1-codex） | 2025年11月13日 | 💻 代码 | 未公开 | 400K | 5.1代码标准版，$1.25/$10 MTok |
| GPT-5.1（gpt-5.1） | 2025年11月13日 | 🌐🧠🖥️ 多模态+推理+计算机操作 | 未公开 | 400K | $1.25/$10 MTok |
| GPT-5.2-chat（gpt-5.2-chat） | 2026年 | 📝 纯文本 | 未公开 | 128K | 5.2聊天优化版，$1.75/$14 MTok |
| GPT-5.2-codex（gpt-5.2-codex） | 2026年1月14日 | 💻🧠 代码+推理 | 未公开 | 400K | 5.2代码专用版，$1.75/$14 MTok |
| GPT-5.2-pro（gpt-5.2-pro） | 2025年12月10日 | 🌐🧠🖥️ 多模态+推理+计算机操作 | 未公开 | 400K | 5.2增强版，$21/$168 MTok |
| GPT-5.2（gpt-5.2） | 2025年12月10日 | 🌐🧠🖥️ 多模态+推理+计算机操作 | 未公开 | 400K | $1.75/$14 MTok |
| GPT-5.3-chat（gpt-5.3-chat） | 2026年 | 📝 纯文本 | 未公开 | 128K | 5.3聊天优化版，$1.75/$14 MTok |
| GPT-5.3-codex（gpt-5.3-codex） | 2026年2月24日 | 💻🧠 代码+推理 | 未公开 | 400K | 5.3代码专用版，$1.75/$14 MTok |
| GPT-6.3 Astra（gpt-6.3-astra）🆕 | 2026年12月11日 | 🌐🧠 多模态+推理（原生音频/视频理解） | 未公开（厂商未公开） | 1050K（128K输出） | GPT-6系列最新旗舰，首次原生理解音频与视频，引入持久模式（Persistent mode，可独立工作数小时至一天），工程/前端/视觉设计增强，Terminal-Bench 4.1 67.3%、Vals Code Migration 89.6%，标准/快速模式提速25%，$8/$40 MTok（>272K输入 $16/$60） |
| GPT-6.2 Cyber（gpt-6.2-cyber）🆕 | 2026年12月21日 | 🧠 推理（网络安全） | 未公开（厂商未公开） | 1050K（922K输入/128K输出） | GPT-6 家族网络安全模型，Daybreak Red 计划授权，面向授权漏洞调查、复现与补丁验证，仅文本输入输出，Responses API，$40/$200 MTok（缓存读$2，>272K输入 $80/$300） |
| GPT-6.2 Astra（gpt-6.2-astra）🆕 | 2026年11月17日 | 🌐🧠 多模态+推理 | 未公开（厂商未公开） | 1050K（128K输出） | GPT-6.2系列旗舰，面向工程设计/专业工作/科研，网页、幻灯片与3D设计视觉推理增强，单任务成本不到GPT-6 Astra的1/3，$8/$40 MTok（>272K输入 $16/$60）；日期为OpenRouter上架日 |
| GPT-6.2 Astra Pro（gpt-6.2-astra-pro）🆕 | 2026年11月17日 | 🌐🧠 多模态+推理 | 未公开（厂商未公开） | 1050K（128K输出） | Astra的Pro推理模式版本（reasoning.mode=pro），$8/$40 MTok（>272K输入 $16/$60）；日期为OpenRouter上架日 |
| GPT-6.2 Sol（gpt-6.2-sol）🆕 | 2026年11月17日 | 🌐🧠 多模态+推理 | 未公开（厂商未公开） | 1050K（128K输出） | GPT-6.1 Sol升级版，位于旗舰Astra之下，面向日常多步Agent工作流与技术/非技术写作，$2/$10 MTok（>272K输入 $4/$15）；日期为OpenRouter上架日 |
| GPT-6.2 Sol Pro（gpt-6.2-sol-pro）🆕 | 2026年11月17日 | 🌐🧠 多模态+推理 | 未公开（厂商未公开） | 1050K（128K输出） | Sol的Pro推理模式版本（reasoning.mode=pro），$2/$10 MTok（>272K输入 $4/$15）；日期为OpenRouter上架日 |
| GPT-5.4 | 2026年3月5日 | 🌐🧠🖥️ 多模态+推理+计算机操作 | 未公开（厂商未公开） | 1050K | 知识截止2025年8月，$2.50/$15 MTok |
| GPT-5.4 mini | 2026年3月17日 | 🌐🧠🖥️ 多模态+推理+计算机操作 | 未公开（厂商未公开） | 400K | 轻量版，$0.75/$4.50 MTok |
| GPT-5.4 nano | 2026年3月17日 | 🌐 多模态 | 未公开（厂商未公开） | 400K | 最小版本，$0.20/$1.25 MTok |
| GPT-5.4-image-2（gpt-5.4-image-2） | 2026年4月21日 | 🖼️ 文生图 | 未公开 | 272K | 5.4图像生成版，$8/$15 MTok |
| GPT-5.4-pro（gpt-5.4-pro） | 2026年3月5日 | 🌐🧠🖥️ 多模态+推理+计算机操作 | 未公开 | 1050K | 5.4增强版，$30/$180 MTok |
| GPT-5.5-pro（gpt-5.5-pro） | 2026年4月24日 | 🌐🧠🖥️ 多模态+推理+计算机操作 | 未公开 | 1050K | GPT-5.5增强版，$30/$180 MTok |
| GPT-5.5（gpt-5.5） | 2026年4月23日 | 🌐🧠🖥️ 多模态+推理+计算机操作 | 未公开（厂商未公开） | 1050K | 最新旗舰，知识截止2025年12月，$5/$30 MTok |
| GPT-5.6 Sol（gpt-5.6-sol） | 2026年7月9日 | 🌐🧠💻 多模态+推理+代码 | 未公开 | 1050K | 旗舰级，复杂推理/编程/Agent，2026年8月21日降价至 $4/$20 MTok（促销价至少至11月21日） |
| GPT-5.6 Sol Pro（gpt-5.6-sol-pro） | 2026年7月9日 | 🌐🧠💻 多模态+推理+代码 | 未公开 | 1050K | Sol的Pro推理模式版本，$4/$20 MTok |
| GPT-5.6 Terra（gpt-5.6-terra） | 2026年7月9日 | 🌐🧠💻 多模态+推理+代码 | 未公开 | 1050K | 中端，日常编码/推理/Agent，$2/$12 MTok（2026年7月30日降价20%） |
| GPT-5.6 Terra Pro（gpt-5.6-terra-pro） | 2026年7月9日 | 🌐🧠💻 多模态+推理+代码 | 未公开 | 1050K | Terra的Pro推理模式版本，$2/$12 MTok |
| GPT-5.6 Luna（gpt-5.6-luna） | 2026年7月9日 | 🌐🧠 多模态+推理 | 未公开 | 1050K | 高性价比，高速轻量任务，$0.20/$1.20 MTok（2026年7月30日降价80%） |
| GPT-5.6 Luna Pro（gpt-5.6-luna-pro） | 2026年7月9日 | 🌐🧠 多模态+推理 | 未公开 | 1050K | Luna的Pro推理模式版本，$0.20/$1.20 MTok |
| GPT-5.6 Cyber（gpt-5.6-cyber）🆕 | 2026年8月7日 | 🧠 推理（网络安全） | 未公开（厂商未公开） | 未公开 | Daybreak Red 专用安全模型，授权漏洞复现/利用验证/渗透测试/红队，$12.5/$75 MTok |
| GPT-6 Astra（gpt-6-astra） | 2026年9月3日 | 🌐 多模态 | 未公开（厂商未公开） | 1050K | GPT-6系列首作，旗舰模型，长时程任务突出，$10/$50 MTok（>272K输入 $20/$75）；⚠️ 2026年9月11日起 OpenRouter 上线 `gpt-astra-latest` 路由别名 |
| GPT-6 Astra Pro（gpt-6-astra-pro） | 2026年9月3日 | 🌐🧠 多模态+推理 | 未公开（厂商未公开） | 1050K（128K输出） | Astra的Pro推理模式版本（reasoning.mode=pro），$10/$50 MTok |
| GPT-6 Cyber（gpt-6-cyber）🆕 | 2026年11月5日 | 🧠 推理（网络安全） | 未公开（厂商未公开） | 1050K（922K输入/128K输出） | Daybreak Red 计划授权，面向授权漏洞调查、复现与修复验证，支持文本+图像输入与工具调用，Responses API，$20/$100 MTok（缓存读$2，>272K输入 $40/$150） |
| GPT-6 Luna（gpt-6-luna）🆕 | 2026年9月22日 | 🌐🧠🖥️ 多模态+推理+计算机操作 | 未公开（厂商未公开） | 1050K（128K输出） | GPT-6系列高速低成本型号，高并发/低延迟场景，$0.10/$0.50 MTok（>272K输入 $0.20/$0.75） |
| GPT-6 Luna Decisions（gpt-6-luna-decisions）🆕 | 2026年10月6日 | 🌐 多模态（结构化判定输出） | 未公开（厂商未公开） | 1050K | GPT-6 Luna 经 Decisions API 提供，不生成文本而返回类型化概率答案（noul/choice/score），输入 $0.10/MTok、输出不计费 |
| GPT-6 Luna Pro（gpt-6-luna-pro）🆕 | 2026年9月22日 | 🌐🧠🖥️ 多模态+推理+计算机操作 | 未公开（厂商未公开） | 1050K（128K输出） | Luna的Pro推理模式版本（reasoning.mode=pro），$0.10/$0.50 MTok |
| GPT-6 Sol（gpt-6-sol）🆕 | 2026年9月22日 | 🌐🧠💻🖥️ 多模态+推理+代码+计算机操作 | 未公开（厂商未公开） | 1050K（128K输出） | GPT-6系列高性价比高端型号，Agent化编程/长时程软件工程，$2/$10 MTok（>272K输入 $4/$15） |
| GPT-6 Sol Pro（gpt-6-sol-pro）🆕 | 2026年9月22日 | 🌐🧠💻🖥️ 多模态+推理+代码+计算机操作 | 未公开（厂商未公开） | 1050K（128K输出） | Sol的Pro推理模式版本（reasoning.mode=pro），$2/$10 MTok |
| GPT-6.1 Sol（gpt-6.1-sol）🆕 | 2026年9月29日 | 🌐🧠💻🖥️ 多模态+推理+代码+计算机操作 | 未公开（厂商未公开） | 1050K（128K输出） | GPT-6 Sol升级版，事实错误更少、更遵守明确限制与用户意图，$2/$10 MTok（>272K输入 $4/$15） |
| GPT-6.1 Sol Pro（gpt-6.1-sol-pro）🆕 | 2026年9月29日 | 🌐🧠💻🖥️ 多模态+推理+代码+计算机操作 | 未公开（厂商未公开） | 1050K（128K输出） | GPT-6.1 Sol的Pro推理模式版本（reasoning.mode=pro），$2/$10 MTok |
| GPT-6.1 Terra（gpt-6.1-terra）🆕 | 2026年10月26日 | 🌐🧠💻 多模态+推理+代码 | 未公开（厂商未公开） | 1050K（128K输出） | GPT-6.1系列中端型号，定价低于GPT-6.1 Sol，面向日常Agent化/编码/写作，擅长理解截图，$1/$5 MTok（>272K输入 $2/$7.50） |
| GPT-6.1 Terra Pro（gpt-6.1-terra-pro）🆕 | 2026年10月26日 | 🌐🧠💻 多模态+推理+代码 | 未公开（厂商未公开） | 1050K（128K输出） | Terra的Pro推理模式版本（reasoning.mode=pro），$1/$5 MTok（>272K输入 $2/$7.50） |
| GPT-Transcribe（gpt-transcribe）🆕 | 2026年7月28日 | 🎤 语音识别 | — | — | 高精度文件转写+Realtime最终转写，支持转写上下文/关键词提示/多语言，$0.0045/分钟 |
| GPT-Live-Transcribe（gpt-live-transcribe）🆕 | 2026年7月28日 | 🎤 语音识别（流式） | — | — | 低延迟实时流式转写，$0.017/分钟；whisper-1/gpt-4o-transcribe系列替代品（⚠️ 旧模型2027年2月26日关停） |
| GPT-Live 1（gpt-live-1）🆕 | 2026年9月10日 | 🎤 语音交互 | — | — | 全双工自然语音对话（平滑打断处理），支持Responses委托后端模型；2026年10月16日新增prompt-to-voice自定义音色与9种自然音色，$0.05/分钟 |
| GPT-Live-1.2（gpt-live-1.2）🆕 | 2026年12月18日 | 🎤 语音交互 | — | — | 全双工语音+实时视频输入（WebRTC），边听边说并回应摄像头画面，新增10种内置音色/音频委托/语音急切度控制，音频会话$0.05/分钟、视频$0.07/分钟、待机$0.02/分钟 |
| GPT-Live-1.1（gpt-live-1.1）🆕 | 2026年11月19日 | 🎤 语音交互 | — | — | 全双工多语言语音模型，改进多语言音质、转写准确度与音色一致性，活跃会话$0.05/分钟、待机$0.02/分钟 |
| GPT-Realtime-2.1（gpt-realtime-2.1）🆕 | 2026年7月6日 | 🎤🧠 语音+推理 | — | — | 实时推理语音模型，改进字母数字识别/静音噪声处理/打断行为，$4/$24 MTok；⚠️ 替代gpt-realtime（2027年1月20日关停） |
| GPT-Realtime-2.1 Mini（gpt-realtime-2.1-mini）🆕 | 2026年7月6日 | 🎤🧠 语音+推理 | — | — | 更快更低成本蒸馏版实时推理语音模型，$0.6/$2.4 MTok；TTS系列关停的官方替代品 |
| GPT-Image-2.5 Sunburst（gpt-image-2.5-sunburst）🆕 | 2026年9月8日 | 🖼️ 文生图/图像编辑 | 未公开（厂商未公开） | 未公开 | 最强图像生成+编辑（编辑精度优先），支持xhigh/max质量档，沿用GPT Image 2 token计价，$5/$30 MTok |
| GPT-Image-2.5 Flare（gpt-image-2.5-flare）🆕 | 2026年9月8日 | 🖼️ 文生图/图像编辑 | 未公开（厂商未公开） | 未公开 | 快速高质量日常图像生成，支持xhigh/max质量档，$5/$30 MTok |
| GPT-Image-2.6 Sunburst（gpt-image-2.6-sunburst）🆕 | 2026年11月4日 | 🖼️ 文生图/图像编辑 | 未公开（厂商未公开） | 未公开 | 详细构图与精细图像编辑，支持markup-guided编辑/SVG/GIF输出，文本输入$5、图像输入$8、图像输出$30 /MTok |
| GPT-Image-2.6 Flare（gpt-image-2.6-flare）🆕 | 2026年11月4日 | 🖼️ 文生图/图像编辑 | 未公开（厂商未公开） | 未公开 | 快速图像生成与编辑，支持markup-guided编辑/SVG/GIF输出，文本输入$5、图像输入$8、图像输出$30 /MTok |
| GPT-Rosalind（gpt-rosalind-research）🆕 | 2026年9月8日 | 🧠 推理（生命科学） | 未公开（厂商未公开） | 未公开 | 生命科学推理模型，经trusted-access计划向获批机构开放，$5/$25 MTok（缓存输入$0.50，2026年10月5日起计费） |
| GPT-Audio-mini（gpt-audio-mini） | 2026年1月19日 | 🎤🌐 语音+多模态 | 未公开 | 128K | 语音交互轻量版 |
| GPT-Audio（gpt-audio） | 2026年1月19日 | 🎤🌐 语音+多模态 | 未公开 | 128K | 语音交互模型 |
| GPT-Chat-Latest（gpt-chat-latest） | 2026年 | 📝 纯文本 | 未公开 | 400K | 聊天优化版，$5/$30 MTok |
| GPT-OSS-120B（gpt-oss-120b） | 2025年8月5日 | 📝 纯文本（开源） | 120B | 131K | 开源模型 |
| GPT-OSS-20B（gpt-oss-20b） | 2025年8月5日 | 📝 纯文本（开源） | 20B | 131K | 开源轻量模型 |
| GPT-OSS-Safeguard-20B（gpt-oss-safeguard-20b） | 2025年10月29日 | 📝 纯文本（开源） | 20B | 131K | 开源安全防护模型 |
| GPT-Realtime mini | 2025年10月6日 | 🎤 语音交互 | — | — | 成本优化版实时语音 |
| GPT-Realtime-1.5 | 2026年2月23日 | 🎤 语音交互 | — | — | 最佳音频输入输出模型 |
| GPT-Realtime-2 | 2026年5月6日 | 🎤 语音交互 | — | — | 推理型实时语音交互模型 |
| GPT-Realtime-Translate | 2026年5月6日 | 🎤 语音翻译 | — | — | 流式语音到语音翻译 |
| GPT-Realtime-Whisper | 2026年5月6日 | 🎤 语音识别 | — | — | 流式语音转文本 |
| o1-mini | 2024年9月12日 | 🧠💻 推理+代码 | 未公开 | 128K | 轻量推理模型 |
| o1-preview | 2024年9月12日 | 🧠 推理 | 未公开 | 128K | 首个推理模型 |
| o1-pro（o1-pro） | 2025年3月19日 | 🧠 推理 | 未公开 | 200K | o1增强版，$150/$600 MTok |
| o1（2024-12-17） | 2024年12月17日 | 🧠 推理 | 未公开 | 200K | 完整版推理模型 |
| o3-deep-research（o3-deep-research） | 2025年6月26日 | 🧠🔍 推理+深度研究 | 未公开 | 200K | 深度研究推理模型 |
| o3-mini（2025-01-31） | 2025年1月31日 | 🧠💻 推理+代码 | 未公开 | 200K | 下一代轻量推理 |
| o3-mini-high | 2025年 | 🧠💻 推理+代码 | 未公开 | 200K | o3-mini高能力版本，$1.10/$4.40 MTok |
| o3-pro（o3-pro） | 2025年6月10日 | 🧠 推理 | 未公开 | 200K | o3增强版，$20/$80 MTok |
| o3（2025-04-16） | 2025年4月16日 | 🧠 推理 | 未公开 | 200K | 下一代完整推理 |
| o4-mini | 2025年4月16日 | 🧠💻 推理+代码 | 未公开 | 200K | 新一代轻量推理 |
| o4-mini-deep-research（o4-mini-deep-research） | 2025年6月26日 | 🧠🔍 推理+深度研究 | 未公开 | 200K | 轻量深度研究推理模型 |
| o4-mini-high（o4-mini-high） | 2025年4月16日 | 🧠💻 推理+代码 | 未公开 | 200K | o4-mini高能力版本 |
| Sora | 2024年12月9日 | 🎬 文生视频 | — | — | 最长60秒视频生成 |
| TTS-1-HD | 2023年11月6日 | 🎤 语音合成 | — | — | 高质量文本转语音 |
| Whisper（large-v3） | 2023年11月6日 | 🎤 语音识别 | 1.55B | — | 开源多语言语音识别 |

## 模型详细介绍

### GPT-3

OpenAI首个大规模预训练语言模型，175B参数，在当时是最大的稠密语言模型。采用自回归Transformer架构，通过大规模互联网文本训练。支持零样本和少样本学习，在文本生成、翻译、问答等任务上表现出色。

### GPT-4

首个商用多模态大语言模型，支持文本+图像输入。采用MoE（混合专家）架构（推测），推理能力较GPT-3.5大幅提升，在多项专业考试中达到人类水平。支持8K和32K两个上下文版本。

### GPT-4o

"Omni"全模态模型，原生支持文本、音频、视觉输入输出。响应速度320ms（接近人类对话速度），成本较GPT-4降低50%。支持实时语音对话、图像理解等。

### GPT-4.1

2025年4月14日发布，编程和指令遵循能力大幅提升，上下文窗口扩展至1M tokens。

### GPT-4.5（Orion）

2025年2月27日发布，OpenAI最大的非推理模型，参数规模推测极大。128K上下文。

### GPT-5系列

GPT-5系列标志着OpenAI进入新一代模型：
- **GPT-5**：GPT-5系列首发版本
- **GPT-5.4**：1050K上下文，知识截止2025年8月，支持推理级别（none/low/medium/high/xhigh），支持Functions、Web search、File search、Computer use。$2.50/$15 MTok
- **GPT-5.4 mini**：400K上下文，轻量版，$0.75/$4.50 MTok
- **GPT-5.4-pro**：1050K（约1M）上下文，增强版，$30/$180 MTok
- **GPT-5.4-image-2**：272K上下文，图像生成版，$8/$15 MTok
- **GPT-5.5**：最新旗舰模型，1050K上下文，128K最大输出，知识截止2025年12月。$5/$30 MTok。支持所有工具（Functions、Web search、File search、Computer use）
- **GPT-5.5-pro**：GPT-5.5增强版，1050K上下文，$30/$180 MTok
- **GPT-5.6 Sol（2026年7月9日）**：GPT-5.6系列旗舰，面向复杂推理、编程和Agent工作流，尤其在命令行和多步编程任务上表现突出。1050K上下文，2026年8月21日起 $4/$20 MTok（促销价至少至11月21日）
- **GPT-5.6 Sol Pro**：Sol的推理增强版（reasoning.mode=pro），处理复杂任务时质量更高，同价$4/$20 MTok
- **GPT-5.6 Terra（2026年7月9日）**：中端定位，介于Sol和Luna之间，适合日常编码、推理和Agent任务。1050K上下文，$2/$12 MTok（2026年7月30日降价20%）
- **GPT-5.6 Terra Pro**：Terra的推理增强版，同价$2/$12 MTok
- **GPT-5.6 Luna（2026年7月9日）**：高性价比模型，适合高吞吐、低延迟场景（聊天、分类、轻量Agent）。1050K上下文，$0.20/$1.20 MTok（2026年7月30日降价80%）
- **GPT-5.6 Luna Pro**：Luna的推理增强版，同价$0.20/$1.20 MTok
- **GPT-6 Astra（2026年9月3日）**：GPT-6系列首作，OpenAI新一代旗舰模型，面向高级分析、软件工程、深度研究、科学工作与文档创建，尤其在长时程（long-horizon）任务上突出。1050K上下文，128K最大输出，$10/$50 MTok（>272K输入 $20/$75）。⚠️ 2026年9月11日 OpenRouter 为 GPT-6 Astra/Sol/Terra/Luna 全家上线 `gpt-astra-latest`/`gpt-sol-latest`/`gpt-terra-latest`/`gpt-luna-latest` 路由别名（始终指向各自家族最新模型）
- **GPT-6 Astra Pro（2026年9月3日）**：Astra的Pro推理模式版本（reasoning.mode=pro），同模型更高质量，1050K上下文，$10/$50 MTok
- **GPT-6 Sol（2026年9月22日）** 🆕：GPT-6系列的高性价比高端型号，定位低于旗舰 Astra、高于高速型 Luna。面向专业工作、Agent化编程、业务流程自动化和 Computer Use，在真实代码库的长时程（long-horizon）软件工程任务上尤为突出；以远低于 Astra 的成本接近 Astra 级的事实可靠性，并沿用 Astra 更清晰简洁的技术沟通风格。精确模型ID `gpt-6-sol`（快照 `gpt-6-sol-20260922`），1050K上下文、128K最大输出，输入模态为文本/图像/文件、输出为文本；支持 reasoning（`reasoning_effort`/`reasoning.mode`）、工具调用、结构化输出、`response_format`、`seed`。定价 $2/$10 MTok（>272K输入 $4/$15，即长上下文附加费约2倍）
- **GPT-6 Sol Pro（2026年9月22日）** 🆕：与 GPT-6 Sol 同一底层模型，以 `reasoning.mode=pro` 提供服务，复杂任务上质量更高但消耗更多推理预算。精确模型ID `gpt-6-sol-pro`（快照 `gpt-6-sol-pro-20260922`），1050K上下文、128K输出，$2/$10 MTok（>272K输入 $4/$15）
- **GPT-6 Luna（2026年9月22日）** 🆕：GPT-6系列中高速、低成本的型号，定位低于 GPT-6 Sol。面向高并发、低延迟场景（聊天、分类、轻量Agent任务）；在较高推理强度下可承担此前需 Sol 级别模型的复杂软件工程与 Computer Use 任务，并继承 GPT-6 家族在事实可靠性和简洁表达上的改进。精确模型ID `gpt-6-luna`（快照 `gpt-6-luna-20260922`），1050K上下文、128K最大输出，$0.10/$0.50 MTok（>272K输入 $0.20/$0.75）
- **GPT-6 Luna Pro（2026年9月22日）** 🆕：与 GPT-6 Luna 同一底层模型，以 `reasoning.mode=pro` 提供服务，复杂任务质量更高。精确模型ID `gpt-6-luna-pro`（快照 `gpt-6-luna-pro-20260922`），1050K上下文、128K输出，$0.10/$0.50 MTok
- **GPT-6 Luna Decisions（2026年10月6日）** 🆕：GPT-6 Luna 通过 OpenAI **Decisions API** 提供，是一类专门的输出模式而非独立训练的模型。它不生成文本，而是读取以 `state` 传入的内容（文本、JSON 或图像），在单次请求中返回对具名问题的**类型化概率答案**：`noul`（是/否问题的"是"概率）、`choice`（每个选项的概率及最可能选项）、`score`（有序评分每一等级的概率及期望分）。面向分类、路由、内容审核和按评分标准打分等场景，由应用代码直接对返回数值取阈值，而无需解析聊天回复；单个请求最多可携带 200 个关于同一内容的问题。精确模型ID `gpt-6-luna-decisions`（快照 `gpt-6-luna-decisions-20261006`），1050K上下文，输入 $0.10/MTok、输出不计费（$0）
- **GPT-6.1 Sol（2026年9月29日）** 🆕：GPT-6 Sol 的升级版，在 GPT-6 系列中定位仍低于旗舰 Astra。面向 Agent化编程、Computer Use、文档密集型专业工作和多步业务流程自动化，能以远低于 Astra 的成本接近 Astra 级结果；相比 GPT-6 Sol，事实性错误更少，且在Agent任务中更可靠地遵守明确限制和用户意图。精确模型ID `gpt-6.1-sol`（快照 `gpt-6.1-sol-20260929`），1050K上下文、128K最大输出，$2/$10 MTok（>272K输入 $4/$15）
- **GPT-6.1 Sol Pro（2026年9月29日）** 🆕：与 GPT-6.1 Sol 同一底层模型，以 `reasoning.mode=pro` 提供服务。精确模型ID `gpt-6.1-sol-pro`（快照 `gpt-6.1-sol-pro-20260929`），1050K上下文、128K输出，$2/$10 MTok（>272K输入 $4/$15）
- **GPT-6.1 Terra（2026年10月26日）** 🆕：GPT-6.1 系列中端型号，定价低于 GPT-6.1 Sol，面向日常 Agent 化、编码与写作工作，尤其擅长理解截图（GUI/界面内容）。精确模型ID `gpt-6.1-terra`，1050K上下文、128K最大输出，输入模态为文本/图像/文件、输出为文本；支持 `reasoning`/`reasoning_effort`、工具调用、结构化输出、`response_format`、`seed`、`verbosity`。定价 $1/$5 MTok（>272K 输入 $2/$7.50，缓存读 $0.05、缓存写 $1.25），Batch 5折（$0.50/$2.50）。参数规模、知识截止均未公开
- **GPT-6.1 Terra Pro（2026年10月26日）** 🆕：与 GPT-6.1 Terra 同一底层模型，以 `reasoning.mode=pro` 提供服务，复杂任务质量更高但消耗更多推理预算。精确模型ID `gpt-6.1-terra-pro`，1050K上下文、128K输出，$1/$5 MTok（>272K 输入 $2/$7.50）
- **GPT-Live 1（2026年9月10日 GA）** 🆕：OpenAI 旗舰实时语音对话模型（`v1/live/sessions`），全双工语音会话可在后端模型/Agent 处理推理与工具时持续进行，支持 Responses 委托（OpenAI 模型）或客户端委托（自有后端）。语音会话 $0.05/分钟（按秒计费），后端模型与工具用量另计。2026年10月15日新增 GPT-Live 内原生 Decisions 集成；2026年10月16日向全部 API 客户开放 prompt-to-voice（文本描述创建自定义音色，音色创建免费）并新增 9 种自然音色（德/法/印地/日/韩语）
- **GPT-Live-1.1（2026年11月19日）** 🆕：GPT-Live 的多语言升级版（`gpt-live-1.1`），改进多语言音质、转写准确度与跨语言音色/口音一致性，并新增待机配置；活跃会话 $0.05/分钟、待机 $0.02/分钟，后端推理与工具另计
- **GPT-Live-1.2（2026年12月18日）** 🆕：在 GPT-Live-1.1 基础上新增**实时视频输入**（WebRTC），模型可边听边说并回应摄像头画面，支持调用方控制摄像头开关；同时新增 10 种内置音色、含音频的委托与语音急切度（speech eagerness）控制。定价：纯音频会话 $0.05/分钟、含视频 $0.07/分钟、待机 $0.02/分钟
- **GPT-Transcribe / GPT-Live-Transcribe（2026年7月28日）** 🆕：新一代语音转写双模型。GPT-Transcribe 面向文件转写与 Realtime 已提交轮次的最终转写（高精度，$0.0045/分钟）；GPT-Live-Transcribe 面向低延迟流式实时转写（$0.017/分钟）。两者均支持自由格式转写上下文、关键词提示与多语言。⚠️ 2026年8月26日官方宣布 `whisper-1`、`gpt-4o-transcribe`、`gpt-4o-mini-transcribe`、`gpt-4o-transcribe-diarize` 弃用，2027年2月26日关停，迁移至这两个模型
- **GPT-Realtime-2.1 / 2.1 Mini（2026年7月6日）** 🆕：更新版实时推理语音模型，改进字母数字识别、静音与噪声处理及打断行为；Mini 为更快更低成本的蒸馏版。定价 $4/$24 与 $0.6/$2.4 MTok。⚠️ 2026年7月20日官方宣布旧 `gpt-realtime`/`gpt-4o-realtime`/`gpt-realtime-mini` 等家族 2027年1月20日关停，推荐迁移至 GPT-Realtime-2.1/2.1 Mini；TTS 系列（tts-1/tts-1-hd/gpt-4o-mini-tts）2026年10月1日弃用、2027年1月6日关停，官方替代品为 `gpt-realtime-2.1-mini`
- **GPT-Image-2.5 Sunburst / Flare（2026年9月8日）** 🆕：新一代图像生成与编辑双模型，经 Image API 与 Responses API 图像生成工具提供。Sunburst 面向编辑精度优先的工作流（最强编辑能力），Flare 面向快速高质量日常图像生成；两者均支持 `xhigh`/`max` 质量档，沿用 GPT Image 2 token 计价（$5/$30 MTok）。⚠️ 2026年6月2日官方宣布 `gpt-image-1-mini`、`gpt-image-1.5`、`chatgpt-image-latest` 2026年12月1日关停，替代品即这两款模型
- **GPT-Image-2.6 Sunburst / Flare（2026年11月4日）** 🆕：GPT-Image-2.5 的迭代版本，经 `v1/images/generations` 与 `v1/images/edits` 提供，支持 markup-guided 编辑、SVG 输出与动画 GIF 输出。Sunburst 面向详细构图与精细编辑，Flare 面向快速图像生成与编辑。定价（两款相同）：文本输入 $5/MTok（缓存读 $1.25）、图像输入 $8/MTok（缓存读 $2）、图像输出 $30/MTok
- **GPT-6 Cyber（2026年11月5日）** 🆕：Daybreak Red 计划授权的网络安全推理模型，支持文本+图像输入，面向授权环境中的漏洞调查、复现与修复验证，仅经 Responses API 提供；1050K 上下文（922K 最大输入/128K 最大输出），$20/$100 MTok（缓存读 $2，>272K 输入 $40/$150）
- **GPT-6.2 Cyber（2026年12月21日）** 🆕：GPT-6.2 代际的网络安全推理模型（`gpt-6.2-cyber`），面向获批组织进行漏洞调查与补丁验证，仅文本输入/输出，需设置 `access_programs.cyber=daybreak_red`；1050K 上下文（922K 最大输入/128K 最大输出），$40/$200 MTok（缓存读 $2，>272K 输入 $80/$300）
- **GPT-5.6 Cyber（2026年8月7日）** 🆕：Daybreak 安全计划 Red 层专用网络安全模型，面向授权漏洞复现、利用验证、渗透测试、红队与复杂系统分析（Blue 层使用 GPT-5.6 Sol 等通用模型）。需单独审批与配置，$12.5/$75 MTok。⚠️ 前代 `gpt-5.4-cyber` 已于 2026年10月1日关停
- **GPT-Rosalind（2026年9月8日 GA）** 🆕：生命科学推理模型，经 trusted-access 计划向获批机构的内部生命科学研究开放，标准定价 $5/$25 MTok（缓存输入 $0.50），2026年10月5日起计费
- **GPT-6 Luna Decisions GA（2026年10月22日）** 🆕：Decisions API 携手 `gpt-6-luna` 正式版（GA），支持跨请求共享输入缓存（享 prompt-cache 折扣）、单问题内嵌图像、`input_json` 直接传结构化数据，单请求问题数上限由公开测试的 200 提升至 400
- **GPT-5.6 Sol 降价（2026年8月21日）**：GPT-5.6 Sol 降至 $4/$20 MTok（输入降20%、输出降33%），促销价至少维持至2026年11月21日
- **GPT-6 家族层级说明**：GPT-6 系列沿用 GPT-5.6 的三档命名（Astra 旗舰 / Sol 高端高性价比 / Luna 高速低成本），首发为 Astra、Astra Pro（2026年9月3日），随后补齐 Sol、Luna 两档（2026年9月22日），并推出 GPT-6.1 Sol（2026年9月29日）作为 Sol 档的迭代；2026年10月26日推出 GPT-6.1 Terra / Terra Pro，补齐 GPT-6.1 的中端档位（定价低于 Sol，$1/$5 MTok）。**GPT-6 Sol/Luna 是 GPT-6 家族的新成员，与 2026年7月9日发布的 GPT-5.6 Sol/Terra/Luna 是不同代际的独立模型，非同一模型的重命名或补充。** 截至 2026年11月19日，上述 GPT-6 系列模型的参数规模、知识截止时间均未公开
- **GPT-6.2 Astra / Sol（2026年11月17日）** 🆕：GPT-6 家族最新迭代。**Astra** 为旗舰档，面向真实工程、专业工作与科研，并强化对网页、幻灯片、3D 设计的视觉推理，OpenRouter 说明称 OpenAI 报告其在自家评测上创新高、单任务成本不到 GPT-6 Astra 的 1/3；**Sol** 位于 Astra 之下，是 GPT-6.1 Sol 的升级版，面向日常多步 Agent 工作流与技术/非技术写作。两者均支持文本/图像/文件输入、1050K 上下文、128K 最大输出；定价 Astra $8/$40 MTok、Sol $2/$10 MTok（>272K 输入 Astra $16/$60、Sol $4/$15），缓存读 Astra $0.40 / Sol $0.10，缓存写 Astra $10 / Sol $2.50（均为 >272K 档位前价格）。Pro 版本以 `reasoning.mode=pro` 接入。**数据来源**：OpenRouter API（`gpt-6.2-astra`、`gpt-6.2-sol` 及 `-pro` 变体，created 2026-11-17T17:59~18:00Z）；官方文档暂未单列，日期为上架日，参数规模与知识截止待官方公布
- **GPT-6.3 Astra（2026年12月11日）** 🆕：GPT-6 家族最新旗舰。相对 GPT-6.2 Astra，在编码、视觉设计与专业工作上全面提升，Terminal-Bench 4.1 67.3%、Vals Code Migration 89.6%（均高于 Gemini 4 Neon 与 Claude Fable 5.2，单任务成本约为 Fable 5.2 的 1/10）；**首次原生理解音频与视频**——音频按 token 直接处理（可感知语调与背景声），视频帧联合编码以降低 token 消耗，可回看视频片段按更高帧率复核细节。引入 Codex 与 Responses API 的**持久模式（Persistent mode）**：单请求可独立工作数小时甚至超过一天，反复质疑假设并据每次尝试改进（难数学研究题 78.5%、KernelGen 1P 76.5%）。标准与快速模式提速 25%，为 OpenAI 迄今最快的前沿模型。精确模型ID `gpt-6.3-astra`，1050K 上下文、128K 最大输出，输入为文本/图像/文件/音频（音频与视频理解另经 Responses/Agents API 提供），输出为文本；支持推理、工具调用、结构化输出。定价沿用 GPT-6.2 Astra：$8/$40 MTok（>272K 输入 $16/$60，缓存读 $0.40、缓存写 $10）。已在 ChatGPT（Plus/Pro/Business/Edu/Enterprise）与 Codex 及 API 上线，ChatGPT 用量提升至 GPT-6.2 Astra 的 3 倍。**来源**：OpenAI 官方博客 openai.com/index/introducing-gpt-6-3-astra/（2026-12-11）；参数规模未公开，知识截止 2026年5月18日（官方模型页）
- **GPT-5-pro**：GPT-5增强版，400K上下文，$15/$120 MTok
- **GPT-5.1**：400K上下文，$1.25/$10 MTok
- **GPT-5.1-chat**：128K上下文，聊天优化版，$1.25/$10 MTok
- **GPT-5.1-codex-mini**：400K上下文，代码轻量版，$0.25/$2 MTok
- **GPT-5.2**：400K上下文，$1.75/$14 MTok
- **GPT-5.2-chat**：128K上下文，聊天优化版，$1.75/$14 MTok
- **GPT-5.3-chat**：128K上下文，聊天优化版，$1.75/$14 MTok
- **GPT-5.3-codex**：400K上下文，代码专用版，$1.75/$14 MTok
- **GPT-5-mini**：400K上下文，轻量版
- **GPT-5-nano**：400K上下文，最小版本
- **GPT-5-codex**：400K上下文，代码专用模型
- **GPT-5-image**：400K上下文，图像生成+推理，$10/$10 MTok
- **GPT-5-image-mini**：400K上下文，图像生成轻量版

### o系列（推理模型）

采用内部链式思维（Chain-of-Thought）的推理模型，在数学、编程、科学等需要深度推理的任务上表现显著优于标准模型：
- **o1-pro**：o1增强版，200K上下文，$150/$600 MTok
- **o1**：首个推理模型，通过"思考"过程生成中间推理步骤
- **o3**：下一代推理模型，在编程和数学基准上达到新高度
- **o3-mini-high**：o3-mini高能力版本，200K上下文，$1.10/$4.40 MTok
- **o3-pro**：o3增强版，200K上下文，$20/$80 MTok
- **o3-deep-research**：深度研究推理模型，200K上下文
- **o4-mini**：新一代轻量推理模型
- **o4-mini-high**：o4-mini高能力版本，200K上下文
- **o4-mini-deep-research**：轻量深度研究推理模型，200K上下文

### 开源模型

- **GPT-OSS-120B**：120B参数开源模型，131K上下文
- **GPT-OSS-20B**：20B参数开源轻量模型，131K上下文
- **GPT-OSS-Safeguard-20B**：20B参数开源安全防护模型，131K上下文

### GPT-Audio系列

- **GPT-Audio**：语音交互模型，128K上下文
- **GPT-Audio-mini**：语音交互轻量版，128K上下文

### 图像与视频生成

- **DALL·E 2/3**：文生图模型，DALL·E 3内置ChatGPT提示词优化
- **GPT Image 2**：最新图像生成模型
- **Sora**：文生视频模型，能够根据文本描述生成最长60秒的高质量视频，具备物理世界模拟能力

### 语音模型系列

OpenAI在语音领域布局广泛：
- **GPT-Realtime-2**：推理型实时语音交互模型
- **GPT-Realtime-1.5**：最佳音频输入输出模型
- **GPT-Realtime-Translate**：流式语音到语音翻译
- **GPT-Realtime-Whisper**：流式语音转文本
- **Whisper**：开源多语言语音识别，1.55B参数
- **TTS-1-HD**：高质量文本转语音

### 定价体系（当前旗舰模型）

| 模型 | 输入价格 ($/MTok) | 输出价格 ($/MTok) | 上下文 |
|------|------|------|------|
| GPT-6.3 Astra | $8 | $40 | 1050K |
| GPT-6.2 Cyber | $40 | $200 | 1050K |
| GPT-6 Cyber | $20 | $100 | 1050K |
| GPT-6 Astra / Astra Pro | $10 | $50 | 1050K |
| GPT-6.1 Sol / Sol Pro | $2 | $10 | 1050K |
| GPT-6.1 Terra / Terra Pro | $1 | $5 | 1050K |
| GPT-6 Sol / Sol Pro | $2 | $10 | 1050K |
| GPT-6 Luna / Luna Pro | $0.10 | $0.50 | 1050K |
| GPT-6 Luna Decisions | $0.10 | 不计费（$0） | 1050K |
| GPT-5.6 Sol / Sol Pro | $4（促销，至2026-11-21） | $20（促销） | 1050K |
| GPT-5.6 Terra / Terra Pro | $2 | $12 | 1050K |
| GPT-5.6 Luna / Luna Pro | $0.20 | $1.20 | 1050K |
| GPT-5.5-pro | $30 | $180 | 1050K |
| GPT-5-pro | $15 | $120 | 400K |
| GPT-5.5 | $5 | $30 | 1050K |
| GPT-5-image | $10 | $10 | 400K |
| o3-pro | $20 | $80 | 200K |
| GPT-5.2 | $1.75 | $14 | 400K |
| GPT-5.2-pro | $21 | $168 | 400K |
| GPT-5.2-codex | $1.75 | $14 | 400K |
| GPT-5.4 | $2.50 | $15 | 1050K |
| GPT-5.1 | $1.25 | $10 | 400K |
| GPT-5.4 mini | $0.75 | $4.50 | 400K |
| GPT-5.4-pro | $30 | $180 | 1050K |
| GPT-5.4-image-2 | $8 | $15 | 272K |
| GPT-5.3-chat | $1.75 | $14 | 128K |
| GPT-5.3-codex | $1.75 | $14 | 400K |
| GPT-5.2-chat | $1.75 | $14 | 128K |
| GPT-5.1-chat | $1.25 | $10 | 128K |
| GPT-5.1-codex | $1.25 | $10 | 400K |
| GPT-5.1-codex-max | $1.25 | $10 | 400K |
| GPT-5.1-codex-mini | $0.25 | $2 | 400K |
| GPT-5-chat | $1.25 | $10 | 128K |
| GPT-4.1 nano | $0.10 | $0.40 | 1M |
| o1-pro | $150 | $600 | 200K |
| GPT-Chat-Latest | $5 | $30 | 400K |

> **长上下文附加费**：GPT-6 系列（Astra / Sol / GPT-6.1 Sol）在单次请求输入超过 272K tokens 时进入长上下文计费档，输入/输出单价上浮。例：GPT-6 Astra $20/$75、GPT-6 Sol 与 GPT-6.1 Sol $4/$15、GPT-6 Luna $0.20/$0.75（单位 $/MTok）。
>
> **未公开信息**：GPT-6 系列（含 Astra、Sol、Luna、GPT-6.1 Sol）的参数规模、激活参数、知识截止时间均未公开（厂商未公开）。以上模型均支持文本/图像/文件输入与文本输出，并支持工具调用、结构化输出与推理强度（`reasoning_effort`）配置。

### ⚠️ 模型弃用与关停通知（2026年10月）

| 公告日期 | 模型 | 关停日期 | 建议替代 |
|------|------|------|------|
| 2026年10月14日 | GPT-4o / 4o mini / 4.1 / 4.1 mini | 2027年1月14日 | `gpt-6-luna` |
| 2026年10月1日 | GPT-5.3-Codex、GPT-5.1、GPT-5.4-Nano | 2027年4月1日 | GPT-6 系列 |
| 2026年10月1日 | TTS 系列（tts-1/tts-1-hd/gpt-4o-mini-tts） | 2027年1月6日 | `gpt-realtime-2.1-mini` |
| 2026年8月26日 | 转写系列（whisper-1/gpt-4o-transcribe/gpt-4o-mini-transcribe/gpt-4o-transcribe-diarize） | 2027年2月26日 | `gpt-transcribe` / `gpt-live-transcribe` |
| 2026年7月20日 | 旧 Realtime/Audio 家族（gpt-realtime、gpt-audio、gpt-4o-realtime、gpt-realtime-mini、gpt-audio-mini 等） | 2027年1月20日 | `gpt-realtime-2.1` / `gpt-audio-1.5` |
| 2026年6月2日 | GPT Image 旧款（gpt-image-1-mini/gpt-image-1.5/chatgpt-image-latest） | 2026年12月1日 | `gpt-image-2.5-sunburst` / `gpt-image-2.5-flare` |
| 2026年4月22日 | 遗留 GPT 快照（gpt-3.5-turbo-0125/gpt-4-0613/gpt-4-turbo/gpt-4.1-nano/o1/o3-mini/o4-mini 等） | 2026年10月23日（已关停） | `gpt-5.6-sol` / `gpt-5.6-terra` / `gpt-5.6-luna` |
| 2026年9月11日 | `gpt-5.4-cyber` | 2026年10月1日（已关停） | 最强可用 cyber 模型（`gpt-5.6-cyber`） |
