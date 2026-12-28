# ExperienceReaderBench (ERB)

<!-- RELEASE-REFERENCE:START -->
> [!NOTE]
> **Best at release (historical reference)** · `Initial release: 2026-12-10` · [Original source](https://arxiv.org/html/2612.16090v1)<br>
> **Team Summary (default) · Claude Fable 5.2 — Pair Accuracy (%): 62.8%** (best of 14 models at default effort (65.6% xhigh; GPT-6.2 Astra 62.5%/63.5%; no-memory <=4.2%)); **Team Principles (default) · GPT-6.2 Astra — Pair Accuracy (%): 75.5%** (best Team Principles at default effort (82.6% xhigh; curated Local Cases 90.6%/95.6%))<br>
> <sub>Appendix Table 16: Full ERB 384 counterfactual pairs (14 models at default reasoning effort, deterministic action-exact match) on released Team Summary and Team Principles (%). <em>Synthetic single-step English items exclude retrieval and multi-turn rollout drift, construction filtered guessable items via GPT-5.2, and v1 publishes SHA-256 digests without an external repo URL yet.</em></sub>
<!-- RELEASE-REFERENCE:END -->

<!-- NOTE-NAV:START -->
[中文](experiencereaderbench.md) · **English** &nbsp;|&nbsp; [🏠 Home](../README.md#registry-memory) · [📚 Library](../library/README.en.md) · [🧭 By Facet](../library/by-facet.en.md) · [📊 Structured Results JSON](../data/results/experiencereaderbench.json)
<!-- NOTE-NAV:END -->

<!-- BENCHMARK-CARD:START -->
| At a Glance | Specification |
| --- | --- |
| **Area & Stage** | Agent Memory · 🔭 Frontier · `2026-12-10` |
| **Core Focus** | Counterfactual single-step benchmark (384 pairs, 3,840 released inputs across 128 fictional teams in 8 service domains) isolating whether LLMs can infer and apply supplied experience across cases, explicit rules, principles, and team summaries; no model exceeds 65.6% on Team Summary. |
| **Evaluation Facets** | `Long-term recall` · `Structured memory` · `Memory-driven action` · `User state and personalization` · `Documents and corpora` · `Offline execution traces` · `Answer quality` · `Execution success` · `Deterministic metric` |
| **Primary Artifacts** | [📄 Paper](https://arxiv.org/abs/2612.16090v1) · [📊 Results JSON](../data/results/experiencereaderbench.json) · [📚 Citations: 0](https://openalex.org/W7250277600) |
| **Related Benchmarks** | [DC-Bench](dc-bench.en.md) · [LifeTrail](lifetrail.en.md) · [PantryBenchGen](pantrybenchgen.en.md) · [MEMPROBE](memprobe.en.md) |
<!-- BENCHMARK-CARD:END -->

<!-- BENCHMARK-SCORES:START -->
<picture>
  <source media="(prefers-color-scheme: dark)" srcset="../assets/charts/experiencereaderbench-dark.svg" />
  <source media="(prefers-color-scheme: light)" srcset="../assets/charts/experiencereaderbench-light.svg" />
  <img alt="ExperienceReaderBench (ERB) primary-track score comparison chart (Pair Accuracy (%))" src="../assets/charts/experiencereaderbench-light.svg" width="100%" />
</picture>

<sub>Pair Accuracy (%) · 52 recorded entries · 14 backbone models · Best recorded: 62.8% (Team Summary (default) / Claude Fable 5.2) · [Model × Benchmark](../matrix/model-x-benchmark.md) · [Method Adoption](../matrix/method-adoption.md) · [Raw JSON](../data/results/experiencereaderbench.json)</sub>
<!-- BENCHMARK-SCORES:END -->

<!-- EVIDENCE:reading:START -->
## Reading scope

Read all main sections (Introduction, Related Work, Task and Benchmark, Does ERB Measure Reading?, Experimental Setup, Results, Discussion, Conclusion, and Limitations) and Appendices A–E of the primary paper covering memory-form Tables 1–2, 8-domain 128-team Table 3, two-hop deletion Table 4, form-vs-rule Table 5, source-framing Table 6, human-audit Table 8, release SHA-256 Appendix D, and 14-model full released-condition Tables 16/19. No independent experiment reproduction; v1 publishes dataset SHA-256 digests without an external repository URL yet.

[arXiv:2612.16090v1](https://arxiv.org/html/2612.16090v1)
<!-- EVIDENCE:reading:END -->

<!-- EVIDENCE:method:START -->
## Measurement object and construction

ExperienceReaderBench (ERB, Microsoft & SJTU) measures **experience reading — whether an LLM can infer and apply a team's local operational rule from already-supplied experience to choose the exact next agent action**, holding the decision scene and gold answer constant while varying only memory form (cases, explicit rules, facts & principles, or team summaries) and source framing.

- **384 counterfactual pairs across 8 domains and 128 fictional teams:** ERB spans 8 service domains (Airline, Business, Game, Outdoors, Retail, Sports, Telecom, Travel) × 4 operational topics × 4 independent teams = **128 fictional teams** (32 dev / 96 test), defining **384 hidden local rules** across three action families (`Stop`, `Transfer`, `Write`) and 12 cue archetypes (32 pairs each), 396 tool rules, and **2,163 library episodes** (median 91 words, styled as shift logs, QA reviews, and handoff notes). Each pair presents two situations differing in one or two cue lines (e.g., traveler vs. relayed colleague request; 192 `Direct` and 192 two-hop `Indirect` pairs) requiring different action-exact outputs (decision `Ask`/`Read`/`Write`/`Transfer`/`Stop`, tool name, and arguments) on both states to earn credit. Five released conditions total **3,840 inputs**: `None`, `Local Cases`, `Local Cases + Distractors`, `Team Principles`, and `Team Summary` (plus `Local Rules`, `Bare Rules`, `Team Cases`, and `Team Rules` analysis conditions).
- **Compared to prior benchmarks:** Unlike end-to-end memory-and-action suites ([Mem2ActBench](mem2actbench.en.md), [MemoryArena](memoryarena.en.md), [InMind](inmind.en.md)) that conflate memory writing, retrieval, and reading, or policy-following benchmarks that hand models stated rules directly, ERB supplies audited experience directly and varies its representation on identical items, backed by two external annotators (100.0% gold acceptance on 96 sampled pairs, 95.1% on all 384 explicit rules).
<!-- EVIDENCE:method:END -->

<!-- EVIDENCE:setup:START -->
## Protocol and fair comparison

ERB requires no live environment or LLM judge — each input is one deterministic JSON call scored by action-exact match — and embeds four built-in validity controls to rule out prior-knowledge shortcuts.

- **Fourteen models across reasoning efforts:** The benchmark evaluates 14 proprietary and open models: 8 API models (`GPT-6.2 Astra`, `GPT-6.2 Sol`, `Gemini 4 Carbon`, `Grok 4.7`, `Kimi K3.1 Pro`, `DeepSeek V4.1 Flash`, `Grok 4.6`, `GPT-5.2`) across low/minimal, default, and highest (`xhigh`/`max`) reasoning efforts at temperature 1; 3 open vLLM models (`Qwen3.5-27B`, `Qwen3.5-9B`, `Hy4`) with thinking on and off; plus `Claude Fable 5.2`, `Claude Opus 5.5`, and `GPT-6 Luna` across all five released conditions. All runs share one prompt, schema, deterministic grader, and team-clustered 95% bootstrap intervals.
- **Four built-in validity checks:** (1) **No-memory floor:** no run at any reasoning effort exceeds **4.2%** pair accuracy without memory (models output the same default action on both states in 80%–96% of pairs); (2) **Two-hop ablation** (Table 4): removing either cue-condition or condition-handling episodes on the 192 Indirect pairs slashes frontier accuracy from 82%–93% to 19%–44%, and removing both returns scores to 0%–3.6%; (3) **Irrelevant-edit invariance:** renaming entities, re-keying IDs, or reversing fact order leaves frontier models stable; and (4) **Source-label framing** (Table 6): labeling an identical `Local Bare Rule` as verified team policy rather than a teammate's past experience shifts pair accuracy by up to **+19.8 pp** (`DeepSeek V4.1 Flash`) and **+18.8 pp** (`GPT-6.2 Astra`).
<!-- EVIDENCE:setup:END -->

<!-- EVIDENCE:result-1:START -->
## Selected primary evidence

Appendix Table 16: All 14 evaluated models at default reasoning effort (default thinking enabled for Qwen3.5 and Hy4) across all five released ExperienceReaderBench (ERB) conditions (384 counterfactual pairs × 5 conditions = 3,840 deterministic single-step inputs), reporting action-exact Pair accuracy (%) requiring exact decision, tool, and argument match on both states.

| Model | None (%) | Local Cases (%) | Local Cases + Distractors (%) | Team Principles (%) | Team Summary (%) |
|---|---|---|---|---|---|
| Claude Fable 5.2 | 2.9 | 91.4 | 93.0 | 73.7 | 62.8 |
| GPT-6.2 Astra | 3.1 | 90.6 | 90.6 | 75.5 | 62.5 |
| Grok 4.7 | 1.6 | 85.4 | 88.3 | 59.4 | 61.2 |
| Kimi K3.1 Pro | 2.1 | 86.2 | 85.2 | 61.2 | 59.4 |
| GPT-6.2 Sol | 3.1 | 85.9 | 85.2 | 69.0 | 59.1 |
| Gemini 4 Carbon | 1.0 | 88.0 | 83.3 | 62.5 | 57.0 |
| Hy4 | 1.6 | 77.1 | 63.8 | 57.6 | 57.0 |
| Grok 4.6 | 1.8 | 80.5 | 78.4 | 56.5 | 54.4 |
| GPT-6 Luna | 1.8 | 59.4 | 60.9 | 49.7 | 48.7 |
| Claude Opus 5.5 | 2.3 | 83.3 | 82.8 | 64.8 | 48.4 |
| Qwen3.5-27B | 1.6 | 60.7 | 54.2 | 31.0 | 40.1 |
| GPT-5.2 | 0.8 | 34.6 | 28.1 | 25.5 | 36.5 |
| Qwen3.5-9B | 2.6 | 53.9 | 51.0 | 30.2 | 35.4 |
| DeepSeek V4.1 Flash | 2.3 | 32.6 | 29.7 | 17.4 | 26.8 |

Table 5 and Appendix Table 16 show that realistic deployed memory forms remain far from solved. First, **team-level memory representations sit firmly in the frontier regime**: even at `xhigh`/`max` reasoning effort, no model exceeds **65.6%** on `Team Summary` (`Claude Fable 5.2` xhigh; **62.8%** default, `GPT-6.2 Astra` **62.5%** default) or **82.6%** on `Team Principles` (`GPT-6.2 Astra` xhigh; **75.5%** default). Second, **following an explicit rule does not imply inferring it from experience** (Table 5): `GPT-5.2` solves **78.9%** with `Local Rules` yet drops to **34.6%** with `Local Cases` (32.3% at `xhigh`), and seven models clustered at 86.2%–95.3% on `Local Rules` spread across 35.4%–73.4% on `Local Principles` (a composition cost of `-15.9` to `-54.4` pp). Third, **optimal memory format depends on the reading model**: while curated `Local Cases` reach 85%–95.6% for top models, `Claude` and `GPT-6.2` families outperform `Team Summary` by +9.9 to +19.0 pp using `Team Principles`, whereas smaller models (`Qwen3.5`, `GPT-5.2`) do better with summaries.

[arXiv:2612.16090v1](https://arxiv.org/html/2612.16090v1)
<!-- EVIDENCE:result-1:END -->

<!-- EVIDENCE:limitations:START -->
## Limits and next control

ExperienceReaderBench isolates experience reading cleanly with zero environment overhead, yet synthetic single-step items, single-model filtering during construction, and an unlinked dataset archive bound interpretation.

- **Limitations & confounders:** ERB is English text-only and single-step, omitting compounding multi-turn trajectory errors; teams and 2,163 episodes were LLM-drafted under structured specs and iteratively revised, leaving them cleaner than real enterprise logs. Gold labels come from specification authoring and human verification rather than an executable rule interpreter. Construction filtered guessable pairs against `GPT-5.2`, partially depressing its no-memory baseline (independently bounded by the other 13 models). External review (Table 8) also notes that distilled team summary cards are only deemed sufficient by both raters on 61.0% of a 77-pair hard subset, reflecting inherent distillation loss. Finally, while Appendix D publishes SHA-256 digests for `test.jsonl` and `item_metadata.jsonl`, v1 does not yet include a clickable external GitHub/HuggingFace repository URL.
- **Remaining gap & next control:** ERB isolates reading with pre-selected experience and therefore cannot predict full end-to-end retrieval-plus-execution gains alone (Appendix C illustrates end-to-end oracle rules on only two models). Next controls should verify the public data/evaluator download URL, add executable verifiers for computable cues, and correlate ERB reading profiles with end-to-end multi-turn memory-agent gains across many models.
<!-- EVIDENCE:limitations:END -->

[arXiv:2612.16090v1](https://arxiv.org/html/2612.16090v1)
