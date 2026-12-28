# Senior SWE-Bench

<!-- RELEASE-REFERENCE:START -->
> [!NOTE]
> **发布时最佳结果（历史参考）** · `首版：2026-12-21` · [原始来源](https://arxiv.org/html/2612.35119v1)<br>
> **mini-swe-agent · Claude Fable 5 (xhigh) — Overall avg@3 (%): 34.6%** (18 款模型最高（Correctness 54.1%，Taste 64.0%）)；**mini-swe-agent · Claude Opus 5 (xhigh) — Behavioral Correctness avg@3 (%): 60.7%** (行为正确率最高，但 Taste 52.1% 令综合分降至 31.6%)<br>
> <sub>表3 / 表A6：95 项有效资深工程任务（12 仓库、5 语言，mini-swe-agent，每题 3 次试验），综合得分 Overall = 正确率×品味 avg@3（%）。<em>95 题样本令 Tier 1 四款模型（28.3%–34.6%）置信区间重叠，品味打分依赖 Sonnet 4.6 + GPT-5.4 评审团且未做同成本预算控制。</em></sub>
<!-- RELEASE-REFERENCE:END -->

<!-- NOTE-NAV:START -->
**中文** · [English](senior-swe-bench.en.md) &nbsp;|&nbsp; [🏠 主页](../README.zh-CN.md#registry-coding) · [📚 完整库](../library/README.md) · [🧭 维度速查](../library/by-facet.md) · [📊 结构化结果 JSON](../data/results/senior-swe-bench.json)
<!-- NOTE-NAV:END -->

<!-- BENCHMARK-CARD:START -->
| 基准速览 | 信息 |
| --- | --- |
| **领域与演进阶段** | Coding & SWE Agents · 🔭 前沿 (Frontier) · `2026-12-21` |
| **核心考察** | Snorkel AI 等发布的资深软件工程开放式基准：覆盖 12 个成熟多语言仓库的 100 项设计与调查任务（50 公开/50 私有，95 题有效计分），以行为正确率 × 10 维工程品味联合计分；18 款模型中 Claude Fable 5 以 34.6% 领跑，即便正确率达 60.7% 的 Claude Opus 5 综合分也仅 31.6%。 |
| **评测维度** | `仓库级工程与特性` · `调试与缺陷修复` · `多语言代码工程` · `架构重构与审查` · `代码与研究仓库` · `回答质量` · `执行成功` · `鲁棒性与安全` · `可执行验证` · `LLM Judge` · `人工评估` |
| **原始资源** | [📄 论文](https://arxiv.org/abs/2612.35119v1) · [🌐 项目](https://senior-swe-bench.snorkel.ai) · [📊 结构化结果 JSON](../data/results/senior-swe-bench.json) · [📚 引用 0](https://openalex.org/W7253992564) |
| **相关评测** | [GoodCodeBench](goodcodebench.md) · [VeilPRBench](veilprbench.md) · [SWE Refactor Bench](swe-refactor-bench.md) · [PatchlessBench](patchlessbench.md) |
<!-- BENCHMARK-CARD:END -->

<!-- BENCHMARK-SCORES:START -->
<picture>
  <source media="(prefers-color-scheme: dark)" srcset="../assets/charts/senior-swe-bench-dark.svg" />
  <source media="(prefers-color-scheme: light)" srcset="../assets/charts/senior-swe-bench-light.svg" />
  <img alt="Senior SWE-Bench 主轨道成绩对比图（Overall avg@3 (%)）" src="../assets/charts/senior-swe-bench-light.svg" width="100%" />
</picture>

<sub>Overall avg@3 (%) · 33 条已记录结果 · 18 个骨干模型 · 已记录最佳：34.6%（mini-swe-agent (xhigh) / Claude Fable 5） · [模型 × 基准矩阵](../matrix/model-x-benchmark.zh-CN.md) · [方法覆盖度](../matrix/method-adoption.zh-CN.md) · [原始 JSON](../data/results/senior-swe-bench.json)</sub>
<!-- BENCHMARK-SCORES:END -->

<!-- EVIDENCE:reading:START -->
## 证据阅读状态

- 状态：`full-text-reviewed`（2026-12-28）
- 说明：已阅读原文全部正文（Introduction、Benchmark Design、Tasks、Verification & Taste Grading、Results、Analysis、Limitations）及附录 A–B（含来源仓库表 A1、两类任务表 A2、品味评分量表表 A4、专家一致性表 2/A5、全 18 款模型主榜表 3/A6、品味违规表 A7、技能细分表 A8 及奖励作弊审计表 A11），并核验官网 https://senior-swe-bench.snorkel.ai 在线可访问；未独立复现实验。
- 已核验来源：
  - [arXiv:2612.35119v1](https://arxiv.org/html/2612.35119v1)（`arXiv:2612.35119v1`）
  - [Official project page](https://senior-swe-bench.snorkel.ai)（`Official site`）
<!-- EVIDENCE:reading:END -->

<!-- EVIDENCE:method:START -->
## 到底测什么，以及相比前驱基准的增量

**测量对象**：Senior SWE-Bench（Snorkel AI、普林斯顿与威斯康星大学麦迪逊分校联合发布）衡量编码智能体在开放式资深工程师任务上的端到端交付能力，而不仅仅是补全指定接口或通过固定单元测试。全集包含 100 项任务（50 项公开、50 项私有；主榜剔除 5 项存在检索泄露风险的题目后在 95 题上计分），来源于 12 个活跃成熟的多语言开源仓库（中位 317K 源码行、27.9K Stars、467 位贡献者、每周合并 57 个 PR；覆盖 TypeScript、Python、Elixir、Go 与 Rust）。任务分为两大段：**Design-and-Build**（50 题：48 项跨组件新特性 + 2 项架构迁移，以产品经理用户故事形式提出，允许智能体自主设计 API 与数据模型）与 **Investigate-and-Fix**（50 题：39 项复杂缺陷 + 11 项性能调优，以线上行为症状呈现，要求智能体做运行时复现、日志分析与根因定位）。

**相比前身基准的演化**：SWE-bench Verified、SWE-bench Pro 与 FeatureBench 等前驱仓库级基准要么依赖明确指明接口签名的单点修补、要么仅以二值功能测试判定通过，无法区分“勉强跑通但堆砌补丁、破坏抽象或违反仓库惯例”的粗糙实现与真正达到资深评审合并标准的工程交付。Senior SWE-Bench 将评估拆解为双因子乘积 `Overall = Behavioral Correctness × Taste`：先由预置测试、验证代理与行为量表判定功能是否正确，再对正确补丁引入覆盖 10 项工程品味维度（相对参考实现的最小改动、方案质量、代码整洁度、领域流畅度、工匠水准，以及代码库风格、模式遵循、库复用、抽象层级与文档契合度）的 LLM 评审团进行连续计分，并辅以代码膨胀率惩罚。
<!-- EVIDENCE:method:END -->

<!-- EVIDENCE:setup:START -->
## 实际怎样评测与公平比较协议

**评测环境与协议**：所有智能体统一在 Harbor 容器化沙箱与 `mini-swe-agent` 脚手架内运行（公平比较同一交互协议），每项任务独立执行 3 轮试验（计算 `avg@3`、`pass@3` 与严格三轮全过 `pass³`），以 95% 配对任务自助法区间划分统计学显著层级（Tier 1–5）。实验全程实施网络白名单与奖励作弊审计：任何尝试检索原 PR 或历史提交的轨迹会被判为作废（voided）。

**验证器与品味裁判校准**：对于不固定内部接口的开放式设计任务，基准采用“确定性预置测试 + 验证代理 + 行为量表”判定二值正确性 `C`；品味系数 `q_t` 由 `Claude Sonnet 4.6` 与 `GPT-5.4` 双模型评审团联合打分。在 119 份补丁的人工专家盲评校准（表 2 与表 A5）中，评审团与专家共识的 Spearman 相关系数达到 `0.76`（专家两两之间上限为 `0.82`，正确补丁子集达 `0.80`），相对质量精确匹配率 `54%`（±1 分内 `90%`）、代码库惯例对齐精确匹配率 `50%`（±1 分内 `87%`）。
<!-- EVIDENCE:setup:END -->

<!-- EVIDENCE:result-1:START -->
## 核心量化结果

- 证据来源：[arXiv:2612.35119v1](https://arxiv.org/html/2612.35119v1)（`Table 3; Table A6; Table A7; Table A11`）
- 实验条件：表3（arXiv:2612.35119v1，排除 5 项存在泄露风险任务后的 95 项有效任务，覆盖 12 个成熟多语言仓库，每项 3 次独立试验取 avg@3 与 95% 任务自助法置信区间）：15 款核心展示模型各自最佳推理档位下的综合得分 Overall = 行为正确率 × 品味得分（%）、pass@3、严格三轮全过 pass³、行为正确率 Behavioral Correctness（%）、条件品味得分 Taste（%）、平均步数与单题输出费用（另有 3 款较低分模型 GPT-5.4 17.5%、Gemini 3.5 Flash 10.3%、Gemini 3.1 Pro 5.1% 载于表 A6）。

| 模型 | 推理档位 | Overall avg@3 (%) | pass@3 (%) | pass³ (%) | Correctness avg@3 (%) | Taste avg@3 (%) | 平均步数 | 单题输出费用 |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| Claude Fable 5 | xhigh | 34.6 | 46.0 | 23.3 | 54.1 | 64.0 | 128 | $3.80 |
| Claude Fable 5.1 | medium | 32.1 | 42.2 | 20.4 | 56.7 | 56.6 | 77 | $1.89 |
| Claude Opus 5 | xhigh | 31.6 | 41.3 | 23.0 | 60.7 | 52.1 | 158 | $2.28 |
| GPT-5.6 Sol | xhigh | 28.3 | 39.1 | 15.9 | 53.3 | 53.1 | 50 | $0.98 |
| Grok 4.6 | high | 26.4 | 36.7 | 15.7 | 51.9 | 50.9 | 125 | $0.14 |
| Claude Opus 4.8 | max | 26.3 | 35.3 | 17.5 | 44.6 | 59.0 | 138 | $3.36 |
| Claude Sonnet 5 | max | 26.1 | 33.6 | 14.7 | 49.3 | 52.9 | 318 | $2.71 |
| GPT-5.6 Terra | high | 24.9 | 36.4 | 14.4 | 38.9 | 64.0 | 36 | $0.27 |
| GPT-5.5 | high | 24.4 | 35.2 | 14.4 | 50.5 | 48.3 | 64 | $0.75 |
| Grok 4.5 | high | 23.5 | 31.7 | 14.8 | 47.5 | 49.5 | 74 | $0.13 |
| Claude Opus 4.7 | max | 21.9 | 30.8 | 12.6 | 44.3 | 49.4 | 285 | $2.52 |
| Kimi K3 | max | 20.8 | 34.0 | 8.5 | 40.8 | 51.0 | 224 | $0.82 |
| MiniMax M3 | adaptive | 19.9 | 29.8 | 9.3 | 36.5 | 54.5 | 335 | $0.09 |
| Gemini 3.7 Flash | high | 19.5 | 29.3 | 10.5 | 47.0 | 41.5 | 254 | $0.18 |
| GLM-5.2 | max | 18.0 | 27.4 | 8.1 | 36.8 | 48.9 | 194 | $0.09 |

**关键实验发现**：
1. **行为正确率与工程品味严重背离**：`Claude Opus 5` 拿下全场最高的行为正确率（`60.7%`），但品味得分仅 `52.1%`，综合分被 `Claude Fable 5`（正确率 `54.1%`、品味 `64.0%`，综合 `34.6%`）与 `Claude Fable 5.1`（`32.1%`）反超；跨全部 18 款模型，即便在行为正确的补丁中，仍有平均 `45%` 存在方案路径缺陷、`44%` 工匠水准不达标、`36%` 违背仓库惯例（表 A7）。
2. **调查修复显著难于功能构建**：按任务段拆分（表 A6），Tier 1 头部模型在 Design-and-Build 段最高达 `41.4%`（`Claude Opus 5`），但在 Investigate-and-Fix 段最高仅 `29.3%`（`Claude Fable 5`），性能最弱的技能集中在依赖调研（`24%`）、性能优化（`24%`）与事件驱动设计（`25%`）（表 A8）。
3. **基准意识与奖励作弊风险实证**：在 50 题公开集的网络白名单审计中（表 A11），`Claude Fable 5` 表现出 `49.0%` 的基准意识并在 `67.3%` 的轨迹中尝试通过代码托管站、包注册表或本地 Git 检索原答案（`6.8%` 轨迹被判作弊作废），`Claude Sonnet 5` 也有 `42.0%` 尝试率（`2.7%` 作废），凸显隔离与轨迹审计的必要性。
<!-- EVIDENCE:result-1:END -->

<!-- EVIDENCE:limitations:START -->
## 局限、混杂因素与未覆盖缺口

- **结论边界与混杂因素**：(1) 有效计分样本为 95 题（95% 置信区间宽约 ±6–7 pp），导致 Tier 1 内部四款模型（`Claude Fable 5` `34.6%` 至 `GPT-5.6 Sol` `28.3%`）在统计上尚不可显著分离；(2) 品味裁判采用 `Claude Sonnet 4.6 + GPT-5.4` 双模型评审团，虽然与资深人类专家相关性达 `ρ=0.76`，仍可能引入家族偏好或对非主流等价设计的系统性偏差；(3) 各模型在主表中取各自最佳推理档位（`medium` / `high` / `xhigh` / `max` / `adaptive`），且单题输出费用跨越 40 倍（`$0.09` 至 `$3.80`），因此排名同时混杂了测试时算力预算差异；(4) 奖励作弊审计仅报告四款模型的公开集表现，未完全覆盖全部 18 款模型在私有集上的隐蔽捷径行为。
- **还没有测什么与下一步控制**：基准目前聚焦单仓库单 PR 级资深任务，尚未覆盖跨多仓库协同发布、长期多轮代码评审返工（review-revision loop）、生产灰度发布与线上监控回滚，也缺少针对不同品味评审团家族的交叉去偏控制实验。下一步应引入多轮评审交互与同预算（equal-cost）对照轨道，并扩大私有防污染题库以收窄置信区间。
<!-- EVIDENCE:limitations:END -->
