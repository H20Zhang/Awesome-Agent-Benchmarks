# LiveGeneBench

<!-- RELEASE-REFERENCE:START -->
> [!NOTE]
> **发布时最佳结果（历史参考）** · `首版：2026-12-21` · [原始来源](https://arxiv.org/html/2612.34691v1)<br>
> **GPT-6.3-Astra (high) · Codex — Joint Score sqrt(S x M) (0–1): 0.5111** (16 套原生智能体最高（Pass Rate 53.8%，Web Rank 0.5460，CoreMech 0.5808）)；**Gemini-4-Neon (high) · Antigravity — Joint Score sqrt(S x M) (0–1): 0.4282** (非 OpenAI 最高（Pass Rate 41.5%；GPT-6.2-Astra 0.4451）)<br>
> <sub>表3：LiveGeneBench 全分母 65 项联合任务（71 项排序任务，2022 年前多组学沙箱 + 日期受限检索），联合分 Joint = sqrt(S × M)。<em>原生模型与厂商脚手架耦合评测；2022–2024 年案例可能存在部分权重参数记忆（已含 21 项 2025–2026 年发现对照）。</em></sub>
<!-- RELEASE-REFERENCE:END -->

<!-- NOTE-NAV:START -->
**中文** · [English](livegenebench.en.md) &nbsp;|&nbsp; [🏠 主页](../README.zh-CN.md#registry-data) · [📚 完整库](../library/README.md) · [🧭 维度速查](../library/by-facet.md) · [📊 结构化结果 JSON](../data/results/livegenebench.json)
<!-- NOTE-NAV:END -->

<!-- BENCHMARK-CARD:START -->
| 基准速览 | 信息 |
| --- | --- |
| **领域与演进阶段** | Data Agents · 🔭 前沿 (Frontier) · `2026-12-21` |
| **核心考察** | 前瞻性人类遗传学发现与机制转化基准，基于 44 项 2022–2026 年湿实验与临床新发现构建 71 项排序任务（65 项联合机制评测）及 40 GB 2022 年前时间锁定多组学沙箱，横评 16 套原生智能体系统（最高联合分 0.5111、通过率 53.8%）。 |
| **评测维度** | `数据代码生成` · `端到端分析` · `数据理解与探索` · `统计与因果` · `网页与实时搜索` · `代码与研究仓库` · `多源与异构数据` · `回答质量` · `检索质量` · `执行成功` · `确定性指标` · `可执行验证` · `LLM Judge` |
| **原始资源** | [📄 论文](https://arxiv.org/abs/2612.34691v1) · [💻 代码](https://github.com/ShuqiLu/LiveGeneBench) · [📦 数据](https://huggingface.co/datasets/shuqi/LiveGeneBench) · [🌐 项目](https://shuqilu.github.io/LiveGeneBench/) · [📊 结构化结果 JSON](../data/results/livegenebench.json) · [📚 引用 2](https://openalex.org/W7253973346) |
| **相关评测** | [AI4Sci-Bench](ai4sci-bench.md) · [FEAL](feal.md) · [Codar-Bio-Bench](codar-bio-bench.md) · [StructReveal-Bench](structreveal-bench.md) |
<!-- BENCHMARK-CARD:END -->

<!-- BENCHMARK-SCORES:START -->
<picture>
  <source media="(prefers-color-scheme: dark)" srcset="../assets/charts/livegenebench-dark.svg" />
  <source media="(prefers-color-scheme: light)" srcset="../assets/charts/livegenebench-light.svg" />
  <img alt="LiveGeneBench 主轨道成绩对比图（Joint Score sqrt(S x M) (0–1)）" src="../assets/charts/livegenebench-light.svg" width="100%" />
</picture>

<sub>Joint Score sqrt(S x M) (0–1) · 24 条已记录结果 · 16 个骨干模型 · 已记录最佳：0.5111（(high) + Codex / GPT-6.3 Astra） · [模型 × 基准矩阵](../matrix/model-x-benchmark.zh-CN.md) · [方法覆盖度](../matrix/method-adoption.zh-CN.md) · [原始 JSON](../data/results/livegenebench.json)</sub>
<!-- BENCHMARK-SCORES:END -->

<!-- EVIDENCE:reading:START -->
## 原始材料阅读与来源核验

- **阅读状态**：已阅读原文全部正文及附录（覆盖基准构成表 2、16 套原生智能体统一榜单表 3、Open-Discovery 硬集表 4 与 Perturbation-V2F 分析、闭卷与时间污染对照及局限讨论），并核验项目主页、GitHub 与 HuggingFace 数据集页面在线可访问；未独立复现实验。
- **核验来源**：
- [arXiv:2612.34691v1](https://arxiv.org/html/2612.34691v1) — `https://arxiv.org/html/2612.34691v1`
- [Project page](https://shuqilu.github.io/LiveGeneBench/) — `https://shuqilu.github.io/LiveGeneBench/`
- [Official GitHub](https://github.com/ShuqiLu/LiveGeneBench) — `https://github.com/ShuqiLu/LiveGeneBench`
- [HuggingFace Dataset](https://huggingface.co/datasets/shuqi/LiveGeneBench) — `https://huggingface.co/datasets/shuqi/LiveGeneBench`
<!-- EVIDENCE:reading:END -->

<!-- EVIDENCE:method:START -->
## 测量对象与方法创新

LiveGeneBench 的核心**测量对象**是自主科研智能体在严格时间截断的生物信息多组学环境中开展**前瞻性人类遗传学发现与分子机制转化**的能力。**相比**静态生物学问答（GeneTuring、LAB-Bench）以及缺乏严格时间截断的既有可执行科研基准（ScienceAgentBench、BixBench、BiomniBench），LiveGeneBench 以 `2022-01-01` 为证据截断点，将 44 项发表于 2022–2026 年（其中 21 项来自 2025–2026 年）的真实湿实验与临床遗传学发现转化为前瞻性评测题，同时把智能体限制在一个 40 GB 的 2022 年前时间锁定多组学沙箱（含 GENCODE、GTEx v8、盲化 GWAS 汇总统计、单细胞与调控元件资源）及日期受限的外部检索工具内。

基准包含两条互补轨道（共 71 项排序任务、65 项含机制验证的联合任务）：(1) **Open-Discovery（Hard，27 题）**要求在约 2 万个人类基因的全基因组空间内结合临床表型与强/弱/无 GWAS 线索排序致病基因（nDCG@10），并围绕 111 条目标限定机制规则块（rule bricks）给出分子机理解释；(2) **Perturbation-V2F（Medium，44 题、923 个变异，含 DMS 错义突变、SNV 基因编辑与 MPRA 远端增强子）**要求对候选变异功能效应排序（Adjusted MAP），并在 38 题的 59 组对比变异对上验证机理解释。最终以排序分 S 与核心机制分 CoreMech（M）的几何均值 Joint = sqrt(S × M) 作为主评分，防止“蒙对基因但机制编造”或“泛泛综述但排序失准”。
<!-- EVIDENCE:method:END -->

<!-- EVIDENCE:setup:START -->
## 评测协议与公平比较控制

在**评测协议**上，全部 16 套前沿闭源与开源模型均配对各自官方原生代码智能体脚手架（Codex、Antigravity、Claude Code、Qwen Code、CodeBuddy、Kimi Code、DeepSeek Harness、ZCode），运行于同一套 40 GB 只读多组学容器沙箱与严格截断于 2022 年前的检索代理，所有主表指标按全分母题目级均值计算（不剔除超时或格式失效样本）。

为支撑**公平比较**并分离外部沙箱探索与模型参数记忆，作者对全部 16 套系统同步报告**带检索/工具（Web Ranking）**与**闭卷无外部检索（Closed-Book Ranking）**双对照，同时在 Open-Discovery 硬集上提供确定性非 LLM 统计遗传学基线（GWAS Nearest-Gene / +GTEx v8 eQTL，nDCG@10 仅 `0.0484`），并针对 `Opus-5.5-high` 出现的平台侧失效透明并行标注全分母均值（`0.3618`）与有效样本均值（`0.4055`）。
<!-- EVIDENCE:setup:END -->

<!-- EVIDENCE:result-1:START -->
## 定量证据与核心结果

- **证据来源**：https://arxiv.org/html/2612.34691v1（Table 3; Table 4）
- **实验条件**：表3：LiveGeneBench 统一榜单全分母题目级均值（71 项排序任务与 65 项含机制验证的联合任务，覆盖 44 项 2022–2026 年人类遗传学发现，其中 21 项来自 2025–2026 年），基于 40 GB 2022-01-01 前时间锁定多组学沙箱与日期受限检索，采用原生智能体脚手架，报告联合分 Joint = sqrt(S × M)、通过率 Pass Rate、带检索排序分 Web Ranking、闭卷排序分 CB Ranking 与核心机制分 CoreMech。

| 系统 / 模型 | Joint (0-1) | Pass Rate (%) | Web Rank | CB Rank | CoreMech |
|---|---:|---:|---:|---:|---:|
| GPT-6.3-Astra (high) + Codex | 0.5111 | 53.8% | 0.5460 | 0.4185 | 0.5808 |
| GPT-6.2-Astra (high) + Codex | 0.4451 | 46.2% | 0.4844 | 0.3392 | 0.5069 |
| Gemini-4-Neon (high) + Antigravity | 0.4282 | 41.5% | 0.5217 | 0.3905 | 0.5138 |
| Opus-5.5-high + Claude Code | 0.3618 | 38.5% | 0.4307 | 0.2578 | 0.4077 |
| GPT-6-Astra (high) + Codex | 0.3486 | 30.8% | 0.3923 | 0.2246 | 0.4204 |
| GPT-5.6-Sol (high) + Codex | 0.3468 | 38.5% | 0.3596 | 0.2135 | 0.4224 |
| Qwen4-Max + Qwen Code | 0.3225 | 33.8% | 0.4003 | 0.1989 | 0.3929 |
| HY4-high + CodeBuddy | 0.2716 | 24.6% | 0.3283 | 0.2282 | 0.3583 |
| Kimi K3.1 Pro + Kimi Code | 0.2553 | 20.0% | 0.3166 | 0.1482 | 0.3371 |
| DeepSeek V4.1 Flash + DeepSeek Harness | 0.2546 | 26.2% | 0.3077 | 0.2083 | 0.3327 |
| GLM-5.3 + ZCode | 0.2511 | 23.1% | 0.2931 | 0.1603 | 0.3186 |
| Qwen4-35B-A3B + Qwen Code | 0.1462 | 12.3% | 0.2347 | 0.0943 | 0.1833 |
| gpt-oss-120b (high) + Qwen Code | 0.0657 | 1.5% | 0.0960 | 0.0929 | 0.1205 |
| Qwen3.8-27B + Qwen Code | 0.0430 | 1.5% | 0.1943 | 0.0825 | 0.0827 |
| Gemma-4-31B-it + Qwen Code | 0.0399 | 1.5% | 0.0979 | 0.0995 | 0.0718 |
| Qwen3.6-35B-A3B + Qwen Code | 0.0160 | 1.5% | 0.1211 | 0.0982 | 0.0667 |

- **前沿阶梯明显，开源小模型几乎失效**：`GPT-6.3-Astra (high) + Codex` 以 `0.5111` Joint 分数与 `53.8%` 通过率居首，领先 `GPT-6.2-Astra`（`0.4451` / `46.2%`）与 `Gemini-4-Neon + Antigravity`（`0.4282` / `41.5%`）；全部 35B–120B 开源权重模型联合分均在 `0.15` 以下，且 `Qwen3.8-27B`、`Gemma-4-31B-it`、`gpt-oss-120b` 与 `Qwen3.6-35B-A3B` 通过率仅 `1.5%`。
- **Open-Discovery 硬集仍有巨大上限空间（表 4）**：在 27 项全基因组临床致病基因发现任务上，尽管全部前沿代理显著超越确定性 GWAS 最近基因/eQTL 基线（`0.0484`），但榜首 `GPT-6.3-Astra` 联合分仍仅 `0.2697`（通过率 `29.6%`，Hit@1 `0.370`，Hit@10 `0.593`），`Gemini-4-Neon` 为 `0.2543`（通过率 `18.5%`），`GPT-6.2-Astra` 与 `Opus-5.5` 均仅 `14.8%`。
- **沙箱与检索增益远大于纯闭卷记忆**：头部系统 Web Ranking 较 Closed-Book Ranking 普遍提升 `0.12–0.17`（如 `GPT-6.3-Astra` `0.5460` vs. `0.4185`，`Gemini-4-Neon` `0.5217` vs. `0.3905`），证明主动多组学数据分析与文献证据整合对科学发现具有实质性贡献。
<!-- EVIDENCE:result-1:END -->

<!-- EVIDENCE:limitations:START -->
## 结论边界、混杂因素与未覆盖缺口

本基准的**结论边界**与核心**混杂**因素需审慎解读：**第一**，虽然沙箱与网页检索严格锁定在 `2022-01-01` 之前，但 2026 年底发布的前沿模型在预训练权重中可能已见过 2022–2024 年发表的部分遗传学研究（表 3 闭卷排序分达 `0.34–0.42` 即印证存在参数记忆贡献），因此真正的抗污染检验高度依赖其中 21 项 2025–2026 年最新发现及后续滚动更新；**第二**，16 套系统采用各自厂商原生脚手架，模型推理能力与代理工程能力相互耦合，形成排名**限制**；**第三**，CoreMech 的 111 条规则块与 59 组对比变异对虽有细粒度结构约束，但自动判定仍依赖模型裁判；**第四**，71 题样本量适中且聚焦人类遗传学单一学科，暂不能直接外推至化学合成或临床试验设计。

**未覆盖**的评估**缺口**与**下一步**对照建议：持续按季度纳入超出全部受测模型训练截断期的新发表湿实验发现，增加“固定同一脚手架横评多模型”的解耦对照实验，并补充生物遗传学专家对 CoreMech 评分器的盲审一致性与运行成本（词元/美元）前沿统计。
<!-- EVIDENCE:limitations:END -->
