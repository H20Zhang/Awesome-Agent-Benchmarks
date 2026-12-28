# SWE-Quant

<!-- RELEASE-REFERENCE:START -->
> [!NOTE]
> **Best at release (historical reference)** · `Initial release: 2026-12-14` · [Original source](https://arxiv.org/html/2612.21946v1)<br>
> **Unified Shell Harness · GPT-6.2-Sol — Overall Pass@1 (%): 53.5%** (best of 19 models (62.2% single-file, 40.7% multi-file, 1.0% cap)); **Unified Shell Harness · DeepSeek-V4.1-Flash — Overall Pass@1 (%): 47.5%** (best open-weight (behind GPT-6.2-Astra 53.0%, Opus 5.5 52.0%))<br>
> <sub>Table 2: 200 real 2026 quant finance PR tasks (12 Python repos, 26,847 dual-container fail-closed tests, unified 50-step/1,200s harness), Overall Pass@1 (%). <em>The 50-step cap truncates exploratory models up to 82%, scope is Python-only, and full task containers await post-acceptance release.</em></sub>
<!-- RELEASE-REFERENCE:END -->

<!-- NOTE-NAV:START -->
[中文](swe-quant.md) · **English** &nbsp;|&nbsp; [🏠 Home](../README.md#registry-coding) · [📚 Library](../library/README.en.md) · [🧭 By Facet](../library/by-facet.en.md) · [📊 Structured Results JSON](../data/results/swe-quant.json)
<!-- NOTE-NAV:END -->

<!-- BENCHMARK-CARD:START -->
| At a Glance | Specification |
| --- | --- |
| **Area & Stage** | Coding & SWE Agents · 🔭 Frontier · `2026-12-14` |
| **Core Focus** | Quantitative finance software engineering benchmark of 200 real 2026 PR-grounded tasks across 12 institutional Python repos and 26,847 tests under dual-container fail-closed grading (50-step/1,200s unified harness); GPT-6.2-Sol leads 19 models at 53.5% (40.7% multi-file) while 72.0% of failures are silent quantitative/regression defects. |
| **Evaluation Facets** | `Issue resolution and patching` · `Repo-scale engineering and features` · `Debugging and defect repair` · `Code and research workspaces` · `Execution success` · `Robustness and safety` · `Efficiency and cost` · `Deterministic metric` · `Executable verification` |
| **Primary Artifacts** | [📄 Paper](https://arxiv.org/abs/2612.21946v1) · [🌐 Project](https://swe-quant.github.io/) · [📊 Results JSON](../data/results/swe-quant.json) · [📚 Citations: 0](https://openalex.org/W7252400362) |
| **Related Benchmarks** | [DeeperSWE](deeperswe.en.md) · [SWE-Lancer](swe-lancer.en.md) · [GameSWE](gameswe.en.md) · [SWE-bench-Live](swe-bench-live.en.md) |
<!-- BENCHMARK-CARD:END -->

<!-- BENCHMARK-SCORES:START -->
<picture>
  <source media="(prefers-color-scheme: dark)" srcset="../assets/charts/swe-quant-dark.svg" />
  <source media="(prefers-color-scheme: light)" srcset="../assets/charts/swe-quant-light.svg" />
  <img alt="SWE-Quant primary-track score comparison chart (Overall Pass@1 (%))" src="../assets/charts/swe-quant-light.svg" width="100%" />
</picture>

<sub>Overall Pass@1 (%) · 38 recorded entries · 17 backbone models · Best recorded: 53.5% (Unified Shell Harness / GPT-6.2 Sol) · [Model × Benchmark](../matrix/model-x-benchmark.md) · [Method Adoption](../matrix/method-adoption.md) · [Raw JSON](../data/results/swe-quant.json)</sub>
<!-- BENCHMARK-SCORES:END -->

<!-- EVIDENCE:reading:START -->
## Reading Status

- Status: `full-text-reviewed` (2026-12-28)
- Notes: Read all main sections (Introduction, Benchmark Construction & Dual-Container Fail-Closed Grading, Quantitative Invariants, Experiments, Domain Pillar & Failure Taxonomy Analysis, Limitations, Conclusion) and all tables (Table 2 full 19-model leaderboard, Table 3 five quantitative pillars, Table 4 pairwise Jaccard overlap, Table 5 quantitative invariant taxonomy) of the primary paper, and verified https://swe-quant.github.io/ is accessible online. No independent experiment reproduction.
- Verified sources:
  - [arXiv:2612.21946v1](https://arxiv.org/html/2612.21946v1) (`arXiv:2612.21946v1`)
  - [SWE-Quant Project Page](https://swe-quant.github.io/) (`Project page`)
<!-- EVIDENCE:reading:END -->

<!-- EVIDENCE:method:START -->
## What It Actually Measures and Delta Relative to Prior Benchmarks

**Measurement object**: SWE-Quant (MAYU Lab, SenseTime, and SMU) measures whether coding agents can preserve strict mathematical, financial, and numerical invariants while resolving real pull-request engineering tasks in institutional quantitative finance repositories. The benchmark spans `200` 2026 PR-grounded tasks (`119` single-file, `81` multi-file) across `12` production Python quant libraries (`skfolio`, `OptimalPortfolios`, `QuantInvestStrats`, `empyrical`, `alphalens`, `pyfolio`, `qlib`, `freqtrade`, `alpaca-py`, `jesse`, `arch`, `StochVolModels`) and `26,847` executable tests covering five quantitative pillars (Table 5): **Portfolio Optimization** (`66` tasks: convex QP/SOCP/CVaR duality, risk-budget parity, PSD covariance shrinkage), **Factor Research** (`55`: point-in-time alignment, zero lookahead, leverage accounting), **Trading Execution & Backtesting** (`46`: fee reservation under capital caps, stop/TP ordering), **Econometrics** (`19`: HAC/Newey–West bandwidths, GARCH stationarity), and **Stochastic Volatility & PDEs** (`14`: Dupire local variance, Crank–Nicolson boundary mass conservation).

**Delta compared to prior benchmarks**: General SWE suites (SWE-bench Verified/Pro/Live) focus on web/CLI/utility repos where syntactic or standard logic bugs dominate, missing the core hazard of quantitative finance—patches that compile and run cleanly while silently introducing lookahead leakage or violating mathematical invariants. SWE-Quant pairs fresh 2026 quant PRs with **dual-container fail-closed grading** separating the agent workspace from an immutable verification container so test tampering or runner faults always fail closed.
<!-- EVIDENCE:method:END -->

<!-- EVIDENCE:setup:START -->
## Evaluation Protocol and Fair Comparison Contract

**Unified constrained protocol**: All `19` evaluated models (`13` closed-source + `6` open-weight) run inside the same minimal shell coding harness under a strict `50`-step, `1,200`-second cap per task, enabling fair cross-model comparisons while exposing step efficiency and cap saturation (`Cap %`). Isolated verification containers replay submitted patches on clean base commits across all `26,847` fail-to-pass and pass-to-pass tests, disaggregated across the five quant pillars (Table 3) and pairwise Jaccard overlap across the eight family leaders (Table 4).
<!-- EVIDENCE:setup:END -->

<!-- EVIDENCE:result-1:START -->
## Core Quantitative Evidence

- Source: [arXiv:2612.21946v1](https://arxiv.org/html/2612.21946v1) (`Table 2; Table 3; Table 4; Table 5`)
- Experimental conditions: Table 2 (arXiv:2612.21946v1; all 200 real 2026 PR-grounded quantitative finance tasks across 12 institutional Python repositories and 26,847 executable tests—119 single-file and 81 multi-file; unified minimal shell harness with 50-step / 1,200s cap under dual-container fail-closed grading): Overall, Single-file, and Multi-file Pass@1 (%), mean steps, mean time (s), and budget-cap rate Cap (%) across all 19 evaluated models (13 closed + 6 open-weight).

| Model | Overall Pass@1 (%) | Single-file (%) | Multi-file (%) | Avg. Steps | Avg. Time (s) | Cap (%) |
| --- | --- | --- | --- | --- | --- | --- |
| GPT-6.2-Sol | 53.5 | 62.2 | 40.7 | 14.5 | 259.2 | 1.0 |
| GPT-6.2-Astra | 53.0 | 61.3 | 40.7 | 13.7 | 219.2 | 3.5 |
| Claude Opus 5.5 | 52.0 | 60.5 | 39.5 | 15.2 | 352.8 | 10.0 |
| Claude Fable 5.1 | 48.5 | 57.1 | 35.8 | 24.1 | 473.4 | 15.5 |
| DeepSeek-V4.1-Flash | 47.5 | 58.0 | 32.1 | 35.5 | 665.9 | 48.5 |
| Claude Haiku 5.5 | 46.0 | 58.0 | 28.4 | 43.6 | 701.5 | 66.0 |
| GPT-5.6-Luna | 45.0 | 57.1 | 27.2 | 11.4 | 171.1 | 0.0 |
| MiniMax-M4 | 44.5 | 58.8 | 23.5 | 44.6 | 646.1 | 74.0 |
| Seed-2.1-Pro | 44.0 | 55.5 | 27.2 | 35.1 | 831.2 | 60.5 |
| Kimi-K3.1-Pro | 43.5 | 56.3 | 24.7 | 26.5 | 844.7 | 49.0 |
| Qwen3.8-Max | 43.0 | 55.5 | 24.7 | 44.1 | 850.1 | 82.0 |
| Seed-2.1-Turbo | 41.5 | 52.1 | 25.9 | 34.3 | 741.8 | 35.5 |
| GLM-5.2 | 41.5 | 53.8 | 23.5 | 43.2 | 718.0 | 66.0 |
| Claude Sonnet 5 | 40.5 | 53.8 | 21.0 | 33.9 | 530.7 | 39.0 |
| Seed-2.1-Lite | 40.0 | 52.9 | 21.0 | 39.9 | 680.4 | 55.0 |
| Qwen3.7-Max | 38.5 | 49.6 | 22.2 | 39.4 | 363.4 | 37.0 |
| Qwen3.6-Plus | 35.0 | 46.2 | 18.5 | 44.0 | 516.7 | 60.5 |
| Qwen3.6-35B-A3B | 33.0 | 45.4 | 14.8 | 44.9 | 229.3 | 62.5 |
| Qwen3.5-27B-A3B | 31.0 | 42.9 | 13.6 | 44.1 | 255.1 | 62.5 |

**Key empirical findings**:
1. **Top models barely clear 53% overall and stall at 40.7% on multi-file tasks**: `GPT-6.2-Sol` (`53.5%`), `GPT-6.2-Astra` (`53.0%`), and `Claude Opus 5.5` (`52.0%`) lead while solving efficiently (`13.7–15.2` steps, `1.0%–10.0%` cap rate). `DeepSeek-V4.1-Flash` leads open-weight models at `47.5%` (nearly matching `Claude Fable 5.1` at `48.5%`), followed by `MiniMax-M4` (`44.5%`) and `Kimi-K3.1-Pro` (`43.5%`). Multi-file performance drops `20–30 pp` across every model, peaking at `40.7%`.
2. **72.0% of failures are silent quantitative or regression defects**: Error taxonomy shows `72.0%` of failures stem from violated financial/mathematical invariants or subtle regressions (dropped budget constraints, lookahead misalignment, omitted fee buffers, non-conserved PDE mass) versus just `9.7%` generic software-engineering errors. **Portfolio Optimization** is the hardest pillar (peaking at `37.9%`), followed by **Factor Research** (`52.7%`), while **Econometrics** reaches `78.9%` (Table 3).
3. **Stark step-budget truncation across open and mid-tier models**: Outside OpenAI and top Anthropic models, `50`-step / `1,200` s caps truncate `48.5%–82.0%` of runs (`Qwen3.8-Max` `82.0%`, `MiniMax-M4` `74.0%`, `Haiku 5.5` and `GLM-5.2` `66.0%`), while family leaders show complementary solved sets (`0.667–0.860` pairwise Jaccard overlap, Table 4).
<!-- EVIDENCE:result-1:END -->

<!-- EVIDENCE:limitations:START -->
## Limitations, Confounders, and Remaining Coverage Gap

- **Score boundary and confounders**: (1) The strict `50`-step / `1,200` s cap disproportionately truncates exploratory models (`66%–82%` cap rates), potentially confounding reasoning capability with turn efficiency; (2) all `200` tasks target `12` open-source Python quant research repos, excluding low-latency production C++/Rust/Kdb+ trading engines; (3) Google Gemini 4 models are absent, and full dataset artifacts are slated for public release upon acceptance (currently project overview at `swe-quant.github.io`).
- **Unmeasured scope and next control**: Unit-test-based PR grading does not evaluate tick-replay latency/throughput, cross-architecture numerical drift, or Monte Carlo convergence statistics. The next control should publish the full 200-task containers, add higher-step-budget ablations (150–250 steps) plus Gemini 4 baselines, and extend into C++/Rust execution codebases.
<!-- EVIDENCE:limitations:END -->
