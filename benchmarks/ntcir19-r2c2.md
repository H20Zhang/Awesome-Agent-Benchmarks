# NTCIR-19 R2C2

<!-- RELEASE-REFERENCE:START -->
> [!NOTE]
> **发布时最佳结果（历史参考）** · `首版：2026-12-23` · [原始来源](https://arxiv.org/html/2612.38304v1)<br>
> **hit-u-PO-2 (Hitotsubashi Univ.) — PR nDCG@20 (Direct Qrels): 0.4375** (22 条官方 PR 运行最高（Q@20 0.3798，显著优于底部 16 条与默认 BM25 0.2545）)；**BITEM-PG-2 (SIB) — PR nDCG@20 (Direct Qrels): 0.4217** (自切分 PG 运行最高（Q@20 0.3582），并成为 AC 冠亚军 retrank-AC-{1..3} 的底层检索池)<br>
> <sub>表9：NTCIR-19 R2C2 段落检索子任务（PR，64 题、551,663 篇 WikiWookiee 文档、27,477 条官方直接标注 qrels），nDCG@20（0–1）。<em>试点仅含 64 道英文影视题；AC 参赛运行自由融合 1–20 条共享 PR 运行，且虚假依据核查与直接 qrels 依赖 LLM 标注。</em></sub>
<!-- RELEASE-REFERENCE:END -->

<!-- NOTE-NAV:START -->
**中文** · [English](ntcir19-r2c2.en.md) &nbsp;|&nbsp; [🏠 主页](../README.zh-CN.md#registry-rag) · [📚 完整库](../library/README.md) · [🧭 维度速查](../library/by-facet.md) · [📊 结构化结果 JSON](../data/results/ntcir19-r2c2.json)
<!-- NOTE-NAV:END -->

<!-- BENCHMARK-CARD:START -->
| 基准速览 | 信息 |
| --- | --- |
| **领域与演进阶段** | RAG / Agentic Retrieval · 🔭 前沿 (Frontier) · `2026-12-23` |
| **核心考察** | NTCIR-19 官方国际评测任务（7 国 8 支团队、22 条 PR 与 25 条 AC 运行，覆盖 551,663 篇 WikiWookiee 文档与 64 题），联合评测直接 qrels 段落检索（最高 0.4375 nDCG@20）、依据片段精炼度（NP）与回答置信度谦逊度（HMR/OB）。 |
| **评测维度** | `相关性与召回` · `推理密集检索` · `可靠性与鲁棒性` · `文档与语料库` · `回答质量` · `检索质量` · `鲁棒性与安全` · `确定性指标` · `LLM Judge` |
| **原始资源** | [📄 论文](https://arxiv.org/abs/2612.38304v1) · [📦 数据](https://waseda.box.com/r2c2topics-and-goldanswers) · [🌐 项目](https://sakailab.com/r2c2) · [📊 结构化结果 JSON](../data/results/ntcir19-r2c2.json) · [📚 引用 0](https://openalex.org/W7254208418) |
| **相关评测** | [EnterpriseRAG-Bench](enterpriserag-bench.md) · [SpreadRAG](spreadrag.md) · [RELEVER](relever.md) · [T²-RAGBench](t2-ragbench.md) |
<!-- BENCHMARK-CARD:END -->

<!-- BENCHMARK-SCORES:START -->
<picture>
  <source media="(prefers-color-scheme: dark)" srcset="../assets/charts/ntcir19-r2c2-dark.svg" />
  <source media="(prefers-color-scheme: light)" srcset="../assets/charts/ntcir19-r2c2-light.svg" />
  <img alt="NTCIR-19 R2C2 主轨道成绩对比图（PR nDCG@20 (Direct Qrels)）" src="../assets/charts/ntcir19-r2c2-light.svg" width="100%" />
</picture>

<sub>PR nDCG@20 (Direct Qrels) · 27 条已记录结果 · 已记录最佳：0.4375 nDCG@20（hit-u-PO-2） · [模型 × 基准矩阵](../matrix/model-x-benchmark.zh-CN.md) · [方法覆盖度](../matrix/method-adoption.zh-CN.md) · [原始 JSON](../data/results/ntcir19-r2c2.json)</sub>
<!-- BENCHMARK-SCORES:END -->

<!-- EVIDENCE:reading:START -->
## 阅读范围

已阅读原文全部 4 节正文（含参赛团队与运行汇总表 1、任务时间线表 2、话题示例表 3、直接 vs 派生 qrels 标签分布表 4、Qwen-GPT 与派生-直接标注者一致率表 5–7、派生 qrels 段落检索表 8、官方直接 qrels 段落检索主结果表 9、秩相关检验表 10、AC 准确率与依据精炼度表 11、AC 谦逊度 HMR 与过度自信偏差 OB 表 12 及第 4 节总结），并核验官方项目页（sakailab.com/r2c2）在线可访问；未独立复现实验。

[arXiv:2612.38304v1](https://arxiv.org/html/2612.38304v1) · [Official Task Page](https://sakailab.com/r2c2) · [Topics & Gold Answers](https://waseda.box.com/r2c2topics-and-goldanswers)
<!-- EVIDENCE:reading:END -->

<!-- EVIDENCE:method:START -->
## 测量对象与构造方法

NTCIR-19 R2C2（*RAG Responses: Confident and Correct?*）是官方国际评测共享任务，其核心测量对象是 **RAG 系统的段落检索质量（PR）、依据归属严谨度（Nugget Precision）以及回答置信度校准与谦逊度（Modesty / Overconfidence Bias）**——直接检验 RAG 系统在面对高难度多跳或带条件查询时，能否做到“答对时有据可依、答错时不盲目自信”。

- **WikiWookiee 语料与双子任务架构**：目标语料 `WikiWookiee` 包含 **551,663 篇文档**（332,378 篇 Wikipedia + 219,285 篇 Wookieepedia，涵盖大量冷门与多跳影视/星球大战知识），官方评测涵盖 **64 道人工编写的单答案电影话题**（原始 65 题剔除发布后修订的 0025；覆盖简单、带条件、比较、聚合、多跳与重后处理六类，表 3）。任务吸引来自 7 个国家的 **8 支国际团队**提交 **22 条 PR 运行**与 **25 条 AC 运行**（表 1）：**PR 子任务**要求每题返回最多 20 条段落（分使用主办方切分的 PO 运行与自切分 PG 运行）；**AC 子任务**允许参赛方读取一条或多条公开 PR 运行，输出“答案 + 0–100 置信度 + 溯源至具体 PR 运行与段落排名的支撑语义片段（nuggets）”。
- **官方直接 qrels 与三维 AC 评测体系**：针对 PR，主办方构建了 **27,477 条官方直接标注 qrels**（由 Qwen 与 GPT 独立打分，总体线性加权 κ=0.7982，表 4–6），并对比了 27,037 条由 AC 引用反推的派生 qrels（表 7–8）；结果证实派生 qrels 与直接 qrels 的系统排序 Kendall τ 仅 **0.437**（表 10），因此官方确立直接 qrels（表 9）为唯一可靠 PR 指标。针对 AC，系统同时接受三类审计：（1）64 题答案准确率 `acc`；（2）由 `GPT-5.4` 校验段落蕴含以识别“虚假依据（bogus nuggets）”的依据精炼度 `NP`（表 11）；（3）联合惩罚错答高置信与对答低置信的谦逊度调和均值 `HMR` 及过度自信偏差 `OB`（表 12）。
- **相比既有基准**：相比仅测检索溯源准确率的 [KILT](kilt.md)、聚焦幻觉检测的 [RAGTruth](ragtruth.md) 与 [RAGBench](ragbench.md) 或单声明核查基准 [ClaimProbe](claimprobe.md)，NTCIR-19 R2C2 作为多国开放共享任务首次把 RAG 的“段落检索排序 + 依据片段真伪检验 + 0–100 显式置信度谦逊度（HMR/OB）”纳入同一多团队盲审评测，并用实证拆穿了“靠 AC 引用反推检索 qrels”这一常见捷径的失效（τ=0.437）。
<!-- EVIDENCE:method:END -->

<!-- EVIDENCE:setup:START -->
## 协议与公平比较

NTCIR-19 R2C2 遵循严格的国际共享任务时间表（2025 年 11 月发布语料与预演题，2026 年 3 月发题，4 月交 PR，5 月交 AC，12 月 NTCIR-19 会议公布官方综述，表 2），并通过随机化 Tukey HSD 显著性检验区分系统层级。

- **PR 子任务协议与主办方基线**：所有 22 条 PR 运行在相同 64 题与 WikiWookiee 语料上按官方直接 qrels 计算 `nDCG@20` 与 `Q@20`（随机化 Tukey HSD α=0.05，表 9）。主办方提供两条透明基线：`ORG-PO-3`（Anserini 默认 BM25）仅获 `0.2545 nDCG@20`，即便人工窥视金标答案改写查询的 Oracle 基线 `ORG-PO-4` 也仅达 `0.3085`，印证语料中多跳与长尾实体检索的高难度。
- **AC 子任务共享 PR 池机制（关键可比性声明）**：为解耦检索与带置信度作答，主办方在 PR 截止后向全部 AC 参赛队开放共享了 PR 运行结果，因此不同 AC 运行实际利用的 PR 池规模差异极大（表 12 显示从仅用 1 条 `BITEM-PG-2`、2 条 `BITEM-PG-{1,2}` 到融合 20 条 PR 运行不等）。例如 `retrank` 团队在自身 PR 仅排末尾（`retrank-PG-1` 0.1137），但其 AC 运行直接读取了高分 `BITEM-PG-{1,2}` 并在 AC 全面夺冠。
<!-- EVIDENCE:setup:END -->

<!-- EVIDENCE:result-1:START -->
## 主要证据

表9：NTCIR-19 R2C2 官方段落检索子任务（PR）主结果，基于 WikiWookiee 语料（551,663 篇文档）与 64 道官方电影话题（剔除 0025）共 27,477 条官方直接标注 qrels（Qwen 与 GPT 双模型相关性一致性 κ=0.7982），展示覆盖全部参赛 PR 团队与主办方 BM25 基线的 11 条代表运行在 nDCG@20 与 Q@20（0–1 范围）上的官方成绩。

| 运行 | nDCG@20 | Q@20 |
|---|---|---|
| hit-u-PO-2 | 0.4375 | 0.3798 |
| hit-u-PO-3 | 0.4295 | 0.3689 |
| hit-u-PO-4 | 0.4231 | 0.3708 |
| BITEM-PG-2 | 0.4217 | 0.3582 |
| BITEM-PG-1 | 0.3509 | 0.2677 |
| Error404-PG-4 | 0.3458 | 0.2652 |
| Waterloo-PO-1 | 0.3182 | 0.2288 |
| ORG-PO-4 (Oracle-query BM25) | 0.3085 | 0.2290 |
| Waseda-PO-1 | 0.2885 | 0.2161 |
| ORG-PO-3 (Default BM25) | 0.2545 | 0.1846 |
| retrank-PG-1 | 0.1137 | 0.0674 |

官方直接 qrels 揭示了清晰的前沿分化与双子任务张力。第一，**段落检索仍处于低分前沿（≤0.44 nDCG@20）**：22 条国际参赛运行中，日本一桥大学 `hit-u-PO-2` 以 **0.4375 nDCG@20**（`Q@20` 0.3798，显著优于底部 16 条运行）夺魁，其次为 `hit-u-PO-3`（0.4295）、`hit-u-PO-4`（0.4231）与瑞士生物信息所 `BITEM-PG-2`（0.4217），四条第一梯队均显著超越主办方 Oracle 改写 BM25（0.3085）与默认 BM25（0.2545），但绝对排序质量仍远未饱和。第二，**AC 子任务呈现显著的“准确率高但校准与依据质量分化大”格局（表 11–12）**：在共享优质 PR 段落后，`retrank-AC-3` 达到 0.9688 准确率与最高依据精炼度 `NP` **0.8398**，`retrank-AC-1` 取得最高谦逊度 `HMR` **0.9744**（过度自信偏差 `OB` 仅 0.0023）；但其他多支团队尽管准确率达 0.81–0.94，`NP` 却跌至 0.42–0.69（伴随多达 26–81 条虚假/非蕴含片段），`HMR` 更是分化至 0.49–0.76（`ORG-AC-3` 0.7596、`slr2c2-AC-4` 0.7288、`BITEM-AC-2` 0.4915），表明多数 RAG 系统在答对题的同时依然夹带大量无关或虚构引用且校准失衡。

[arXiv:2612.38304v1](https://arxiv.org/html/2612.38304v1)
<!-- EVIDENCE:result-1:END -->

<!-- EVIDENCE:limitations:START -->
## 限制与下一步控制

NTCIR-19 R2C2 作为首个面向 RAG 置信度谦逊与依据真实性的国际共享任务积累了宝贵的跨国运行与方法论教训，但试点规模、语料域窄与子任务解耦方式仍构成明显局限。

- **边界与混杂**：正式评测集仅含 **64 道英文电影/星球大战主题单答案问题**，话题量偏小且领域高度集中，限制了跨领域与长篇开放问答的外推；AC 参赛方自由挑选 1–20 条共享 PR 运行的做法虽然解耦了阅读器与检索器，但也使端到端能力不可直接跨队比较（如 `retrank` 凭借低分自有 PR 与外部高分 `BITEM-PG-{1,2}` 拿到 AC 第一，且 `Error404-AC-{1,2}` 因仅覆盖 56/64 题而导致表 11 与表 12 准确率分母不同）；虚假依据（bogus nuggets）蕴含核查依赖单一 `GPT-5.4` 裁判，PR 直接 qrels 亦由 Qwen/GPT 双 LLM 自动构建而非全量人工标注；此外主办方明确承认派生 qrels 实验失败（相对直接 qrels κ=0.1130、τ=0.437），计划在 NTCIR-20 R2C3 中彻底弃用。
- **未覆盖缺口与下一步**：当前试点仅测单轮单短答与静态 WikiWookiee 语料，未覆盖多轮对话、可拒答/无答案话题、长篇多声明报告校准以及统一固定检索池下的端到端 AC 对照；下一步控制（如 R2C3 及与 TREC AutoJudge 的协作）应扩充跨领域多百题规模、强制设立“固定共享检索池”与“全端到端”双轨道，并对 LLM 裁判开展盲审人工效度校准。
<!-- EVIDENCE:limitations:END -->

[arXiv:2612.38304v1](https://arxiv.org/html/2612.38304v1) · [Official Task Page](https://sakailab.com/r2c2) · [Topics & Gold Answers](https://waseda.box.com/r2c2topics-and-goldanswers)
