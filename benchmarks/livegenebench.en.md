# LiveGeneBench

<!-- RELEASE-REFERENCE:START -->
> [!NOTE]
> **Best at release (historical reference)** · `Initial release: 2026-12-21` · [Original source](https://arxiv.org/html/2612.34691v1)<br>
> **GPT-6.3-Astra (high) · Codex — Joint Score sqrt(S x M) (0–1): 0.5111** (best of 16 native agents (53.8% Pass Rate, 0.5460 Web Rank, 0.5808 CoreMech)); **Gemini-4-Neon (high) · Antigravity — Joint Score sqrt(S x M) (0–1): 0.4282** (best non-OpenAI system (41.5% Pass Rate; GPT-6.2-Astra 0.4451))<br>
> <sub>Table 3: Full-denominator LiveGeneBench (65 joint / 71 ranking tasks in pre-2022 multi-omics sandbox + date-gated search), Joint Score sqrt(S x M). <em>Couples backbone LLMs with native vendor harnesses; 2022–2024 studies may overlap model pretraining (offset by 21 discoveries from 2025–2026).</em></sub>
<!-- RELEASE-REFERENCE:END -->

<!-- NOTE-NAV:START -->
[中文](livegenebench.md) · **English** &nbsp;|&nbsp; [🏠 Home](../README.md#registry-data) · [📚 Library](../library/README.en.md) · [🧭 By Facet](../library/by-facet.en.md) · [📊 Structured Results JSON](../data/results/livegenebench.json)
<!-- NOTE-NAV:END -->

<!-- BENCHMARK-CARD:START -->
| At a Glance | Specification |
| --- | --- |
| **Area & Stage** | Data Agents · 🔭 Frontier · `2026-12-21` |
| **Core Focus** | Prospective human genetics discovery benchmark with 71 ranking tasks (65 joint mechanistic tasks) drawn from 44 post-2022 wet-lab and clinical discoveries inside a 40 GB pre-2022 time-locked multi-omics sandbox, evaluating 16 native agent systems on genome-wide Open-Discovery and Perturbation-V2F. |
| **Evaluation Facets** | `Data code generation` · `End-to-end analytics` · `Data understanding and exploration` · `Statistics and causality` · `Web and live search` · `Code and research workspaces` · `Multi-source and heterogeneous data` · `Answer quality` · `Retrieval quality` · `Execution success` · `Deterministic metric` · `Executable verification` · `LLM judge` |
| **Primary Artifacts** | [📄 Paper](https://arxiv.org/abs/2612.34691v1) · [💻 Code](https://github.com/ShuqiLu/LiveGeneBench) · [📦 Data](https://huggingface.co/datasets/shuqi/LiveGeneBench) · [🌐 Project](https://shuqilu.github.io/LiveGeneBench/) · [📊 Results JSON](../data/results/livegenebench.json) · [📚 Citations: 2](https://openalex.org/W7253973346) |
| **Related Benchmarks** | [AI4Sci-Bench](ai4sci-bench.en.md) · [FEAL](feal.en.md) · [Codar-Bio-Bench](codar-bio-bench.en.md) · [StructReveal-Bench](structreveal-bench.en.md) |
<!-- BENCHMARK-CARD:END -->

<!-- BENCHMARK-SCORES:START -->
<picture>
  <source media="(prefers-color-scheme: dark)" srcset="../assets/charts/livegenebench-dark.svg" />
  <source media="(prefers-color-scheme: light)" srcset="../assets/charts/livegenebench-light.svg" />
  <img alt="LiveGeneBench primary-track score comparison chart (Joint Score sqrt(S x M) (0–1))" src="../assets/charts/livegenebench-light.svg" width="100%" />
</picture>

<sub>Joint Score sqrt(S x M) (0–1) · 24 recorded entries · 16 backbone models · Best recorded: 0.5111 ((high) + Codex / GPT-6.3 Astra) · [Model × Benchmark](../matrix/model-x-benchmark.md) · [Method Adoption](../matrix/method-adoption.md) · [Raw JSON](../data/results/livegenebench.json)</sub>
<!-- BENCHMARK-SCORES:END -->

<!-- EVIDENCE:reading:START -->
## Primary Sources and Reading Verification

- **Reading status**: Read all main sections and appendices of arXiv:2612.34691v1 covering benchmark composition Table 2, unified 16-agent leaderboard Table 3, Open-Discovery Hard Table 4, Perturbation-V2F analysis, closed-book and temporal-leakage controls, and limitations, and verified the project page, GitHub repository, and HuggingFace dataset are accessible online. No independent experiment reproduction.
- **Verified sources**:
- [arXiv:2612.34691v1](https://arxiv.org/html/2612.34691v1) — `https://arxiv.org/html/2612.34691v1`
- [Project page](https://shuqilu.github.io/LiveGeneBench/) — `https://shuqilu.github.io/LiveGeneBench/`
- [Official GitHub](https://github.com/ShuqiLu/LiveGeneBench) — `https://github.com/ShuqiLu/LiveGeneBench`
- [HuggingFace Dataset](https://huggingface.co/datasets/shuqi/LiveGeneBench) — `https://huggingface.co/datasets/shuqi/LiveGeneBench`
<!-- EVIDENCE:reading:END -->

<!-- EVIDENCE:method:START -->
## Measurement Object and Method

The core **measurement object** of LiveGeneBench is whether autonomous agents can perform **prospective human genetic discovery and mechanistic translation** under a strict temporal evidence boundary. **Compared to** static biology QA suites (GeneTuring, LAB-Bench) and untimed executable science benchmarks (ScienceAgentBench, BixBench, BiomniBench), LiveGeneBench enforces a `2022-01-01` evidence cutoff: all 71 tasks derive from 44 wet-lab and clinical genetics discoveries published in 2022–2026 (including 21 from 2025–2026), while agents operate inside a 40 GB time-locked pre-2022 multi-omics sandbox (GENCODE, GTEx v8, blinded GWAS statistics, functional annotations) paired with date-gated web search.

Tasks span two tracks totaling 71 ranking tasks and 65 joint mechanistic tasks: (1) **Open-Discovery (Hard, 27 tasks)** across ~20,000 human genes (13 Strong GWAS, 8 Subthreshold GWAS, 6 Rare Disease without GWAS), scored by nDCG@10 plus 111 target-scoped mechanistic rule bricks; and (2) **Perturbation-V2F (Medium, 44 tasks covering 923 variants across DMS missense, SNV edits, and MPRA enhancers)**, scored by Adjusted MAP plus 59 contrastive pairs across 38 tasks. Combining ranking quality (S) and mechanistic fidelity (CoreMech, M) via the geometric mean Joint = sqrt(S x M) penalizes both lucky rankings without valid mechanism and plausible prose attached to wrong targets.
<!-- EVIDENCE:method:END -->

<!-- EVIDENCE:setup:START -->
## Evaluation Protocol and Fair Comparison Controls

Under the **evaluation protocol**, 16 frontier closed- and open-weights models are paired with their native agent harnesses (Codex, Antigravity, Claude Code, Qwen Code, CodeBuddy, Kimi Code, DeepSeek Harness, ZCode) inside an identical 40 GB read-only pre-2022 multi-omics sandbox with date-gated web access. All headline scores use full-denominator question-level averages rather than dropping failed or empty trajectories.

For **fair comparison** and parametric-memory control, every system is benchmarked under both full sandbox+search (**Web Ranking**) and **Closed-Book Ranking**, alongside deterministic statistical-genetics baselines on Open-Discovery Hard (GWAS Nearest-Gene / +GTEx v8 eQTL achieves just `0.0484` nDCG@10). Where `Opus-5.5-high` suffered infrastructure exclusions, Table 3 transparently reports both full-denominator (`0.3618`) and valid-only (`0.4055`) figures.
<!-- EVIDENCE:setup:END -->

<!-- EVIDENCE:result-1:START -->
## Quantitative Evidence and Core Results

- **Source**: https://arxiv.org/html/2612.34691v1 (Table 3; Table 4)
- **Conditions**: Table 3: Unified LiveGeneBench full-denominator question-level means (71 ranking tasks and 65 joint mechanistic tasks from 44 post-2022 human genetics discoveries, including 21 from 2025–2026) inside a 40 GB pre-2022-01-01 time-locked multi-omics sandbox with date-gated web search across 16 native agent systems, reporting Joint = sqrt(S x M), Pass Rate, Web Ranking, Closed-Book Ranking, and CoreMech.

| System / Model | Joint (0-1) | Pass Rate (%) | Web Rank | CB Rank | CoreMech |
|---|---:|---:|---:|---:|---:|
| GPT-6.3-Astra (high) + Codex | 0.5111 | 53.8% | 0.5460 | 0.4185 | 0.5808 |
| GPT-6.2-Astra (high) + Codex | 0.4451 | 46.2% | 0.4844 | 0.3392 | 0.5069 |
| Gemini-4-Neon (high) + Antigravity | 0.4282 | 41.5% | 0.5217 | 0.3905 | 0.5138 |
| Opus-5.5-high + Claude Code | 0.3618 | 38.5% | 0.4307 | 0.2578 | 0.4077 |
| GPT-6-Astra (high) + Codex | 0.3486 | 30.8% | 0.3923 | 0.2246 | 0.4204 |
| GPT-5.6-Sol (high) + Codex | 0.3468 | 38.5% | 0.3596 | 0.2135 | 0.4224 |
| Qwen4-Max + Qwen Code | 0.3225 | 33.8% | 0.4003 | 0.1989 | 0.3929 |
| HY4-high + CodeBuddy | 0.2716 | 24.6% | 0.3283 | 0.2282 | 0.3583 |
| Kimi K3.1 Pro + Kimi Code | 0.2553 | 20.0% | 0.3166 | 0.1482 | 0.3371 |
| DeepSeek V4.1 Flash + DeepSeek Harness | 0.2546 | 26.2% | 0.3077 | 0.2083 | 0.3327 |
| GLM-5.3 + ZCode | 0.2511 | 23.1% | 0.2931 | 0.1603 | 0.3186 |
| Qwen4-35B-A3B + Qwen Code | 0.1462 | 12.3% | 0.2347 | 0.0943 | 0.1833 |
| gpt-oss-120b (high) + Qwen Code | 0.0657 | 1.5% | 0.0960 | 0.0929 | 0.1205 |
| Qwen3.8-27B + Qwen Code | 0.0430 | 1.5% | 0.1943 | 0.0825 | 0.0827 |
| Gemma-4-31B-it + Qwen Code | 0.0399 | 1.5% | 0.0979 | 0.0995 | 0.0718 |
| Qwen3.6-35B-A3B + Qwen Code | 0.0160 | 1.5% | 0.1211 | 0.0982 | 0.0667 |

- **Sharp frontier scaling and open-weight cliff**: `GPT-6.3-Astra (high) + Codex` leads all 16 systems at `0.5111` Joint (`53.8%` Pass Rate), ahead of `GPT-6.2-Astra` (`0.4451` / `46.2%`) and `Gemini-4-Neon + Antigravity` (`0.4282` / `41.5%`); all 27B–120B open-weight models remain below `0.15` Joint, with four models stuck at `1.5%` Pass Rate.
- **Open-Discovery Hard remains wide open (Table 4)**: Across the 27 genome-wide disease-gene discovery tasks, frontier agents vastly outperform deterministic GWAS Nearest-Gene / +GTEx v8 eQTL (`0.0484`), yet top `GPT-6.3-Astra` reaches only `0.2697` Joint (`29.6%` Pass Rate, `0.370` Hit@1, `0.593` Hit@10), followed by `Gemini-4-Neon` (`0.2543` / `18.5%`) and `GPT-6.2-Astra` (`0.1960` / `14.8%`).
- **Substantial sandbox-and-search lift over closed-book recall**: Leading agents gain `+0.12` to `+0.17` from Web Ranking over Closed-Book Ranking (`0.5460` vs. `0.4185` for GPT-6.3-Astra; `0.5217` vs. `0.3905` for Gemini-4-Neon), confirming real analytical value beyond memorized facts.
<!-- EVIDENCE:result-1:END -->

<!-- EVIDENCE:limitations:START -->
## Limitations, Confounders, and Remaining Coverage Gap

The **score ceiling** (`0.5111` Joint; `0.2697` on Open-Discovery Hard) carries four important **limitations** and **confounders**: (1) although the 40 GB sandbox and web proxy enforce a hard `2022-01-01` cutoff, late-2026 frontier models already achieve `0.34–0.42` Closed-Book Ranking, indicating nontrivial parametric overlap with 2022–2024 publications—making the 21 post-2025 discoveries and future rolling waves critical for contamination-free tracking; (2) native vendor harnesses are coupled to each model, conflating base scientific reasoning with CLI engineering; (3) CoreMech rubric verification over the 111 rule bricks and 59 contrastive pairs still depends on automated LLM grading; and (4) the 71-task scope focuses strictly on human genetics rather than broader experimental biology.

The **remaining gap** and recommended **next control** are rolling post-cutoff waves strictly newer than all evaluated model weights, fixed-harness cross-model ablations to disentangle model vs. scaffold gains, and standardized cost-per-discovery and expert-agreement audits.
<!-- EVIDENCE:limitations:END -->
