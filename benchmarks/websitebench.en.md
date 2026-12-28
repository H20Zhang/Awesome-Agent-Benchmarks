# WebsiteBench

<!-- RELEASE-REFERENCE:START -->
> [!NOTE]
> **Best at release (historical reference)** · `Initial release: 2026-12-23` · [Original source](https://arxiv.org/html/2612.39766v1)<br>
> **Claude Code · Claude Opus 5.5 (max) — Overall Mc (%): 26.1%** (best of 8 models (71.2% T1, 21.8% T2, 35.7% T3, $305.1/site)); **Codex CLI · GPT-6.1 Sol (max) — Overall Mc (%): 20.2%** (runner-up at lower cost (15.9% T2, $35.8/site))<br>
> <sub>Table 2: 70-site black-box full-stack rebuild (46,916 deterministic hidden tests, 16h Harbor 0.25.0, max effort), test-pooled Overall Mc (%). <em>Stubbed services and JS/CSS stripping trade production realism for reproducibility, SSIM >= 0.99 is strict on minor shifts, and GPT-6.1 Sol uses Codex CLI vs Claude Code.</em></sub>
<!-- RELEASE-REFERENCE:END -->

<!-- NOTE-NAV:START -->
[中文](websitebench.md) · **English** &nbsp;|&nbsp; [🏠 Home](../README.md#registry-coding) · [📚 Library](../library/README.en.md) · [🧭 By Facet](../library/by-facet.en.md) · [📊 Structured Results JSON](../data/results/websitebench.json)
<!-- NOTE-NAV:END -->

<!-- BENCHMARK-CARD:START -->
| At a Glance | Specification |
| --- | --- |
| **Area & Stage** | Coding & SWE Agents · 🔭 Frontier · `2026-12-23` |
| **Core Focus** | Black-box full-stack website reconstruction benchmark of 70 self-hosted sites and 46,916 deterministic hidden tests across Request (T1), dual-executor Browser + SSIM>=0.99 (T2), and System (T3) tiers under a 16-hour offline build budget; Claude Opus 5.5 leads 8 frontier models at just 26.1% Overall ($305.1/site). |
| **Evaluation Facets** | `Code generation and algorithms` · `Repo-scale engineering and features` · `Test generation and verification` · `Architecture refactoring and review` · `Web and live search` · `Code and research workspaces` · `Multimodal and GUI` · `Execution success` · `Trajectory quality` · `Efficiency and cost` · `Deterministic metric` · `Executable verification` |
| **Primary Artifacts** | [📄 Paper](https://arxiv.org/abs/2612.39766v1) · [💻 Code](https://github.com/TIGER-AI-Lab/WebsiteBench) · [🌐 Project](https://website-bench.com/) · [📊 Results JSON](../data/results/websitebench.json) · [📚 Citations: 1](https://openalex.org/W7254340424) |
| **Related Benchmarks** | [ProgramBench Pro](programbench-pro.en.md) · [SciProgramBench](sciprogrambench.en.md) · [Spec2Repo](spec2repo.en.md) · [NL2FullStack](nl2fullstack.en.md) |
<!-- BENCHMARK-CARD:END -->

<!-- BENCHMARK-SCORES:START -->
<picture>
  <source media="(prefers-color-scheme: dark)" srcset="../assets/charts/websitebench-dark.svg" />
  <source media="(prefers-color-scheme: light)" srcset="../assets/charts/websitebench-light.svg" />
  <img alt="WebsiteBench primary-track score comparison chart (Overall Mc (%))" src="../assets/charts/websitebench-light.svg" width="100%" />
</picture>

<sub>Overall Mc (%) · 16 recorded entries · 8 backbone models · Best recorded: 26.1% (Claude Code (max) / Claude Opus 5.5) · [Model × Benchmark](../matrix/model-x-benchmark.md) · [Method Adoption](../matrix/method-adoption.md) · [Raw JSON](../data/results/websitebench.json)</sub>
<!-- BENCHMARK-SCORES:END -->

<!-- EVIDENCE:reading:START -->
## Reading Status

- Status: `full-text-reviewed` (2026-12-28)
- Notes: Read all main sections (Introduction, Benchmark Design, Evaluation Protocol, Main Results, Trajectory & Human-Trace Analysis, Limitations, Conclusion) and Appendices A–E of the primary paper covering category Table 1, scale Table 4, access Table 5, runtime Table 6, validation Table 9, main leaderboard Table 2, exploration Tables 12–13, and stopping Table 14, and verified https://website-bench.com/ and https://github.com/TIGER-AI-Lab/WebsiteBench are accessible online. No independent experiment reproduction.
- Verified sources:
  - [arXiv:2612.39766v1](https://arxiv.org/html/2612.39766v1) (`arXiv:2612.39766v1`)
  - [WebsiteBench Homepage](https://website-bench.com/) (`Project page`)
  - [TIGER-AI-Lab/WebsiteBench](https://github.com/TIGER-AI-Lab/WebsiteBench) (`Official GitHub`)
<!-- EVIDENCE:reading:END -->

<!-- EVIDENCE:method:START -->
## What It Actually Measures and Delta Relative to Prior Benchmarks

**Measurement object**: WebsiteBench (TIGER-AI-Lab, UBC, Waterloo, CMU, and collaborators) measures whether coding agents can actively explore unfamiliar full-stack websites through a restricted browser gateway and rebuild them offline into runnable applications within a 16-hour budget. The corpus spans 70 expert-authored self-hosted websites across 9 domains (E-commerce 20, Food 11, Professional services 9, Content 8, Events 6, Productivity 5, Travel 5, Education 4, Jobs 2; 20-site audited subset has median 33 URL paths, 65 API endpoints, and 3,169 reference LOC), evaluated against `46,916` hidden deterministic tests (median `561.5`/site, range `302–2,016`).

**Delta compared to prior benchmarks**: Web-agent suites (WebArena, VisualWebArena, Mind2Web) only operate existing sites, whereas screenshot- or video-to-code suites (Design2Code, Vision2Web, IWR-Bench) supply fixed artifacts and rarely verify backend persistence, multi-user isolation, or error recovery. WebsiteBench strips JavaScript, CSS, raw HTML exports, and server source behind a browser-only gateway (permitting media download) and requires agents to deliver an offline-built (`compile.sh`) single-process (`executable`) full-stack server. Grading eliminates LLM judges entirely across three tiers: **T1 Request** (HTTP checks), **T2 Browser** (L1 single-page, L2 cross-page state, L3 restart persistence / multi-user access / error recovery, requiring BOTH deterministic Playwright and Browser Use executors to pass plus baseline-normalized visual SSIM ≥ `0.99`), and **T3 System** (runtime contracts).
<!-- EVIDENCE:method:END -->

<!-- EVIDENCE:setup:START -->
## Evaluation Protocol and Fair Comparison Contract

**Deterministic isolated protocol**: Runs execute in Harbor 0.25.0 containers (16-hour generation limit, 20-minute offline relocated build, 8-hour verifier limit with 8 vCPUs / 8 GiB RAM, loopback-only candidate networking, local mail and payment sandboxes). Main experiments evaluate 8 frontier models at `max` effort (`Claude Code 2.1.268` for 7 models; `Codex CLI` for `GPT-6.1 Sol`). Build/launch failures and absent candidates score zero while remaining in the denominator; only infrastructure-invalidated runs are excluded (`67–70` eligible sites per model).

**Empirical validation (Table 9)**: (1) **Oracle repeatability**: two independent full runs across all 70 reference sites pass `100%` of `46,916` tests (`1.0` raw reward); (2) **Implementation invariance and defect sensitivity**: on Confluence and Simplify-Jobs, 4 valid alternative implementations changing storage/CSS/API internals pass `70/70` tests with zero regressions, while 10 defective variants fail `107/107` targeted tests (visual defects score `0.13–0.68` SSIM vs. `0.99` threshold); (3) **Cross-machine repeatability**: re-evaluating 18 submissions yields `7,508/7,510` (`99.97%`) identical verdicts, `< 0.0001` SSIM variance, and `1,447/1,447` (`100%`) Playwright/Browser Use agreement.
<!-- EVIDENCE:setup:END -->

<!-- EVIDENCE:result-1:START -->
## Core Quantitative Evidence

- Source: [arXiv:2612.39766v1](https://arxiv.org/html/2612.39766v1) (`Table 2; Table 9; Tables 12–14`)
- Experimental conditions: Table 2 (arXiv:2612.39766v1; 70 self-hosted full-stack websites, 46,916 hidden tests, 16-hour exploration-and-build budget in Harbor 0.25.0 at max effort; Claude Code 2.1.268 for 7 models and Codex CLI for GPT-6.1 Sol): test-pooled Overall Mc (%) across 67–70 eligible sites, Request (T1) / Browser (T2, dual Playwright + Browser Use with SSIM >= 0.99) / System (T3) pass rates (%), and mean per-task API cost, tokens, and turns across 8 frontier models.

| Model | Overall (%) | Request T1 (%) | Browser T2 (%) | System T3 (%) | Mean Cost | Mean Tokens | Mean Turns |
| --- | --- | --- | --- | --- | --- | --- | --- |
| Claude Opus 5.5 | 26.1 | 71.2 | 21.8 | 35.7 | $305.1 | 1,095.6M | 2,234.8 |
| GPT-6.1 Sol | 20.2 | 59.7 | 15.9 | 31.8 | $35.8 | 136.5M | 1,023.1 |
| Claude Opus 5 | 17.1 | 58.8 | 12.9 | 28.8 | $202.0 | 352.6M | 807.8 |
| GLM-5.3-Flash | 14.7 | 42.6 | 11.4 | 26.2 | $4.9 | 154.2M | 565.2 |
| DeepSeek-V4.1-Flash | 13.5 | 39.9 | 9.8 | 29.7 | $4.6 | 133.1M | 583.3 |
| Grok 4.6 | 12.1 | 39.3 | 8.3 | 29.5 | $75.0 | 37.1M | 396.5 |
| Kimi K3 | 10.6 | 41.0 | 6.8 | 25.6 | $36.1 | 83.7M | 574.1 |
| Qwen3.8-Max | 7.3 | 28.7 | 4.1 | 22.8 | $9.6 | 30.3M | 253.5 |

**Key empirical findings**:
1. **Severe under-saturation centered on stateful workflows**: `Claude Opus 5.5` leads Overall at just `26.1%` (averaging `$305.1`, `1.10B` tokens, and `2,235` turns per site), followed by `GPT-6.1 Sol` at `20.2%` (`$35.8`/site), while open-weight `GLM-5.3-Flash` (`14.7%`, `$4.9`) and `DeepSeek-V4.1-Flash` (`13.5%`, `$4.6`) trail closely at <2% of the spend. While T1 Request scores reach `71.2%`, T2 stateful Browser + visual scores collapse to `4.1%–21.8%`.
2. **Even human exploration traces leave stateful logic largely unsolved**: Across all 8 models, `89.7%` (`6,028/6,723`) of explored stateful workflows still fail in submitted code (`85.3%` even for Opus 5.5). Supplying expert human traces on 18 paired `Grok 4.6` sites lifts median pre-edit workflow coverage from `40.0%` to `77.8%`, yet unweighted mean score rises only from `2.8%` to `9.8%` (`+7.0 pp`, `p = 0.039`), mostly by rescuing zero-score launch failures.
3. **Premature self-termination without end-to-end verification**: Six of eight models stop below 5 median hours (`82.4%–100%` self-ended; `GLM-5.3-Flash` stops at `0.99` h median). Adding an explicit verification exit hook on Lowe's pushes `Grok 4.6` from `1.0` h (`0%`) to `10.9` h (`31.2%`).
<!-- EVIDENCE:result-1:END -->

<!-- EVIDENCE:limitations:START -->
## Limitations, Confounders, and Remaining Coverage Gap

- **Score boundary and confounders**: (1) Local stubbed services and JS/CSS filtering trade real-world production realism for deterministic reproducibility; (2) strict binary checkpoint SSIM ≥ `0.99` is sensitive to minor rendering shifts and does not measure interactive usability; (3) test-pooled scoring (`M_c`) weights large test suites (EveryPlate `2,016` tests) much more heavily than smaller sites (Hipcamp `302`); (4) `GPT-6.1 Sol` runs on Codex CLI whereas the other 7 models run on Claude Code, 1–3 sites are excluded per model due to infrastructure failures, and single-trial runs omit run-to-run variance.
- **Unmeasured scope and next control**: Single-process candidate restrictions forbid multi-process architectures, and the benchmark does not assess concurrent traffic load, security hardening, or code maintainability. The next control should report multi-trial variance, matched-harness/matched-budget comparisons, and layout-tolerant semantic visual checks alongside strict SSIM.
<!-- EVIDENCE:limitations:END -->
