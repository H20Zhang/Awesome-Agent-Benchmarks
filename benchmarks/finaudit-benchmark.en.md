# FinAudit-Benchmark

<!-- RELEASE-REFERENCE:START -->
> **Best at release (not yet verified)** · `Benchmark recorded date: 2026-12-23` · [Original source](https://github.com/robertmtolan/FinAudit-Benchmark)<br>
> <sub>A best result tied to a model, metric, and protocol in the initial release has not yet been verified. No substitution from a live board, a single baseline, or a later paper; unknown is neither zero nor a claim that the authors reported no results.</sub>
<!-- RELEASE-REFERENCE:END -->

<!-- NOTE-NAV:START -->
[中文](finaudit-benchmark.md) · **English** &nbsp;|&nbsp; [🏠 Home](../README.md#registry-data) · [📚 Library](../library/README.en.md) · [🧭 By Facet](../library/by-facet.en.md) · [📊 Structured Results JSON](../data/results/finaudit-benchmark.json)
<!-- NOTE-NAV:END -->

<!-- BENCHMARK-CARD:START -->
| At a Glance | Specification |
| --- | --- |
| **Area & Stage** | Data Agents · 🔭 Frontier · `2026-12-23` |
| **Core Focus** | Can an auditor tell when a financial filing supports a specific figure? |
| **Evaluation Facets** | `End-to-end analytics` · `Business semantics and delivery` · `Documents and corpora` · `Web and live search` · `Answer quality` · `Robustness and safety` · `Deterministic metric` |
| **Primary Artifacts** | [💻 Code](https://github.com/robertmtolan/FinAudit-Benchmark) · [📦 Data](https://huggingface.co/datasets/robertmtolan/FinAudit-Benchmark) · [🏆 Leaderboard](https://finaudit.roberttolan.com) · [📊 Results JSON](../data/results/finaudit-benchmark.json) |
| **Related Benchmarks** | [DataAmbigBench](dataambigbench.en.md) · [FDABench2](fdabench2.en.md) · [WarehouseReliabilityBench](warehouse-reliability-bench.en.md) · [TML-Bench](tml-bench.en.md) |
<!-- BENCHMARK-CARD:END -->

<!-- BENCHMARK-SCORES:START -->
<picture>
  <source media="(prefers-color-scheme: dark)" srcset="../assets/charts/finaudit-benchmark-dark.svg" />
  <source media="(prefers-color-scheme: light)" srcset="../assets/charts/finaudit-benchmark-light.svg" />
  <img alt="FinAudit-Benchmark primary-track score comparison chart (Verdict accuracy (%))" src="../assets/charts/finaudit-benchmark-light.svg" width="100%" />
</picture>

<sub>Verdict accuracy (%) · 2 recorded entries · 2 backbone models · Best recorded: 100% (FinAudit CLI / Grok 4.7) · [Model × Benchmark](../matrix/model-x-benchmark.md) · [Method Adoption](../matrix/method-adoption.md) · [Raw JSON](../data/results/finaudit-benchmark.json)</sub>
<!-- BENCHMARK-SCORES:END -->

<!-- EVIDENCE:reading:START -->
## Sources

Reviewed the linked evaluation protocol and reported results. No independent rerun. [FinAudit v0.9.4](https://github.com/robertmtolan/FinAudit-Benchmark/blob/dfdf870ec5aa566df8bd4c6b11c1e0d0d9ea9e25/README.md)
<!-- EVIDENCE:reading:END -->

<!-- EVIDENCE:method:START -->
## What the agent does

Read two questions about the same SEC filing. Find and cite a footnote for the supported figure, and abstain when the filing gives only a related measure.

Pairing questions within a filing controls for document difficulty. For example, an amount for remaining performance obligations can resemble backlog. The audit checks whether the requested concept is supported, and tracks confident errors separately from abstentions.
<!-- EVIDENCE:method:END -->

<!-- EVIDENCE:setup:START -->
## Evaluation setup

The v0.9.4 regrade reuses saved trajectories. The corpus has 91 pairs and excludes ten ambiguous or mislabeled twins. The eight-model experiment sampled 30 pairs with seed 42, one run per model and a maximum of eight steps. Only intact pairs enter joint accuracy.
<!-- EVIDENCE:setup:END -->

<!-- EVIDENCE:results:START -->
## Reported results

[Eight-model leaderboard](https://github.com/robertmtolan/FinAudit-Benchmark/blob/dfdf870ec5aa566df8bd4c6b11c1e0d0d9ea9e25/README.md) · Both condition, 54 scored items per model after exclusions, low effort for the two configurations shown.

| Configuration | Verdict accuracy (%) |
|---|---:|
| grok-4.7-low | 100.0 |
| kimi-k3-low | 98.1 |
<!-- EVIDENCE:results:END -->

<!-- EVIDENCE:limitations:START -->
## What the scores leave open

The difference is one verdict. Both systems solve all 24 complete pairs. Selecting only complete pairs changes the denominator and hides that miss. The audit targeted suspect labels and did not independently certify all remaining twins. Keep these results separate from single-turn Track A and the original labels.
<!-- EVIDENCE:limitations:END -->
