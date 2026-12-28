# Rashomon Recall (LSREP)

<!-- RELEASE-REFERENCE:START -->
> [!NOTE]
> **Best at release (historical reference)** · `Initial release: 2026-12-21` · [Original source](https://arxiv.org/html/2612.34986v1)<br>
> **ICE (own budget) · Qwen4-35B-A3B — Exact Accuracy (%): 60.1%** (best on six real users (31.5K tokens; 49.5% at 2K, +17.4 pp over 2K vector search 31.8%)); **Plain vector search (own budget) · Qwen4-35B-A3B — Exact Accuracy (%): 47.4%** (dated single-message vector search (ahead of A-Mem 42.4%, Mem0 30.7%, Graphiti 16.1%))<br>
> <sub>Table 2: LSREP six real WildChat histories (1,390 checkpoint queries, Qwen4-35B-A3B answerer, GLM-5.3 Flash judge, Gemma 4 E4B shared local writer), exact accuracy (%). <em>Same author built ICE and LSREP, the six WildChat histories were rule-selected rather than random, and A-Mem/Mem0/Graphiti used local Gemma 4 E4B writers and smaller default embedders.</em></sub>
<!-- RELEASE-REFERENCE:END -->

<!-- NOTE-NAV:START -->
[中文](rashomon-recall.md) · **English** &nbsp;|&nbsp; [🏠 Home](../README.md#registry-memory) · [📚 Library](../library/README.en.md) · [🧭 By Facet](../library/by-facet.en.md) · [📊 Structured Results JSON](../data/results/rashomon-recall.json)
<!-- NOTE-NAV:END -->

<!-- BENCHMARK-CARD:START -->
| At a Glance | Specification |
| --- | --- |
| **Area & Stage** | Agent Memory · 🔭 Frontier · `2026-12-21` |
| **Core Focus** | Longitudinal state-replay conversational memory benchmark (19 histories including 6 releasable >256K-token real WildChat user logs with 1,390 checkpoint queries) exposing cross-benchmark verdict flips driven by assistant-reply share and showing a 60.1% ceiling on real long chats. |
| **Evaluation Facets** | `Long-term recall` · `State update` · `Structured memory` · `Lifecycle integrity` · `Conversation and long histories` · `Offline execution traces` · `Answer quality` · `Retrieval quality` · `Efficiency and cost` · `Deterministic metric` · `LLM judge` |
| **Primary Artifacts** | [📄 Paper](https://arxiv.org/abs/2612.34986v1) · [💻 Code](https://github.com/Deepnar/ice-research) · [📊 Results JSON](../data/results/rashomon-recall.json) · [📚 Citations: 0](https://openalex.org/W7253985565) |
| **Related Benchmarks** | [HEAMS](heams.en.md) · [Beyond Recall](beyond-recall.en.md) · [DRM-Bench](drm-bench.en.md) · [Revision-Ready Memory](revision-ready-memory.en.md) |
<!-- BENCHMARK-CARD:END -->

<!-- BENCHMARK-SCORES:START -->
<picture>
  <source media="(prefers-color-scheme: dark)" srcset="../assets/charts/rashomon-recall-dark.svg" />
  <source media="(prefers-color-scheme: light)" srcset="../assets/charts/rashomon-recall-light.svg" />
  <img alt="Rashomon Recall (LSREP) primary-track score comparison chart (Exact Accuracy (%))" src="../assets/charts/rashomon-recall-light.svg" width="100%" />
</picture>

<sub>Exact Accuracy (%) · 14 recorded entries · 2 backbone models · Best recorded: 60.1% (ICE (own budget) / Qwen4-35B-A3B) · [Model × Benchmark](../matrix/model-x-benchmark.md) · [Method Adoption](../matrix/method-adoption.md) · [Raw JSON](../data/results/rashomon-recall.json)</sub>
<!-- BENCHMARK-SCORES:END -->

<!-- EVIDENCE:reading:START -->
## Reading scope

Read all main sections (Introduction, Related work, The memories under test, LSREP, Who wins depends on the test, Why the verdict moves, Which parts earn their place, Can the numbers be trusted?, What to build first, Limitations, Conclusion) and Appendices A–M of the primary paper covering seven-test reversal Table 1, six-real-people five-memory Table 2, speaker-attribution Table 3, ICE architecture Tables B.2–B.5, and question-type Table D.6, and verified the official GitHub repository is reachable online (HTTP 200). No independent experiment reproduction.

[arXiv:2612.34986v1](https://arxiv.org/html/2612.34986v1) · [Official GitHub](https://github.com/Deepnar/ice-research)
<!-- EVIDENCE:reading:END -->

<!-- EVIDENCE:method:START -->
## Measurement object and construction

Rashomon Recall (full-scale **LSREP** — Longitudinal State-Replay Evaluation Protocol) measures **longitudinal conversational memory under realistic state replay and cross-benchmark verdict sensitivity**, replaying multi-month histories turn by turn into live memory stores and re-asking questions at four evolving checkpoints against time-valid keys to test whether architecture or benchmark design drives who wins.

- **Longitudinal state replay & 19 multi-source histories:** Rather than scoring static end-of-chat snapshots, LSREP streams recorded turns through each system's live write/decay loop, freezes the store at 25%, 50%, 75%, and 100% checkpoints, and grades answers against the key valid at that exact moment (treating outdated facts stated as current as wrong). The full suite spans **19 histories**: 8 planned synthetic histories (`S1–S7`, `S9`; 2,397 asks), 5 private author histories (752 asks), and **6 releasable real WildChat user histories** (4,319 turns total, each >256K tokens, **1,390 checkpoint asks** across 10 question types including facts, procedures, time, multi-fact synthesis, messy wording, threads over time, counting, preferences, changed facts, and never-said abstention). Keys are extracted by consensus of two non-answering/non-judging LLM families and cite exact source turns and speakers, enabling model-free `Evidence Found` auditing.
- **Compared to prior benchmarks:** Unlike synthetic or user-utterance-skewed benchmarks such as [LoCoMo](locomo.en.md) (no assistant replies), [LongMemEval](longmemeval.en.md) (only 10.7% assistant-reply questions), and [LongMemEval-v2](longmemeval-v2.en.md), LSREP releases rebuild scripts for six real >256K-token user histories where **58.7%** of evidenced questions depend on long assistant replies (median 426 words vs. 34 words for user messages), diagnosing why identical memory systems flip rankings across benchmarks.
<!-- EVIDENCE:method:END -->

<!-- EVIDENCE:setup:START -->
## Protocol and fair comparison

LSREP enforces one fixed answering model, prompt, and blind judge per setup across all memories, backed by two separate evaluation setups, model-free evidence auditing, and component-switch ablations.

- **Two unmixed setups & five memory systems:** All 19 histories run under the **Muse setup** (`Muse Spark 1.2` answering, temperature-zero `Muse Spark 1.3` judging), while the six releasable real histories also run in full under the **Qwen setup** (`Qwen4-35B-A3B` answering, human-validated `GLM-5.3 Flash` judging), alongside LoCoMo, LongMemEval-S (100 Q), and BEAM (100K/500K). Evaluated systems include modular PostgreSQL hybrid memory **ICE** (`Qwen3-Embedding-0.6B` + `Qwen3-Reranker-0.6B`), dated single-message **Plain vector search**, 256K **Long context**, **A-Mem**, **Mem0**, **Graphiti** (each run in its documented local setup sharing `Gemma 4 E4B` as background writer), and a recent-turns **No memory** floor (11.2%).
- **Model-free controls & ablations:** Beyond accuracy and partial-credit rates, LSREP logs model-free 2K `Evidence Found`, cross-family judge checks (`Claude Haiku 5.5`), blind human validation (99/107 agreement between two raters), and leave-one-out switches on every ICE component to prevent crediting inactive modules.
<!-- EVIDENCE:setup:END -->

<!-- EVIDENCE:result-1:START -->
## Selected primary evidence

Table 2: LSREP six real WildChat users' public long histories (4,319 turns total, each >256K tokens, 1,390 checkpoint queries across 4 progress points) under the Qwen setup (Qwen4-35B-A3B answering, human-validated GLM-5.3 Flash judging); ICE and Plain vector search are reported at both own budget and fixed 2K budget, with Gemma 4 E4B shared as background writer.

| Memory System | Prompt Tokens | Exact Correct (%) | Correct or Partial (%) |
|---|---|---|---|
| ICE (own budget) | 31548 | 60.1 | 79.7 |
| ICE (2K budget) | 4537 | 49.5 | 69.6 |
| Plain vector search (own budget) | 32504 | 47.4 | 65.8 |
| A-Mem | 17735 | 42.4 | 60.7 |
| Plain vector search (2K budget) | 4870 | 31.8 | 45.6 |
| Mem0 | 3460 | 30.7 | 54.5 |
| Graphiti | 3263 | 16.1 | 29.7 |
| No memory (recent turns) | 2840 | 11.2 | 14.0 |

Tables 1–3 uncover three critical, frontier-level results. First, **real multi-month chat histories remain far from solved**: on the 1,390 six-person checkpoint asks (Table 2), `ICE` leads at **60.1%** exact accuracy (31.5K prompt tokens; **49.5%** at 2K), dated `Plain vector search` achieves **47.4%** (**31.8%** at 2K), while deployed frameworks trail substantially — `A-Mem` **42.4%**, `Mem0` **30.7%**, and `Graphiti` **16.1%** (barely clearing the 11.2% no-memory floor; 256K `Long context` hits 44.9% in the Muse setup). Second, **benchmark verdicts flip sign on the exact same memory** (Table 1): at 2K tokens, dated vector search beats ICE by **+11.1 pp** on LongMemEval-S (-25.1 pp model-free evidence found), whereas ICE beats vector search by **+17.4 pp** on the six real people (+26.9 pp evidence found); `Mem0` and `A-Mem` also swap order between LoCoMo and LSREP. Third, **speaker attribution and a single reranker drive the gap** (Table 3, §7): ICE and vector search tie on user-message evidence (69.5% vs. 68.0%), but ICE leads by **+18.5 pp** on assistant replies (64.1% vs. 45.5%) because single-message vector search retrieves the short user prompt 87.3% of the time rather than the 426-word reply; meanwhile, adding a 0.6B reranker accounts for +12.5 to +20.6 pp at 2K while extra ICE write modules show no verified gain.

[arXiv:2612.34986v1](https://arxiv.org/html/2612.34986v1)
<!-- EVIDENCE:result-1:END -->

<!-- EVIDENCE:limitations:START -->
## Limits and next control

Rashomon Recall provides a rigorous open longitudinal replay harness and real >256K-token histories that expose hidden benchmark artifacts, yet dual author roles, non-random history selection, and constrained baseline writers define clear boundaries.

- **Limitations & confounders:** One author built both ICE and LSREP and supplied two-thirds of human verdicts (mitigated by 99/107 second-rater agreement and model-free evidence-found flips). The six public WildChat histories were hand-selected by pre-specified rules after opening preregistered results rather than randomly sampled (only 7 individuals across 11 real histories, yielding wide per-person variance), and training exposure to public WildChat cannot be ruled out (11.2% no-memory floor). `Mem0`, `A-Mem`, and `Graphiti` ran with a small local `Gemma 4 E4B` writer, their smaller default embedders, and top-10 cutoffs rather than their original frontier API configs; `Claude Haiku 5.5` both authored synthetic plans and acted as a sampled cross-family judge; and the answering prompt was designed around ICE's date labels.
- **Remaining gap & next control:** Real-world prevalence of assistant-reply recall queries remains empirically unknown, and LSREP covers English text chats only without multimodal payloads, tool execution, or privacy/deletion governance. Next controls should benchmark Mem0, A-Mem, and Graphiti with matched strong writers and embedders on the six WildChat histories and expand LSREP to randomly sampled multilingual real user logs.
<!-- EVIDENCE:limitations:END -->

[arXiv:2612.34986v1](https://arxiv.org/html/2612.34986v1) · [GitHub](https://github.com/Deepnar/ice-research)
