# Awesome Jev Prompts（中文版）

> 面向**类型化决策模型**的问题模式库——[Jev](https://typesafe.ai/blog/introducing-system-one-models-and-jev) 及一切 System One 兼容引擎（Clef、StartLux、d3、SGLang `/v1/decisions`、任何 `/v1/systemone` 端点）：经过验证的问题模板、反模式与校准实践。**在类型化决策的世界里，"问题设计"就是提示词工程——而且问题措辞是可移植的部分。** 本库同时承载选型层（基准地图与场景卡）与每日自动更新的生态排行榜——问题设计、引擎选型、生态追踪，一处齐全。

[![Stars](https://img.shields.io/github/stars/vicfei/awesome-jev-prompts?style=social&label=Star)](https://github.com/vicfei/awesome-jev-prompts/stargazers)
[![Link check](https://github.com/vicfei/awesome-jev-prompts/actions/workflows/link-check.yml/badge.svg)](https://github.com/vicfei/awesome-jev-prompts/actions/workflows/link-check.yml)
[![Tests](https://github.com/vicfei/awesome-jev-prompts/actions/workflows/tests.yml/badge.svg)](https://github.com/vicfei/awesome-jev-prompts/actions/workflows/tests.yml)
[![License: CC0](https://img.shields.io/badge/license-CC0-007ec6)](LICENSE)

**English version is [here](README.md).** 全部 63 条条目均提供[中文译本](#模式库--10-个分类-63-条)（以英文版为准，同步于 2026-11-06）。

Jev 返回的是**类型化答案**——**Choice**（选择）、**Score**（评分）、**Noul**（0–1 概率判断）——附带概率，70–500 毫秒内出结果。它不生成任何文本，所以你在 LLM 上积累的提示词技巧几乎全部失效。真正起作用的是**问题设计**：怎么把一个决策拆成原子判断、选项描述怎么措辞、阈值定在哪、什么时候不该信任那个数字。本库收录实践中有效的模式，以及悄悄毁掉生产系统的反模式。


<p align="center">
  <img src="assets/banner.png" alt="Awesome Jev Prompts — 面向类型化决策模型的问题模式库" width="880">
</p>

## Contents

- [排行榜 — 收录项目按星数与周增量排行](#排行榜)
- [我该用哪个模式？](#我该用哪个模式)
- [同一个问题，问遍每台引擎](#同一个问题问遍每台引擎)
- [基准与数据集](#基准与数据集)
- [which-jev——按场景选引擎](#which-jev按场景选引擎)
- [训练地图——五阶段回路](#训练地图五阶段回路)
- [生态动态](#生态动态)
- [官方资源](#官方资源)
- [相关](#相关)
- [相关清单](#相关清单)

## 排行榜

<!-- leaderboard:start -->
本清单引用的 70 个 GitHub 项目星数 Top 10——完整排名与周增量表见[LEADERBOARD.zh-CN.md](LEADERBOARD.zh-CN.md)。

| # | 项目 | 星数 | 周增量 |
|---|---|---:|---:|
| 1 | [TauricResearch/TradingAgents](https://github.com/TauricResearch/TradingAgents) | 127,237 | +588 |
| 2 | [virattt/ai-hedge-fund](https://github.com/virattt/ai-hedge-fund) | 65,266 | +115 |
| 3 | [HKUDS/Vibe-Trading](https://github.com/HKUDS/Vibe-Trading) | 43,306 | +3,072 |
| 4 | [agentscope-ai/QwenPaw](https://github.com/agentscope-ai/QwenPaw) | 38,715 | +208 |
| 5 | [vllm-project/semantic-router](https://github.com/vllm-project/semantic-router) | 6,893 | +128 |
| 6 | [HarnessRouter/harnessrouter](https://github.com/HarnessRouter/harnessrouter) | 4,809 | +108 |
| 7 | [typesafe-ai/skills](https://github.com/typesafe-ai/skills) | 2,956 | -1 |
| 8 | [yibie/awesome-jev](https://github.com/yibie/awesome-jev) | 2,703 | +10 |
| 9 | [StartLuxLabs/Startlux-Decision](https://github.com/StartLuxLabs/Startlux-Decision) | 1,822 | -15 |
| 10 | [heyjunpenn/awesome-jev](https://github.com/heyjunpenn/awesome-jev) | 1,122 | +2 |
<!-- leaderboard:end -->

## Jev 是什么

一个 "System One" 模型（命名来自卡尼曼的"快思考"）：输入非结构化状态，输出类型化的概率决策。它放弃字符串生成，换来类型安全且校准过的输出——在"判断"形状的任务上比聊天模型快两个数量级、便宜两个数量级。

| 原语 | 你提供 | 你得到 |
|---|---|---|
| **Choice** | `instructions` + `criteria` 字典（选项 → 描述） | 选中的选项、每个选项的 `probabilities`、`confidence` |
| **Score** | `instructions` + `criteria` **有序**评分等级列表 | 概率加权的 `score`（可落在两级之间）、`legend`、`probabilities`、`confidence` |
| **Noul** | 仅 `instructions` | `noul`：陈述为真的概率，0–1 |

有 ML 背景？同一组原语换成任务形态：

| 原语 | 最像的经典任务 | 关键差别 |
|---|---|---|
| **Choice** | 单标签多分类 | 标签空间按题现写、零训练，且返回全分布——是"答题"不是"识别" |
| **Noul** | 二分类（概率输出） | 真假边界写在题干里；概率配阈值使用 |
| **Score** | **有序回归**，不是多分类 | 按档位概率加权可落在档间（2.1 合法）；取 argmax 即把这一点丢掉 |

传统分类器靠训练数据与特征工程变强；类型化决策模型靠**问题设计**变强——问题设计就是这个领域的特征工程。（真要自己训一个时，见[训练地图](#训练地图五阶段回路)。）

速查（对应 Jev 1.14，请以[官方文档](https://docs.typesafe.ai/models)为准）：

| | |
|---|---|
| 端点 | `POST https://api.typesafe.ai/v1/systemone` |
| 别名 / 版本 | `jev-latest`、`jev-preview` → `jev-1.14.0`（别名会漂移，阈值敏感场景请锁定版本） |
| 价格 | 输入 $0.042 / 百万 token；输出免费 |
| 上下文 | 每请求 64k token（32k 状态 + 最长问题） |
| 限制 | 250k token/秒；1,200 请求/分钟 |
| 模态 | 仅文本（Jev 本体）——多模态 System One 变体已出现，见[生态动态](#生态动态) |

### 为什么是确定性的？

同一输入、同一引擎版本、同一分布——每次都是。聊天模型不确定，是因为随机性住在**解码环节**（每步从分布里抽一个 token）；直读路线的决策模型没有解码环节：一次前向 → 读候选 logits → softmax → **分布本身就是返回值**——不会从 `{a: 0.93, b: 0.05}` 里抽样。同一 logits 过 softmax 恒得同一概率，如同同一组特征过 logistic regression 恒得同一概率。（决策端点的 `temperature=1` 是归一化，不是采样旋钮。）

三个限定让这句话保持诚实：

1. "同一"指**钉死的引擎版本**——别名会漂移，即[反模式 #7](categories/anti-patterns.zh-CN.md#7-阈值敏感路径上信任-jev-latest)。
2. 跨引擎**不**成立——校准会漂移，阈值永不跨引擎搬运（见[引擎 Cookbook](#同一个问题问遍每台引擎)）。
3. 带思考步骤的引擎（如 StartLux AutoThink）不严格确定。

门卫需要这条性质：分布稳定，阈值才有意义；审计可回放；题干可回归测试。

## 快速上手

见 [README.md 快速上手](README.md#quick-start)（Python / TypeScript 双示例）。

## 我该用哪个模式？

<p align="center">
  <img src="assets/which-pattern.svg" alt="决策形状路由：挑选项 → Choice，评等级 → Score，判真假 → Noul" width="880">
</p>

- **从你可控的选项集合里挑一个** → [Choice 模式](categories/choice-patterns.zh-CN.md)——意图、工具、模型路由、Best-of-N
- **在量表上给强度或质量打分** → [Score 模式](categories/score-patterns.zh-CN.md)——严重度、门禁、审核、相关性
- **问"是否为真 / 是否违规 / 是否同一个"** → [Noul 模式](categories/noul-patterns.zh-CN.md)——策略、去重、引用、升级
- **给非结构化的输入流分拣** → [路由与分诊](categories/routing-and-triage.zh-CN.md)
- **评判另一个模型的输出** → [护栏与校验](categories/guardrails-and-verification.zh-CN.md)
- **决定上下文窗口里留什么** → [上下文压缩](categories/context-compaction.zh-CN.md)
- **问屏幕、视频或机器人** → [具身与多模态](categories/embodied-multimodal-patterns.zh-CN.md)
- **以上任何一条上线之前** → 先读[反模式](categories/anti-patterns.zh-CN.md)，再读[校准与评估](categories/calibration-and-eval.zh-CN.md)

## 模式库 — 10 个分类 63 条

| 分类 | 条数 | 覆盖内容 |
|---|---|---|
| [Choice 模式](categories/choice-patterns.zh-CN.md) | 7 | 意图路由、工具选择、模型路由、Best-of-N、文档分类、技能路由 |
| [Score 模式](categories/score-patterns.zh-CN.md) | 6 | 严重度、质量门禁、内容审核、RAG 相关性、优先级、研报确信度评分 |
| [Noul 模式](categories/noul-patterns.zh-CN.md) | 6 | 策略检查、去重、引用核验、人工升级、重试控制 |
| [路由与分诊](categories/routing-and-triage.zh-CN.md) | 6 | 收件箱分诊、工单队列、RAG 过滤、文档流、置信度门控推理（AutoThink） |
| [护栏与校验](categories/guardrails-and-verification.zh-CN.md) | 8 | 输出护栏、越狱检测、结构化校验、代码评审门禁、注入筛查、信号-噪声筛选 |
| [上下文压缩](categories/context-compaction.zh-CN.md) | 3 | 保留或丢弃、摘要或原文、工具结果裁剪 |
| [反模式](categories/anti-patterns.zh-CN.md) | 10 | Jev 问题十种常见的翻车方式与修复方法 |
| [校准与评估](categories/calibration-and-eval.zh-CN.md) | 6 | 从日志定阈值、问题版本化、影子模式、何时交给 System Two |
| [具身与多模态](categories/embodied-multimodal-patterns.zh-CN.md) | 8 | 咨询门控、能力表、任务合同、多模态状态绑定、逐轴控制 |
| [结构化状态模式](categories/structured-state-patterns.zh-CN.md) | 3 | 状态是表时的路由、列语义、跨范式校准 |

**一条衍生出大半规则的元规则：** *问题只描述判断；组合、阈值与副作用归代码。*

## 同一个问题，问遍每台引擎

线格式正在收敛（见下方生态动态）：一套问题，多台引擎。同一个工单分诊三件套——`team`（Choice）、`urgent`（Noul）、`severity`（Score）——打在状态 `"I was charged twice for order #4411 and the app still shows it as unpaid."` 上：

<p align="center">
  <img src="assets/engine-cookbook.svg" alt="同一套问题（team Choice、urgent Noul、severity Score）跑在五台引擎上——Jev、StartLux、SGLang、Clef、vllm-jev——附可移植性注意事项" width="880">
</p>

| 引擎 | 端点 / 接入 | 备注 |
|---|---|---|
| **Jev**（TypeSafe 托管） | `POST /v1/systemone`——[Python SDK](https://github.com/typesafe-ai/typesafe-sdk-python) 或裸 HTTP | 参考格式；也可走 OpenRouter（`typesafe/jev-1.13`，按输入 Mtok 计费、输出免费） |
| **StartLux**（免费托管/自部署） | `POST /v1/systemone`——[bamboonode](https://bamboonode.dev/) 免费 27B AutoThink；自带 vLLM/llama.cpp/MLX 引擎 | Jev 兼容线格式；AutoThink 仅对不确定的问题触发推理（`think_mode`/`gate`） |
| **SGLang**（任意聊天模型） | `POST /v1/decisions`——[决策模型文档](https://docs.sglang.io/docs/supported-models/decision_models) | 无需专用检查点：任何带 Jinja 模板的聊天模型；逐请求检查（答案须单 token）；官方验证 Qwen3.8-27B / Qwen3.5-35B-A3B |
| **Clef**（Cloudflare） | Workers AI 上 Jev 兼容；Apache-2.0 权重（[clef](https://huggingface.co/Cloudflare/clef)、[clef-flash](https://huggingface.co/Cloudflare/clef-flash)） | 带视觉 + 64k 上下文；flash 中位 ~39ms |
| **vllm-jev**（本地开源检查点） | `vllm-jev serve <model>` → `POST /v1/systemone`——[仓库](https://github.com/mode-io/vllm-jev) | 24+ 开源检查点（Laya、Kev、Decider…）；Linux/Mac；Windows CPU 路径 |

```json
{
  "state": {"ticket": "I was charged twice for order #4411 and the app still shows it as unpaid."},
  "questions": {
    "team":     {"type": "choice", "instructions": "Which team should handle this ticket?",
                 "criteria": {"billing": "Payments and refunds", "technical": "Software bugs",
                              "unknown": "Not decidable from the ticket; escalate"}},
    "urgent":   {"type": "noul", "instructions": "Does this need an answer today?",
                 "criteria": {"true": "Page the on-call.", "false": "Queue for business hours."}},
    "severity": {"type": "score", "instructions": "How bad is it for the customer?",
                 "criteria": ["minor", "major", "critical"]}
  }
}
```

可移植性注记：各引擎在**选项上限**（单趟 A–Z 26 个是公共上界，超出走分组淘汰或拒收）、**none-of-the-above 处理**（显式附加选项 vs 隐藏检查）、**思考模式**（Jev 无；StartLux AutoThink 可选；SGLang 拒绝答案落在推理块内）与**校准漂移**上各不相同——在一台引擎上拟合的阈值不可直接迁移，按引擎重拟合（见[校准与评测](categories/calibration-and-eval.zh-CN.md)分类）。待其文档落地后收录：[d3](https://huggingface.co/vllm-sr)（vLLM Semantic Router）、[pplx-decider](https://huggingface.co/perplexity-ai)（Perplexity）、[Gemini Decision 1](https://blog.google/innovation-and-ai/technology/developers-tools/gemini-decisions-api/)（Google——注意：单趟最多可评 1000 个问题）。

**与这些技能的配合方式**：① 在本库挑模式起草问题 → ② 用 [VBS2004/jev-questions-skill](https://github.com/VBS2004/jev-questions-skill) 的 `lint_questions.py` + `spread.py` 做静态与区分度检查（纯标准库、不调 API）→ ③ 拿不准该不该用 Jev 就跑 [abhisheksharma001/jev-skill](https://github.com/abhisheksharma001/jev-skill) 的 `fit_check.py`（确定性 go/no-go）→ ④ 或直接用 [jev-pipeline-skill](https://github.com/vicfei/jev-pipeline-skill) 一条命令串起来（可装为 Claude Code / Codex / OpenCode / ClawHub 技能）。

## 基准与数据集

上面的模式库回答"怎么问"；这些回答"该问哪台引擎"。没有哪台引擎能通吃所有场景——尺寸、延迟与校准的权衡因任务而异，而已发表的大多数数字出自厂商自己。地图如下：

| 基准 | 测什么 | 语言 | 校准 | 延迟/成本 | 独立性 |
|---|---|---|---|---|---|
| [Jev Decision Index](https://huggingface.co/spaces/multimodalart/jev-decision-index) | 通用排名——30+ 开源权重模型 × 35+ 基准、13.2 万冻结条目；Full 分混合公开基准、私有同技能测试与新领域任务 | en | 各基准分 | — | 社区 |
| [Artificial Analysis Decision Index v2](https://artificialanalysis.ai/decision-models/jev-1-14) | 托管+开源模型、六个文档决策基准（简历/收据等）；分数同时奖励正确率与校准置信 | en | ✓（计入总分） | ✓ | 是（专有） |
| [JevBench](https://github.com/fstandhartinger/jevbench) | 类型化决策的准确率、校准、延迟、成本一次测齐；12 个切片 | en | ✓ | ✓ | 是 |
| [JevalKit](https://github.com/Valen-Team/JevalKit) | 文本/图像/视频决策基准，统一 runner，公开榜单 | en | 各基准 | — | 社区 |
| [HarnessJevBench](https://github.com/agentscope-ai/HarnessJevBench) | Harness 职责——工具执行、资源调度、上下文管理、权限边界、异常恢复；另报 TV 分布距离 | en | TV 距离 | — | 厂商（AgentScope） |
| [DataJevBench](https://github.com/datajuicer/DataJevBench) | 数据工作流——准入、处理方案、质量、就绪、披露；500 题 | 中+英 | ECE + Brier | — | 厂商（Data-Juicer） |
| [RLCDAlignBench](https://github.com/sumleo/RLCDAlignBench) | 对齐失败检测——44 个基准上零样本中位 AUROC 0.886 | en | AUROC | — | 学术 |
| [S1CogBench](https://github.com/dengzhe-hou/S1CogBench) | 认知套件——24 个实验测 System-1 决策模型（Jev、Laya、Intern-Decision）能与不能做什么；协议感知 runner（[arXiv 2611.00911](https://arxiv.org/abs/2611.00911)） | en | — | — | 学术（新，2026-11） |
| [jev-rag-zh-benchmark](https://github.com/vicfei/jev-rag-zh-benchmark) | 中文 RAG 重排——nDCG@5 配对置信区间对比托管 Jev 与 BM25，引擎版本钉死 | 中 | 配对 CI | — | 我方 |

注意榜单互相打架：托管 Jev 在部分社区榜居首，在 [AA v2](https://artificialanalysis.ai/decision-models/jev-1-14) 却**低于中位（66 分）**——聚合指数回答"谁最聪明"，回答不了"谁适合你的场景"。

训练数据——只做链接收录，且一切测试集保持 held-out：

- [THX-01](https://huggingface.co/doofz/THX-01) 权重、训练数据与脚本齐发（210 万决策、八个后训练阶段）
- [RLCDAlignBench](https://github.com/sumleo/RLCDAlignBench)——代码 + 判定数据
- [t2reranking-4level-judgments](https://huggingface.co/datasets/cnfeichen/t2reranking-4level-judgments)——T2Reranking 四级教师判定（我方）
- [JevAny](https://github.com/SimpleJev/JevAny)——五个检查点在 218 万标注决策上训练（发布状态见仓库）

**纪律**：训练数据收录永不触碰测试集——污染是独立性的死穴，Decision Index 把 Full 分测试集藏起来正是这个原因。

## which-jev——按场景选引擎

不存在万能决策模型：引擎为速度而生的尺寸，尺寸又约束了通用性——所以选型必须按场景、按预算。下面按场景收集证据，一场景一张卡，数字落地即更新。

### 卡 1——工具审批与准入控制

**要做的判断。** 工具调用执行前：只读还是破坏性？会不会删除/覆盖用户数据？泄露凭据？扩大权限？——这是 [Piccolo 在 QwenPaw](https://github.com/agentscope-ai/Piccolo) 里产品化的四问 rubric，也是插件门禁（[dsh-permission-rules](https://github.com/PerryLink/dsh-permission-rules)、[jev-permission-gate](https://github.com/madisonrickert/jev-permission-gate)）的实现面。

**这个场景要什么**
- **延迟**——门跑在*每一次*工具调用上；预算是几十毫秒，不是几秒。
- **成本**——单次 × 高频；$42/百万输入的门挂在一个话痨 Agent 上会复利。
- **校准优先于准确率**——阈值决定自动放行/标记/转人工；概率质量*就是*产品。
- **失效不对称**——拦下合法调用损失一次重试，放过破坏性调用损失整个工作区：阈值偏向误拦（[注入筛选门禁](categories/guardrails-and-verification.zh-CN.md#注入筛选门禁)的规则）。

**现有证据**

| 引擎 | 信号 | 来源 |
|---|---|---|
| Piccolo-27B | HarnessJevBench Hard 84.41%（含权限边界的 Harness 职责）；GGUF 可经 QwenPaw 本地跑 | [发布评测](https://github.com/agentscope-ai/Piccolo) |
| Clef-flash | 中位应答 ~38.8 ms | [发布公告](https://blog.cloudflare.com/clef-decision-models) |
| THX-01（322M） | 单次前向 ~10 ms；可边缘部署 | [模型卡](https://huggingface.co/doofz/THX-01) |
| Jev（托管） | 92 ms/任务；AA v2 66 分——中游 | [Artificial Analysis](https://artificialanalysis.ai/decision-models/jev-1-14) |
| Laya（421M） | p50 33 ms；零样本弱——先在任务上调优 | [评测](https://flowtivity.ai/blog/laya-open-source-jev-alternative) |

**空位**——该场景尚无独立的跨引擎对比：HarnessJevBench 是厂商自建，聚合指数不做场景切片。下面的场景榜单程序就是为填这个空而立项。

### 卡 2——模型网关分流

**要做的判断。** 任何模型被调用之前：这个请求交给哪一档（轻/标准/旗舰）、哪个后端、哪份算力。网关上每个请求一道 Choice，可加一道金丝雀 Noul（可缓存？可安全降档？）。这是 [vLLM Semantic Router](https://github.com/vllm-project/semantic-router) 产品化的位置——"面向模型与算力的可编程决策层"——且自带决策模型家族（[d3 / vllm-sr](https://huggingface.co/vllm-sr)）。

**这个场景要什么**
- **延迟**——门是*纯增加的关键路径*，任何模型调用之前、全站 QPS 规模；预算个位数到十几毫秒。
- **成本**——单次 × 全站流量：这个量级上本地小模型胜过按 token 计费的 API。
- **校准优先于准确率**——分档是对概率切阈值；"多少流量能被安全降档"*就是*省下的钱，错路由率是质量指标。
- **稳定性**——边界请求在档位间抖动是独立失效：加迟滞；直读式引擎的确定性有帮助。

**现有证据**

| 引擎 | 信号 | 来源 |
|---|---|---|
| d3 家族（vllm-sr） | 网关项目为本场景自练；实测参数量（HF safetensors，2026-11-27）：pico **153M**（ONNX）· lite 853M · mini **4.54B**（多模态，Qwen3.5-4B 底座）· flash **8.39B**——*大于 mini："flash" 是调优方向不是尺寸档*· d3 与 ultra 均 **26.09B**；官方尚无 GGUF → GPU 服务（BF16 显存：mini≈9G、flash≈17G、d3≈52G）；免费端点 decision.vllm-sr.ai | [HF 组织页](https://huggingface.co/vllm-sr) |
| Clef-flash | 中位 ~38.8 ms；Apache-2.0、原生跑 Workers AI——边缘公司为边缘决策而造 | [发布公告](https://blog.cloudflare.com/clef-decision-models) |
| THX-01（322M） | 单次前向 ~10 ms；`pip install thx01`——CPU/边缘自建 | [模型卡](https://huggingface.co/doofz/THX-01) |
| Jev（托管） | 92 ms/任务——低频内部路由可用，热路径太慢 | [Artificial Analysis](https://artificialanalysis.ai/decision-models/jev-1-14) |

尺寸现实：网关热路径的真实选项通常是"mini 级 GPU 或 pico 级 CPU"二选一，中间档少人用。验收盯三个数：路由延迟 p95、错路由率（历史回测+事后质量标注）、成本节省。上线先影子模式。

### 场景榜单程序

场景卡负责组织证据；suite 负责裁决。一个场景 = 一个 suite = held-out 测试集 + runner + 榜单，所有 suite 强制同构四列：**准确率 · ECE + Brier · p50/p95 延迟 · 每千次决策 $**。

| # | Suite | 状态 |
|---|---|---|
| 0 | [中文 RAG 重排](https://github.com/vicfei/jev-rag-zh-benchmark) | 已运行——原仓进行，钉死引擎版本、配对置信区间 |
| 1 | 工具审批与准入控制（卡 1） | 已立项——held-out 测试集与 runner 随后 |

地面规则：测试集保持 **held-out**（污染是独立性的死穴）；厂商可提交但须**标注**；榜单**实时渲染**、行文永不写死分数；不能改变工程师选择的 suite 不发。Suite #1 立项书：每次工具调用前的门——只读 vs 破坏性、数据丢失、凭据泄露、权限扩大——按阈值敏感性曲线计分，不报单点。

## 训练地图——五阶段回路

没有哪台引擎能覆盖所有场景、预算与数据边界——总有时候你需要自己训一个。训练类型化决策模型不是一次性流水线，而是**数据迭代回路**（Piccolo 自己的总结：诊断 → 选材构数 → 训练评测 → 更新配方）。下面五个阶段里只有阶段 2 是炼丹，其余全是工程。**模型大小决定下限，数据回路决定上限。**这里引用的每条实践都锚定公开项目——完整叙事见[生态动态](#生态动态)各条。

### 阶段 0——训练前先定契约

- **读取路线。**Direct-token 在末位读取候选 logits（选项应为单 token）；Pointer 用注意力指向候选片段（多 token 选项无碍）。[JevAny](https://github.com/SimpleJev/JevAny) 两条路线都做；Piccolo 与 [inner-Jev 配方](https://arxiv.org/abs/2610.17205) 走 Direct-token。路线约束问题措辞——写第一条训练样本之前先定它。
- **底座策略。**从头训编码器（[THX-01](https://huggingface.co/doofz/THX-01)：322M、自定义决策头、8 个后训练阶段）/ 冻结编码器 + 小头（[minimind-jev](https://github.com/vicfei/minimind-jev)：冻结 bge-small + 66 万参数头）/ 冻结 LLM + LoRA + 头（[Clef](https://blog.cloudflare.com/clef-decision-models)：冻结 Qwen 底座上的 rank-256 适配器；inner-Jev 用 LM head 的一个切片初始化决策头）/ 全量微调（Piccolo）。
- **训练与推理同一布局。**用什么注意力排布训练，就用什么排布服务——Piccolo 训练与服务都用双向 prompt 注意力。
- **一切材料一个 schema。**每条样本化为状态 / 问题 / 候选 / 目标分布——确定选择给硬标签，评分或存疑给软标签。

### 阶段 1——数据工程（成败在此）

- 多源汇集：分类、检索、数理、偏好、工具使用，外加环境构造任务（Piccolo：665 万条原始记录）。
- 治理：去重、答案溯源、候选区分度、**位置偏差轮换**、**训练/评测重叠清除**——防污染的命门。
- 切片标注：领域 × 能力 × 难度 × 任务形式（Piccolo：经 Data-Juicer 切片、551 个标签取值）。
- 每轮回路四种数据动作：删除降采样 / 筛选配比 / 审计改写 / 定向合成。
- **监督信号选型。**有真值时直接监督胜过教师软标签：minimind-jev 的蒸馏弧线把前沿教师蒸进同一个头，成绩从 0.488 跌到 0.428（[DISTILLATION-NOTES](https://github.com/vicfei/minimind-jev/blob/main/docs/DISTILLATION-NOTES.md)）——教师的信号存在（AUC 0.716），但没有在迁移中存活。

### 阶段 2——训练本体

- 损失：候选分布交叉熵为主，混编校准项（Clef：标签平滑 CE + Brier + RLCD 次级目标，有序选项相邻档给部分分）。
- 逐切片监控 `CE = H(y) + KL(y‖p)`：熵是数据固有难度（降不动），KL 是模型偏差（该降）。CE 下降快 = 有效学习区；低位走平 = 该切片转回放；高位卡死 = 复核答案 + 定向补数。

### 阶段 3——评测与校准（独立于训练）

- 与场景榜单程序同构的四列一起报：准确率 · ECE + Brier · p50/p95 延迟 · 每千次决策 $。
- 短路检查：选项轮换后重测；删问题只留 state 重测。
- 阈值从落盘的分数分布拟合，永不默认 0.5。
- held-out 纪律：测试集与训练数据物理隔离——开放训练材料见[基准与数据集](#基准与数据集)（只放链接）。

### 阶段 4——部署与运维

- 量化成 GGUF 出货（Piccolo：BF16/Q8_0/Q4_K_M 供 llama.cpp），或挂 `/v1/systemone` 端点——Piccolo 两种都做。
- **版本钉死。**阈值绑定特定权重分布；换模型即重校下游一切。
- 影子模式先行；线上分布落盘；漂移检测回喂阶段 1——回路就此闭合。

阶段 0–4 最小的端到端走查（含一份记录在案的失败）是 [minimind-jev](https://github.com/vicfei/minimind-jev)；开放训练材料在[基准与数据集](#基准与数据集)。

## 验证政策

每条条目都引用来源，来源分三类——上线前请先看清是哪类：

- **官方文档（Documented）**——基于 TypeSafe 官方文档或 cookbook（已链接）。模式的*形态*有据可查，示例措辞是我们写的。
- **社区实践（Community-observed）**——有公开项目或文章报告在这么做（已链接）。我们描述其做法，不构成背书。
- **推导实践（Derived practice）**——从已文档化规则推导的工程默认值；无外部来源处已注明。

**本清单中的阈值是起点，不是实测结果。** 请在你自己的日志分布上重新拟合——这正是[校准与评估](categories/calibration-and-eval.md)分类存在的意义。

## 生态动态

本清单的问题设计方法可跨 System One 模型迁移。值得关注的进展：

- **2026-11-27 · SystemOneHarness：决策模型有了专属 harness，且每次状态转移都过概率门。** [HarnessRouter/SystemOneHarness](https://github.com/HarnessRouter/SystemOneHarness)（213★，Apache-2.0，v0.3.1，Python）把 System One 模型跑成完整的 agent 回路：observe → compile（把环境的有限动作空间编译成带类型的题目）→ encode → decide（每步恰好一次模型调用）→ gate → execute。首个支持的模型是 Jev，经 OpenRouter 或 TypeSafe 直连。对问题设计要紧的三件事：**finish 和 escalate 是动作而非生成的散文**——控制器永远知道为什么停；**读/写/破坏性动作可要求不同的概率阈值**——置信门按风险分级；每步记录分布、判决、延迟与用量，[UHP Core 一致性报告](https://github.com/HarnessRouter/SystemOneHarness/blob/main/docs/reports/uhp-conformance-core-2026-09-19.json)随仓入库。环境以"动作空间+进程 / MCP server / 浏览器 / Python 子类"四种方式接入；实时环境把被拒绝或重复的决策当作时钟滴答。背景：它是 [HarnessRouter CE](https://github.com/HarnessRouter/harnessrouter)（4.5k★，UHP 旗舰，DSH 是其对等底座之一）服务的 31 个 harness 底座之一——而 UHP 规范本体现就住在该仓的 [protocol/](https://github.com/HarnessRouter/harnessrouter/tree/main/protocol) 目录里，旧的 universal-harness/protocol 链接已死。对问题设计的含义：这是 2026-10-08 工具链契约（"模型提议、Jev 作答、代码组合、宿主授权"）从插件模式升格为整个 harness——compile 步骤把原子判断工业化（一个动作一道带类型的题），按风险分级的阈值正是[校准与评估](categories/calibration-and-eval.md)纪律落到每个动作类上；阈值敏感路径照旧钉引擎（[反模式 #7](categories/anti-patterns.md#7-trusting-jev-latest-on-threshold-sensitive-paths)）。
- **2026-11-12 · Piccolo：阿里 AgentScope 发布全尺寸开源权重 Jev 兼容决策模型。** [Piccolo](https://github.com/agentscope-ai/Piccolo)（Apache-2.0）10-30 发布 4B/9B/27B 文本检查点、11-08 发布 VL 三档——候选 token logits 直读 + 全注意力层双向 prompt attention，原生 `/v1/systemone` 格式，BF16/Q8_0/Q4_K_M GGUF 可经 llama.cpp 本地跑，且已合入 [QwenPaw](https://github.com/agentscope-ai/QwenPaw) 主分支作为工具审批（四问 rubric：操作影响/数据破坏/凭据暴露/权限扩大）与上下文压缩的决策层。11-12，[Piccolo-27B-VL 登顶 Decision Index Vision Full（75.59）](https://huggingface.co/spaces/multimodalart/jev-decision-index)——大厂开源权重家族首次领跑公开决策指数；27B 在 JevBench-231 得 92.21%、HarnessJevBench Hard 得 84.41%。训练是数据迭代回路——665 万条原始记录统一为"状态/问题/候选/目标分布"、经 Data-Juicer 切片的 551 个标签取值、Agent 设计实验。对问题设计的含义："Jev 兼容"是线协议属性迄今最重的一锤——问题原样迁移到 Piccolo；其读取方式是 Direct-token 路线（见下方 JevAny）；其工具审批 rubric 就是场景卡 1 在生产环境跑起来的样子。

- **2026-11-13 · 首个完整周窗：金融集群吃掉 Top-10 涨幅的 89%。** 本清单排行榜已连续 12 天每日自动刷新，第一个完整周窗（11-13 展示值）结论毫无歧义：[TradingAgents](https://github.com/TauricResearch/TradingAgents) 突破 12 万星（122,405★，周 +1,310）、[Vibe-Trading](https://github.com/HKUDS/Vibe-Trading) +337、[ai-hedge-fund](https://github.com/virattt/ai-hedge-fund) +128——三者合计占 Top-10 涨幅的 89%。开源权重模型如今占周榜 Top-10 两席：[StartLux-Decision](https://github.com/StartLuxLabs/Startlux-Decision) 第 7（+78）、[Valen](https://github.com/Liuziyu77/Valen) 第 10。与此同时，评论圈已进入宣告炒作退潮的阶段（[The rise and fall of Jev hype](https://news.ycombinator.com/item?id=50206361)，10-23）——采用曲线不同意：11 月没有任何新引擎发布，金融技术栈却在复利式增长。对问题设计的含义：[信号-噪声筛选](categories/guardrails-and-verification.zh-CN.md#信号-噪声筛选)与[研报确信度评分](categories/score-patterns.zh-CN.md#研报确信度评分)正搭上生态里最陡的采用曲线——今天拟合的阈值，明天就在生产规模上被检验。

- **2026-11-11 · Google 入场：Gemini Decisions API 单趟可评 1000 个问题。** Google DeepMind 上线 [Gemini Decisions API](https://blog.google/innovation-and-ai/technology/developers-tools/gemini-decisions-api/)，搭载 **Gemini Decision 1**——托管 System One 模型，不写文本：带概率的类型化答案、多模态，且**单趟最多评分 1000 个问题**。最后这个数字才是设计层面的新闻：当公共单趟上界还是每题 A–Z 26 个选项时，这个宽度的批量评分改写了"宽问题集"的经济学——大规模 rubric、整套分类法、按文档成组的题目电池——[第三方横评](https://www.datacamp.com/blog/gemini-decision-1)已开始逐项对比。品类至此成为托管三方竞速：TypeSafe Jev、[OpenAI Decisions API](https://techcrunch.com/2026/10/22/openai-makes-its-jev-competitor-widely-available-as-decision-model-competition-heats-up)（10-22 起 GA）与 Google——DataCamp 的跨指数表显示当前 Jev 排第 7/第 3，OpenAI 第 8/第 14。TypeSafe 的回应是一次值得引用的措辞后撤：[《Don't Call It a Decision Model》](https://typesafe.ai/blog/dont-call-it-a-decision-model)（11-03）——"Jev makes judgments, code makes decisions"，与本清单的元规则同构。对问题设计的含义：选项集按 26 上限的地板设计以便处处可移植，引擎给出 1000 趟天花板时就放手用；三份大厂合同都在说类型化问题之后，可移植的层依然只有问题本身——这正是本清单的全部论点。

- **2026-11-08 · 决策模型进入工业视觉质检。** [VerdictAD](https://github.com/sgstq0811/VerdictAD-Jev-AD)（[arXiv 2611.02654](https://arxiv.org/abs/2611.02654)）是免训练的少样本工业异常检测框架：用 [Clef-Flash 9B](https://huggingface.co/Cloudflare/clef-flash) 的 Noul 问题精修现有检测器在 MVTec AD、VisA、MVTec LOCO AD 上的图像分数与异常图，per-class 日志与决策缓存全部公开——类型化决策开始承受产线负载，而不只跑在 Agent 循环里。基建层同步加密：[onesie](https://github.com/frodi-karlsson/onesie) 向 `/v1/systemone` 发类型化 Noul/Choice/Score，`--print-request` 打印精确请求体便于审计；[mu](https://github.com/qybaihe/mu) 决策点数增至 40。对问题设计的含义：把 Noul 门移植到新模态仍必须重拟合阈值——VerdictAD 的 per-class 日志正是[校准与评估](categories/calibration-and-eval.zh-CN.md)所要的那种校准数据。

- **2026-10-31 · JevAny：一条训练管线，五个底座，两种读取。** [JevAny](https://github.com/SimpleJev/JevAny)（127★，Apache-2.0，双语）是训练/评估/部署 System 1 决策模型的开源基础设施——五个已发布 LoRA 检查点（Gemma-4B、Qwen3.5-4B、Qwen3.8-27B 默认、Muse-Glimmer-30B），在 218 万标注决策上训练。两种读取方式分化：**Pointer**（从输入指向候选选项位置的注意力——选项不需要是单 token）vs **Direct-token**（末位 logit 直读，inner-Jev 路线）。它们的 agent 回路演示是"模型提议、Jev 答问、代码组合裁定"合同的最佳可视化证据：WebShop 带 Jev 时 5 步选对颜色/尺码（LLM-only 9 步）；FrozenLake 1 次 LLM 调用（LLM-only 4 次）。其基准表同时报告 NLL/Brier/ECE——值得注意，hosted Jev 1.13 ECE 最低（0.033）但 NLL 不是最低，印证排序质量与概率校准是两种不同属性。对问题设计的含义：Pointer/Direct-token 分化意味着问题措辞与读取方式交互——Pointer 容忍较长的选项描述（多 token），Direct-token 偏好简短标签；迁移问题前先查你的引擎用哪种读取。

- **2026-10-28 · 决策模型进入交易 Agent 主流。** [TradingAgents](https://github.com/TauricResearch/TradingAgents)（117k★，多 Agent LLM 金融交易，arXiv:2412.20138）从 v0.5.1 起提供可选的 Jev 社交帖子筛选：一道 Noul 门控决定帖子是信号还是噪声，过了才给分析师看。[ai-hedge-fund](https://github.com/virattt/ai-hedge-fund)（64k★，AI 对冲基金团队）把 TypeSafe (Jev) 列为投资人 Agent 的一等模型提供商——与 Anthropic、OpenAI、DeepSeek 同级。合计 181k★ 的交易基础设施现在把决策模型当原生组件：LLM Agent 提议，Jev 判断，代码组合交易。对问题设计的含义：下方[信号-噪声筛选](categories/guardrails-and-verification.zh-CN.md#信号-噪声筛选)和[研报确信度评分](categories/score-patterns.zh-CN.md#研报确信度评分)模式正是这些接入所需要的问题设计层。

- **2026-10-27 · 云大厂进场，决策模型成为正式品类。** Jev 发布五周后，这个品类有了市场名和全梯队的入场者。一手核实：AWS 开源了 [Strands Decider 2B](https://huggingface.co/StrandsAgents)（权重、训练数据与脚本齐全），[Perplexity 发了 pplx-decider](https://huggingface.co/perplexity-ai)（27B + flash，开放权重）。据 [Kai Waehner 的品类时间线](https://www.kai-waehner.de/blog/2026/10/20/how-decision-models-became-a-new-ai-category-after-jev)，这波还包括 OpenAI 的 Decisions API（GPT-6 Luna 套决策接口）、Microsoft Decision-1（Qwen3.5-9B 后训练）、Liquid d1、Snowflake Decision——同期 TypeSafe 以 75 亿美元估值融资 8.7 亿。对本清单最有指示性的细节：**快速跟随者抄的请求 schema 是 TypeSafe 的**——问题设计从此是跨厂商技能；而人人都是自家基准第一的乱象里，独立协议才是经得起比较的地方。对问题设计的含义：这里的模式适用于 Decision-1、pplx-decider 和接下来出场的任何模型；阈值仍按引擎单独拟合。

- **2026-10-27 · 决策端点无处不在。** 服务栈的每一层都开始原生说"决策"。[vLLM Semantic Router](https://github.com/vllm-project/semantic-router)（6.3k★，Go，自我定位"面向模型与算力的可编程决策层"）按你的 质量/延迟/成本 策略为每次调用选择模型、算力与位置——并且自带一条决策模型产品线（[vllm-sr](https://huggingface.co/vllm-sr)：d3、d3-mini、d3-flash……d3-ultra；"Decision 3.0" 合集 10-14 登上 HF Trending 第一）。[SGLang](https://docs.sglang.io/docs/supported-models/decision_models) 加了原生 `/v1/decisions` 端点——不需要专用检查点，任何带 Jinja 模板的聊天模型都能从 next-token 分数回答类型化问题（官方验证 Qwen3.8-27B / Qwen3.5-35B-A3B；由 [ekzhang/openjev-sglang](https://github.com/ekzhang/openjev-sglang) 毕业而来）。llama.cpp 长出了决策检查点转换（conversion/clef.py、conversion/pplx_decider.py 等）。加上已在阵的 vllm-jev 与 StartLux 引擎，每条主流服务路线现在都在回答问题、而不只是吐 token。对问题设计的含义：线格式赢了——而逐调用的策略路由（质量 × 延迟 × 成本 × 位置）已是基础设施，这正是[路由与分诊](categories/routing-and-triage.zh-CN.md)分类在生产环境集群规模上的运行。

- **2026-10-22 · 开源权重在中文基准上追平 hosted 模型。** [jev-rag-zh-benchmark](https://github.com/vicfei/jev-rag-zh-benchmark) 迎来首批开源权重成绩：[StartLux-Decision 27B AutoThink](https://github.com/StartLuxLabs/Startlux-Decision)（经 [bamboonode](https://bamboonode.dev/) 免费托管，同一 `/v1/systemone` 请求、同一冻结问题措辞）在 T2Reranking 难负例上 score-zh nDCG@5 **0.557** / noul-zh **0.540**——对 hosted Jev-1.13 配对 **+0.011 [−0.039, +0.060]**（统计打平、点估计略高），对 BM25 **+0.144 [+0.064, +0.227]**（显著）；其 noul 分离度 AUC 0.727 为本样本最高。中文重排的选型从此不再只是"hosted Jev 或没有"——带免费托管的开源权重已统计打平。阈值仍需按引擎单独拟合。

- **2026-10-22 · 服务层收敛到 System One 线格式。** [vllm-jev](https://github.com/mode-io/vllm-jev)（668★）现已服务 24+ 个开源检查点（Laya、Kev、Decider、Open-Jev、JevK5……含 Clef），覆盖 Linux/Apple Silicon；其实验性 RadixFlow 调度器建立在一个正确的观察上——决策负载的打分走 **prefill**，共享前缀复用正是吞吐量所在。[StartLux](https://github.com/StartLuxLabs/Startlux-Decision)（1,183★，0.8B–27B，arXiv 2610.17309）自带 vLLM/llama.cpp/MLX 引擎、说同一种 `/v1/systemone` 格式，另有 27B 免费托管。对问题设计的含义："Jev 兼容"正在变成线格式属性而非厂商属性——本清单的模式适用于任何应答引擎，问题措辞才是可移植的部分。

- **2026-10-21 · 3 分钟从零训练的头追平 hosted Jev；蒸馏的反而不行。** [minimind-jev](https://github.com/vicfei/minimind-jev)（已公开）在冻结 bge-small-zh 上训练一个 66 万参数的决策头——笔记本 RTX 4060 训练 3 分钟、零 API 成本：nDCG@5 0.488，对 hosted Jev-1.13 的 0.546（n=100 配对 CI 含零，不可分），显著胜 BM25（+0.075）。有教益的负结果：把前沿教师的四级判断（其期望分 AUC 0.716 就在 Jev 同档）蒸馏进同一个头，反而**掉到 0.428**——纯蒸馏与混合监督三种配置一致。当你的指标已有二元 gold 标签时，直接监督胜过教师软标签。检查点：[cnfeichen/minimind-jev-v0.1](https://huggingface.co/cnfeichen/minimind-jev-v0.1)；教师判断已[作为数据集发布](https://huggingface.co/datasets/cnfeichen/t2reranking-4level-judgments)。对问题设计的含义：[RAG 相关性评分](categories/score-patterns.zh-CN.md#相关性评分rag)这对模式里"谁来给你的问题打分"，现在有了实测答案——数据集自己的标签，而不是教师评分尺。

- **2026-10-12 · 全模态竞速。** 视觉波已经拥挤——并且撞名了：[OmniJev](https://github.com/tinnel123666888/OmniJev)（全模态：图像/视频/屏幕/机器人场景，开放权重）、[shapsider/OmniJev](https://github.com/shapsider/OmniJev)（MuJoCo 具身工作台，Qwen3.5-9B + 校正头——我们具身模式的第四个独立印证）、[jev-omni.js](https://github.com/ai-ecoverse/jev-omni.js)（WebGPU 在浏览器里跑决策模型，DecisionBench 上与 fp32 对齐）加入了 [OneJev](https://github.com/OmniJev/OneJev)（163★）与 [Valen](https://github.com/Liuziyu77/Valen) 的行列。三个几乎同名的项目、尚无标准——引用时请确认名字指向的到底是哪个模型。多模态类型化决策的供给方越多，问题设计的消费方越多：[具身与多模态](categories/embodied-multimodal-patterns.zh-CN.md)分类的模式对它们全部适用。

- **2026-10-12 · 第一批中文实测数字。** [jev-rag-zh-benchmark](https://github.com/vicfei/jev-rag-zh-benchmark)：Jev Score 在 T2Reranking 难负例上 **nDCG@5 0.546 vs BM25 0.413**（n=100、单次运行、锁定 `typesafe/jev-1.13-20260917`）；纯排序场景 Score 与 Noul 几乎打平；分离度 AUC≈0.715。本清单的 RAG 相关性与 Noul 阈值从此有了中文实测参照——按验证政策计 **measured** 级来源。

- **2026-10-12 · "内在 Jev"配方。** [Releasing the Inner Jev](https://arxiv.org/abs/2610.17205)（Geuter、Cheng、Alvarez-Melis）主张这种能力并不绑定专用架构：开源指令模型只需读末位 token 上选项字母的 logit，零训练就能回答类型化选择题——Gemma 4 31B 在其 OpenDecisions 集上 79.6，Jev 为 80.1。再加一份轻量配方（LoRA + 从 LM head 切片初始化的 decision head），同一模型在 OpenDecisions 拿到 84.4、JevBench v1.7 上 81.5，两项都反超 Jev 约 4 个点；模型、serving 代码与 2,352 题数据集全部开源。对问题设计的含义：若任何指令模型都能坐在同一份契约之下，耐久的资产就是问题本身——本库模式适用于任何打分引擎。

- **2026-10-10 · 小型开源决策模型出现。** [THX-01](https://huggingface.co/doofz/THX-01)（HAL-X AI，[发布说明](https://huggingface.co/blog/doofz/thx-01-we-open-sourced-a-322m-decision-model-that)）：322M mmBERT-base 编码器 + ~15M 决策头，单次前向（~10 ms）覆盖六种能力（Choice、Noul、Score、Number、Excerpt、Citation），8 阶段 RLCD 后训练、210 万条决策、18 语种，Apache 2.0，另有托管 API 与 `pip install thx01`。其内部多语工单基准自称对 Jev 1.13 约 98.4% 准确率——同时承认精确数字查找输给 Jev（93.4% vs 96.6%）；厂商自测、serving 条件不同，但这份诚实的胜负切分本身就有参考价值。对问题设计的含义：问题设计不再绑定托管 API——模式集从此可以在边缘侧落地。

- **2026-10-08 · 编码 Agent 工具链收敛。** harness 生态已经沉淀出一份合同：模型提议，Jev 回答窄化的类型问题，**代码组合裁定，host 授权执行**——没有任何实现允许 Jev 打补丁或授予权限（[TypeSafeAI/jev-harness](https://github.com/TypeSafeAI/jev-harness)，注意：独立于 TypeSafe AI 的社区组织；[PerryLink/jevcore](https://github.com/PerryLink/jevcore)）。反复出现的实践：离线 mock 优先开发、门控默认关闭、出口披露、每个 Noul 都写判定边界。模型调用正收敛到锁版本：[jev-permission-gate](https://github.com/madisonrickert/jev-permission-gate) 锁定 `jev-1.13.0`（阈值在该版本上调校，并做了双盲标注评估），还向老用户发出从 `jev-latest` 迁移的提示——正是[反模式 #7](categories/anti-patterns.zh-CN.md#7-信任-jev-latest-当阈值敏感时)的田野验证。价格参照：[jev-decision-gate](https://github.com/f-tiger/jev-decision-gate) 实测输入价格约为前沿聊天模型的 1/238。
- **2026-10-08 · RAG 之波。** 重排是 Jev 落地最集中的方向：[hotchpotch/jev-reranker](https://github.com/hotchpotch/jev-reranker)（相关性过滤 + 重排库）、[WiktorB2004/llama-index-jev](https://github.com/WiktorB2004/llama-index-jev)（LlamaIndex 适配器）、[spring-ai-community/spring-ai-typesafe](https://github.com/spring-ai-community/spring-ai-typesafe)（Spring AI 官方社区集成，提供 `JevDocumentFilter` / `JevDocumentReranker`）、[erendikmenn/jev-rag-benchmark](https://github.com/erendikmenn/jev-rag-benchmark) 与 [PPRAMANIK62/yc-jev-bench](https://github.com/PPRAMANIK62/yc-jev-bench)（可复现基准）、[aifabrice/jev-rag](https://github.com/aifabrice/jev-rag)（本地优先知识检索，零向量库依赖）。社区对 Jev 在这里的角色已收敛：**昂贵 cross-encoder 之前的廉价预过滤层**——正是本库[相关性评分](categories/score-patterns.zh-CN.md#相关性评分rag)与 [RAG 过滤](categories/routing-and-triage.zh-CN.md#rag-段落过滤)这对模式的位置。
- **2026-10-08 · 问题设计技能化。** 可安装的 agent 技能开始从不同角度覆盖本清单的领域：[VBS2004/jev-questions-skill](https://github.com/VBS2004/jev-questions-skill)（9 条实测规则 + 5 个标准库检查脚本）、[abhisheksharma001/jev-skill](https://github.com/abhisheksharma001/jev-skill)（适配检查、代码库发现、问题优化，基准数据诚实）、[wuyoscar/jev-skill](https://github.com/wuyoscar/jev-skill)（5 个技能 + 108 个场景模板）。它们与本清单互补——想把它们串成一条工作流，可以用 [jev-pipeline-skill](https://github.com/vicfei/jev-pipeline-skill)：find → fit → draft → lint → spread → threshold → cascade。
- **2026-10-02 · 视觉来了。** [PixelJev](https://arxiv.org/abs/2609.29283)（论文：原生图像的类型化决策——图像 + 指令 + 候选集 → 结构化输出）、[OneJev](https://github.com/OmniJev/OneJev)（对屏幕、照片、视频和文本的类型化问题，单次前向传播给出校准答案）、[Valen](https://github.com/Liuziyu77/Valen)（自己训练 Jev 式多模态模型）把这一范式扩展到了像素。对问题设计的影响：Choice/Score/Noul 的思路对视觉状态原样适用，但阈值必须按模态重新校准——不要照搬文本上调好的阈值。
- **2026-10-01 · 头部云厂商入场。** Cloudflare 发布 [Clef 与 Clef-flash](https://blog.cloudflare.com/clef-decision-models)：冻结 Qwen 底座（3.8-27B / 3.5-9B）+ 路由头 + rank-256 LoRA，prefill-only 两阶段注意力并行给 schema 选项打分；Apache 2.0 权重（[clef](https://huggingface.co/Cloudflare/clef)、[clef-flash](https://huggingface.co/Cloudflare/clef-flash)），且 Jev-API 兼容、可直接替换。训练用 label-smoothed 交叉熵 + Brier loss，RLCD 作为第二优化目标——相邻序数选项给部分分、参考惩罚抗分布漂移。目前登顶 Jev Decision Index，Clef-flash 中位延迟 ~38.8 ms（Jev 约 ~524 ms）。对问题设计的含义：Jev 兼容不再等于只能用 Jev——类型化的问题可以原样跨引擎迁移。
- **2026-09-29 · 第一份独立学术评测。** [Evaluating and Benchmarking the System One Model Jev](https://arxiv.org/abs/2609.37647)（Deußer、Sparrenberg、Sifa）对 Jev v1.13.0 做 37 个公开数据集的零样本评测——346,009 次请求、总花费不到 $10：对 Qwen3.8-27B 27/37 胜、对 Gemma-4-E4B 37/37 全胜，Choice 概率校准足以支撑选择性预测。对本清单最有教益的负面发现：二分类概率相对固定 0.5 阈值表现不佳——调阈值后 UNFAIR-ToS micro-F1 从 0.50 升到 0.75，这正是[校准与评测](categories/calibration-and-eval.zh-CN.md)存在的理由。选项轮换与去题检查排除了浅层捷径。
- **2026-09-24 · Jev 作为零样本对齐检测器。** [Just Ask Jev](https://arxiv.org/abs/2609.29429)（Guo 等）用类型化问题替代生成式裁判：单个通用问题在 RLCDAlignBench（10 类失败类型、44 个基准、5 个目标模型）上零样本 median AUROC 0.886，成本仅为 LLM-judge 裁判的 1/63，与参照裁判对人工标注的一致度持平。其设计教训本身就是一条模式：问题措辞影响甚微，而承载参照物的上下文字段——用户的信念、被注入的指令——影响巨大；失败是关系性的，要把"问什么"与"给什么看"分开。代码与数据：[sumleo/RLCDAlignBench](https://github.com/sumleo/RLCDAlignBench)。

## 相关

- [awesome-ai-quant](https://github.com/vicfei/awesome-ai-quant)——AI 工程师进量化金融的桥梁；覆盖交易 Agent、因子挖掘，以及本清单金融模式条目所记录的决策模型×金融交叉。

## 官方资源

- [文档](https://docs.typesafe.ai/) — [原语](https://docs.typesafe.ai/primitives) · [模式](https://docs.typesafe.ai/patterns) · [置信度](https://docs.typesafe.ai/confidence) · [状态](https://docs.typesafe.ai/concepts/state) · [用例地图](https://docs.typesafe.ai/concepts/use-case-map) · [快速开始](https://docs.typesafe.ai/introduction/quickstart)
- SDK — [Python](https://github.com/typesafe-ai/typesafe-sdk-python) · [JavaScript](https://github.com/typesafe-ai/typesafe-sdk-js) · [Skills 仓库](https://github.com/typesafe-ai/skills)
- [TypeSafeAI/jev-harness](https://github.com/TypeSafeAI/jev-harness) — TypeSafeAI 社区组织（独立于 TypeSafe AI）的参考编码 harness："模型提议，Jev 提供证据，代码做决定"
- [评测](https://evals.typesafe.ai/) · [控制台与 Playground](https://console.typesafe.ai/) · [发布文章](https://typesafe.ai/blog/introducing-system-one-models-and-jev)
- 也可通过 [Vercel AI Gateway](https://vercel.com/ai-gateway/models/jev) 与 [Cloudflare Workers AI](https://developers.cloudflare.com/ai/models/typesafe/jev/) 使用

## 相关清单

英文版 README 底部维护着社区清单对照表（星数由 CI 每日刷新）：[查看](README.md#related-lists)。

## 贡献

有有效的模式或踩过的坑？欢迎 PR / issue——一个 PR 一条模式、必须附来源、必须含模板。见 [CONTRIBUTING.md](CONTRIBUTING.md)。纠错优先于新增——一行错误的信息比一行缺失的信息代价更大。

## 许可

[CC0 1.0](LICENSE)——贡献至公共领域，随意使用。

**免责声明：** 本仓库为独立社区资源，与 TypeSafe AI 无隶属关系。事实性数据（价格、限制、行为）引用自公开来源，可能变动，请以[官方文档](https://docs.typesafe.ai/)为准。
