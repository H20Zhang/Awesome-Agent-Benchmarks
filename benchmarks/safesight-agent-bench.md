# SafeSight Agent Bench

<!-- RELEASE-REFERENCE:START -->
> **发布时最佳结果（待核验）** · `基准记录日期：2026-12-27` · [原始来源](https://github.com/safesightanalytics/safesight-agent)<br>
> <sub>尚未核验原始发布版本中可定位到模型、指标和协议的最佳成绩。不以最新榜单、单条基线或后续论文成绩代替；未知不代表零分或原作者未报告。</sub>
<!-- RELEASE-REFERENCE:END -->

<!-- NOTE-NAV:START -->
**中文** · [English](safesight-agent-bench.en.md) &nbsp;|&nbsp; [🏠 主页](../README.zh-CN.md#registry-tool) · [📚 完整库](../library/README.md) · [🧭 维度速查](../library/by-facet.md) · [📊 结构化结果 JSON](../data/results/safesight-agent-bench.json)
<!-- NOTE-NAV:END -->

<!-- BENCHMARK-CARD:START -->
| 基准速览 | 信息 |
| --- | --- |
| **领域与演进阶段** | Tool-Use & Enterprise Workflows · 🔭 前沿 (Frontier) · `2026-12-27` |
| **核心考察** | 能否把分散的公开记录整理成准确的结构化答案？ |
| **评测维度** | `函数与 API 调用` · `多步 API 组合编程` · `文档与语料库` · `多源与异构数据` · `回答质量` · `执行成功` · `确定性指标` |
| **原始资源** | [💻 代码](https://github.com/safesightanalytics/safesight-agent) · [📦 数据](https://huggingface.co/datasets/safesightanalytics/safesight-agent-bench) · [🏆 榜单](https://huggingface.co/spaces/safesightanalytics/safesight-agent-bench-leaderboard) · [📊 结构化结果 JSON](../data/results/safesight-agent-bench.json) |
| **相关评测** | [MCP-Universe](mcp-universe.md) · [ComplexFuncBench](complexfuncbench.md) · [MCP-Bench](mcp-bench.md) · [AppWorld](appworld.md) |
<!-- BENCHMARK-CARD:END -->

<!-- BENCHMARK-SCORES:START -->
<picture>
  <source media="(prefers-color-scheme: dark)" srcset="../assets/charts/safesight-agent-bench-dark.svg" />
  <source media="(prefers-color-scheme: light)" srcset="../assets/charts/safesight-agent-bench-light.svg" />
  <img alt="SafeSight Agent Bench 主轨道成绩对比图（Accuracy (%)）" src="../assets/charts/safesight-agent-bench-light.svg" width="100%" />
</picture>

<sub>Accuracy (%) · 2 条已记录结果 · 2 个骨干模型 · 已记录最佳：96.25%（safesight-agent 0.1.0 / Gemini 3.8 Flash） · [模型 × 基准矩阵](../matrix/model-x-benchmark.zh-CN.md) · [方法覆盖度](../matrix/method-adoption.zh-CN.md) · [原始 JSON](../data/results/safesight-agent-bench.json)</sub>
<!-- BENCHMARK-SCORES:END -->

<!-- EVIDENCE:reading:START -->
## 核验范围

已核对所链接的评测协议和报告结果，未独立复跑。 [safesight-agent 0.1.0](https://github.com/safesightanalytics/safesight-agent/blob/2768354872f00739f26eb691f4cf2c95ecf41ad6/docs/leaderboards-report.md)
<!-- EVIDENCE:reading:END -->

<!-- EVIDENCE:method:START -->
## 任务过程

调用工具查找监管文件或公开目录条目，匹配不同记录，计算指定的数量、比率或日期差，并按要求逐字段返回答案。

例如，题目要求比较两家公司提交年报的先后和相差天数。智能体要先找到两份正确的报告，再计算日期差。评分器按题型使用规范化字符串、数值容差、集合 F1 或逐字段核验。若达到上限或因错误终止，则按空答案计分。
<!-- EVIDENCE:method:END -->

<!-- EVIDENCE:setup:START -->
## 评测设置

公开开发集含 60 题，保留测试集含 400 题，覆盖 SEC EDGAR 和 NVD/CISA KEV 公开记录。十类任务各贡献 40 道测试题，中等和困难题各占一半。准确率按整题通过数计算，与允许部分得分的平均分分开报告。
<!-- EVIDENCE:setup:END -->

<!-- EVIDENCE:results:START -->
## 实验结果

[SafeSight Agent Bench (SEC/CVE tool use)](https://github.com/safesightanalytics/safesight-agent/blob/2768354872f00739f26eb691f4cf2c95ecf41ad6/docs/leaderboards-report.md) · 保留测试集共 400 题，每题最多 12 步，使用 0.1.0 版框架。

| 配置 | 准确率（%） |
|---|---:|
| gemini-3.8-flash | 96.25 |
| gemini-3.5-flash-lite | 92.50 |
<!-- EVIDENCE:results:END -->

<!-- EVIDENCE:limitations:START -->
## 解读边界

Flash 通过 385 题，Flash-Lite 通过 370 题，平均步数分别为 4.29 和 3.01。相同步数上限下实际成本仍有差别。两者都容易在申报日期比较上出错，总分接近满分时更值得查看分项错误。数据来源集中，工具多样性低于 ToolBench。
<!-- EVIDENCE:limitations:END -->
