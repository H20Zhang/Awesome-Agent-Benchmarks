# Rashomon Recall (LSREP)

<!-- RELEASE-REFERENCE:START -->
> [!NOTE]
> **发布时最佳结果（历史参考）** · `首版：2026-12-21` · [原始来源](https://arxiv.org/html/2612.34986v1)<br>
> **ICE (own budget) · Qwen4-35B-A3B — Exact Accuracy (%): 60.1%** (六位真实用户最高（31.5K 词元；2K 预算 49.5%，对比向量检索 2K 31.8% 领先 +17.4 pp）)；**Plain vector search (own budget) · Qwen4-35B-A3B — Exact Accuracy (%): 47.4%** (带日期单消息向量检索（高于 A-Mem 42.4%、Mem0 30.7%、Graphiti 16.1%）)<br>
> <sub>表 2：LSREP 六位真实 WildChat 用户历史 1,390 次检查点提问（Qwen4-35B-A3B 回答、GLM-5.3 Flash 裁判、Gemma 4 E4B 本地写入器），精确准确率（%）。<em>作者同时构建 ICE 与 LSREP，六位公开历史系手工按规则筛选，且 A-Mem/Mem0/Graphiti 受限于 Gemma 4 E4B 本地写入器与较小默认嵌入器。</em></sub>
<!-- RELEASE-REFERENCE:END -->

<!-- NOTE-NAV:START -->
**中文** · [English](rashomon-recall.en.md) &nbsp;|&nbsp; [🏠 主页](../README.zh-CN.md#registry-memory) · [📚 完整库](../library/README.md) · [🧭 维度速查](../library/by-facet.md) · [📊 结构化结果 JSON](../data/results/rashomon-recall.json)
<!-- NOTE-NAV:END -->

<!-- BENCHMARK-CARD:START -->
| 基准速览 | 信息 |
| --- | --- |
| **领域与演进阶段** | Agent Memory · 🔭 前沿 (Frontier) · `2026-12-21` |
| **核心考察** | 全规模纵向状态回放对话记忆基准（含 6 位可公开重建的超 256K 词元真实 WildChat 用户历史与 1,390 次检查点提问），揭示同一记忆系统跨基准胜负翻转（罗生门召回）源于助手长回复占比，真实长对话精确准确率上限仅 60.1%。 |
| **评测维度** | `长期召回` · `状态更新` · `结构化记忆` · `生命周期完整性` · `对话与长期历史` · `离线执行轨迹` · `回答质量` · `检索质量` · `效率与成本` · `确定性指标` · `LLM Judge` |
| **原始资源** | [📄 论文](https://arxiv.org/abs/2612.34986v1) · [💻 代码](https://github.com/Deepnar/ice-research) · [📊 结构化结果 JSON](../data/results/rashomon-recall.json) · [📚 引用 0](https://openalex.org/W7253985565) |
| **相关评测** | [HEAMS](heams.md) · [Beyond Recall](beyond-recall.md) · [DRM-Bench](drm-bench.md) · [Revision-Ready Memory](revision-ready-memory.md) |
<!-- BENCHMARK-CARD:END -->

<!-- BENCHMARK-SCORES:START -->
<picture>
  <source media="(prefers-color-scheme: dark)" srcset="../assets/charts/rashomon-recall-dark.svg" />
  <source media="(prefers-color-scheme: light)" srcset="../assets/charts/rashomon-recall-light.svg" />
  <img alt="Rashomon Recall (LSREP) 主轨道成绩对比图（Exact Accuracy (%)）" src="../assets/charts/rashomon-recall-light.svg" width="100%" />
</picture>

<sub>Exact Accuracy (%) · 14 条已记录结果 · 2 个骨干模型 · 已记录最佳：60.1%（ICE (own budget) / Qwen4-35B-A3B） · [模型 × 基准矩阵](../matrix/model-x-benchmark.zh-CN.md) · [方法覆盖度](../matrix/method-adoption.zh-CN.md) · [原始 JSON](../data/results/rashomon-recall.json)</sub>
<!-- BENCHMARK-SCORES:END -->

<!-- EVIDENCE:reading:START -->
## 阅读范围

已阅读原文全部正文（Introduction、Related work、The memories under test、LSREP、Who wins depends on the test、Why the verdict moves、Which parts earn their place、Can the numbers be trusted?、What to build first、Limitations、Conclusion）及附录 A–M（含七基准跨测翻转表 1、六位真实用户五套记忆系统主表 2、说话人归因拆分表 3、ICE 架构与禁用组件表 B.2–B.5 及题型拆解表 D.6），并核验官方 GitHub 仓库在线可访问（HTTP 200）；未独立复现实验。

[arXiv:2612.34986v1](https://arxiv.org/html/2612.34986v1) · [Official GitHub](https://github.com/Deepnar/ice-research)
<!-- EVIDENCE:reading:END -->

<!-- EVIDENCE:method:START -->
## 测量对象与构造方法

Rashomon Recall（全规模 **LSREP**——Longitudinal State-Replay Evaluation Protocol）以**纵向演进真实长对话中的动态记忆状态回放与评测基准诊断（benchmark verdict sensitivity）**为测量对象，通过逐轮重放真实用户超长对话、在历史推进的四个检查点冻结存储并对照当时有效的动态答案键评分，系统检验“决定记忆系统胜负的究竟是架构本身还是基准特性”。

- **纵向状态回放与 19 条多源对话历史**：不同于传统基准在整段固定对话末尾对照静态答案键打分，LSREP 将对话逐轮写入记忆并允许其后台整理与衰减，随后在约 25%、50%、75%、100% 四个进度检查点冻结存储、反复提出同一问题，且严格依据该检查点有效的最新事实（旧事实答作现态即判错）与引用的原始轮次打分。全规模套件包含 **19 条长对话历史**：8 条计划生成的合成历史（`S1–S7`、`S9`，2,397 次提问）、5 条作者私有历史（752 次提问）以及 **6 位公开 WildChat 真实用户超长历史**（共 4,319 轮、每人均超 256K 词元、1,390 次提问，覆盖事实召回、流程建议、时间、多事实综合、口语化、跨期线索、计数列表、偏好、变更事实与从未提及十类问题）。真值键由两个独立于回答与裁判家族的 LLM 交集提取，且每道题记录证据来源轮次与说话人（用户消息 vs. 助手回复），从而在不依赖任何回答模型或裁判的情况下即可直接计算 `Evidence Found` 检索到达率。
- **相比既有基准**：相比主要基于合成对话或以用户话语为主的 [LoCoMo](locomo.md)（无助手回复题）、[LongMemEval](longmemeval.md)（仅 10.7% 题依赖助手回复）及 [LongMemEval-v2](longmemeval-v2.md)，LSREP 首次公开可重建的超 256K 词元真实用户纵向演进历史（其中 **58.7%** 有证据问题指向助手历史长回复，中位长度 426 词对比用户消息 34 词），并揭示了基准间胜负符号翻转（“罗生门召回”）的核心机制。
<!-- EVIDENCE:method:END -->

<!-- EVIDENCE:setup:START -->
## 协议与公平比较

LSREP 坚持“同一回答模型、同一提示词、同一盲评裁判、两套独立配置绝不混排”的对比原则，并辅以组件开关消融与无模型证据到达审计。

- **双独立回答-裁判配置与五套记忆系统**：全集 19 条历史采用 **Muse 配置**（`Muse Spark 1.2` 回答、`Muse Spark 1.3` 温度零裁判），公开六位真实用户集额外完整复跑 **Qwen 配置**（`Qwen4-35B-A3B` 回答、预先经人类裁决校验选出的 `GLM-5.3 Flash` 裁判），并在同等条件旁侧运行 LoCoMo、LongMemEval-S（100 题）与 BEAM（100K/500K）。受测系统涵盖模块可逐一开关的本地 PostgreSQL 混合检索记忆 **ICE**（0.6B `Qwen3-Embedding` + `Qwen3-Reranker`）、带日期的单消息向量检索基线 **Plain vector search**、256K **Long context**、开源框架 **A-Mem**、**Mem0**、**Graphiti**（均在文档默认本地配置下运行并统一固定 `Gemma 4 E4B` 作为本地写入器）以及仅含近期轮次的 **No memory** 下限（11.2%）。
- **无模型反证与组件归因**：除端到端准确率与“完全正确或部分正确”率外，基准还统计无需回答器与裁判的 2K 证据到达率、跨家庭裁判校验（`Claude Haiku 5.5`）及两位人类评审员的盲评一致率（107 题一致 99 题），并对 ICE 各个组件逐一关闭消融以防止“归功于未实际触发的机制”。
<!-- EVIDENCE:setup:END -->

<!-- EVIDENCE:result-1:START -->
## 主要证据

表 2：LSREP 六位真实 WildChat 用户公开长对话历史（共 4,319 轮、每人均超 256K 词元、4 个检查点共 1,390 次提问），Qwen 评测配置（Qwen4-35B-A3B 回答、GLM-5.3 Flash 经人工验证后裁判）；ICE 与 Plain vector search 同时报告自有预算与固定 2K 预算，所有记忆系统共用 Gemma 4 E4B 后台写入器。

| 记忆系统 | Prompt Tokens | Exact Correct (%) | Correct or Partial (%) |
|---|---|---|---|
| ICE (own budget) | 31548 | 60.1 | 79.7 |
| ICE (2K budget) | 4537 | 49.5 | 69.6 |
| Plain vector search (own budget) | 32504 | 47.4 | 65.8 |
| A-Mem | 17735 | 42.4 | 60.7 |
| Plain vector search (2K budget) | 4870 | 31.8 | 45.6 |
| Mem0 | 3460 | 30.7 | 54.5 |
| Graphiti | 3263 | 16.1 | 29.7 |
| No memory (recent turns) | 2840 | 11.2 | 14.0 |

表 1–3 揭示了三项深刻且仍处前沿未饱和区间的实证发现：第一，**真实长对话记忆仍有巨大提升空间**——在六位真实用户 1,390 次检查点提问（表 2）上，最优系统 `ICE` 自有预算（31.5K 词元）仅达 **60.1%** 精确准确率（2K 预算 **49.5%**），带日期朴素向量检索为 **47.4%**（2K 仅 **31.8%**），而主流显式记忆框架 `A-Mem`（**42.4%**）、`Mem0`（**30.7%**）与 `Graphiti`（**16.1%**，仅略高于无记忆下限 11.2%）表现普遍低迷（在 Muse 配置上 256K `Long context` 亦仅 44.9%，显著低于搜索型记忆）。第二，**同一记忆系统在不同基准上胜负完全翻转**（表 1）：在 2K 预算下，朴素向量检索在 LongMemEval-S 上反超 ICE **+11.1 个百分点**（无模型证据到达率领先 +25.1 pp），但在六位真实用户历史上 ICE 反超朴素向量检索 **+17.4 个百分点**（证据到达率领先 +26.9 pp）；`Mem0` 与 `A-Mem` 的名次同样在 LoCoMo 与 LSREP 间互换。第三，**决定胜负翻转的核心变量是“问谁说的话”以及单一重排器**（表 3、§7）：在指向用户话语的问题上 ICE 与向量检索几乎打平（69.5% vs. 68.0%），但在指向助手长回复的问题上向量检索跌至 45.5% 而 ICE 领先 **+18.5 pp**（因单消息检索 87.3% 返回了短提问而非长回复）；组件消融进一步证明，在 2K 预算下仅一个 0.6B 交叉编码重排器就贡献了 +12.5 至 +20.6 pp 增益，而 ICE 其余复杂写入机制并未带来显著额外收益。

[arXiv:2612.34986v1](https://arxiv.org/html/2612.34986v1)
<!-- EVIDENCE:result-1:END -->

<!-- EVIDENCE:limitations:START -->
## 限制与下一步控制

Rashomon Recall 通过开源纵向状态回放协议和 6 位超 256K 真实用户历史有力挑战了单一基准排名，但作者自建双重角色、非随机历史抽样与受限的第三方写入配置构成明确边界。

- **边界与混杂**：作者同时构建了被测系统 ICE 与评测协议 LSREP 并承担了三分之二人工校验（另一名独立评审员在 107 题中与作者一致 99 题，且无模型证据到达翻转独立验证了核心发现）。6 位公开 WildChat 真实历史是在打开预注册结果后手工按规则筛选的（非随机抽样用户，且 11 条真实历史仅来自 7 个人，个体间方差大），且无法排除托管闭源模型在预训练中见过 WildChat 文本的可能（无记忆下限 11.2%）。此外，`Mem0`、`A-Mem` 与 `Graphiti` 为保证本地同规模写入而被限定使用 `Gemma 4 E4B` 与各自较小的默认嵌入器及 Top-10 截断，因此其得分不代表各自原论文使用强闭源模型时的上限；`Claude Haiku 5.5` 同时参与合成题构造与跨家族抽样裁判；回答提示词为 ICE 自拟并显式解释日期标签。
- **未覆盖缺口与下一步**：真实用户究竟以何种比例追问助手历史回复仍缺乏大规模野外观测；基准目前为纯文本英文对话、不覆盖多模态证据、工具调用状态或隐私删除权限；下一步控制应在同等强嵌入器与强写入模型下重测 Mem0/A-Mem/Graphiti，并扩充随机抽样的多语种真实用户纵向历史，以分离写入压缩损失与检索/重排收益。
<!-- EVIDENCE:limitations:END -->

[arXiv:2612.34986v1](https://arxiv.org/html/2612.34986v1) · [GitHub](https://github.com/Deepnar/ice-research)
