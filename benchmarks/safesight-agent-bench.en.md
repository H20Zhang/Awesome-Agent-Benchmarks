# SafeSight Agent Bench

<!-- RELEASE-REFERENCE:START -->
> **Best at release (not yet verified)** · `Benchmark recorded date: 2026-12-27` · [Original source](https://github.com/safesightanalytics/safesight-agent)<br>
> <sub>A best result tied to a model, metric, and protocol in the initial release has not yet been verified. No substitution from a live board, a single baseline, or a later paper; unknown is neither zero nor a claim that the authors reported no results.</sub>
<!-- RELEASE-REFERENCE:END -->

<!-- NOTE-NAV:START -->
[中文](safesight-agent-bench.md) · **English** &nbsp;|&nbsp; [🏠 Home](../README.md#registry-tool) · [📚 Library](../library/README.en.md) · [🧭 By Facet](../library/by-facet.en.md) · [📊 Structured Results JSON](../data/results/safesight-agent-bench.json)
<!-- NOTE-NAV:END -->

<!-- BENCHMARK-CARD:START -->
| At a Glance | Specification |
| --- | --- |
| **Area & Stage** | Tool-Use & Enterprise Workflows · 🔭 Frontier · `2026-12-27` |
| **Core Focus** | Can an agent combine public records into a precise structured answer? |
| **Evaluation Facets** | `Function and API calling` · `Multi-step API composition` · `Documents and corpora` · `Multi-source and heterogeneous data` · `Answer quality` · `Execution success` · `Deterministic metric` |
| **Primary Artifacts** | [💻 Code](https://github.com/safesightanalytics/safesight-agent) · [📦 Data](https://huggingface.co/datasets/safesightanalytics/safesight-agent-bench) · [🏆 Leaderboard](https://huggingface.co/spaces/safesightanalytics/safesight-agent-bench-leaderboard) · [📊 Results JSON](../data/results/safesight-agent-bench.json) |
| **Related Benchmarks** | [MCP-Universe](mcp-universe.en.md) · [ComplexFuncBench](complexfuncbench.en.md) · [MCP-Bench](mcp-bench.en.md) · [AppWorld](appworld.en.md) |
<!-- BENCHMARK-CARD:END -->

<!-- BENCHMARK-SCORES:START -->
<picture>
  <source media="(prefers-color-scheme: dark)" srcset="../assets/charts/safesight-agent-bench-dark.svg" />
  <source media="(prefers-color-scheme: light)" srcset="../assets/charts/safesight-agent-bench-light.svg" />
  <img alt="SafeSight Agent Bench primary-track score comparison chart (Accuracy (%))" src="../assets/charts/safesight-agent-bench-light.svg" width="100%" />
</picture>

<sub>Accuracy (%) · 2 recorded entries · 2 backbone models · Best recorded: 96.25% (safesight-agent 0.1.0 / Gemini 3.8 Flash) · [Model × Benchmark](../matrix/model-x-benchmark.md) · [Method Adoption](../matrix/method-adoption.md) · [Raw JSON](../data/results/safesight-agent-bench.json)</sub>
<!-- BENCHMARK-SCORES:END -->

<!-- EVIDENCE:reading:START -->
## Sources

Reviewed the linked evaluation protocol and reported results. No independent rerun. [safesight-agent 0.1.0](https://github.com/safesightanalytics/safesight-agent/blob/2768354872f00739f26eb691f4cf2c95ecf41ad6/docs/leaderboards-report.md)
<!-- EVIDENCE:reading:END -->

<!-- EVIDENCE:method:START -->
## What the agent does

Use tools to look up public filings or catalog entries, match records and compute a requested count, ratio or date difference. Return each field in the specified format.

A filing question might ask which of two issuers filed first and by how many days. The agent must identify both reports before subtracting dates. The grader uses normalized strings, numeric tolerances, set F1 or field checks. A timeout or tool error ending the run yields an empty prediction.
<!-- EVIDENCE:method:END -->

<!-- EVIDENCE:setup:START -->
## Evaluation setup

There are 60 public development tasks and 400 held-out tasks across SEC EDGAR and NVD/CISA KEV records. Each of ten families contributes 40 test tasks. Medium and hard tasks are equally represented. Accuracy counts passed tasks, independently of the average partial score.
<!-- EVIDENCE:setup:END -->

<!-- EVIDENCE:results:START -->
## Reported results

[SafeSight Agent Bench (SEC/CVE tool use)](https://github.com/safesightanalytics/safesight-agent/blob/2768354872f00739f26eb691f4cf2c95ecf41ad6/docs/leaderboards-report.md) · Held-out test, 400 tasks, 12 steps with harness 0.1.0.

| Configuration | Accuracy (%) |
|---|---:|
| gemini-3.8-flash | 96.25 |
| gemini-3.5-flash-lite | 92.50 |
<!-- EVIDENCE:results:END -->

<!-- EVIDENCE:limitations:START -->
## What the scores leave open

Flash passed 385 tasks against 370 for Flash-Lite but averaged 4.29 steps against 3.01. The common cap permits different costs. Both struggle with filing dates, so inspecting family errors is useful near the ceiling. These two sources cover a small fraction of the API variety in ToolBench.
<!-- EVIDENCE:limitations:END -->
