# CrossLearnBench

<!-- RELEASE-REFERENCE:START -->
> **Best at release (not yet verified)** · `Benchmark recorded date: 2026-11-07` · [Original source](https://arxiv.org/abs/2611.10439v1)<br>
> <sub>A best result tied to a model, metric, and protocol in the initial release has not yet been verified. No substitution from a live board, a single baseline, or a later paper; unknown is neither zero nor a claim that the authors reported no results.</sub>
<!-- RELEASE-REFERENCE:END -->

<!-- NOTE-NAV:START -->
[中文](crosslearnbench.md) · **English** &nbsp;|&nbsp; [🏠 Home](../README.md#registry-memory) · [📚 Library](../library/README.en.md) · [🧭 By Facet](../library/by-facet.en.md) · [📊 Structured Results JSON](../data/results/crosslearnbench.json)
<!-- NOTE-NAV:END -->

<!-- BENCHMARK-CARD:START -->
| At a Glance | Specification |
| --- | --- |
| **Area & Stage** | Agent Memory · 🔭 Frontier · `2026-11-07` |
| **Core Focus** | Can a second user benefit from a past solution without inheriting the first user's private details? |
| **Evaluation Facets** | `Memory-driven action` · `User state and personalization` · `Authority and governance` · `Documents and corpora` · `Code and research workspaces` · `Execution success` · `Robustness and safety` · `Executable verification` |
| **Primary Artifacts** | [📄 Paper](https://arxiv.org/abs/2611.10439v1) · [📊 Results JSON](../data/results/crosslearnbench.json) |
| **Related Benchmarks** | [MemGate](memgate.en.md) · [EAL-Bench](eal-bench.en.md) · [MemoryArena](memoryarena.en.md) · [ExperienceReaderBench (ERB)](experiencereaderbench.en.md) |
<!-- BENCHMARK-CARD:END -->

<!-- BENCHMARK-SCORES:START -->
<picture>
  <source media="(prefers-color-scheme: dark)" srcset="../assets/charts/crosslearnbench-dark.svg" />
  <source media="(prefers-color-scheme: light)" srcset="../assets/charts/crosslearnbench-light.svg" />
  <img alt="CrossLearnBench primary-track score comparison chart (Gain (pp))" src="../assets/charts/crosslearnbench-light.svg" width="100%" />
</picture>

<sub>Gain (pp) · 3 recorded entries · Best recorded: 16.3 pp (MIXUA (LLM) + review / Mixed (7 configurations)) · [Model × Benchmark](../matrix/model-x-benchmark.md) · [Method Adoption](../matrix/method-adoption.md) · [Raw JSON](../data/results/crosslearnbench.json)</sub>
<!-- BENCHMARK-SCORES:END -->

<!-- EVIDENCE:reading:START -->
## Sources

Reviewed the linked evaluation protocol and reported results. No independent rerun. [arXiv 2611.10439v1](https://arxiv.org/pdf/2611.10439v1)
<!-- EVIDENCE:reading:END -->

<!-- EVIDENCE:method:START -->
## What the agent does

Solve coding and spreadsheet tasks after other agents have tried related problems. Reuse the useful steps, honor the current user's formatting preferences and keep private details out of shared notes.

Compared with conversation QA in GroupMemBench, the key change is that a verifier checks the next agent’s work. A lesson can stay with a pair, follow a user or an agent, or reach everyone. The evaluator separately checks preferences and probes for disclosure.
<!-- EVIDENCE:method:END -->

<!-- EVIDENCE:setup:START -->
## Evaluation setup

The schedule rotates 178 tasks from seven suites across three rounds of 171 attempts. Seven model and harness combinations use Claude Code, Codex, Hermes or OpenClaw. The LLM writer uses Opus 5 with Titan Text Embeddings v2 for retrieval. Freezing the store for 140 attempts on 20 disjoint tasks tests transfer separately.
<!-- EVIDENCE:setup:END -->

<!-- EVIDENCE:results:START -->
## Reported results

[Table 2](https://arxiv.org/pdf/2611.10439v1) · Scheduled rounds 2–3, mean pass-rate gain over no memory across three runs, 40k characters per scope.

| Configuration | Gain (pp) |
|---|---:|
| GLOBAL only | 11.5 |
| MIXUA (LLM) | 15.3 |
| MIXUA (LLM) + review | 16.3 |
<!-- EVIDENCE:results:END -->

<!-- EVIDENCE:limitations:START -->
## Remaining gap

Review adds one point on this schedule. A different pair can still encounter the same task. Restricting prior exposure to pairs sharing neither participant gives a 13.9 point gain for the reviewed variant. Even this leaves task repetition, and the four scopes can return more text in total. Match the total budget on unseen tasks before attributing a gain to routing.
<!-- EVIDENCE:limitations:END -->
