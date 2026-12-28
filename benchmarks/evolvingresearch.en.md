# EvolvingResearch Benchmark

<!-- RELEASE-REFERENCE:START -->
> [!NOTE]
> **Best at release (historical reference)** · `Initial release: 2026-12-24` · [Original source](https://arxiv.org/html/2612.41016v1)<br>
> **Kimi K3 · ReAct Harness — Overall (0–100): 78.46** (best of 5 frontier models (Q 80.82, U 83.11, P 70.44; 3-run mean 77.38±0.94)); **GLM-5.3 · ReAct Harness — Overall (0–100): 77.28** (runner-up leading Q (81.24) and Mixed (75.04), with P at 66.07)<br>
> <sub>Table 2: Full EvolvingResearch benchmark (150 multi-turn tasks, 543 turns, shared ReAct harness, DeepSeek-V4-Pro-0813 primary judge), 0–100 Overall score. <em>Primary judge DeepSeek-V4-Pro is also an evaluated model, live Serper/Jina retrieval drifts over time, and v1 covers only 5 models (no OpenAI/Gemini).</em></sub>
<!-- RELEASE-REFERENCE:END -->

<!-- NOTE-NAV:START -->
[中文](evolvingresearch.md) · **English** &nbsp;|&nbsp; [🏠 Home](../README.md#registry-rag) · [📚 Library](../library/README.en.md) · [🧭 By Facet](../library/by-facet.en.md) · [📊 Structured Results JSON](../data/results/evolvingresearch.json)
<!-- NOTE-NAV:END -->

<!-- BENCHMARK-CARD:START -->
| At a Glance | Specification |
| --- | --- |
| **Area & Stage** | RAG / Agentic Retrieval · 🔭 Frontier · `2026-12-24` |
| **Core Focus** | Multi-turn deep research benchmark (150 tasks, 543 human-reviewed turns across Deepening, Withdrawal, Direction Switching, and Mixed scenarios) scoring continuing satisfaction (Q), newly applicable satisfaction (U), and scope compliance (P) under evolving requirement graphs. |
| **Evaluation Facets** | `Reasoning-intensive retrieval` · `Iterative agentic search` · `Live and evolving corpora` · `Conversation and long histories` · `Web and live search` · `Answer quality` · `Trajectory quality` · `Robustness and safety` · `LLM judge` · `Human evaluation` |
| **Primary Artifacts** | [📄 Paper](https://arxiv.org/abs/2612.41016v1) · [💻 Code](https://github.com/zjukg/EvolvingResearch) · [📊 Results JSON](../data/results/evolvingresearch.json) · [📚 Citations: 0](https://openalex.org/W7254494035) |
| **Related Benchmarks** | [GISA](gisa.en.md) · [MERRIN](merrin.en.md) · [EvoBrowseComp](evobrowsecomp.en.md) · [DeepResearch Bench II](deepresearch-bench-ii.en.md) |
<!-- BENCHMARK-CARD:END -->

<!-- BENCHMARK-SCORES:START -->
<picture>
  <source media="(prefers-color-scheme: dark)" srcset="../assets/charts/evolvingresearch-dark.svg" />
  <source media="(prefers-color-scheme: light)" srcset="../assets/charts/evolvingresearch-light.svg" />
  <img alt="EvolvingResearch Benchmark primary-track score comparison chart (Overall (0–100))" src="../assets/charts/evolvingresearch-light.svg" width="100%" />
</picture>

<sub>Overall (0–100) · 15 recorded entries · 5 backbone models · Best recorded: 78.46 (ReAct Deep Research Harness / Kimi-K3) · [Model × Benchmark](../matrix/model-x-benchmark.md) · [Method Adoption](../matrix/method-adoption.md) · [Raw JSON](../data/results/evolvingresearch.json)</sub>
<!-- BENCHMARK-SCORES:END -->

<!-- EVIDENCE:reading:START -->
## Reading scope

Read all 7 main sections (Introduction, Related Work, Problem Formulation, Benchmark Construction, Evaluation Protocol, Experiments, Conclusion) and Appendices A–C of the primary paper covering dataset statistics Table 6, measurability rules Table 7, scope-exit example Table 8, tool environment C.1, three-judge sensitivity Table 9, three-run stability Table 10, and the 35-report / 566-item human-judge audit Table 11, and verified the official GitHub repository is accessible online. No independent experiment reproduction.

[arXiv:2612.41016v1](https://arxiv.org/html/2612.41016v1) · [Official GitHub](https://github.com/zjukg/EvolvingResearch)
<!-- EVIDENCE:reading:END -->

<!-- EVIDENCE:method:START -->
## Measurement object and construction

EvolvingResearch Benchmark measures **how well deep research agents adapt to evolving user requirements across multi-turn sessions**—testing whether an agent producing a full updated research report on every turn can retain continuing requirements, fulfill newly introduced or resumed requirements, and stop pursuing deprecated or suspended scope.

- **Requirement-graph state machine & four scenarios:** Built on top of the single-turn DRACO benchmark, each task is governed by an evolving requirement graph supporting four state transitions: `Deepen` (activate progression sub-requirements), `Switch` (enter a new direction while suspending prior scope), `Withdraw` (permanently deprecate requirements), and `Resume` (reactivate previously suspended directions) (Table 1). The finalized benchmark contains **150 multi-turn tasks and 543 human-reviewed turns** (mean 3.62 turns/task) partitioned across **Deepening (29 tasks / 72 turns)**, **Requirement withdrawal (39 / 94)**, **Direction switching (32 / 127)**, and fixed 5-turn **Mixed scenarios (50 / 250)** (Table 6), enforcing explicit per-turn measurability criteria (Table 7) and verbatim scope-exit rules (Table 8).
- **Decoupled turn-level dimensions:** Every turn is graded on three 0–100 axes: **Continuing Requirement Satisfaction (`Q`)**, **Newly Applicable Requirement Satisfaction (`U`)**, and **Scope Compliance (`P`)**, with benchmark `Overall` averaging the four scenario means equally.
- **Compared to prior benchmarks:** Unlike single-turn deep research benchmarks such as [DeepResearch Bench](deepresearch-bench.en.md), [DeepResearch Bench II](deepresearch-bench-ii.en.md), [DRBench Pro](drbench-pro.en.md), and [LiveDRBench](livedrbench.en.md), EvolvingResearch evaluates turn-by-turn requirement transitions under matched query trajectories. Its controlled single-turn vs. multi-turn ablation (Figure 3) proves that multi-turn execution (`MT`) trails single-turn execution of the same final task (`ST`) by 5.14–10.27 points, while appending the consolidated flat query on each turn (`MT+FQ`) narrows the gap to 0.50–2.25 points—showing that the bottleneck lies in requirement-state tracking rather than multi-turn length alone.
<!-- EVIDENCE:method:END -->

<!-- EVIDENCE:setup:START -->
## Protocol and fair comparison

EvolvingResearch isolates adaptation quality by fixing the agent scaffold, tool suite, context window, and predefined turn sequence across all evaluated models while auditing judge sensitivity and rerun variance.

- **Unified ReAct harness & execution rules:** Five frontier models (`Kimi K3`, `GLM-5.3`, `DeepSeek-V4-Flash-0731`, `DeepSeek-V4-Pro-0813`, and `Claude Sonnet 5`) run across all 150 tasks inside a shared ReAct harness with identical system prompts, 1M-token context limit, highest supported reasoning mode, and shared tools: Serper `web_search` (10 snippets default), Jina Reader `web_fetch` (summarized by the active model), and a 60s-per-call `python_interpreter` (Appendix C.1). Each subsequent user update is appended to the complete execution trajectory and prior reports, requiring a full report covering all currently active requirements.
- **Judge validation & rerun controls:** Primary judge `DeepSeek-V4-Pro-0813` grades every turn's content rubrics and scope-exit rules five times at temperature 0 (thinking disabled) using item-level majority vote. Appendix C.2 validates rank stability across `GPT-5.6 Luna` (Spearman 1.00 vs. primary) and `DeepSeek-V4-Flash-0731` (Spearman 0.90) (Table 9). Appendix C.3 runs three full live-web repeats for four models, showing Overall standard deviations below 1.0 point (Table 10: `Kimi K3` 77.38±0.94, `GLM-5.3` 77.11±0.15, `DeepSeek Flash` 75.48±0.75, `DeepSeek Pro` 73.30±0.48). Appendix C.4 conducts a 160.2-person-hour human audit over 35 reports (566 items, 2 raters/item), measuring 92.76% inter-annotator agreement and **86.66%** human-judge agreement (Macro-F1 0.860, Table 11).
<!-- EVIDENCE:setup:END -->

<!-- EVIDENCE:result-1:START -->
## Selected primary evidence

Table 2: Full EvolvingResearch benchmark (150 multi-turn deep-research tasks / 543 human-reviewed turns across Deepening 29/72, Requirement withdrawal 39/94, Direction switching 32/127, and Mixed 50/250), evaluated in a shared ReAct harness (Serper web_search + Jina Reader web_fetch + 60s python_interpreter, 1M context, highest reasoning setting) with primary judge DeepSeek-V4-Pro-0813 (5x temperature-0 majority vote), reporting 0–100 Overall, Continuing (Q), Newly Applicable (U), Scope Compliance (P), and per-scenario scores.

| Model | Overall | Q | U | P | Deepening | Withdrawal | Switching | Mixed |
|---|---|---|---|---|---|---|---|---|
| Kimi K3 | 78.46 | 80.82 | 83.11 | 70.44 | 81.37 | 82.47 | 75.43 | 74.57 |
| GLM-5.3 | 77.28 | 81.24 | 82.84 | 66.07 | 78.65 | 82.31 | 73.13 | 75.04 |
| DeepSeek-V4-Flash | 75.50 | 78.78 | 80.94 | 65.37 | 77.34 | 79.01 | 71.28 | 74.37 |
| DeepSeek-V4-Pro | 72.97 | 75.31 | 75.43 | 67.15 | 71.65 | 77.40 | 70.01 | 72.80 |
| Claude Sonnet 5 | 71.01 | 73.24 | 74.19 | 64.64 | 73.08 | 74.33 | 66.67 | 69.96 |

Across all five frontier models, Overall scores span **71.01–78.46**, exposing sharp, uneven deficits in requirement adaptation. First, **scope compliance (`P`) is the universal floor**: benchmark-level `P` sits at 64.64–70.44—consistently trailing `Q` (73.24–81.24) and `U` (74.19–83.11)—and collapses to **52.49–64.64** during Direction Switching and Mixed updates (Table 3), as agents carry forward deprecated or suspended sections. Second, **deepening erodes continuing obligations**: Table 4 documents absolute drops of **10.40–18.75 points** (12.46%–24.16% relative decline) on continuing criteria when follow-up depth is requested. Third, **resuming suspended directions triggers restoration regression**: Table 5 shows **12.73%–20.57%** of previously satisfied criteria become unmet again upon resumption (`Kimi K3` 12.73% up to `DeepSeek Pro` 20.57%). Leaders also split by axis: `GLM-5.3` leads `Q` (81.24) and Mixed (75.04), whereas `Kimi K3` leads `U` (83.11), `P` (70.44), and the three single-operation scenarios.

[arXiv:2612.41016v1](https://arxiv.org/html/2612.41016v1)
<!-- EVIDENCE:result-1:END -->

<!-- EVIDENCE:limitations:START -->
## Limits and next control

EvolvingResearch formalizes multi-turn requirement adaptation for deep research agents with audited rubric scoring, yet judge coupling, live-web drift, and scripted turns bound its conclusions.

- **Limitations & confounders:** Primary judge `DeepSeek-V4-Pro-0813` is also one of the five evaluated systems; while `GPT-5.6 Luna` and `DeepSeek-V4-Flash` preserve the top-3 ordering (Table 9), absolute judge shifts reach 7–10 points and Flash swaps 4th/5th place (`DeepSeek Pro` vs. `Claude Sonnet 5`). Live Serper search and Jina Reader fetching introduce temporal web drift; sampling settings differ slightly (`Claude Sonnet 5` API defaults vs. temperature 1.0 / top-p 0.95 for the other four); and only five models are evaluated in v1 (omitting OpenAI GPT-5.6/GPT-6 and Google Gemini families).
- **Remaining gap & next control:** Predefined user query sequences prevent measuring proactive clarification, ambiguous conflict resolution, incremental diff editing (rather than full report rewrites), citation factuality, or token/tool cost efficiency. Next controls should benchmark OpenAI and Gemini models within a synchronized or frozen search snapshot, pair adaptation metrics with citation-grounding audits, and report cost-accuracy Pareto frontiers.
<!-- EVIDENCE:limitations:END -->

[arXiv:2612.41016v1](https://arxiv.org/html/2612.41016v1) · [Official GitHub](https://github.com/zjukg/EvolvingResearch)
