# ProgramBench Pro

<!-- RELEASE-REFERENCE:START -->
> [!NOTE]
> **Best at release (historical reference)** · `Initial release: 2026-12-21` · [Original source](https://lab.einsia.ai/programbench-pro)<br>
> **Claude Code · Claude Sonnet 5.5 (max) — Episode Pass Rate (%): 69.1%** (best of 21 configs (84.9% full-stack web, $580.1/task)); **Codex CLI · GPT-6 Astra (max) — Episode Pass Rate (%): 67.4%** (leads desktop doc (69.4%), media (52.6%), and TUI (86.6%))<br>
> <sub>Table 1 / Official Leaderboard: 37 mature apps (3,756 episodes, 8h offline Harbor 0.24.0 black-box rebuild, Kimi K3 high frontend verifier + deterministic backend scripts), Overall Episode Pass Rate (%). <em>Agentic frontend verification carries +2.14 pp human-reviewed bias, while Codex vs Claude Code harness differences and >15x cost gaps confound raw model comparisons.</em></sub>
<!-- RELEASE-REFERENCE:END -->

<!-- NOTE-NAV:START -->
[中文](programbench-pro.md) · **English** &nbsp;|&nbsp; [🏠 Home](../README.md#registry-coding) · [📚 Library](../library/README.en.md) · [🧭 By Facet](../library/by-facet.en.md) · [📊 Structured Results JSON](../data/results/programbench-pro.json)
<!-- NOTE-NAV:END -->

<!-- BENCHMARK-CARD:START -->
| At a Glance | Specification |
| --- | --- |
| **Area & Stage** | Coding & SWE Agents · 🔭 Frontier · `2026-12-21` |
| **Core Focus** | Black-box real-world GUI application reconstruction benchmark of 37 mature open-source apps (4.13M LoC across full-stack web, browser front-end, desktop document, desktop media, and terminal TUI), grading 3,756 end-to-end episodes via hybrid agentic frontend + deterministic backend checkpoints across 21 model–effort configs (top Claude Sonnet 5.5 max at 69.1%). |
| **Evaluation Facets** | `Code generation and algorithms` · `Repo-scale engineering and features` · `Test generation and verification` · `Architecture refactoring and review` · `Web and live search` · `Code and research workspaces` · `Multimodal and GUI` · `Execution success` · `Trajectory quality` · `Efficiency and cost` · `Deterministic metric` · `Executable verification` · `LLM judge` |
| **Primary Artifacts** | [📄 Paper](https://arxiv.org/abs/2612.33947v1) · [🌐 Project](https://lab.einsia.ai/programbench-pro) · [📊 Results JSON](../data/results/programbench-pro.json) · [📚 Citations: 0](https://openalex.org/W7254001213) |
| **Related Benchmarks** | [WebsiteBench](websitebench.en.md) · [SciProgramBench](sciprogrambench.en.md) · [Spec2Repo](spec2repo.en.md) · [NL2FullStack](nl2fullstack.en.md) |
<!-- BENCHMARK-CARD:END -->

<!-- BENCHMARK-SCORES:START -->
<picture>
  <source media="(prefers-color-scheme: dark)" srcset="../assets/charts/programbench-pro-dark.svg" />
  <source media="(prefers-color-scheme: light)" srcset="../assets/charts/programbench-pro-light.svg" />
  <img alt="ProgramBench Pro primary-track score comparison chart (Episode Pass Rate (%))" src="../assets/charts/programbench-pro-light.svg" width="100%" />
</picture>

<sub>Episode Pass Rate (%) · 21 recorded entries · 10 backbone models · Best recorded: 69.1% (Claude Code (max) / Claude Sonnet 5.5) · [Model × Benchmark](../matrix/model-x-benchmark.md) · [Method Adoption](../matrix/method-adoption.md) · [Raw JSON](../data/results/programbench-pro.json)</sub>
<!-- BENCHMARK-SCORES:END -->

<!-- EVIDENCE:reading:START -->
## Reading Status

- Status: `full-text-reviewed` (2026-12-28)
- Notes: Read all main sections (Introduction, ProgramBench Pro, Experiments, Analysis, Benchmark Validation, Related Work, Conclusion) and Appendices A–C of the primary paper covering the 37-application catalog Tables 3–4, runtime contracts Table 5, experimental settings Table 6, human-agreement Table 2, and episode construction Table 7, and verified all 21 model–effort leaderboard rows on https://lab.einsia.ai/programbench-pro. No independent experiment reproduction.
- Verified sources:
  - [arXiv:2612.33947v1](https://arxiv.org/html/2612.33947v1) (`arXiv:2612.33947v1`)
  - [ProgramBench Pro Leaderboard](https://lab.einsia.ai/programbench-pro) (`Official leaderboard`)
<!-- EVIDENCE:reading:END -->

<!-- EVIDENCE:method:START -->
## What It Actually Measures and Delta Relative to Prior Benchmarks

**Measurement object**: ProgramBench Pro (Tsinghua, PKU, Einsia.AI, and collaborators) tests whether coding agents can independently explore, architect, and rebuild 37 mature real-world open-source applications from an empty workspace within an 8-hour offline budget using only black-box runtime access. The 37 upstream targets span `4,130,235` total lines of code (averaging `18.1K` GitHub stars, up to `84K`) across five categories: **Full-stack web** (7, e.g., Gitea, Grocy, Navidrome), **Browser front-end** (7, e.g., BentoPDF, drawDB, SVG-edit), **Desktop document** (8, e.g., Joplin, Gnumeric, Zotero), **Desktop media** (7, e.g., Audacity, darktable, MuseScore Studio), and **Terminal TUI** (8, e.g., lazygit, VisiData, Tig). Agents receive no source code, feature list, or hidden tests.

**Delta compared to prior benchmarks**: Issue-fixing suites like SWE-bench operate within fixed architectures, repo-generation suites such as Commit0 and NL2Repo-Pro provide explicit specifications or stubs, prior black-box suites (ProgramBench, MirrorCode) focus on CLI programs, and web-UI benchmarks focus on static or shallow rendering. ProgramBench Pro advances black-box reconstruction to full browser, native X11/AT-SPI desktop, and pseudo-terminal GUI applications evaluated at the **episode** level: across `3,756` end-to-end episodes (`5,267` frontend and `53,128` backend checkpoints), an episode passes only if every frontend and backend checkpoint succeeds.
<!-- EVIDENCE:method:END -->

<!-- EVIDENCE:setup:START -->
## Evaluation Protocol and Fair Comparison Contract

**Isolation and hybrid verification protocol**: Development and hidden grading execute in separate Harbor 0.24.0 containers (4 vCPUs, 16 GiB RAM, 20 GiB disk, 8-hour budget, offline except model APIs, with dangerous reference plugins disabled). Across 21 model–effort configurations of 11 frontier models (777 task evaluations), GPT models use `Codex CLI 0.162.1` and all other models use `Claude Code CLI 2.1.296`. Each episode starts from a fresh state: `Kimi K3 (high)` acts as the frontend agentic verifier comparing candidate screens against frozen reference screenshots, while deterministic scripts check API, CLI, clipboard, and file state.

**Evaluation validity and human calibration**: (1) **Oracle check**: evaluating the 37 unmodified upstream applications achieves `98.4%` overall (`97.14%–99.36%` by category, `1.6 pp` evaluator interaction loss); (2) **Verifier sensitivity**: re-evaluating 185 saved candidates with `GPT-6.1 Sol (high)` shifts means by `-2.1 pp` with Pearson `r = 0.9998` and zero rank swaps; (3) **Blinded human review** (Table 2, 370 stratified episodes, `98.92%` pre-adjudication inter-rater agreement): weighted agreement reaches `92.80%` for `Kimi K3` (`+2.14 pp` bias, `3.73%` FNR, `11.92%` FPR) and `91.47%` for `GPT-6.1 Sol` (`-1.68 pp` bias).
<!-- EVIDENCE:setup:END -->

<!-- EVIDENCE:result-1:START -->
## Core Quantitative Evidence

- Source: [ProgramBench Pro Leaderboard](https://lab.einsia.ai/programbench-pro) (`Official Leaderboard Table 1; arXiv:2612.33947v1 Section 3.2 & Table 2`)
- Experimental conditions: Official leaderboard https://lab.einsia.ai/programbench-pro and paper Table 1 (arXiv:2612.33947v1; all 37 mature open-source applications, 3,756 episodes, 5,267 frontend checkpoints, and 53,128 backend checkpoints; Harbor 0.24.0 isolated containers, 8-hour offline black-box rebuild; Codex CLI 0.162.1 for GPT models and Claude Code 2.1.296 for others; Kimi K3 high frontend agentic verifier + deterministic backend scripts): best-effort configuration for all 11 evaluated models (all 21 model–effort configs recorded in the structured results).

| Model | Effort | Overall (%) | Full-stack web (%) | Browser front-end (%) | Desktop document (%) | Desktop media (%) | Terminal TUI (%) |
| --- | --- | --- | --- | --- | --- | --- | --- |
| Claude Sonnet 5.5 | max | 69.1 | 84.9 | 64.3 | 62.3 | 48.3 | 84.7 |
| GPT-6 Astra | max | 67.4 | 69.6 | 55.6 | 69.4 | 52.6 | 86.6 |
| Claude Opus 5.5 | max | 67.2 | 70.9 | 70.7 | 64.9 | 47.3 | 80.6 |
| GPT-6.1 Sol | max | 64.6 | 65.6 | 60.5 | 62.0 | 48.5 | 83.8 |
| Kimi K3.1 Pro | max | 34.0 | 35.0 | 24.2 | 26.8 | 21.7 | 59.6 |
| GPT-6 Luna | max | 22.0 | 26.6 | 13.5 | 17.4 | 11.7 | 39.1 |
| DeepSeek-V4.1-Flash-1017 | max | 21.9 | 33.3 | 15.4 | 18.1 | 12.5 | 29.6 |
| HY4 | max | 19.9 | 17.0 | 13.9 | 18.5 | 6.1 | 40.9 |
| Doubao-Seed-Evolving-1105 | high | 17.2 | 25.3 | 11.3 | 16.8 | 5.2 | 26.4 |
| Qwen3.8 Max | xhigh | 15.9 | 22.5 | 8.5 | 12.4 | 5.7 | 29.3 |
| GLM 5.3 Flash | max | 13.6 | 28.8 | 7.7 | 12.3 | 3.2 | 15.9 |

**Key empirical findings**:
1. **Best score stays below 70% with stark modality and cost gaps**: `Claude Sonnet 5.5 (max)` leads at `69.1%` (`84.9%` on full-stack web at `$580.1`/task), followed by `GPT-6 Astra (max)` (`67.4%`), `Claude Opus 5.5 (max)` (`67.2%`), and Pareto-efficient `GPT-6.1 Sol (max)` (`64.6%` at `$38.0`/task), while 7 of 11 models stay below `35%`. Character-grid Terminal TUI reaches `86.6%`, whereas visually rich Desktop Media peaks at just `52.6%`.
2. **Multi-agent orchestration drives complex web coverage**: Sonnet spawns parallel subagents in 36/37 tasks (`17.0`/task overall; `24.6`/task and `91.8%` of tool calls on full-stack web). Disabling delegation drops Sonnet by `15.0 pp` overall (`69.1% -> 54.2%`) and `23.8 pp` on full-stack web, collapsing passes on episodes with ≥150 checkpoints from `16/19` to `0/19`.
3. **Systematic time miscalibration and hollow self-tests**: Without a clock check in the last 15 minutes, agents underestimate remaining time by a median of `-40.6` min (`42.9%` off by >1 hour). Among 31 runs whose own self-tests report `100%` pass, `45.2%` (14/31) score under `30%`: auditing 124 failed episodes shows `76.6%` stem from features or behavioral variants never probed in the reference software.
<!-- EVIDENCE:result-1:END -->

<!-- EVIDENCE:limitations:START -->
## Limitations, Confounders, and Remaining Coverage Gap

- **Score boundary and confounders**: (1) Frontend verification relies on `Kimi K3 (high)`, introducing a `+2.14 pp` upward score bias and `11.92%` false positive rate compared to human review; (2) GPT models run in Codex CLI while non-GPT models run in Claude Code—and Sonnet's lead depends heavily on Claude Code subagent orchestration at `$580.1`/task—confounding base model skill with harness parallelism and inference spend; (3) single-trial evaluation across 37 mature public open-source applications omits run-to-run variance and retains potential prior familiarity with upstream UI workflows.
- **Unmeasured scope and next control**: Offline packaging excludes network-backed services, plugin ecosystems, and hardware-accelerated workloads, and grading ignores code maintainability, UI responsiveness, and resource efficiency. The next control should enforce unified harness/cost-matched tracks, introduce private or newly authored applications to audit memorization, and report multi-trial confidence intervals.
<!-- EVIDENCE:limitations:END -->
