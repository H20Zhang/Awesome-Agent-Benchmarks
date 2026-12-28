# AutoCV-Bench

<!-- RELEASE-REFERENCE:START -->
> [!NOTE]
> **Best at release (historical reference)** · `Initial release: 2026-12-17` · [Original source](https://arxiv.org/html/2612.29408v1)<br>
> **Independent CV Agent · Claude Fable 5.2 — Unified Mean Score s100 (0–100): 72.1** (best single-model agent (beats 67.4 human, $22.78/run; Gemini 4 Neon 71.2)); **CV Expert · Gemini 4 Neon + Sonnet 5.5 — Unified Mean Score s100 (0–100): 72.8** (best dual-model CV Expert delegation ($8.57/run, cuts timeouts 48% to 11%))<br>
> <sub>Table 1: Full AutoCV-Bench (46 CV engineering tasks), Independent CV Agent (OpenHands) unified 0–100 mean score s100. <em>Evaluates 4 closed models with CV Expert sharing a fixed Claude Sonnet 5.5 coder; all 46 tasks draw from public vision datasets.</em></sub>
<!-- RELEASE-REFERENCE:END -->

<!-- NOTE-NAV:START -->
[中文](autocv-bench.md) · **English** &nbsp;|&nbsp; [🏠 Home](../README.md#registry-data) · [📚 Library](../library/README.en.md) · [🧭 By Facet](../library/by-facet.en.md) · [📊 Structured Results JSON](../data/results/autocv-bench.json)
<!-- NOTE-NAV:END -->

<!-- BENCHMARK-CARD:START -->
| At a Glance | Specification |
| --- | --- |
| **Area & Stage** | Data Agents · 🔭 Frontier · `2026-12-17` |
| **Core Focus** | Application-level autonomous computer vision engineering benchmark covering 46 real-world problems across 6 domains, 77 public datasets, and 5 modeling paradigms under fixed GPU/time budgets, comparing Independent CV Agents (OpenHands) against CV Expert planner-coder delegation and human expert references (67.4). |
| **Evaluation Facets** | `Data code generation` · `End-to-end analytics` · `ML engineering` · `Code and research workspaces` · `Multi-source and heterogeneous data` · `Answer quality` · `Execution success` · `Efficiency and cost` · `Deterministic metric` · `Executable verification` |
| **Primary Artifacts** | [📄 Paper](https://arxiv.org/abs/2612.29408v1) · [💻 Code](https://github.com/mbzuai-oryx/autocv-bench) · [🌐 Project](https://mbzuai-oryx.github.io/autocv-bench) · [📊 Results JSON](../data/results/autocv-bench.json) · [📚 Citations: 0](https://openalex.org/W7252902043) |
| **Related Benchmarks** | [RSI-Compass](rsi-compass.en.md) · [DeltaScience](deltascience.en.md) · [RecurSciBench](recurscibench.en.md) · [RSI-Exam 1.0](rsi-exam.en.md) |
<!-- BENCHMARK-CARD:END -->

<!-- BENCHMARK-SCORES:START -->
<picture>
  <source media="(prefers-color-scheme: dark)" srcset="../assets/charts/autocv-bench-dark.svg" />
  <source media="(prefers-color-scheme: light)" srcset="../assets/charts/autocv-bench-light.svg" />
  <img alt="AutoCV-Bench primary-track score comparison chart (Unified Mean Score s100 (0–100))" src="../assets/charts/autocv-bench-light.svg" width="100%" />
</picture>

<sub>Unified Mean Score s100 (0–100) · 9 recorded entries · 5 backbone models · Best recorded: 72.1 (Independent CV Agent · (OpenHands) / Claude Fable 5.2) · [Model × Benchmark](../matrix/model-x-benchmark.md) · [Method Adoption](../matrix/method-adoption.md) · [Raw JSON](../data/results/autocv-bench.json)</sub>
<!-- BENCHMARK-SCORES:END -->

<!-- EVIDENCE:reading:START -->
## Primary Sources and Reading Verification

- **Reading status**: Read all main sections and appendices of arXiv:2612.29408v1 covering the 46-task Table 1 across 5 modeling paradigms, cost/timeout summary table, failure analyses, and limitations, and verified the project page and GitHub repository are accessible online. No independent experiment reproduction.
- **Verified sources**:
- [arXiv:2612.29408v1](https://arxiv.org/html/2612.29408v1) — `https://arxiv.org/html/2612.29408v1`
- [Project page](https://mbzuai-oryx.github.io/autocv-bench) — `https://mbzuai-oryx.github.io/autocv-bench`
- [Official GitHub](https://github.com/mbzuai-oryx/autocv-bench) — `https://github.com/mbzuai-oryx/autocv-bench`
<!-- EVIDENCE:reading:END -->

<!-- EVIDENCE:method:START -->
## Measurement Object and Method

The core **measurement object** of AutoCV-Bench is whether autonomous agents can engineer end-to-end **application-level computer vision solutions**—spanning data inspection, architecture selection, custom representation engineering, multi-model orchestration, and GPU training under realistic compute constraints. **Compared to** tabular-heavy Kaggle suites or generic ML research benchmarks (MLE-bench, MLAgentBench, BuggyMLE), AutoCV-Bench spans 46 real-world problems curated from 77 public vision datasets across 6 industry domains and organized into five engineering paradigms: Single-Model Adaptation with Faithful Validation (SMA-Std, 7 tasks), Hidden Distribution Shift (SMA-Shift, 8 tasks), Custom Model/Representation Design (CMD, 12 tasks), Training-Free Multi-Model Pipelines (MMP-Free, 7 tasks), and Trained Multi-Model Pipelines (MMP-Train, 12 tasks).

Each task scores predictions with its native domain metric (AP, FROC, Macro-F1, CER, PSNR, IoU, MAE, AUPRO, IDF1, HOTA, xView2, PQ) and maps results onto a unified 0–100 scale (`s100`) anchored against matched Human Expert baselines (`67.4` mean) and a standalone coding-agent baseline (`50.7`).
<!-- EVIDENCE:method:END -->

<!-- EVIDENCE:setup:START -->
## Evaluation Protocol and Fair Comparison Controls

Under the **evaluation protocol**, all 46 problems run inside GPU-equipped containers with tiered compute and wall-clock budgets (R1/R2/R3); agents autonomously inspect data, train or compose vision models, and submit test predictions for deterministic evaluation against hidden labels.

To ensure **fair comparison** across orchestration designs, four frontier models (Claude Fable 5.2, Gemini 4 Neon, GPT-6 Astra, Muse Wonder Full) are benchmarked under two matched regimes: (1) **Independent CV Agent** (end-to-end single-model execution in OpenHands), and (2) **CV Expert** (the frontier model acts as a high-level CV planner/reviewer delegating implementation to a fixed `Claude Code + Claude Sonnet 5.5` coder, whose standalone baseline scores only `50.7`). Paired reporting of `s100`, dollar cost per run, rounds, and timeout rates exposes both accuracy and operational efficiency.
<!-- EVIDENCE:setup:END -->

<!-- EVIDENCE:result-1:START -->
## Quantitative Evidence and Core Results

- **Source**: https://arxiv.org/html/2612.29408v1 (Table 1)
- **Conditions**: Table 1: Full AutoCV-Bench (46 application-level CV engineering problems across 6 domains, 77 public datasets, and 5 modeling paradigms SMA-Std/SMA-Shift/CMD/MMP-Free/MMP-Train under tiered GPU/time budgets), reporting unified 0–100 mean score s100, mean cost per run ($), and timeout rate for Independent CV Agent (OpenHands) vs. CV Expert (delegating to fixed Claude Code + Claude Sonnet 5.5); Human Expert reference 67.4, standalone coding agent 50.7.

| System / Model | Agent s100 | Expert s100 | Agent Cost ($) | Expert Cost ($) | Agent Timeout (%) | Expert Timeout (%) |
|---|---:|---:|---:|---:|---:|---:|
| Claude Fable 5.2 | 72.1 | 70.2 | 22.78 | 6.33 | 0% | 0% |
| Gemini 4 Neon | 71.2 | 72.8 | 11.22 | 8.57 | 48% | 11% |
| GPT-6 Astra | 68.5 | 68.5 | 22.61 | 7.65 | 2% | 0% |
| Muse Wonder Full | 64.0 | 66.5 | 8.16 | 3.81 | 2% | 0% |

- **Frontier agents surpass the human expert mean overall, yet struggle on hidden distribution shifts**: In Independent CV Agent mode, `Claude Fable 5.2` (`72.1`), `Gemini 4 Neon` (`71.2`), and `GPT-6 Astra` (`68.5`) all exceed the Human Expert reference (`67.4`) and far outperform the standalone coding agent (`50.7`). However, under **SMA-Shift**, agents collapse on tasks like parking occupancy detection (`8.75–36.7` AP vs. `81.1` human).
- **CV Expert delegation cuts cost by 59% and reduces timeouts**: Averaged across the four models, delegating code execution reduces mean cost from `$16.19` to `$6.59` (`-59%`) while lifting mean `s100` from `68.9` to `69.5`. Notably, `Gemini 4 Neon` rises from `71.2` (`48%` timeouts) to `72.8` (`11%` timeouts, `$8.57`/run), and `Claude Fable 5.2` cuts cost by `-72%` (`$22.78` to `$6.33`).
- **Strongest gains on multi-model and custom pipelines**: Agents outperform human references most sharply on tasks rewarding systematic backbone composition and tuning, such as 6D object pose estimation (`79.0–82.2` vs. `27.6` human) and PCB defect detection (`89.1–97.1` vs. `77.2` human).
<!-- EVIDENCE:result-1:END -->

<!-- EVIDENCE:limitations:START -->
## Limitations, Confounders, and Remaining Coverage Gap

The **score ceiling** (`72.1` Independent; `72.8` CV Expert) carries four **limitations** and **confounders**: (1) only four closed frontier models were evaluated (no open-weight coding models or GPT-6.2/6.3 flagships); (2) the CV Expert track fixes `Claude Sonnet 5.5` as the shared coding executor, making its scores a dual-model composite rather than pure single-model capability; (3) all 46 problems derive from 77 public datasets, leaving residual exposure to public dataset conventions; and (4) single-pass runs combined with `Gemini 4 Neon`'s `48%` Independent timeout rate show that runtime/budget management strongly perturbs scores.

The **remaining gap** and recommended **next control** are expanding the single-model Independent track to open-weight and newer frontier models, running coder-swap ablations in CV Expert to separate planning from coding skill, and adding freshly captured post-cutoff hidden distribution-shift benchmarks.
<!-- EVIDENCE:limitations:END -->
