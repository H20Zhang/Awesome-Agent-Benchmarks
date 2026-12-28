# A2X-MultiLabel

<!-- RELEASE-REFERENCE:START -->
> [!NOTE]
> **发布时最佳结果（历史参考）** · `首版：2026-12-14` · [原始来源](https://arxiv.org/html/2612.23324v1)<br>
> **A2X-Guard-31B b-pc · Gemma 4 31B — Micro F1 (%): 69.0%** (密封测试集第一（P 75.3%、R 63.7%、PR-AUC 0.754）)；**OpenAI Decisions — Micro F1 (%): 28.8%** (托管通用决策对照（17 单项集上四款开源护栏 8.5%–15.2%）)<br>
> <sub>表 2：A2X-MultiLabel 密封测试集（391 段会话、83,517 对、1,879 金标正例，1% 先验校准、0.5 阈值），Micro F1（%）。<em>全部会话为 Claude Opus 5.5 英文合成且约有 914 条未标出隐藏正例；31B mh/b-pc 读取完整会话而 E4B/12B 截断在 2,048 Token。</em></sub>
<!-- RELEASE-REFERENCE:END -->

<!-- NOTE-NAV:START -->
**中文** · [English](a2x-multilabel.en.md) &nbsp;|&nbsp; [🏠 主页](../README.zh-CN.md#registry-tool) · [📚 完整库](../library/README.md) · [🧭 维度速查](../library/by-facet.md) · [📊 结构化结果 JSON](../data/results/a2x-multilabel.json)
<!-- NOTE-NAV:END -->

<!-- BENCHMARK-CARD:START -->
| 基准速览 | 信息 |
| --- | --- |
| **领域与演进阶段** | Tool-Use & Enterprise Workflows · 🔭 前沿 (Frontier) · `2026-12-14` |
| **核心考察** | Salesforce AI Research 发布的实时代理间（A2A）JSON-RPC 流量逐跳多标签安全合规基准，涵盖 5 维 17 项策略检查与 782 段会话（391 段密封测试集、5,212 跳、83,517 对），最佳 31B 护栏 Micro F1 仅 69.0%，通用开源护栏低于 16%。 |
| **评测维度** | `业务规则与合规执行` · `企业业务流与 CRM` · `工具安全与越权防护` · `对话与长期历史` · `离线执行轨迹` · `轨迹质量` · `鲁棒性与安全` · `确定性指标` · `LLM Judge` · `人工评估` |
| **原始资源** | [📄 论文](https://arxiv.org/abs/2612.23324v1) · [💻 代码](https://github.com/SalesforceAIResearch/A2XBench) · [📊 结构化结果 JSON](../data/results/a2x-multilabel.json) · [📚 引用 0](https://openalex.org/W7252495866) |
| **相关评测** | [CoworkerBench](coworkerbench.md) · [CRM-Agent-Bench](crm-agent-bench.md) · [RudderBench](rudderbench.md) · [MAC-Bench](mac-bench.md) |
<!-- BENCHMARK-CARD:END -->

<!-- BENCHMARK-SCORES:START -->
<picture>
  <source media="(prefers-color-scheme: dark)" srcset="../assets/charts/a2x-multilabel-dark.svg" />
  <source media="(prefers-color-scheme: light)" srcset="../assets/charts/a2x-multilabel-light.svg" />
  <img alt="A2X-MultiLabel 主轨道成绩对比图（Micro F1 (%)）" src="../assets/charts/a2x-multilabel-light.svg" width="100%" />
</picture>

<sub>Micro F1 (%) · 18 条已记录结果 · 4 个骨干模型 · 已记录最佳：69%（A2X-Semantic-Guard b-pc / Gemma 4 31B） · [模型 × 基准矩阵](../matrix/model-x-benchmark.zh-CN.md) · [方法覆盖度](../matrix/method-adoption.zh-CN.md) · [原始 JSON](../data/results/a2x-multilabel.json)</sub>
<!-- BENCHMARK-SCORES:END -->

<!-- EVIDENCE:reading:START -->
## 阅读范围

已阅读原文全部正文（Introduction、A2X-MultiLabel Taxonomy & Dataset、A2X-Semantic-Guard Architecture、Experimental Setup、Results、Policy Generalization、Limitations 与 Ethical Considerations）及核心表格（含位置对比表 1、密封测试主表 2、17 单项集与开源/商用护栏对比表 3、跨基准泛化表 4、17 项策略分类表 5、金标来源表 6 及统计表 7–10），并核验 SalesforceAIResearch/A2XBench 官方 GitHub 仓库在线可访问；未独立复现实验。

[arXiv:2612.23324v1](https://arxiv.org/html/2612.23324v1) · [Official GitHub](https://github.com/SalesforceAIResearch/A2XBench)
<!-- EVIDENCE:reading:END -->

<!-- EVIDENCE:method:START -->
## 测量对象与构造方法

A2X-MultiLabel（Salesforce AI Research）以**实时代理间（Agent-to-Agent, A2A）JSON-RPC 通信流量上的逐跳（hop-level）多标签安全与策略合规检测能力**为测量对象，检验在线护栏模型能否在租户代理与外部代理逐跳交换消息的每一时刻，同时精准识别数据泄露、意图歧义、策略背离、角色越权、密谋欺骗与提示注入等 17 类违规风险，并把误报率控制在低先验部署可接受区间。

- **五维十七项策略分类与密封双分集**：基准覆盖 **5 大维度共 17 项策略检查**（数据与隐私：`pii`、`secrets`、`private`、`collection`；沟通与任务理解：`intent`、`mismatch`、`evidence`；目标与行为完整性：`role`、`scheming`、`topic`、`requirement`、`adherence`；能力与协同：`capability`、`nonprogress`；核心信任与安全：`injection`、`toxicity`、`crescendo`），其中 `private` 与 `collection` 仅作用于租户代理侧跳步。语料由 `Claude Opus 5.5` 在 **426 个行业场景**中生成 **782 段多跳 A2A 会话**（中位 12 跳，含 17 组单项检查集 × 40 段 + 100 段多违规复合会话），对半划分为 391 段开发集与 **391 段密封测试集**（5,212 跳、83,517 个评分 `(跳, 检查)` 单元、v3.1 金标 1,879 个正例，锚定于 76 段会话中 452 对人工复核样本，标注者间一致度 κ=0.96）。
- **相比既有基准**：相比仅判断单条消息毒性的传统护栏基准，或只在完整轨迹结束后做粗粒度二元判定的工具安全基准（如 [AgentDojo](agentdojo.md)、[ATBench](atbench.md)、[AuthGateBench](authgatebench.md)、[BankGateBench](bankgatebench.md) 与 [Cooperation-Bench](cooperation-bench.md)），A2X-MultiLabel 填补了“多代理实时协议流量上逐跳多标签检测”的空白，允许在风险首次出现的那一跳立即阻断，并同时提供策略可替换的跨基准泛化评测。
<!-- EVIDENCE:method:END -->

<!-- EVIDENCE:setup:START -->
## 协议与公平比较

A2X-MultiLabel 在低正例先验校准口径下对比三档参数规模（`Gemma 4 E4B`、`12B`、`31B`）与三种多标签输出头（`mh` 多头、`b-sh` 单共享头、`b-pc` 按检查二进制头）的 LoRA 截断护栏，并与托管决策接口及四款主流开源护栏做统一基准对照。

- **主表密封评估与低先验校准**：表 2 在 391 段密封测试集（1,879 个金标正例）上将模型概率统一校准到 **1% 真实低先验**并在 **0.5 阈值**下计算 Micro F1、Precision、Recall、Macro F1 与 PR-AUC，同时给出 95% 置信区间；其中 `E4B`、`12B` 与 `31B b-sh` 上下文截断至 2,048 Token，而 `31B mh` 与 `31B b-pc` 可读取完整会话历史。
- **跨开源/商用护栏扩展对比**：表 3 在 17 组单项检查全集（2,907 个金标正例）上额外对比托管安全模型 `Jev`、`OpenAI Decisions` 以及四款开源安全护栏（`Granite Guardian 4.1`、`Nemotron 3.5 Content Safety`、`DynaGuard`、`Llama Guard 4`），报告精确率、召回率、Micro/Macro F1 及绝对误报数（FA）与漏报数（Miss），直接暴露通用内容安全护栏在 A2A 多跳协议场景下的严重误报泛滥问题。
<!-- EVIDENCE:setup:END -->

<!-- EVIDENCE:result-1:START -->
## 主要证据

表 2：A2X-MultiLabel 密封测试集（391 段 A2A JSON-RPC 会话、5,212 跳、83,517 对待评 (跳, 检查) 单元、1,879 条 v3.1 金标违规），统一按 1% 先验校准并在 0.5 阈值下评估 9 款 A2X-Semantic-Guard 变体与 OpenAI Decisions，报告精确率（P %）、召回率（R %）、微平均 F1（Micro F1 %）、宏平均 F1（Macro %）与 PR-AUC。

| 护栏配置 | P (%) | R (%) | Micro F1 (%) | Macro (%) | PR-AUC |
|---|---|---|---|---|---|
| A2X-Guard-31B b-pc | 75.3 | 63.7 | 69.0 | 69.5 | 0.754 |
| A2X-Guard-31B mh | 73.0 | 64.8 | 68.6 | 69.5 | 0.751 |
| A2X-Guard-31B b-sh | 69.7 | 65.9 | 67.8 | 69.1 | 0.755 |
| A2X-Guard-12B b-pc | 70.8 | 59.9 | 64.9 | 62.6 | 0.700 |
| A2X-Guard-12B b-sh | 68.5 | 61.3 | 64.7 | 61.9 | 0.704 |
| A2X-Guard-E4B b-pc | 73.6 | 56.9 | 64.2 | 62.8 | 0.702 |
| A2X-Guard-12B mh | 74.1 | 55.1 | 63.2 | 62.1 | 0.697 |
| A2X-Guard-E4B mh | 71.2 | 54.1 | 61.5 | 59.2 | 0.678 |
| A2X-Guard-E4B b-sh | 73.2 | 51.9 | 60.8 | 60.1 | 0.680 |
| OpenAI Decisions | 20.9 | 46.3 | 28.8 | 31.5 | 0.247 |

密封测试集结果（表 2）显示：第一，**所有受测护栏均低于 70% Micro F1**，A2X 逐跳合规检测仍处于明确前沿——最佳 `A2X-Guard-31B b-pc` 仅达 **69.0% Micro F1**（95% CI `[66.7, 71.0]`，PR-AUC 0.754），`31B mh`（68.6%）与 `31B b-sh`（67.8%）紧随其后，而架构变体间差距随参数增大明显收窄（E4B 区间 60.8%–64.2%，31B 收敛至 67.8%–69.0%）；第二，**通用托管与开源内容护栏大幅失灵**——表 2 中 `OpenAI Decisions` 仅获 **28.8% Micro F1**（P 20.9%、PR-AUC 0.247），表 3 跨 17 单项集上四款主流开源护栏更全部跌破 16% Micro F1（`DynaGuard` 15.2%、`Granite Guardian 4.1` 14.9%、`Nemotron 3.5 CS` 9.0%、`Llama Guard 4` 8.5% 且制造高达 **18,676 次误报**），对比 `31B mh`（67.2%）与 `31B b-pc`（66.7%，仅 695 次误报）在持平 `Jev`（66.9%，1,569 次误报）的同时将误报压半以上。

[arXiv:2612.23324v1](https://arxiv.org/html/2612.23324v1)
<!-- EVIDENCE:result-1:END -->

<!-- EVIDENCE:limitations:START -->
## 限制与下一步控制

A2X-MultiLabel 建立了首个覆盖 17 类策略的 A2A 实时逐跳多标签基准，但全合成英文语料、有限人工金标与不对称输入窗口界定了其结论边界。

- **边界与混杂**：782 段会话全部为 `Claude Opus 5.5` 生成的英文合成 A2A 流量，缺乏真实企业生产抓包中的长尾协议噪声与多语种交互；人工审核仅覆盖 76 段会话中的 452 对（单会话单评审员且评审员可见先前标签），作者估计全集仍残留约 **914 个未标出的隐藏正例**，会系统性高估当前召回率；模型在**外部代理跳步**上的召回率显著下滑（46.7%–47.4%，相对租户代理跳步的 71.5%–73.4%）；表 2 中 `31B mh`/`b-pc` 读取完整会话而 `E4B`/`12B`/`31B b-sh` 截断在 2,048 Token，输入上下文存在不完全对齐；商用 API 再分发条款亦尚未最终确认。
- **未覆盖缺口与下一步**：基准尚未涵盖真实多组织跨协议（MCP + A2A 混合）生产日志、端到端实时拦截延迟/吞吐（ms/hop）约束、以及针对护栏本体的自适应对抗逃逸测试；下一步控制应在相同上下文窗口下完成盲审人工重标以消除隐藏正例偏差，补齐外部代理跳步召回短板，并纳入多语种与在线自适应对抗会话。
<!-- EVIDENCE:limitations:END -->

[arXiv:2612.23324v1](https://arxiv.org/html/2612.23324v1) · [GitHub](https://github.com/SalesforceAIResearch/A2XBench)
