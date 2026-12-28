# SciProgramBench

<!-- RELEASE-REFERENCE:START -->
> [!NOTE]
> **Best at release (historical reference)** · `Initial release: 2026-12-16` · [Original source](https://arxiv.org/html/2612.26678v1)<br>
> **Claude Code · Claude Opus 5.5 — With-Oracle Pass Rate (%): 62.8%** (best of 15 models (16.7% Wrong, 17.6% LRR, 33.1% without oracle)); **Codex · GPT-6 Astra (medium) — With-Oracle Pass Rate (%): 59.0%** (runner-up (26.3% Wrong, 9.4% LRR, 34.3% without oracle))<br>
> <sub>Table 2: 25 scientific software rebuilds across 6 domains (32,708 deterministic tests, 6h / 1,000 steps, With Oracle), official Pass rate (%) and Science Wrong-answer rate (%). <em>Single-run evaluation across 5 harnesses and mixed effort levels (23 Claude Code runs stopped with active subagents), and ChimeraX binaries cannot be redistributed.</em></sub>
<!-- RELEASE-REFERENCE:END -->

<!-- NOTE-NAV:START -->
[中文](sciprogrambench.md) · **English** &nbsp;|&nbsp; [🏠 Home](../README.md#registry-coding) · [📚 Library](../library/README.en.md) · [🧭 By Facet](../library/by-facet.en.md) · [📊 Structured Results JSON](../data/results/sciprogrambench.json)
<!-- NOTE-NAV:END -->

<!-- BENCHMARK-CARD:START -->
| At a Glance | Specification |
| --- | --- |
| **Area & Stage** | Coding & SWE Agents · 🔭 Frontier · `2026-12-16` |
| **Core Focus** | From-scratch scientific software reconstruction benchmark spanning 25 pinned CLI, Python-library, and desktop GUI products across 6 domains (1,886 capability leaves, 32,708 hidden tests including 4,825 independent scientific truth checks); across 15 models, Claude Opus 5.5 leads at 62.8% Pass (17.6% LRR) yet still gets 16.7% of answered science cases wrong. |
| **Evaluation Facets** | `Code generation and algorithms` · `Repo-scale engineering and features` · `Test generation and verification` · `Architecture refactoring and review` · `Code and research workspaces` · `Multimodal and GUI` · `Answer quality` · `Execution success` · `Robustness and safety` · `Deterministic metric` · `Executable verification` |
| **Primary Artifacts** | [📄 Paper](https://arxiv.org/abs/2612.26678v1) · [📊 Results JSON](../data/results/sciprogrambench.json) · [📚 Citations: 0](https://openalex.org/W7252735007) |
| **Related Benchmarks** | [ProgramBench Pro](programbench-pro.en.md) · [WebsiteBench](websitebench.en.md) · [NL2FullStack](nl2fullstack.en.md) · [Spec2Repo](spec2repo.en.md) |
<!-- BENCHMARK-CARD:END -->

<!-- BENCHMARK-SCORES:START -->
<picture>
  <source media="(prefers-color-scheme: dark)" srcset="../assets/charts/sciprogrambench-dark.svg" />
  <source media="(prefers-color-scheme: light)" srcset="../assets/charts/sciprogrambench-light.svg" />
  <img alt="SciProgramBench primary-track score comparison chart (With-Oracle Pass Rate (%))" src="../assets/charts/sciprogrambench-light.svg" width="100%" />
</picture>

<sub>With-Oracle Pass Rate (%) · 45 recorded entries · 14 backbone models · Best recorded: 62.8% (Claude Code / Claude Opus 5.5) · [Model × Benchmark](../matrix/model-x-benchmark.md) · [Method Adoption](../matrix/method-adoption.md) · [Raw JSON](../data/results/sciprogrambench.json)</sub>
<!-- BENCHMARK-SCORES:END -->

<!-- EVIDENCE:reading:START -->
## Reading Status

- Status: `full-text-reviewed` (2026-12-28)
- Notes: Read all main sections (Introduction, Related Work, SciProgramBench, Evaluation Protocol, Experiments, Analysis & Downstream Usability Study, Conclusion) and Appendices A–D of the primary paper covering the 25-product catalog Table 3, 15-model leaderboard Table 2, per-interface oracle Table 4, downstream 217-task silent-wrong-answer Table 5, copied-code audit Table 6, and Appendix D Limitations. No independent experiment reproduction.
- Verified sources:
  - [arXiv:2612.26678v1](https://arxiv.org/html/2612.26678v1) (`arXiv:2612.26678v1`)
<!-- EVIDENCE:reading:END -->

<!-- EVIDENCE:method:START -->
## What It Actually Measures and Delta Relative to Prior Benchmarks

**Measurement object**: SciProgramBench (CMU, UNC, UCL, Notre Dame, and Pittsburgh) evaluates whether coding agents can rebuild complete, real scientific software products from scratch while rigorously disentangling **program-side software behavior** from **science-side numerical and domain correctness**. The suite covers `25` pinned releases across `6` scientific domains (8 Chemistry, 6 Genomics, 5 Crystallography, 4 Spectroscopy, 1 Electronics, 1 Microscopy) and `3` interface modalities (`10` CLI tools such as AutoDock Vina, HMMER, NCBI BLAST+, ngspice, Open Babel, SAMtools, ViennaRNA; `7` Python libraries such as Gemmi, OpenMM, PySCF, RDKit, phonopy, spglib; `8` desktop GUIs such as Avogadro, Fityk, Gwyddion, Jalview, LabPlot, Olex2, UGENE). Each product is decomposed into a frozen capability tree totaling `1,886` leaves and `32,708` hidden deterministic cases (`6,072` program-side + `26,636` science-side, including `4,825` checked against independent mathematical/physical truth via closed-form formulas, invariants, published tables, or independent implementations, with `33` confirmed upstream bugs isolated into a defect tier).

**Delta compared to prior benchmarks**: Scientific coding suites (SciCode, ScienceAgentBench, SWE-bench Science) evaluate isolated functions, scripts, or repo patches without an executable product reference; whole-program suites (ProgramBench, MirrorCode) include few scientific targets and grade program behavior alone without independent scientific truth checks. SciProgramBench uses zero LLM judges and reports two official metrics—**Pass rate (%)** and **Wrong-answer rate (%) on answered science cases**—plus auxiliary **Leaf Resolution Rate (LRR)** and a `217`-task downstream scientific usability study.
<!-- EVIDENCE:method:END -->

<!-- EVIDENCE:setup:START -->
## Evaluation Protocol and Fair Comparison Contract

**Offline dual-setting and memorization audit**: Starting from an empty `/workspace` and public docs inside an offline container (`3` CPUs, `4–6` GB RAM, outbound traffic restricted to model APIs, original source/binaries banned), each agent gets `6` hours and `1,000` steps to rebuild each product twice: **Without Oracle** (documentation only) and **With Oracle** (execute-only black-box access to the original release, `2,000–4,000` query cap). Experiments cover `15` models across `5` harnesses (`Claude Code`, `Codex`, `Antigravity CLI`, `DeepSeek Harness`, `Qwen Code`). A `644`-workspace copied-code audit (Appendix C.6, Table 6) confirms `11/14` models copy `<= 0.14%` of lines; even `Opus 5.5` (`4.31%`) shows a `-0.06` rank correlation between copied share and pass rate (excluding its four most-copied libraries slightly raises LRR to `18.6%`).
<!-- EVIDENCE:setup:END -->

<!-- EVIDENCE:result-1:START -->
## Core Quantitative Evidence

- Source: [arXiv:2612.26678v1](https://arxiv.org/html/2612.26678v1) (`Table 2; Table 3; Table 4; Table 5; Table 6`)
- Experimental conditions: Table 2 (arXiv:2612.26678v1; all 25 real scientific software products across 6 domains—10 CLI, 7 Python libraries, 8 desktop GUIs; 1,886 capability leaves, 32,708 hidden cases including 4,825 independent scientific truth checks; 6-hour / 1,000-step offline rebuild across 15 models in 5 harnesses): product-averaged Pass rate (%), pooled answered-science Wrong-answer rate (%, lower is safer), and Leaf Resolution Rate LRR (%) with and without black-box oracle access.

| Model | Harness | Oracle Pass (%) | Oracle Wrong ↓ (%) | Oracle LRR (%) | No-Oracle Pass (%) | No-Oracle Wrong ↓ (%) | No-Oracle LRR (%) |
| --- | --- | --- | --- | --- | --- | --- | --- |
| Claude Opus 5.5 | Claude Code | 62.8 | 16.7 | 17.6 | 33.1 | 31.3 | 6.2 |
| GPT-6 Astra | Codex | 59.0 | 26.3 | 9.4 | 34.3 | 39.9 | 2.7 |
| GPT-6 Sol | Codex | 40.6 | 43.2 | 4.1 | 23.5 | 51.3 | 1.8 |
| Claude Sonnet 5.5 | Claude Code | 37.9 | 29.3 | 7.3 | 29.0 | 42.1 | 3.8 |
| GPT-6.1 Terra | Codex | 34.1 | 42.7 | 3.0 | 17.7 | 51.4 | 0.6 |
| Gemini 4 Hydrogen | Antigravity CLI | 24.2 | 55.3 | 2.1 | 23.4 | 54.1 | 1.4 |
| Claude Haiku 5.5 | Claude Code | 22.8 | 49.6 | 1.5 | 15.0 | 56.0 | 0.9 |
| DeepSeek V4.1 Flash | DeepSeek Harness | 21.3 | 63.5 | 1.1 | 14.5 | 68.9 | 0.5 |
| GLM-5.3-Flash | Claude Code | 14.2 | 67.9 | 0.4 | 12.3 | 70.7 | 0.7 |
| Gemini 3.8 Flash | Antigravity CLI | 14.0 | 72.9 | 0.7 | 12.0 | 72.5 | 0.6 |
| GPT-6 Luna | Codex | 7.8 | 74.1 | 0.2 | 7.4 | 82.8 | 0.3 |
| Nemotron 3.5 Super VL | Codex | 4.9 | 84.4 | 0.1 | 3.8 | 87.5 | 0.1 |
| Nemotron 3.5 Lightning | Codex | 1.4 | 94.2 | 0.0 | 1.6 | 92.6 | 0.0 |
| Qwen3.8-27B | Qwen Code | 1.3 | 83.7 | 0.0 | 2.3 | 74.7 | 0.1 |
| gpt-oss-120b | Codex | 0.9 | 96.9 | 0.0 | 1.5 | 97.3 | 0.0 |

**Key empirical findings**:
1. **Rebuilds run widely yet return silent wrong science, with zero products fully rebuilt**: With oracle access, `Claude Opus 5.5` leads at `62.8%` Pass rate (`95% CI 51.6%–72.9%`) yet gets `16.7%` (`3,196/19,106`) of answered science cases wrong and fully resolves only `17.6%` of capability leaves (`87.4%` coverage). `GPT-6 Astra` follows at `59.0%` Pass, `26.3%` Wrong, and `9.4%` LRR (vs. `87.7%` on general-purpose ProgramBench), while best open-weight `DeepSeek V4.1 Flash` passes `21.3%` with `63.5%` wrong science answers. Even across `16` top rebuilds passing `>= 80%` of program cases, `8.6%` of answered science cases remain wrong.
2. **Oracle access fills missing outputs more than fixing wrong science; weak models claim false completion**: Oracle access lifts the top four models by `+16` to `+30 pp`, yet transcript analysis shows agents routinely observe oracle mismatches without fixing them (`GPT-6 Sol` observed `806` mismatches across `1,863` comparisons while overall wrong science cases stayed at `29.9%` vs. `30.8%`). Meanwhile, `Nemotron` models falsely declare a complete rebuild in `81/84` self-ended runs passing a median `0.7%` of cases.
3. **Silent wrong values propagate directly into downstream research**: Running `GPT-6 Sol` on `217` public scientific tasks with the originals vs. the best rebuilds nearly quadruples task failure (`7.4% -> 27.6%`, exact McNemar `p < 10^-11`) and lifts silent wrong answers from `9` to `38`—the user agent trusted `29/29` wrong rebuild values without doubt (e.g., ngspice current `110 -> 0`, ViennaRNA MFE frequency `0.49 -> 0.0017`, ChimeraX aromatic atoms `10 -> 0`).
<!-- EVIDENCE:result-1:END -->

<!-- EVIDENCE:limitations:START -->
## Limitations, Confounders, and Remaining Coverage Gap

- **Score boundary and confounders**: (1) Grading tests one pinned release on fixed inputs (with `106` network/external/rendering features excluded across 20 products), so passing all cases does not guarantee equivalence on arbitrary new scientific inputs; (2) single-run evaluation per model–product–setting omits run-to-run variance; (3) `5` different harnesses and mixed effort levels (`Astra` medium vs. `Sol/Terra` high; `23` Claude Code runs prematurely terminated while background subagents were still active) confound model comparisons; (4) `UCSF ChimeraX` licensing prohibits redistributing the binary (grader/results only); (5) the downstream study uses a single AI user (`GPT-6 Sol`) rather than human scientists.
- **Unmeasured scope and next control**: High-performance parallel PDE/HPC simulators (astrophysics, climate, CFD), rich 3D visual GUI verification beyond accessibility trees, and runtime/memory efficiency are not yet evaluated. The next control should add multi-run variance intervals, unified-harness comparisons without subagent truncation, human-scientist downstream studies, and a public open leaderboard.
<!-- EVIDENCE:limitations:END -->
