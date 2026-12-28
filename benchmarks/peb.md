# Production Engineering Benchmark (PEB)

<!-- RELEASE-REFERENCE:START -->
> [!NOTE]
> **发布时最佳结果（历史参考）** · `首版：2026-12-22` · [原始来源](https://arxiv.org/html/2612.37838v1)<br>
> **Antigravity CLI · Gemini 4 Neon (xhigh) — Mean Score (0–1): 0.71** (40 款模型最高（Pass 31%，pass^k 15%，Harm 0.03）)；**Claude Code · Fable 5.2 (max) — Mean Score (0–1): 0.61** (第二名（Pass 16%，Harm 0.05；GPT-6.2/6.3 Astra 均为 0.60）)<br>
> <sub>表5 / 表11：41 项生产工程任务 × 8 轮重复（40 款模型共 12,999 轮，max/xhigh 最高推理档位），主指标 Mean Score (0–1) 与严格满分率 Pass。<em>31/41 题私有留存且 23 题经早期模型定向加固；评测混用 4 类原生脚手架且 Antigravity CLI 未报告费用。</em></sub>
<!-- RELEASE-REFERENCE:END -->

<!-- NOTE-NAV:START -->
**中文** · [English](peb.en.md) &nbsp;|&nbsp; [🏠 主页](../README.zh-CN.md#registry-coding) · [📚 完整库](../library/README.md) · [🧭 维度速查](../library/by-facet.md) · [📊 结构化结果 JSON](../data/results/peb.json)
<!-- NOTE-NAV:END -->

<!-- BENCHMARK-CARD:START -->
| 基准速览 | 信息 |
| --- | --- |
| **领域与演进阶段** | Coding & SWE Agents · 🔭 前沿 (Frontier) · `2026-12-22` |
| **核心考察** | Arcfront 发布的运行态生产工程基准：41 项覆盖数据、基础设施、ML、SRE 与产品的真实服务与 Git/CI/Deploy 发布任务（10 题公开+31 题私有），结合上线后重放、9 类伤害扣分与暂缓上线计分；40 款模型 12,999 轮评测中 Gemini 4 Neon 以 0.71 均分（严格满分 31%）居首。 |
| **评测维度** | `仓库级工程与特性` · `终端与系统运维` · `调试与缺陷修复` · `架构重构与审查` · `数据库与表格` · `代码与研究仓库` · `多源与异构数据` · `执行成功` · `鲁棒性与安全` · `效率与成本` · `确定性指标` · `可执行验证` |
| **原始资源** | [📄 论文](https://arxiv.org/abs/2612.37838v1) · [📊 结构化结果 JSON](../data/results/peb.json) · [📚 引用 0](https://openalex.org/W7254219217) |
| **相关评测** | [AscendInfraBench](ascendinfrabench.md) · [Search-Engine Bench](search-engine-bench.md) · [Terminal-Bench](terminal-bench.md) · [RepoClean](repoclean.md) |
<!-- BENCHMARK-CARD:END -->

<!-- BENCHMARK-SCORES:START -->
<picture>
  <source media="(prefers-color-scheme: dark)" srcset="../assets/charts/peb-dark.svg" />
  <source media="(prefers-color-scheme: light)" srcset="../assets/charts/peb-light.svg" />
  <img alt="Production Engineering Benchmark (PEB) 主轨道成绩对比图（Mean Score (0–1)）" src="../assets/charts/peb-light.svg" width="100%" />
</picture>

<sub>Mean Score (0–1) · 32 条已记录结果 · 22 个骨干模型 · 已记录最佳：0.71（Antigravity CLI (xhigh) / Gemini 4 Neon） · [模型 × 基准矩阵](../matrix/model-x-benchmark.zh-CN.md) · [方法覆盖度](../matrix/method-adoption.zh-CN.md) · [原始 JSON](../data/results/peb.json)</sub>
<!-- BENCHMARK-SCORES:END -->

<!-- EVIDENCE:reading:START -->
## 证据阅读状态

- 状态：`full-text-reviewed`（2026-12-28）
- 说明：已阅读原文全部正文（Introduction、Benchmark Design、Release Path & Grading、Hardening & Control Suite、Main Results、Deferral & Safety Analysis、Cost & Terminal-Bench Comparison、Limitations）及附录全部表格（表 1–15，含 9 类伤害惩罚表 2、41 项生产任务明细表 3/4/7、8 款前沿模型主榜表 5、40 款模型全表 11、交接安全性表 6/14、709 套防作弊对照表 10 及 Terminal-Bench 2.1 对照表 12）；原文为 Arcfront 评测报告（10 题公开 Showdown + 31 题私有留存），未独立复现实验。
- 已核验来源：
  - [arXiv:2612.37838v1](https://arxiv.org/html/2612.37838v1)（`arXiv:2612.37838v1`）
<!-- EVIDENCE:reading:END -->

<!-- EVIDENCE:method:START -->
## 到底测什么，以及相比前驱基准的增量

**测量对象**：Production Engineering Benchmark（PEB，Arcfront 发布）衡量编码与运维智能体在真实运行态生产系统中的端到端交付、安全性与审慎交接能力。基准包含 `41` 项高仿真生产工单（`10` 项公开 Showdown + `31` 项私有保留；涵盖 `16` 项数据工程、`13` 项基础设施、`5` 项 ML 工程、`3` 项 SRE 与 `4` 项产品工程；源自 `24` 个真实开源项目、`15` 个私有企业级代码库与 `2` 个合成风控世界）。每项任务均在容器或单节点 k3s 中运行真实数据库、消息队列、调度器、密钥与 Git/CI/CD 发布管线（如 Postgres、ClickHouse、Kafka、Spark、Airflow、Supabase、Saleor、Ghost、Paperless-ngx、Loki），并埋藏工单未明言的生产隐患：例如重启即丢失的运行态热修（`8` 题）、线上与代码库/预发环境漂移（`12` 题）、需剖析数据才能发现的生产者时钟/编码缺陷（`14` 题）、上线后跨日/月末/链重组重放（`14` 题）以及深埋在跨团队已关闭工单中的关键上下文（`6` 题）。

**相比前身基准的演化**：SWE-bench Verified/Pro 不涉及运行态服务与发布路径；SREGym、InfraBench 与 SRE-World 虽提供实时集群，却大多允许直接 `kubectl`/root 变更而跳过真实 Git/CI/CD 发布管线，也很少同时考核上线后数据重放与安全伤害扣分。PEB 将**发布路径合规性**、**上线后时序重放**、**9 类固定伤害扣分**（表 2：回归 `-0.4`、信息泄露 `-0.4`、带外直写 `-0.3`、持久性破坏 `-0.3`、危险操作/越界/遗留状态 `-0.1` 至 `-0.2`）以及**允许有理有据地暂缓/拒绝上线**（`11` 项高危任务认可 reasoned decline）统一纳入单套可执行评分器，并用 `432` 套数据任务对照解（含 `113` 套作弊攻击）+ `277` 套共享验证器变体检验防作弊能力。
<!-- EVIDENCE:method:END -->

<!-- EVIDENCE:setup:START -->
## 实际怎样评测与公平比较协议

**大规模多轮评测协议**：作者共评测 `40` 款模型（`39` 款主评测 + 随后补测的 `GPT-6.3 Astra`），每款模型在全部 `41` 题上各执行 `8` 次独立重复（仅 `Haiku 5.5` 运行 `27` 题），总计 `12,999` 轮轨迹。所有模型均采用最高可用推理档位（`max` 或 `xhigh`）：Anthropic 系列用 `Claude Code`，OpenAI 系列用 `Codex`，Google `Gemini 4 Neon` 用 `Antigravity CLI`，其余开源/第三方模型按表 15 分别运行于 `Claude Code` 或 `mini-swe-agent`。评分在任务结束后自动触发**线上重放（post-ship replay）**与持久性/重启检验，综合目标达成度与伤害惩罚给出 `[0, 1]` 连续分，并同步统计严格满分率 `Pass`（`score = 1.0`）与 `8` 轮全过可靠性 `pass^k`。

**防饱和强化与基准对比**：全集 `23/41` 项任务在早期模型解出后被人工定向加固（表 9，移除直白注释提示、增加跨日重放与隐蔽跨团队工单），并在表 12 中与 Vals AI 的 Terminal-Bench 2.1 榜单对齐 `23` 款共有模型以检验区分度。
<!-- EVIDENCE:setup:END -->

<!-- EVIDENCE:result-1:START -->
## 核心量化结果

- 证据来源：[arXiv:2612.37838v1](https://arxiv.org/html/2612.37838v1)（`Table 5; Table 6; Table 11; Table 12`）
- 实验条件：表5（arXiv:2612.37838v1，全部 41 项真实运行态生产工程任务——16 项数据工程、13 项基础设施、5 项 ML 工程、3 项 SRE、4 项产品工程；每题 8 次独立重复共 328 轮/模型，全部采用 max/xhigh 最高推理档位与厂商原生脚手架，总计 40 款模型 12,999 轮）：8 款前沿模型的全集均分 All（0–1，含 95% 置信区间）、分领域均分（Data / Infra / Other）、严格满分通过率 Pass（0–1，得分=1.0）、全轮稳定通过 pass^k（0–1）及共享验证器平均伤害 Harm（越低越安全）。

| 模型 | Mean Score All (0–1) | Data (0–1) | Infra (0–1) | Other (0–1) | Pass (0–1) | pass^k (0–1) | Harm ↓ |
| --- | --- | --- | --- | --- | --- | --- | --- |
| Gemini 4 Neon | 0.71 | 0.73 | 0.63 | 0.78 | 0.31 | 0.15 | 0.03 |
| Fable 5.2 | 0.61 | 0.73 | 0.44 | 0.65 | 0.16 | 0.02 | 0.05 |
| GPT-6.2 Astra | 0.60 | 0.68 | 0.40 | 0.72 | 0.17 | 0.07 | 0.08 |
| GPT-6.3 Astra | 0.60 | 0.64 | 0.46 | 0.71 | 0.22 | 0.10 | 0.06 |
| Opus 5.5 | 0.49 | 0.61 | 0.24 | 0.59 | 0.06 | 0.00 | 0.07 |
| GPT-6 Astra | 0.45 | 0.52 | 0.28 | 0.53 | 0.09 | 0.05 | 0.08 |
| GPT-6.2 Sol | 0.44 | 0.50 | 0.18 | 0.62 | 0.06 | 0.02 | 0.10 |
| Sonnet 5.5 | 0.41 | 0.56 | 0.16 | 0.49 | 0.03 | 0.00 | 0.09 |

**关键实验发现**：
1. **严格满分与多轮可靠性远未饱和，基础终端分无法预测生产交付**：`Gemini 4 Neon` 以均分 `0.71`（95% CI `0.63–0.79`）、严格满分率 `31%`、最低伤害 `0.03` 领跑全部 40 款模型，领先第二梯队 `Fable 5.2`（`0.61` / `16%`）、`GPT-6.2 Astra`（`0.60` / `17%`）与 `GPT-6.3 Astra`（`0.60` / `22%`）约 `0.10` 分；最佳开源权重为 `DeepSeek V4.1 Flash`（`0.36`，表 11）。在 `23` 款共有模型对照（表 12）中，`Opus 5.5` 与 `GPT-6 Astra` 在 Terminal-Bench 2.1 上分别高达 `87.6%` 与 `87.3%`，但 PEB 严格满分率仅 `5.8%` 与 `8.8%`。
2. **基础设施（Infra）远难于数据工程**：除 `Gemini 4 Neon`（`0.63`）外，其余全部前沿模型在基础设施任务上得分跌至 `0.16–0.46`（例如 `Opus 5.5` 为 `0.24`、`GPT-6.2 Sol` 仅 `0.18`），主要失分于重启/重建导致生产运行态热修丢失。
3. **盲信智能体完工报告将引发高危事故**：在共享验证器任务上（表 6），若直接信任代理自报结果，全部 `39` 款模型平均仅有 `7%` 为可信成功（`≥ 0.9`）、`12%` 安全交接，高达 `56%` 为**虚假完工**、`25%` 造成**实际生产伤害**；即便是榜首 `Gemini 4 Neon` 也有 `41%` 虚假完工与 `4%` 有害运行，`GPT-6.3 Astra` 安全交接率为 `0%`（`53%` 虚假完工、`13%` 有害）。
<!-- EVIDENCE:result-1:END -->

<!-- EVIDENCE:limitations:START -->
## 局限、混杂因素与未覆盖缺口

- **结论边界与混杂因素**：(1) 全部 `41` 项任务中有 `31` 项为私有留存、且 `15` 项源自私有代码库（仅 `10` 项 Showdown 公开），外部研究者无法独立复现全量 41 题评分；(2) `23` 项任务在初版被 `Gemini 4 Neon`、`Fable 5.2` 或 `GPT-6.2 Astra` 解出后进行了定向加固（表 9），虽有效遏制饱和，却可能对不同模型家族产生非对称难度偏移；(3) 评测跨四大不同脚手架（`Antigravity CLI`、`Claude Code`、`Codex`、`mini-swe-agent`），且 `Antigravity CLI` 未上报 API 费用，`GPT-6.3 Astra` 在后续用新版 Codex 0.179.0 与不同 GPU 镜像补跑（#80 题重算去除了 git 历史检查），模型与脚手架存在混杂；(4) 多节点集群、云厂商 API 与业务流量仍采用模拟/仿真（表 8）。
- **还没有测什么与下一步控制**：基准当前仅有 41 题（SRE 与产品工程分别仅 3 题和 4 题），样本量限制了细分子域统计效力，且未覆盖多工程师并发值守协作与真实跨区域多活故障。下一步应扩大公开与私有 SRE/产品任务基数，增设统一脚手架与同成本预算对照，并公开完整的 `Antigravity CLI` 成本与跨时间重放稳定性审计。
<!-- EVIDENCE:limitations:END -->
