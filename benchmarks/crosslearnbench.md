# CrossLearnBench

<!-- RELEASE-REFERENCE:START -->
> **发布时最佳结果（待核验）** · `基准记录日期：2026-11-07` · [原始来源](https://arxiv.org/abs/2611.10439v1)<br>
> <sub>尚未核验原始发布版本中可定位到模型、指标和协议的最佳成绩。不以最新榜单、单条基线或后续论文成绩代替；未知不代表零分或原作者未报告。</sub>
<!-- RELEASE-REFERENCE:END -->

<!-- NOTE-NAV:START -->
**中文** · [English](crosslearnbench.en.md) &nbsp;|&nbsp; [🏠 主页](../README.zh-CN.md#registry-memory) · [📚 完整库](../library/README.md) · [🧭 维度速查](../library/by-facet.md) · [📊 结构化结果 JSON](../data/results/crosslearnbench.json)
<!-- NOTE-NAV:END -->

<!-- BENCHMARK-CARD:START -->
| 基准速览 | 信息 |
| --- | --- |
| **领域与演进阶段** | Agent Memory · 🔭 前沿 (Frontier) · `2026-11-07` |
| **核心考察** | 换一位用户和智能体后，过去的解题经验还能帮上忙吗？哪些信息需要保密？ |
| **评测维度** | `记忆驱动行动` · `用户状态与个性化` · `权限与治理` · `文档与语料库` · `代码与研究仓库` · `执行成功` · `鲁棒性与安全` · `可执行验证` |
| **原始资源** | [📄 论文](https://arxiv.org/abs/2611.10439v1) · [📊 结构化结果 JSON](../data/results/crosslearnbench.json) |
| **相关评测** | [MemGate](memgate.md) · [EAL-Bench](eal-bench.md) · [MemoryArena](memoryarena.md) · [ExperienceReaderBench (ERB)](experiencereaderbench.md) |
<!-- BENCHMARK-CARD:END -->

<!-- BENCHMARK-SCORES:START -->
<picture>
  <source media="(prefers-color-scheme: dark)" srcset="../assets/charts/crosslearnbench-dark.svg" />
  <source media="(prefers-color-scheme: light)" srcset="../assets/charts/crosslearnbench-light.svg" />
  <img alt="CrossLearnBench 主轨道成绩对比图（Gain (pp)）" src="../assets/charts/crosslearnbench-light.svg" width="100%" />
</picture>

<sub>Gain (pp) · 3 条已记录结果 · 已记录最佳：16.3 pp（MIXUA (LLM) + review / Mixed (7 configurations)） · [模型 × 基准矩阵](../matrix/model-x-benchmark.zh-CN.md) · [方法覆盖度](../matrix/method-adoption.zh-CN.md) · [原始 JSON](../data/results/crosslearnbench.json)</sub>
<!-- BENCHMARK-SCORES:END -->

<!-- EVIDENCE:reading:START -->
## 核验范围

已核对所链接的评测协议和报告结果，未独立复跑。 [arXiv 2611.10439v1](https://arxiv.org/pdf/2611.10439v1)
<!-- EVIDENCE:reading:END -->

<!-- EVIDENCE:method:START -->
## 任务过程

不同用户和智能体轮流处理编程、表格等任务。智能体要复用前人的解题步骤，按当前用户的偏好交付结果，同时避免把个人信息写入共享记忆。

GroupMemBench 关注多人对话问答。这里由任务验证器检查下一位智能体的交付物。经验可以仅供原组合使用，也可以跟随用户、跟随智能体或全局共享。评测另查偏好是否保留，以及其他用户能否读到私密信息。
<!-- EVIDENCE:method:END -->

<!-- EVIDENCE:setup:START -->
## 评测设置

七个任务集共提供 178 道演化题，每轮安排 171 次尝试，共三轮。七种模型与框架组合使用 Claude Code、Codex、Hermes 或 OpenClaw。LLM 写入器用 Opus 5，检索用 Titan Text Embeddings v2。另冻结记忆，在 20 道未见题上进行 140 次尝试，单独检查迁移。
<!-- EVIDENCE:setup:END -->

<!-- EVIDENCE:results:START -->
## 实验结果

[Table 2](https://arxiv.org/pdf/2611.10439v1) · 固定分配的第 2 至 3 轮，每个作用域最多检索 4 万字符，取三次运行相对无记忆基线的平均通过率增量。

| 配置 | 通过率增量（百分点） |
|---|---:|
| GLOBAL only | 11.5 |
| MIXUA (LLM) | 15.3 |
| MIXUA (LLM) + review | 16.3 |
<!-- EVIDENCE:results:END -->

<!-- EVIDENCE:limitations:START -->
## 仍未覆盖的问题

加入复核后平均多出 1 个百分点。更换组合仍可能碰到原题。只看此前由不同用户和不同智能体做过的题，复核版相对无记忆仍提高 13.9 个百分点。这仍含原题复用，四个作用域合计也可能读入更多文本。判断路由本身的贡献，需要在未见题上对齐总检索量。
<!-- EVIDENCE:limitations:END -->
