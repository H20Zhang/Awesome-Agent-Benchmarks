# Codar-Bio-Bench

<!-- RELEASE-REFERENCE:START -->
> [!NOTE]
> **Best at release (historical reference)** · `Initial release: 2026-12-16` · [Original source](https://arxiv.org/html/2612.25928v1)<br>
> **Codar · GPT-6.3-Astra (Medium) — Score_20 (0–100): 91.76** (best of 7 models (17/20 strict pass, 11/20 L3, 0.701M tok, 9.65 min)); **Codar · Kimi-K3.1-Pro (High) — Score_20 (0–100): 82.45** (runner-up (15/20 strict; on fixed DeepSeek harness slice, Codar 79.32 > Codex 76.97))<br>
> <sub>Table 7: Codar-Bio-Bench 20 open-ended bioinformatics studies (unified Codar harness, gpt-6.1-sol 4-signal multimodal judge), Score_20 (0–100). <em>20-task sample scored by a single gpt-6.1-sol judge (self-family bias risk); bottom 5 harnesses in Table 4 come from an earlier batch.</em></sub>
<!-- RELEASE-REFERENCE:END -->

<!-- NOTE-NAV:START -->
[中文](codar-bio-bench.md) · **English** &nbsp;|&nbsp; [🏠 Home](../README.md#registry-data) · [📚 Library](../library/README.en.md) · [🧭 By Facet](../library/by-facet.en.md) · [📊 Structured Results JSON](../data/results/codar-bio-bench.json)
<!-- NOTE-NAV:END -->

<!-- BENCHMARK-CARD:START -->
| At a Glance | Specification |
| --- | --- |
| **Area & Stage** | Data Agents · 🔭 Frontier · `2026-12-16` |
| **Core Focus** | Open-ended bioinformatics research benchmark of 20 large-scale public omics studies (0.39 MB to 16.4 GB, bilingual 11 zh / 9 en) using 4-signal evidence-grounded multimodal scoring (347 research criteria + 62 figure-to-source-table checks + error caps + cumulative evidence tiers L0–L3 + log-quoted trace audit). |
| **Evaluation Facets** | `Data code generation` · `End-to-end analytics` · `Data understanding and exploration` · `Statistics and causality` · `Code and research workspaces` · `Multi-source and heterogeneous data` · `Answer quality` · `Execution success` · `Trajectory quality` · `Efficiency and cost` · `Executable verification` · `LLM judge` |
| **Primary Artifacts** | [📄 Paper](https://arxiv.org/abs/2612.25928v1) · [🌐 Project](https://speedai.com/research/codar-bio-bench) · [📊 Results JSON](../data/results/codar-bio-bench.json) · [📚 Citations: 1](https://openalex.org/W7252632291) |
| **Related Benchmarks** | [AI4Sci-Bench](ai4sci-bench.en.md) · [FEAL](feal.en.md) · [LiveGeneBench](livegenebench.en.md) · [StructReveal-Bench](structreveal-bench.en.md) |
<!-- BENCHMARK-CARD:END -->

<!-- BENCHMARK-SCORES:START -->
<picture>
  <source media="(prefers-color-scheme: dark)" srcset="../assets/charts/codar-bio-bench-dark.svg" />
  <source media="(prefers-color-scheme: light)" srcset="../assets/charts/codar-bio-bench-light.svg" />
  <img alt="Codar-Bio-Bench primary-track score comparison chart (Score_20 (0–100))" src="../assets/charts/codar-bio-bench-light.svg" width="100%" />
</picture>

<sub>Score_20 (0–100) · 15 recorded entries · 7 backbone models · Best recorded: 91.76 (Codar · (Medium) / GPT-6.3 Astra) · [Model × Benchmark](../matrix/model-x-benchmark.md) · [Method Adoption](../matrix/method-adoption.md) · [Raw JSON](../data/results/codar-bio-bench.json)</sub>
<!-- BENCHMARK-SCORES:END -->

<!-- EVIDENCE:reading:START -->
## Primary Sources and Reading Verification

- **Reading status**: Read all main sections and appendices of arXiv:2612.25928v1 covering benchmark comparison Table 1, 20-task catalog Table 2, 8-agent harness comparison Tables 4–6, 7-model Table 7, error-cap rules, and limitations, and verified the official research page is accessible online. No independent experiment reproduction.
- **Verified sources**:
- [arXiv:2612.25928v1](https://arxiv.org/html/2612.25928v1) — `https://arxiv.org/html/2612.25928v1`
- [Official research page](https://speedai.com/research/codar-bio-bench) — `https://speedai.com/research/codar-bio-bench`
<!-- EVIDENCE:reading:END -->

<!-- EVIDENCE:method:START -->
## Measurement Object and Method

The core **measurement object** of Codar-Bio-Bench is whether autonomous agents can execute **open-ended bioinformatics studies** over real multi-gigabyte public omics archives and produce reports whose prose, rendered figures, and execution logs are mutually consistent. **Compared to** static biology QA (LAB-Bench, GenomeQA) and closed-answer executable suites (BixBench, BiomniBench-DA, ScienceAgentBench, OmicsBench, HyBioBench), Codar-Bio-Bench designs 20 open-ended studies across 6 omics domains (single-cell, spatial transcriptomics, CODEX imaging, cancer genomics, epigenomics/methylation, eQTL, CRISPR, microbiome, CHM13 annotation; `0.39 MB` to `16.4 GB` locally staged; 11 Chinese / 9 English prompts) that explicitly reward warranted negative or uncertain scientific conclusions.

Scoring combines **four evidence-grounded signals**: (1) 347 task-specific research rubric criteria (50 pts); (2) 62 multimodal figure-verification units (50 pts) checking rendered plots pixel-by-pixel against saved `figure_data/` source tables; (3) named error caps and cumulative evidence tiers (L0–L3), where Strict pass requires `Score >= 70`, `L >= 2`, and zero core/fabrication errors; and (4) code-verified verbatim-quote trajectory scoring (`Traj.`, 0–100) paired with token and wall-clock efficiency.
<!-- EVIDENCE:method:END -->

<!-- EVIDENCE:setup:START -->
## Evaluation Protocol and Fair Comparison Controls

Under the **evaluation protocol**, each study runs with locally staged datasets under a 2-hour budget and requires a structured deliverables bundle (report, code, `figure_data/` tables, and rendered figures). Headline `Score_20` averages over all 20 tasks (scoring undelivered bundles as zero), and all four grading signals are evaluated by a frozen `gpt-6.1-sol` multimodal judge.

To support **fair comparison**, the paper separates harness effects from backbone capability along two axes: (1) **Table 4 harness axis** fixes `DeepSeek-V4.1-Flash-1017` across 8 general and scientific harnesses (Codar, Codex, Claude Code, OmicOS, open-science, OpenScience, EvoScientist, Wisp Science); and (2) **Table 7 model axis** fixes the unified `Codar` 256K profile across 7 frontier models (all achieving 20/20 valid bundles).
<!-- EVIDENCE:setup:END -->

<!-- EVIDENCE:result-1:START -->
## Quantitative Evidence and Core Results

- **Source**: https://arxiv.org/html/2612.25928v1 (Table 7; Table 4)
- **Conditions**: Table 7: Full Codar-Bio-Bench (v0.6.0, 20 open-ended bioinformatics studies spanning 6 omics areas, 0.39 MB–16.4 GB staged datasets, 11 zh / 9 en prompts, 2h/task budget), evaluated inside the unified Codar general harness (256K context, 20/20 valid bundles each) under the gpt-6.1-sol 4-signal multimodal judge, reporting Score_20 (out of 100), Res. (/50), Fig. (/50), Strict pass count (/20), L3 count, Traj. (/100), mean tokens (M), and runtime (min).

| System / Model | Score_20 | Res. (/50) | Fig. (/50) | Strict (/20) | L3 (/20) | Traj. (/100) | Tok. (M) | Min |
|---|---:|---:|---:|---:|---:|---:|---:|---:|
| GPT-6.3-Astra (Medium) | 91.76 | 43.59 | 48.18 | 17 | 11 | 84.12 | 0.701 | 9.65 |
| Kimi-K3.1-Pro (High) | 82.45 | 42.70 | 39.75 | 15 | 9 | 76.62 | 4.448 | 33.27 |
| GLM-5.4 (Max) | 80.74 | 41.64 | 39.10 | 13 | 7 | 74.62 | 11.828 | 39.37 |
| DeepSeek-V4.1-Flash-1017 (High) | 79.32 | 40.14 | 39.18 | 13 | 4 | 65.25 | 12.122 | 24.96 |
| Hy4 (High) | 76.15 | 39.54 | 36.61 | 13 | 5 | 68.75 | 5.938 | 33.94 |
| Qwen4-Max (High) | 74.73 | 38.70 | 36.78 | 12 | 4 | 73.12 | 6.358 | 24.67 |
| MiniMax-M4 (High) | 72.39 | 38.14 | 34.26 | 10 | 2 | 61.75 | 7.596 | 29.76 |

- **Near-saturation on composite Score_20 alongside clear L3 headroom**: Inside Codar (Table 7), `GPT-6.3-Astra` leads decisively at `91.76` (`48.18/50` Figure score, `17/20 = 85%` strict pass) while consuming just `0.701M` tokens and `9.65 min` (`16.9x` fewer tokens than `GLM-5.4`). Yet top-tier L3 cumulative evidence reaches only `11/20` (`55%`) for GPT-6.3-Astra, `9/20` for `Kimi-K3.1-Pro` (`82.45`), and `2–7/20` for the remaining five models.
- **34+ point harness spread on fixed DeepSeek-V4.1-Flash-1017 (Table 4)**: Across 8 agent frameworks, `Score_20` spans from `Codar` (`79.32`, 13/20 Strict) and `Codex` (`76.97`, 12/20 Strict, top `6/20` L3) down through `Claude Code` (`68.58`), `OmicOS` (`66.43`), `open-science` (`63.69`), `OpenScience` (`63.00`), `EvoScientist` (`53.01`), and `Wisp Science` (`44.70`, 2/20 Strict, burning `51.715M` tokens/task).
- **General coding harnesses outperform specialized bio agents**: Under the matched DeepSeek backbone, general CLIs `Codex` and `Claude Code` outscore all five specialized science frameworks (`44.70–66.43`).
<!-- EVIDENCE:result-1:END -->

<!-- EVIDENCE:limitations:START -->
## Limitations, Confounders, and Remaining Coverage Gap

The **score ceiling** (`91.76` Score_20; `17/20` Strict) carries four key **limitations** and **confounders**: (1) all 347 research criteria and 62 multimodal figure units are graded by a single `gpt-6.1-sol` judge, creating self-family preference risk for `GPT-6.3-Astra`; (2) a 20-task sample gives coarse 5-point strict-pass granularity, and `Codar` is the benchmark authors' own harness; (3) the bottom five frameworks in Table 4 originate from an earlier archive batch, while an eighth backbone (`Claude-Opus-5-5`) was relegated to Appendix E due to policy restrictions; and (4) all 20 datasets are established public archives without a prospective post-cutoff blind wave.

The **remaining gap** and recommended **next control** are multi-family judge ensembles (Gemini/Claude alongside GPT) calibrated against blinded bioinformaticians, synchronized re-evaluation of all harnesses on one archive version, and expansion to post-cutoff omics cohorts with harder L3 evidence gates.
<!-- EVIDENCE:limitations:END -->
