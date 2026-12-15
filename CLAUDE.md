# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Project Overview

This is a documentation-only project (no code) that catalogs major AI model products from various companies. The content is written in Chinese.

**Structure:**
- `README.md` — master timeline table with capability annotations, plus company index
- Per-company markdown files — one file per company, covering company background, model version history, and detailed model introductions
- `scripts/` — 维护脚本（见下方说明）

## 维护脚本 (Maintenance Scripts)

`scripts/` 目录下存放用于维护本项目的 Node.js 脚本，通过 `package.json` 中的 npm scripts 调用。

### `scripts/sort_timeline.js` — README 时间线排序

将 `README.md` 中「大模型发版时间线总览」表格的数据行按**发版时间倒序**重新排列（最新在上、最旧在下）。

**用法：**
```bash
node scripts/sort_timeline.js              # 原地排序 README.md
node scripts/sort_timeline.js <file>       # 排序指定文件
node scripts/sort_timeline.js --check      # 仅校验顺序（不修改），CI 可用

# 或等价地通过 npm scripts：
npm run sort:timeline                      # 排序
npm run check:timeline                     # 仅校验
```

**行为说明：**
- 自动定位表格数据行（以 `| 中国 |` / `| 美国 |` / `| 法国 |` 开头），无需硬编码行号
- 支持混合日期格式：精确日期（`2026年9月7日`）、年月（`2026年9月`）、仅年份（`2026年`）、年份区间（`2025-2026年`）、`2026年初`、`未公开` / `待确认`
- 排序规则：年→月→日倒序；同日期时精确日期优先于模糊日期；模糊日期排在同年的精确日期之后；`未公开` / `待确认` 排在最后
- 幂等：已排序的表格再次运行不会改动

**何时使用：** 每次向 README 时间线表新增/更新模型条目后，运行一次以保持倒序。

### `scripts/pick_vendors.js` — 定时更新的厂商分组

按「北京时间年积日 % 分组数」选择当天要更新的厂商，供 GitHub Actions 自动更新使用。

**用法：**

```bash
npm run check:vendors                      # 校验分组覆盖（所有厂商文件被且仅被覆盖一次）
npm run pick:vendors                       # 查看今天选中的分组
node scripts/pick_vendors.js --date 2026-10-30
node scripts/pick_vendors.js --group all   # 全量
```

分组配置在 `scripts/vendors.json`，新增厂商文件时必须同步加入其中一个分组，否则 `check:vendors` 会失败。

### 自动更新 Workflow

`.github/workflows/auto-update.yml` 每天北京时间 06:17 运行，按分组调用 Claude Code 检索并更新模型数据，校验通过后在 `auto-update` 分支创建/更新 PR。

配套文件：
- `.github/auto-update.config.json` — 非敏感参数（中转数量 `relays.max`、重试次数、预算、上限）
- `.github/prompts/auto-update.md` — 给 Claude 的任务提示词
- `scripts/ci/setup-ccswitch.sh` — 按 `RELAY_1_*`~`RELAY_<max>_*` 注册多个 Provider 并填充 failover 队列
- `scripts/ci/start-proxy.sh` — 启动 cc-switch daemon 托管代理并启用 claude 路由
- `scripts/ci/run-claude.sh` — 带退避重试的 Claude 调用（代理启动后启用 failover，并打印每次尝试的用量）
- `scripts/ci/validate_run.js` — 校验运行报告与变更范围
- `scripts/ci/build_pr_body.js` — 生成 PR 描述

**手动触发：** Actions → 「自动更新模型数据」→ Run workflow，可指定 `group=0..3/all` 与 `dry_run`。

**故障排查：** 历史运行问题与修复方法见 [docs/auto-update-troubleshooting.md](docs/auto-update-troubleshooting.md)。

**中转配置（多中转 failover）：** 按编号顺序支持最多 `relays.max` 个中转，编号越小优先级越高，请求失败（含 `403 额度不足`）时自动切换到下一个。第 `i` 号需要：

| 名称 | 类型 | 必填 | 说明 |
|------|------|------|------|
| `RELAY_${i}_BASE_URL` | Variable | ✅ | 中转地址，如 `https://api.example.com/v1` |
| `RELAY_${i}_API_KEY` | Secret | ✅ | 中转密钥 |
| `RELAY_${i}_MODEL` | Variable | ✅ | 主模型名 |
| `RELAY_${i}_HAIKU_MODEL` | Variable | 可选 | 轻量模型名，默认同主模型 |

至少配置 1 号，其余编号可缺省（缺省的编号会被跳过）；若某编号只配了部分变量则报错终止。此外需在仓库 Settings → Actions → General 中允许 GitHub Actions 创建 PR。

> 说明：`claude.max_budget_usd` 默认 1000（视为不设上限）。每次尝试的用量会打印在日志与运行摘要中，据此再收敛该值。

## File Naming Convention

Files must follow the pattern: **国家-公司英文名-经典模型名.md**

Examples:
- `中国-深度求索-DeepSeek.md`
- `美国-OpenAI-GPT.md`
- `美国-Anthropic-Claude.md`
- `美国-Google-Gemini.md`
- `美国-Meta-Llama.md`
- `法国-Mistral-Mistral.md`
- `美国-xAI-Grok.md`
- `中国-百度-文心.md`
- `中国-阿里巴巴-通义千问.md`
- `中国-字节跳动-豆包.md`
- `中国-腾讯-混元.md`
- `中国-华为-盘古.md`
- `中国-小米-MiMo.md`
- `中国-科大讯飞-星火.md`
- `中国-智谱AI-GLM.md`
- `中国-月之暗面-Kimi.md`
- `中国-零一万物-Yi.md`
- `中国-MiniMax-abab.md`
- `中国-百川智能-Baichuan.md`

## Content Requirements

### Each company file must include:

1. **公司简介** — company overview table (country, HQ, founded, founder, positioning)
2. **模型总览表** — summary table of all model versions with: version, release date, capability type, parameters, active parameters, context length, key features
3. **模型详细介绍** — detailed description of each major model (architecture, training data, benchmarks, use cases, API info, etc.)

### Model version entries must include:

- **精确版本号** — e.g., `Claude 4 Opus (claude-opus-4-20250514)`, not just `Claude 4 Opus`
- **功能属性** — use emoji annotations (see below)
- **参数规模** — total parameters (e.g., 671B)
- **激活参数** — active parameters for MoE models (e.g., 37B)
- **上下文长度** — context window (e.g., 128K, 200K, 1M)
- **精确发布时间** — 必须精确到天或月，不能只标注年份或时间范围。格式：`YYYY年MM月DD日` 或 `YYYY年MM月`。例如：`2025年8月7日`，不能写成`2025年`或`2025-2026年`
- **状态信息** — 如有暂停、弃用、停用等状态变更，需在版本说明中注明（如 `⚠️ 2026年6月12日起暂停`）

### README.md timeline table must include columns:

国家 | 公司名 | 大模型名称 | 版本 | 功能属性 | 发版时间

## Capability Annotations (功能属性图例)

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

## Conventions

- All content is written in **Chinese (简体中文)**.
- When adding a new company, also add its release entries to the timeline table in `README.md`.
- Keep data up to date — the AI model field iterates very fast.
- Update the ⚠️ data cutoff notice in README.md when refreshing data.

## Data Update Strategy (数据更新策略)

### Problem

- `WebSearch` tool is unreliable — returns model-generated text instead of real search results.
- `WebFetch` works for some URLs but many sites block it (403 Forbidden, anti-scraping, auth walls).
- Solution: use `WebFetch` to access **official API documentation pages** which typically don't have anti-scraping.

### ⚠️ 重要原则：必须搜索产品官网

**不能只依赖 GitHub/HuggingFace，必须同时搜索产品官网获取准确信息。**

原因：
1. **HuggingFace "Updated" 时间是上传日期，不是正式发布日期**（如小米 MiMo-V2.5-Pro：HuggingFace显示2025年5月，实际发布于2026年4月27日）
2. **GitHub README 可能不完整**，只包含部分模型或旧版本
3. **产品官网包含最准确的发布日期、定价、功能说明**

数据源优先级：
1. **产品官网/API文档**（如 `mimo.xiaomi.com`、`platform.baichuan-ai.com`）→ 最准确的发布日期
2. **OpenRouter API** → 跨厂商标准化数据（上下文长度、定价、模型ID），可用于交叉验证
3. **GitHub 仓库** → 模型架构、训练数据、基准分数
4. **HuggingFace 组织页面** → 完整模型列表、参数规模
5. **Wikipedia** → 公司背景、历史时间线

### OpenRouter API（跨厂商统一数据源）

OpenRouter 聚合了所有主流厂商的模型数据，提供标准化的 API 接口，适合用于：
- **交叉验证**：对比各厂商官方文档中的上下文长度、定价是否一致
- **发现遗漏**：OpenRouter 上架的模型可能尚未在厂商文档中列出
- **统一格式**：所有模型使用相同的数据结构（id、context_length、pricing）

| 数据 | URL | 说明 |
|------|------|------|
| 全部模型列表 | `https://openrouter.ai/api/v1/models` | JSON格式，含340+模型 |
| 按厂商筛选 | `https://openrouter.ai/models?q={关键词}` | 网页版，JS动态渲染需用API |
| 模型详情 | `https://openrouter.ai/{model-id}` | 单个模型的详细信息页 |

**使用方法：**
```bash

# 获取全部模型数据（JSON）

curl -s "https://openrouter.ai/api/v1/models" | node -e "
const chunks = [];
process.stdin.on('data', c => chunks.push(c));
process.stdin.on('end', () => {
  const data = JSON.parse(Buffer.concat(chunks));
  data.data.forEach(m => {
    console.log(m.id + ' | ctx:' + m.context_length + ' | \$' + m.pricing.prompt + '/\$' + m.pricing.completion);
  });
});
"
```

**已验证的 OpenRouter 厂商覆盖（2026年6月）：**
- OpenAI: 62 模型 | Qwen: 49 | Google: 28 | Mistral: 19 | Anthropic: 15
- 智谱AI(z-ai): 12 | Meta: 12 | NVIDIA: 11 | DeepSeek: 11 | MiniMax: 8
- xAI: 4 | 小米: 2 | 腾讯: 2 | 月之暗面: 6

### Official Documentation URLs (优先级从高到低)

| Vendor | URL | Status | 备注 |
|------|------|------|------|
| **OpenRouter** | `https://openrouter.ai/api/v1/models` | ✅ Verified | **跨厂商统一API**，340+模型，含上下文/定价/模型ID，适合交叉验证 |
| **Anthropic** | `https://platform.claude.com/docs/en/models/overview` | ✅ Verified | 完整模型列表，含定价、上下文、弃用信息 |
| **Anthropic（中文）** | `https://platform.claude.com/docs/zh-CN/models/overview` | ✅ Verified | 中文版模型概述，含Fable 5/Mythos 5/Opus 4.8详细参数 |
| **Anthropic弃用** | `https://platform.claude.com/docs/zh-CN/about-claude/model-deprecations` | ✅ Verified | 模型弃用/停用时间表，含所有历史弃用记录和替代方案 |
| **OpenAI** | `https://developers.openai.com/api/docs/models` | ✅ Verified | 重定向后可用，含GPT-6/5系列与o系列 |
| **Google Gemini** | `https://docs.cloud.google.com/gemini/platform/models/google-models` | ✅ Verified | 2026-12-15 复核：`ai.google.dev` 已改为 OAuth 登录墙不可直连，改用 Gemini 平台文档；含 Gemini 4 Neon/Hydrogen/Carbon/Argon 型号导航 |
| **Mistral** | `https://docs.mistral.ai/models` | ✅ Verified | 完整模型列表含生命周期（弃用/退役日期） |
| **阿里通义千问模型列表** | `https://help.aliyun.com/zh/model-studio/models` | ✅ Verified（须带浏览器 UA） | 完整模型列表（Qwen4-Max / Qwen3.8-Omni-Flash 等）；原 `.../getting-started/models` 已 302 至此 |
| **Meta Llama** | `https://huggingface.co/meta-llama` | ✅ Verified | HuggingFace页面比developer.meta.com更完整 |
| **DeepSeek** | `https://github.com/deepseek-ai/DeepSeek-V3` | ✅ Verified | V3详情，含架构、训练成本 |
| **DeepSeek** | `https://huggingface.co/deepseek-ai` | ✅ Verified | 87个模型，含V4/V3.2/OCR参数确认 |
| **Qwen（阿里）** | `https://github.com/QwenLM/Qwen3` | ✅ Verified | Qwen3完整列表含2507版，Apache 2.0 |
| **通义千问（阿里云）** | `https://www.aliyun.com/product/tongyi` | ✅ Verified | 产品官网，含Qwen3.7/万相系列/LiveTranslate等最新模型 |
| **智谱AI GLM** | `https://github.com/zai-org/GLM-5` | ✅ Verified | GLM-5.2/5.1/5完整列表，含基准分数 |
| **月之暗面 Kimi** | `https://github.com/MoonshotAI/Kimi-VL` | ✅ Verified | Kimi-VL-A3B系列，含Thinking/Instruct版 |
| **百度文心** | `https://cloud.baidu.com/product-s/qianfan_home` | ✅ Verified | 千帆平台首页，含ERNIE 5.0/5.0-Thinking/X1.1/4.5 Turbo，含定价和API ID |
| **腾讯混元** | `https://cloud.tencent.com/document/product/1729/97731` | ✅ Verified | 定价页含HY 2.0、T1、TurboS等模型列表，含TokenHub迁移通知 |
| **腾讯混元** | `https://aistudio.tencent.com/modelSquare` | ✅ Verified（浏览器） | 模型广场，含精确参数（HY3:295B/21B、A13B:80B/13B）、Hy-MT2翻译系列 |
| **腾讯混元** | `https://huggingface.co/Tencent-Hunyuan` | ⚠️ 有限信息 | 仅含HunyuanDiT图像模型，无文本模型详情 |
| **字节豆包** | `https://en.wikipedia.org/wiki/Doubao` | ⚠️ Wikipedia | 官方文档JS渲染无法抓取，Wikipedia有基本信息 |
| **字节豆包** | `https://ark.volcengine.com/region:cn-beijing/model` | ✅ Verified（浏览器） | 火山方舟模型广场，含Seed 2.1/Evolving/Seedance/Seedream/Seed3D/语音系列 |
| **字节跳动** | `https://huggingface.co/bytedance` | ⚠️ 有限信息 | 含Bernini/Ouro等模型，无Doubao系列 |
| **科大讯飞星火** | `https://xinghuo.xfyun.cn/desk` | ❌ 无法抓取 | 页面JS渲染，无有效内容 |
| **NVIDIA Nemotron** | `https://huggingface.co/nvidia` | ✅ Verified | HuggingFace含完整Nemotron/Cosmos/GR00T系列 |
| **MiniMax** | `https://en.wikipedia.org/wiki/MiniMax_(company)` | ✅ Verified | 含abab 1-3早期版本、M系列完整时间线 |
| **百川智能** | `https://huggingface.co/baichuan-inc` | ✅ Verified | 25个模型，含M2/M3/Med系列新模型 |
| **01.AI 零一万物** | `https://huggingface.co/01-ai` | ✅ Verified | 28个模型，含Yi/Yi-1.5/Yi-Coder完整列表 |
| **商汤科技** | `https://huggingface.co/SenseNova` | ✅ Verified | 28个模型，含U1/SI系列参数确认 |
| **商汤科技** | `https://www.sensenova.cn/models` | ✅ Verified | 产品官网，含SenseNova 6.7 Flash-Lite/U1 Fast等最新模型 |
| **小米** | `https://huggingface.co/XiaoMi` | ❌ 401 Unauthorized | 需认证，无法访问 |
| **小米 MiMo** | `https://huggingface.co/XiaoMiMiMo` | ✅ Verified | 24个模型，含V2.5-Pro(1T)/Audio系列 |
| **小米 MiMo** | `https://mimo.xiaomi.com` | ✅ Verified | 产品官网，含准确发布日期（如V2.5-Pro: 2026年4月27日） |
| **DeepSeek** | `https://api-docs.deepseek.com/zh-cn/quick_start/pricing` | ✅ Verified | API定价页，含V4上下文1M/384K输出 |
| **月之暗面 Kimi** | `https://platform.kimi.com` | ✅ Verified | 平台首页，含K2.5/K2.6/K2.7系列、定价、模型描述 |
| **月之暗面 Kimi** | `https://platform.kimi.ai/docs/pricing/` | ✅ Verified | 各模型定价详情页（K2.7 Code/K2.6/K2.5/Moonshot V1） |
| **智谱AI GLM** | `https://docs.bigmodel.cn/cn/guide/start/model-overview` | ✅ Verified | 完整模型列表含GLM-5.2/4.7/视觉/视频/音频模型 |
| **智谱AI GLM发版日期** | `https://docs.z.ai/release-notes/new-released` | ✅ Verified | 精确发版日期（GLM-5.2:2026-06-16等） |
| **MiniMax** | `https://platform.minimaxi.com` | ✅ Verified | 平台首页，含M3定价、Speech-2.8、music-2.6 |
| **MiniMax** | `https://www.minimaxi.com/models/text/m27` | ✅ Verified | M2.7产品页，含基准分数（SWE-Pro/VIBE-Pro/Terminal Bench）、API接入方式、自动Cache说明 |
| **MiniMax** | `https://platform.minimaxi.com/subscribe/token-plan?tab=api-enterprise` | ❌ JS渲染 | 定价页JS动态渲染+需登录，无法抓取 |
| **华为盘古** | `https://www.huaweicloud.com/product/pangu.html` | ⚠️ 有限信息 | 产品首页，含五大基础模型（LLM/视觉/多模态/预测/气象）和应用场景，无具体参数和发布时间 |
| **华为盘古NLP** | `https://www.huaweicloud.com/product/pangu/nlp.html` | ✅ Verified | NLP模型详情页，含N1/N2/N4三个系列，N4为718B MoE，含上下文长度和支持特性 |
| **百川智能** | `https://platform.baichuan-ai.com/docs` | ✅ Verified | 平台文档，含M3Plus、医疗大模型 |
| **科大讯飞星火** | `https://www.xfyun.cn/doc/spark/Web.html` | ✅ Verified | API文档，含Spark Ultra/Max/Pro/Lite完整信息、上下文长度、domain参数 |
| **科大讯飞星火** | `https://xinghuo.xfyun.cn/sparkapi` | ⚠️ JS渲染 | 产品页，JS动态渲染无法抓取 |
| **科大讯飞星火** | `https://training.xfyun.cn/modelSquare` | ✅ Verified（浏览器） | 星辰MaaS模型广场，含定价/更新时间（2026年10月核查可用） |
| **OpenRouter详情页** | `https://openrouter.ai/{vendor}/{model-id}` | ✅ Verified | 单模型详情页HTML内嵌完整description JSON（API的description截断200字符，页面版完整），可获取RELEASED日期/模态/参数 |
| **HuggingFace org API** | `https://huggingface.co/api/models?author={org}&sort=createdAt&direction=-1` | ✅ Verified | 比org网页准确，含createdAt/lastModified精确时间；WebFetch被拦时可用 |
| **GitHub org API** | `https://api.github.com/orgs/{org}/repos?sort=created&direction=desc` | ✅ Verified | 仓库创建/推送时间，未被robots拦截 |
| **MiniMax发版日志** | `https://platform.minimaxi.com/docs/release-notes/models.md` | ✅ Verified | 精确发版日期（M2.7:2026-03-18、M3:2026-06-01、H3:2026-07-31） |
| **MiniMax文档索引** | `https://platform.minimaxi.com/docs/llms.txt` | ✅ Verified | 完整文档索引，含.md直链 |
| **智谱AI GLM定价** | `https://docs.z.ai/guides/overview/pricing.md` | ✅ Verified | 美元定价（GLM-5.3-FlashX $0.37/$1.25） |
| **智谱AI Flash指南** | `https://docs.z.ai/guides/vlm/glm-5.3-flash.md` | ✅ Verified | Flash/FlashX共用文档，确认320B/18B、200 tokens/s |
| **智谱BigModel定价** | `https://docs.bigmodel.cn/cn/guide/start/pricing.md` | ✅ Verified | 人民币定价，含GLM-5.3/Flash/FlashX（2元/7元） |
| **Mistral官方博客** | `https://mistral.ai/news/` | ✅ Verified | 含精确发布日期（Large 4: 2026-10-06、OCR 4: 2026-06-23、Shieldstral: 2026-08-04） |
| **腾讯TokenHub模型列表** | `https://cloud.tencent.com/document/product/1823/130051` | ✅ Verified | TokenHub收录Hy-Image-3.5-preview/Hy-ASR-3.0-Preview/HY-3D-3.1（无发布日） |
| **腾讯TokenHub定价** | `https://cloud.tencent.com/document/product/1823/130055` | ✅ Verified | TokenHub模型价格页（2026-09-24更新） |
| **字节火山方舟模型列表** | `https://www.volcengine.com/docs/82379` | ✅ Verified | SSR后含模型列表/公告导航（2026-10-09更新） |
| **字节模型发布公告** | `https://www.volcengine.com/docs/82379/1159178` | ✅ Verified | 新模型发布公告，含精确日期（Seed-2.1: 260915即9月15日） |
| **字节模型下线公告** | `https://www.volcengine.com/docs/82379/1350667` | ✅ Verified | 模型下线公告（第九/十批EOS时间表） |
| **百度千帆模型列表** | `https://cloud.baidu.com/doc/qianfan/s/rmh4stp0j` | ✅ Verified | 千帆模型列表（2026-10-08更新），含ERNIE 5.1旗舰信息 |
| **百度千帆模型更新记录** | `https://cloud.baidu.com/doc/qianfan/s/Kmh4stnjp` | ✅ Verified | 模型更新记录（2026-09-16更新） |
| **百度千帆退役机制** | `https://cloud.baidu.com/doc/qianfan/s/zmh4stou3` | ✅ Verified | 模型版本升级及退役机制（ERNIE全系退役时间表） |
| **华为盘古（复核）** | `https://www.huaweicloud.com/product/pangu/nlp.html` | ❌ 混淆JS+EdgeOne | 2026年10月复核：raw HTML为混淆JS，浏览器被安全验证拦截，无法抓取 |
| **xAI 模型与定价（新域名）** | `https://docs.grok.com/developers/models.md` | ✅ Verified | 2026-12-15 复核：docs.x.ai 已迁移至 docs.grok.com，含 Grok 4.7 上下文/定价/别名规则 |
| **xAI 发版日志** | `https://docs.grok.com/developers/release-notes.md` | ✅ Verified | 模型上线/弃用/EOL 日期（如 grok-build-0.1 于 2026-11-19 EOL） |
| **xAI 文档索引** | `https://docs.grok.com/llms.txt` | ✅ Verified | 文档全量索引（docs.x.ai/llms.txt 可达，可作为入口） |
| **智谱AI 发布记录** | `https://docs.bigmodel.cn/cn/update/new-releases.md` | ✅ Verified | docs.z.ai 不可达时的替代源，含模型上线日期与能力说明（GLM-5.4：2026-12-02） |
| **OpenAI 模型列表（备用）** | `https://platform.openai.com/docs/models` | ✅ Verified | developers.openai.com 返回 403 时的可用镜像，含 GPT-6.3 Astra 等旗舰规格 |
| **Meta Muse 模型页** | `https://dev.meta.ai/models` | ✅ Verified | llama.com 重定向至 dev.meta.ai；含 Muse Wonder/Spark/Ember/Glimmer 系列 |
| **Google 官方博客 RSS** | `https://blog.google/rss/` | ✅ Verified | 含 pubDate 与摘要，用于判断当日是否有新模型/产品（Gemini Live 升级等） |
| **DeepSeek 更新日志** | `https://api-docs.deepseek.com/zh-cn/updates` | ✅ Verified | 版本快照发布与基准（DeepSeek-V4.1-Flash-1214：2026-12-14） |

### 备用数据源（当官方文档不可用时）

| 数据源 | URL | 适用场景 |
|------|------|------|
| **HuggingFace** | `https://huggingface.co/{org}` | 开源模型列表、参数、架构 |
| **Wikipedia** | `https://en.wikipedia.org/wiki/{Model}` | 模型历史、发布时间、用户规模 |
| **GitHub** | `https://github.com/{org}/{repo}` | 模型详情、基准分数、训练数据 |

### 已验证的HuggingFace组织页面

| 厂商 | HuggingFace URL | 模型数量 | 信息丰富度 |
|------|------|------|------|
| DeepSeek | `https://huggingface.co/deepseek-ai` | 87 | ⭐⭐⭐ 含参数、架构 |
| 百川智能 | `https://huggingface.co/baichuan-inc` | 25 | ⭐⭐⭐ 含M2/M3/Med系列 |
| 01.AI | `https://huggingface.co/01-ai` | 28 | ⭐⭐⭐ 含完整Yi系列 |
| 商汤科技 | `https://huggingface.co/SenseNova` | 28 | ⭐⭐ 含U1/SI参数 |
| 腾讯混元 | `https://huggingface.co/Tencent-Hunyuan` | 25 | ⭐ 仅图像模型 |
| 字节跳动 | `https://huggingface.co/bytedance` | 53 | ⭐ 无Doubao系列 |
| 小米 | `https://huggingface.co/XiaoMi` | — | ❌ 401需认证 |

### URL 管理规则

当用户提供的网址经验证有有价值的内容时，必须将其添加到上方 `Official Documentation URLs` 表格中，记录：
- **Vendor**：厂商名称
- **URL**：完整网址
- **Status**：✅ Verified（可抓取有效内容）/ ⚠️ 有限信息 / ❌ 无法抓取（注明原因，如JS渲染、需登录、403等）
- **备注**：该页面包含的具体内容（模型列表、定价、基准分数等）

这样后续更新数据时可以直接从已验证的URL列表中选取数据源，无需重复探索。

### Update Procedure

1. Use `WebFetch` to access the official documentation URL for each vendor
2. Parse the model list, extract: model name, API ID, release date, context window, pricing, capabilities
3. Update the per-company markdown file with new models
4. Add new entries to the README.md timeline table
5. Update the ⚠️ data cutoff notice in README.md
6. If `WebFetch` fails for a vendor, try alternative URLs (GitHub repos, blog posts, Wikipedia)
7. Mark URL status in the table above after verification

### Fallback Strategy

If official docs are inaccessible:
1. Try the vendor's GitHub repository (releases/README)
2. Try HuggingFace organization page (`https://huggingface.co/{org}`)
3. Try Wikipedia pages for the model family
4. Try tech news sites (Ars Technica, The Verge, etc.)
5. Document what was tried and why it failed

### 已知限制

- **JS渲染页面**：火山引擎（字节跳动）、科大讯飞等使用JS动态渲染，WebFetch无法获取内容
- **认证墙**：部分厂商文档需要登录才能访问（如阿里云、腾讯云部分页面）
- **反爬虫**：部分网站返回403或需要特殊headers
- **解决方案**：优先使用GitHub/HuggingFace/Wikipedia等开放平台
