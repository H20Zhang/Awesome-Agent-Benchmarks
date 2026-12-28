# RepoDiet

<!-- RELEASE-REFERENCE:START -->
> [!NOTE]
> **Best at release (historical reference)** · `Initial release: 2026-12-23` · [Original source](https://arxiv.org/html/2612.39207v1)<br>
> **Claude Code · Claude Opus 5.5 — Mean Gated F1 (0–1): 0.494** (best of 5 agents (0.790 Recall, 0.462 Precision, 0.933 Gate)); **Claude Code · Claude Haiku 5.5 — Mean Gated F1 (0–1): 0.455** (runner-up (0.451 3-round mean; Vulture static baseline 0.167))<br>
> <sub>Table 2: 164 Python cleanup tasks across 128 repos (1,635 required units, test + protected-contract safety gate), first-round Mean gated F1 (0–1). <em>Python-only corpus with 1-round Opus vs 3-round peers, no GPT-6/Gemini 4 coverage, and conservative historical reference commits.</em></sub>
<!-- RELEASE-REFERENCE:END -->

<!-- NOTE-NAV:START -->
[中文](repodiet.md) · **English** &nbsp;|&nbsp; [🏠 Home](../README.md#registry-coding) · [📚 Library](../library/README.en.md) · [🧭 By Facet](../library/by-facet.en.md) · [📊 Structured Results JSON](../data/results/repodiet.json)
<!-- NOTE-NAV:END -->

<!-- BENCHMARK-CARD:START -->
| At a Glance | Specification |
| --- | --- |
| **Area & Stage** | Coding & SWE Agents · 🔭 Frontier · `2026-12-23` |
| **Core Focus** | Repository code-deletion and maintenance benchmark of 164 historical cleanup tasks across 128 Python repos (1,635 required units across compatibility, expired deprecation, and internal dead code) scored by contract-and-test safety-gated F1; Claude Opus 5.5 leads at 0.494 (vs Vulture 0.167) while non-test safety gates catch 38.1% of rejected patches. |
| **Evaluation Facets** | `Repo-scale engineering and features` · `Debugging and defect repair` · `Test generation and verification` · `Code and research workspaces` · `Answer quality` · `Execution success` · `Robustness and safety` · `Deterministic metric` · `Executable verification` |
| **Primary Artifacts** | [📄 Paper](https://arxiv.org/abs/2612.39207v1) · [📊 Results JSON](../data/results/repodiet.json) · [📚 Citations: 0](https://openalex.org/W7254292857) |
| **Related Benchmarks** | [CyberPlayground](cyberplayground.en.md) · [MedSWE-Bench](medswe-bench.en.md) · [SciProgramBench](sciprogrambench.en.md) · [GoodCodeBench](goodcodebench.en.md) |
<!-- BENCHMARK-CARD:END -->

<!-- BENCHMARK-SCORES:START -->
<picture>
  <source media="(prefers-color-scheme: dark)" srcset="../assets/charts/repodiet-dark.svg" />
  <source media="(prefers-color-scheme: light)" srcset="../assets/charts/repodiet-light.svg" />
  <img alt="RepoDiet primary-track score comparison chart (Mean Gated F1 (0–1))" src="../assets/charts/repodiet-light.svg" width="100%" />
</picture>

<sub>Mean Gated F1 (0–1) · 5 recorded entries · 5 backbone models · Best recorded: 0.494 F1 (Claude Code / Claude Opus 5.5) · [Model × Benchmark](../matrix/model-x-benchmark.md) · [Method Adoption](../matrix/method-adoption.md) · [Raw JSON](../data/results/repodiet.json)</sub>
<!-- BENCHMARK-SCORES:END -->

<!-- EVIDENCE:reading:START -->
## Reading Status

- Status: `full-text-reviewed` (2026-12-28)
- Notes: Read all main sections (Introduction, Benchmark Design & Evidence Classes, Safety-Gated F1 Scoring, Experiments, Precision-Recall & Multi-Round Stability Analysis, Beyond-Reference Audits, Limitations) and all tables (Tables 1–20, covering evidence classes Table 1, first-round ranking Table 2, 3-round stability Table 9, class splits Tables 3/10, timing Table 12, gate rejection breakdown Table 16, and beyond-reference audits Tables 17–20) of the primary paper. No independent experiment reproduction.
- Verified sources:
  - [arXiv:2612.39207v1](https://arxiv.org/html/2612.39207v1) (`arXiv:2612.39207v1`)
<!-- EVIDENCE:reading:END -->

<!-- EVIDENCE:method:START -->
## What It Actually Measures and Delta Relative to Prior Benchmarks

**Measurement object**: RepoDiet (NUS and Peking University) evaluates **code-deletion judgment**—whether coding agents can accurately identify and safely remove obsolete compatibility layers, expired deprecations, and internal dead code from real repositories without breaking untested public contracts, entry points, or supported runtime versions. Curated from historical cleanup commits across `128` Python repositories, the benchmark contains `164` tasks and `1,635` required deletion units across three evidence classes (Table 1): **E1 Compatibility** (`1,301` units, `81` pure tasks), **E2 Expired deprecations** (`177` units, `21` pure tasks), and **E3 Internal dead code** (`157` units, `57` pure tasks, plus `5` mixed tasks).

**Delta compared to prior benchmarks**: Nearly every repository-level benchmark (SWE-bench, FeatureBench, Commit0) measures additive feature synthesis or bug patching while ignoring subtractive maintenance, where naive deletion silently violates public APIs or deprecation timelines missed by unit tests. RepoDiet introduces **safety-gated F1** (`Gated F1 = S_auto × F1`): beyond running repository test suites, `S_auto` deterministically enforces Python version compatibility, registered entry points, generated code artifacts, and protected public API / active deprecation deadlines, zeroing out any patch that breaks a protected contract.
<!-- EVIDENCE:method:END -->

<!-- EVIDENCE:setup:START -->
## Evaluation Protocol and Fair Comparison Contract

**Multi-round protocol and static baselines**: The main evaluation (Table 6) totals `2,460` runs across `164` tasks covering `5` coding agents (`Claude Opus 5.5` for 1 round in Claude Code; `Claude Haiku 5.5` and `Claude Sonnet 5.5` for 3 rounds in Claude Code; `GLM 5.3 Flash` for 3 rounds in ZCode; `DeepSeek V4.1 Flash` for 3 rounds in DeepSeek Harness) alongside `2` deterministic Vulture static-analysis pipelines (`>= 60` and `= 100` confidence, 1 round each). Each patch is scored on unit-level recall `R`, precision `P` (distinguishing required, optional, and excess deletions), and `S_auto`. Appendices audit beyond-reference deletions under relaxed scoring rules A/B/C and human preference pairs (Tables 17–20).
<!-- EVIDENCE:setup:END -->

<!-- EVIDENCE:result-1:START -->
## Core Quantitative Evidence

- Source: [arXiv:2612.39207v1](https://arxiv.org/html/2612.39207v1) (`Table 2; Table 7; Table 9; Table 12; Table 16`)
- Experimental conditions: Table 2 (arXiv:2612.39207v1; 164 historical code-cleanup tasks across 128 real Python repositories spanning 81 E1 compatibility, 21 E2 expired deprecation, 57 E3 internal dead-code, and 5 mixed tasks totaling 1,635 required deletion units; 2,460 total runs): first-round Mean gated F1 (0–1), pre-gate Recall, pre-gate Precision, safety Gate pass rate, tasks with any accepted hit (out of 164), and strict zero-excess Full credit tasks across 5 coding agents and 2 Vulture static pipelines.

| System | Mean gated F1 (0–1) | Recall | Precision | Gate pass rate | Any hit | Full credit |
| --- | --- | --- | --- | --- | --- | --- |
| Claude Opus 5.5 | 0.494 | 0.790 | 0.462 | 0.933 | 133 | 16 |
| Claude Haiku 5.5 | 0.455 | 0.755 | 0.425 | 0.902 | 126 | 16 |
| GLM 5.3 Flash | 0.415 | 0.775 | 0.399 | 0.835 | 120 | 8 |
| Claude Sonnet 5.5 | 0.410 | 0.467 | 0.472 | 0.927 | 93 | 32 |
| DeepSeek V4.1 Flash | 0.315 | 0.789 | 0.335 | 0.732 | 104 | 4 |
| Static pipeline (Vulture >= 60) | 0.167 | 0.210 | 0.224 | 0.835 | 43 | 9 |
| Static pipeline (Vulture = 100) | 0.147 | 0.183 | 0.194 | 0.860 | 36 | 8 |

**Key empirical findings**:
1. **High recall paired with low precision and widespread over-deletion**: `Claude Opus 5.5` leads at `0.494` Mean Gated F1 (`0.790` recall vs. `0.462` precision, only `16/164` strict zero-excess full-credit patches), far outperforming Vulture static pipelines (`0.167` / `0.147`). Conversely, `Claude Sonnet 5.5` achieves the highest precision (`0.472`) and doubles full-credit patches (`32/164`), yet stops so aggressively (median `8` turns / `50.7` s, Table 12) that recall drops to `0.467` (`71.9%` zero-hit rate on E3 dead code).
2. **Repository unit tests miss 38% of harmful deletions**: Across `2,132` agent runs (Table 16), `339` patches fail the safety gate—`210` fail repository tests, while **`129` (`38.1%`) pass all repository tests** and are caught only by non-test contract checks (`70` protected APIs/deadlines, `51` Python compatibility, `7` model generation, `1` entry point).
3. **Excess deletions are highly stochastic across repeats**: Although overall Gated F1 stays tight across 3 rounds (`SD 0.004–0.010`, Table 9), among `227` full-recall gate-passing task instances, **`80.2%` (`182/227`) delete different excess blocks across rounds** (`DeepSeek` `93.0%`, `GLM` `91.4%`, `Haiku` `84.9%`, Table 7), showing unstable scoping outside clear target signals.
<!-- EVIDENCE:result-1:END -->

<!-- EVIDENCE:limitations:START -->
## Limitations, Confounders, and Remaining Coverage Gap

- **Score boundary and confounders**: (1) Coverage is limited to Python (`128` repos) and excludes statically typed compiled ecosystems (Go, Rust, TypeScript, Java, C++) where compilers/linkers change dead-code discoverability; (2) `Claude Opus 5.5` ran 1 round while the other four agents ran 3 rounds, three distinct agent harnesses were used (`Claude Code`, `ZCode`, `DeepSeek Harness`), and OpenAI GPT-6 and Google Gemini 4 families were not evaluated; (3) reference cleanup commits may omit other genuinely dead code—relaxed beyond-reference scoring rules A/B/C lift model means by `0.01–0.04` (Table 19), signaling partial reference-commit conservatism.
- **Unmeasured scope and next control**: The benchmark does not yet measure downstream consumer telemetry awareness, multi-PR staged deprecation rollouts, or interactive maintainer review. The next control should expand to statically typed languages, run GPT-6 and Gemini 4 models under a unified harness for 3 rounds each, and incorporate audited valid beyond-reference deletions into an evolving ground truth.
<!-- EVIDENCE:limitations:END -->
