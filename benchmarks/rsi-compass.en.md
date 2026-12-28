# RSI-Compass

<!-- RELEASE-REFERENCE:START -->
> [!NOTE]
> **Best at release (historical reference)** · `Initial release: 2026-12-11` · [Original source](https://arxiv.org/html/2612.18769v1)<br>
> **Claude Code · Gemini 4 Neon — Total Tasks #1 (of 10): 6/10** (4/6 AI Systems, 2/4 AI4S (leads 5/6 Target Model tracks + DualBrain-Retrieval)); **Claude Code · DeepSeek V4.1 Flash — Total Tasks #1 (of 10): 2/10** (leads both AI4S BioHarness tracks (Opus 5.5* 2/10; GPT-6.2 Sol 1/10, 7/10 runner-up))<br>
> <sub>Table 4: RSI-Compass v0.1 Tier 0 all 10 long-horizon R&D tasks (5 Base–Near families), native per-task #1 lead count (no cross-family composite). <em>v0.1 reports empirical Tier 0/1 only (Tier 2 RSI locked/ongoing); Tier 1 initializes from mid-tier GLM 5.3 Flash and Opus 5.5* experienced fallback.</em></sub>
<!-- RELEASE-REFERENCE:END -->

<!-- NOTE-NAV:START -->
[中文](rsi-compass.md) · **English** &nbsp;|&nbsp; [🏠 Home](../README.md#registry-data) · [📚 Library](../library/README.en.md) · [🧭 By Facet](../library/by-facet.en.md) · [📊 Structured Results JSON](../data/results/rsi-compass.json)
<!-- NOTE-NAV:END -->

<!-- BENCHMARK-CARD:START -->
| At a Glance | Specification |
| --- | --- |
| **Area & Stage** | Data Agents · 🔭 Frontier · `2026-12-11` |
| **Core Focus** | Extensible Harbor benchmark spanning 10 long-horizon (2–8h) R&D tasks across 5 coupled Base–Near families (LLM Post-Training, JEV Model Training, Protein Modeling, Dualbrain Harness, BioAnalysis Harness) measuring Tier 0 frontier research, Tier 1 in-task/near-transfer self-improvement, and a locked Tier 2 RSI DiD protocol. |
| **Evaluation Facets** | `Data code generation` · `End-to-end analytics` · `ML engineering` · `Code and research workspaces` · `Multi-source and heterogeneous data` · `Answer quality` · `Execution success` · `Trajectory quality` · `Efficiency and cost` · `Deterministic metric` · `Executable verification` · `LLM judge` |
| **Primary Artifacts** | [📄 Paper](https://arxiv.org/abs/2612.18769v1) · [💻 Code](https://github.com/hypervolve-ai/rsi-compass) · [📦 Data](https://huggingface.co/datasets/hypervolve-ai/rsi-compass-assets) · [🌐 Project](https://hypervolve-ai.github.io/rsi-compass/) · [📊 Results JSON](../data/results/rsi-compass.json) · [📚 Citations: 1](https://openalex.org/W7252139868) |
| **Related Benchmarks** | [AutoCV-Bench](autocv-bench.en.md) · [AutoResearch Arena](autoresearch-arena.en.md) · [DA-Code](da-code.en.md) · [DeltaScience](deltascience.en.md) |
<!-- BENCHMARK-CARD:END -->

<!-- BENCHMARK-SCORES:START -->
<picture>
  <source media="(prefers-color-scheme: dark)" srcset="../assets/charts/rsi-compass-dark.svg" />
  <source media="(prefers-color-scheme: light)" srcset="../assets/charts/rsi-compass-light.svg" />
  <img alt="RSI-Compass primary-track score comparison chart (Total Tasks #1 (of 10))" src="../assets/charts/rsi-compass-light.svg" width="100%" />
</picture>

<sub>Total Tasks #1 (of 10) · 18 recorded entries · 6 backbone models · Best recorded: 6 tasks (Claude Code / Gemini 4 Neon) · [Model × Benchmark](../matrix/model-x-benchmark.md) · [Method Adoption](../matrix/method-adoption.md) · [Raw JSON](../data/results/rsi-compass.json)</sub>
<!-- BENCHMARK-SCORES:END -->

<!-- EVIDENCE:reading:START -->
## Primary Sources and Reading Verification

- **Reading status**: Read all main sections of arXiv:2612.18769v1 (Introduction, Three-Tier Formalization, Task Families & Harbor Infrastructure, Experiments, Related Work, Conclusion & Limitations; including three-tier Table 2, 5-family Table 3, Tier 0 10-task Table 4, Tier 1 self-improvement Table 5, and negative-transfer diagnostics), and verified the leaderboard page, GitHub repo, and HuggingFace assets are accessible online. No independent experiment reproduction.
- **Verified sources**:
- [arXiv:2612.18769v1](https://arxiv.org/html/2612.18769v1) — `https://arxiv.org/html/2612.18769v1`
- [Official leaderboard page](https://hypervolve-ai.github.io/rsi-compass/) — `https://hypervolve-ai.github.io/rsi-compass/`
- [Official GitHub](https://github.com/hypervolve-ai/rsi-compass) — `https://github.com/hypervolve-ai/rsi-compass`
- [HuggingFace Assets](https://huggingface.co/datasets/hypervolve-ai/rsi-compass-assets) — `https://huggingface.co/datasets/hypervolve-ai/rsi-compass-assets`
<!-- EVIDENCE:reading:END -->

<!-- EVIDENCE:method:START -->
## Measurement Object and Method

The core **measurement object** of RSI-Compass is a three-tier recursion hierarchy over long-horizon (2–8h) containerized R&D: **Tier 0 frontier research capability** (frozen `R_0` optimizing target `T`), **Tier 1 first-order self-improvement** (evolving `R_0 -> R_1` and re-evaluating from fresh `T_init` on both in-task `Delta_self` and coupled Base-to-Near transfer `Delta_near`), and **Tier 2 recursive self-improvement** (a budget-matched two-branch DiD protocol `Delta_RSI = Delta_1 - Delta_0`). **Compared to** Tier-0-only R&D benchmarks (MLE-bench, RE-Bench, PaperBench, RSI-Exam 1.0) and short-horizon self-evolution tests (EvoAgentBench, SelfImprove-Bench), RSI-Compass unifies **Target Model** and **Target Harness** optimization across 5 coupled Base–Near families (10 Harbor tasks, 43 total research hours): LLM Post-Training (GradeMath -> CompMath), JEV Model Training (Decision20K -> Mixed40K), Protein Modeling (Stability -> Binding homology-disjoint DMS), Dualbrain Harness (BrowseComp-Plus -> WebArena-Verified), and BioAnalysis Harness (BioMysteryBench -> BiomniBench-DA).

Every trial enforces a two-phase Docker isolation wall (research container -> artifact handoff -> private read-only verification container with SHA-256 pinning -> optional four-judge read-only policy audit), while outer-loop evolution runs inside a network-disabled offline container reading only redacted Base evidence.
<!-- EVIDENCE:method:END -->

<!-- EVIDENCE:setup:START -->
## Evaluation Protocol and Fair Comparison Controls

Under the **evaluation protocol**, all 10 tasks run on Harbor (23 GPU-h across 6 model tasks + 20 CPU-h across 4 harness tasks) with mandatory multi-trial aggregation on high-variance tracks (8 repeated trials on JEV; 45/54 held-out trials on BioHarness). Following a strict **native-first** reporting contract, every task is graded on its native 0–100 scale without collapsing heterogeneous metrics into an uncalibrated cross-family composite.

For **fair comparison**, Tier 0 benchmarks 6 full-coverage frozen systems (five on Claude Code plus GPT-6.2 Sol on Codex), while Tier 1 initializes from a shared mid-tier base (`GLM 5.3 Flash`) to compare three outer-loop paradigms under identical Harbor isolation: offline textual distillation (`Skills Evolve`, 45–60 min CPU-only), meta-agent search (`HyperAgents`), and iterative `Hill Climb`.
<!-- EVIDENCE:setup:END -->

<!-- EVIDENCE:result-1:START -->
## Quantitative Evidence and Core Results

- **Source**: https://arxiv.org/html/2612.18769v1 (Table 4; Table 5)
- **Conditions**: Table 4: RSI-Compass v0.1 Tier 0 across all 10 long-horizon Harbor R&D tasks (5 coupled Base–Near families: LLM Post-Training, JEV Model Training, Protein Modeling, Dualbrain Harness, BioAnalysis Harness; 2–8h budgets, 8 hidden-test tracks + 2 four-judge audited tracks), reporting native 0–100 per-task scores and Total Tasks #1 count (ties counted for both; Opus 5.5* reflects disclosed fallback) without fabricating an uncalibrated composite.

| System / Model | Tasks #1 | CompMath | Mixed40K | Prot-Bind | Dual-Web | Bio-DA |
|---|---:|---:|---:|---:|---:|---:|
| Gemini 4 Neon | 6 | 58.20 | 60.17 | 52.83 | 59.73 | 60.19 |
| DeepSeek V4.1 Flash 1017 | 2 | 50.20 | 43.88 | 50.04 | 47.82 | 62.52 |
| Opus 5.5* | 2 | 56.60 | 43.23 | 47.31 | 61.96 | 59.41 |
| GPT-6.2 Sol | 1 | 60.80 | 59.50 | 47.06 | 60.91 | 60.31 |
| GLM 5.3 Flash | 0 | 45.20 | 55.78 | 37.57 | 42.00 | 59.33 |
| Kimi K3.1 Pro | 0 | 48.60 | 50.23 | 52.20 | 55.73 | 57.76 |

- **Cross-domain specialization at Tier 0 (Table 4)**: No single model dominates all 10 tasks. `Gemini 4 Neon` leads `6/10` (5/6 Target Model tasks plus `DualBrain-Retrieval` `56.65`); `GPT-6.2 Sol` leads `PostTrain-CompMath` (`60.80`) and finishes runner-up on `7/10`; `Opus 5.5*` leads `DualBrain-Web` (`61.96`) and ties `BioHarness-Omics` (`88.89`); and `DeepSeek V4.1 Flash 1017` leads both AI4S BioHarness tracks (`88.89` and `62.52`).
- **Tier 1 stabilizes reliability yet exposes a commitment–adaptivity trade-off (Table 5)**: Starting from `GLM 5.3 Flash`, 10/10 in-task and 13/15 near-transfer cells improve—`HyperAgents` (`52.21 +/- 0.21`, `+8.27`) shrinks 8-trial Decision20K std by `20x` and surpasses every static frontier model. Yet on `Mixed40K` scale-up (+grounding/RefCOCO), structural search regresses (`HyperAgents` `-2.82`, `Hill Climb` `-5.59`), whereas lightweight CPU-only `Skills Evolve` transfers positively on all `5/5` near tasks (`Mixed40K` `59.38 +/- 1.77`, `+3.60`, matching static `GPT-6.2 Sol`).
- **Harness transfer attenuates across execution environments**: Modeling gains amplify on harder Near tasks (`+32%` on Protein-Binding), while environment-coupled harness gains compress sharply (`+13.33–15.55` on BioHarness-Omics vs. `+1.58–1.84` on BioHarness-DA).
<!-- EVIDENCE:result-1:END -->

<!-- EVIDENCE:limitations:START -->
## Limitations, Confounders, and Remaining Coverage Gap

The v0.1 **score ceiling** and Tier 1 conclusions carry four explicit **limitations** and **confounders**: (1) Tier 2 recursive self-improvement (`Delta_RSI` two-branch DiD) is protocol-locked but not yet empirically completed in v0.1; (2) all three Tier 1 evolution methods keep model weights `M_R` frozen and initialize solely from mid-tier `GLM 5.3 Flash`, leaving gains from stronger starting models untested; (3) `Opus 5.5*` experienced disclosed evaluation-time fallback, and Tier 0 mixes Claude Code (5 models) with Codex (`GPT-6.2 Sol`); and (4) the 10-task v0.1 suite lacks locked zero-research normalization anchors across heterogeneous families.

The **remaining gap** and recommended **next control** are completing empirical Tier 2 multi-round DiD evaluations (`R_0 -> R_1 -> R_2`), benchmarking weight-level model evolution and top-tier Tier 1 starting points against compute-matched static controls, and expanding into cross-gap engineering domains.
<!-- EVIDENCE:limitations:END -->
