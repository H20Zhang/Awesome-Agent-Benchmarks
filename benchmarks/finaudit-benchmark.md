# FinAudit-Benchmark

<!-- RELEASE-REFERENCE:START -->
> **发布时最佳结果（待核验）** · `基准记录日期：2026-12-23` · [原始来源](https://github.com/robertmtolan/FinAudit-Benchmark)<br>
> <sub>尚未核验原始发布版本中可定位到模型、指标和协议的最佳成绩。不以最新榜单、单条基线或后续论文成绩代替；未知不代表零分或原作者未报告。</sub>
<!-- RELEASE-REFERENCE:END -->

<!-- NOTE-NAV:START -->
**中文** · [English](finaudit-benchmark.en.md) &nbsp;|&nbsp; [🏠 主页](../README.zh-CN.md#registry-data) · [📚 完整库](../library/README.md) · [🧭 维度速查](../library/by-facet.md) · [📊 结构化结果 JSON](../data/results/finaudit-benchmark.json)
<!-- NOTE-NAV:END -->

<!-- BENCHMARK-CARD:START -->
| 基准速览 | 信息 |
| --- | --- |
| **领域与演进阶段** | Data Agents · 🔭 前沿 (Frontier) · `2026-12-23` |
| **核心考察** | 年报真的披露了所问的数字吗？ |
| **评测维度** | `端到端分析` · `业务语义与交付` · `文档与语料库` · `网页与实时搜索` · `回答质量` · `鲁棒性与安全` · `确定性指标` |
| **原始资源** | [💻 代码](https://github.com/robertmtolan/FinAudit-Benchmark) · [📦 数据](https://huggingface.co/datasets/robertmtolan/FinAudit-Benchmark) · [🏆 榜单](https://finaudit.roberttolan.com) · [📊 结构化结果 JSON](../data/results/finaudit-benchmark.json) |
| **相关评测** | [DataAmbigBench](dataambigbench.md) · [FDABench2](fdabench2.md) · [WarehouseReliabilityBench](warehouse-reliability-bench.md) · [TML-Bench](tml-bench.md) |
<!-- BENCHMARK-CARD:END -->

<!-- BENCHMARK-SCORES:START -->
<picture>
  <source media="(prefers-color-scheme: dark)" srcset="../assets/charts/finaudit-benchmark-dark.svg" />
  <source media="(prefers-color-scheme: light)" srcset="../assets/charts/finaudit-benchmark-light.svg" />
  <img alt="FinAudit-Benchmark 主轨道成绩对比图（Verdict accuracy (%)）" src="../assets/charts/finaudit-benchmark-light.svg" width="100%" />
</picture>

<sub>Verdict accuracy (%) · 2 条已记录结果 · 2 个骨干模型 · 已记录最佳：100%（FinAudit CLI / Grok 4.7） · [模型 × 基准矩阵](../matrix/model-x-benchmark.zh-CN.md) · [方法覆盖度](../matrix/method-adoption.zh-CN.md) · [原始 JSON](../data/results/finaudit-benchmark.json)</sub>
<!-- BENCHMARK-SCORES:END -->

<!-- EVIDENCE:reading:START -->
## 核验范围

已核对所链接的评测协议和报告结果，未独立复跑。 [FinAudit v0.9.4](https://github.com/robertmtolan/FinAudit-Benchmark/blob/dfdf870ec5aa566df8bd4c6b11c1e0d0d9ea9e25/README.md)
<!-- EVIDENCE:reading:END -->

<!-- EVIDENCE:method:START -->
## 任务过程

针对同一份 SEC 文件回答两道问题。能找到依据时，需从附注中提取数字并引用原文。如果只披露了相近指标，则应说明证据不足。

同一份财报配两道题，可以控制文档难度。例如，剩余履约义务金额可能接近在手订单，但两者口径未必相同。评测检查文档是否支持问题要求的概念，另行统计给出错误结论与拒答的情况。
<!-- EVIDENCE:method:END -->

<!-- EVIDENCE:setup:START -->
## 评测设置

v0.9.4 对保存的轨迹重新评分。完整语料有 91 对问题，修订后排除 10 道标签有误或存在歧义的孪生题。八模型实验用种子 42 分层抽取 30 对，每个模型运行一次，每题最多八步。成对准确率只计两道题都保留的组合。
<!-- EVIDENCE:setup:END -->

<!-- EVIDENCE:results:START -->
## 实验结果

[Eight-model leaderboard](https://github.com/robertmtolan/FinAudit-Benchmark/blob/dfdf870ec5aa566df8bd4c6b11c1e0d0d9ea9e25/README.md) · 采用 both 条件，排除问题标签后每个模型计 54 题，所列两种配置均使用低推理强度。

| 配置 | 判定准确率（%） |
|---|---:|
| grok-4.7-low | 100.0 |
| kimi-k3-low | 98.1 |
<!-- EVIDENCE:results:END -->

<!-- EVIDENCE:limitations:START -->
## 解读边界

表中只差一道题。两者在保留完整的 24 对上都全部答对。只看完整配对会改变分母，也会漏掉这次错误。标签复核聚焦可疑题目，剩余孪生题并未全部经过独立审核。解读时应把这批重评分与单轮 Track A 及旧标签成绩分开。
<!-- EVIDENCE:limitations:END -->
