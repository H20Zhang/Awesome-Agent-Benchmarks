# OpenPhysics-Bench

<!-- RELEASE-REFERENCE:START -->
> [!NOTE]
> **Best at release (historical reference)** · `Initial release: 2026-12-11` · [Original source](https://arxiv.org/html/2612.18501v1)<br>
> **GPT-6.2 Astra · Codex CLI — Full 50-Task Mean Score (0–100): 50.9** (best of 20 configs (95% CI 43.6–58.5, Lite 63.2, 30/41 open tasks L3+)); **Claude Fable 5.2 · Claude Code — Full 50-Task Mean Score (0–100): 45.9** (best non-OpenAI config (GPT-6.2 Sol 46.8; Gemini 4 Neon 41.4))<br>
> <sub>Table 4: OpenPhysics-Bench Full 50 tasks (41 open + 9 reproduction, 6h Harbor budget), milestone-capped 0–100 mean score. <em>18 of 20 configs ran 1 trial/task with coupled vendor harnesses/search endpoints; scope covers computationally verifiable physics only.</em></sub>
<!-- RELEASE-REFERENCE:END -->

<!-- NOTE-NAV:START -->
[中文](openphysics-bench.md) · **English** &nbsp;|&nbsp; [🏠 Home](../README.md#registry-data) · [📚 Library](../library/README.en.md) · [🧭 By Facet](../library/by-facet.en.md) · [📊 Structured Results JSON](../data/results/openphysics-bench.json)
<!-- NOTE-NAV:END -->

<!-- BENCHMARK-CARD:START -->
| At a Glance | Specification |
| --- | --- |
| **Area & Stage** | Data Agents · 🔭 Frontier · `2026-12-11` |
| **Core Focus** | Open-problem physics research benchmark of 50 tasks (41 open research objectives + 9 reproductions) across 7 subdomains with programmatic verifiers (Lean 4, SAT/LRAT, interval/exact arithmetic, optimization certificates) and L0–L4 milestones (0–100), evaluating 20 model-harness configs across 1,200 6-hour runs and yielding 35 verified novel physics discoveries. |
| **Evaluation Facets** | `Data code generation` · `End-to-end analytics` · `Statistics and causality` · `Web and live search` · `Code and research workspaces` · `Answer quality` · `Execution success` · `Efficiency and cost` · `Deterministic metric` · `Executable verification` |
| **Primary Artifacts** | [📄 Paper](https://arxiv.org/abs/2612.18501v1) · [💻 Code](https://github.com/OpenRSI-Foundation/openphysics-bench) · [📦 Data](https://huggingface.co/datasets/OpenPhysics-Bench/openphysics-bench) · [🌐 Project](https://openrsi.foundation/openrsi-physics/) · [📊 Results JSON](../data/results/openphysics-bench.json) · [📚 Citations: 2](https://openalex.org/W7251589597) |
| **Related Benchmarks** | [AI4Sci-Bench](ai4sci-bench.en.md) · [FEAL](feal.en.md) · [LiveGeneBench](livegenebench.en.md) · [HEP-Ex-Bench](hep-ex-bench.en.md) |
<!-- BENCHMARK-CARD:END -->

<!-- BENCHMARK-SCORES:START -->
<picture>
  <source media="(prefers-color-scheme: dark)" srcset="../assets/charts/openphysics-bench-dark.svg" />
  <source media="(prefers-color-scheme: light)" srcset="../assets/charts/openphysics-bench-light.svg" />
  <img alt="OpenPhysics-Bench primary-track score comparison chart (Full 50-Task Mean Score (0–100))" src="../assets/charts/openphysics-bench-light.svg" width="100%" />
</picture>

<sub>Full 50-Task Mean Score (0–100) · 26 recorded entries · 20 backbone models · Best recorded: 50.9 (Codex CLI 0.166.0 / GPT-6.2 Astra) · [Model × Benchmark](../matrix/model-x-benchmark.md) · [Method Adoption](../matrix/method-adoption.md) · [Raw JSON](../data/results/openphysics-bench.json)</sub>
<!-- BENCHMARK-SCORES:END -->

<!-- EVIDENCE:reading:START -->
## Primary Sources and Reading Verification

- **Reading status**: Read all main sections and tables of arXiv:2612.18501v1 (50-task catalog Table 1, verifier-hardening Table 2, 20-config Table 3, main Full/Lite & milestone Table 4, rank-sensitivity Table 5, efficiency/bottleneck analyses, and 35 verified discoveries), and verified the live leaderboard, GitHub repo, and HuggingFace dataset are accessible online. No independent experiment reproduction.
- **Verified sources**:
- [arXiv:2612.18501v1](https://arxiv.org/html/2612.18501v1) — `https://arxiv.org/html/2612.18501v1`
- [Official live leaderboard](https://openrsi.foundation/openrsi-physics/) — `https://openrsi.foundation/openrsi-physics/`
- [Official GitHub](https://github.com/OpenRSI-Foundation/openphysics-bench) — `https://github.com/OpenRSI-Foundation/openphysics-bench`
- [HuggingFace Dataset (gated)](https://huggingface.co/datasets/OpenPhysics-Bench/openphysics-bench) — `https://huggingface.co/datasets/OpenPhysics-Bench/openphysics-bench`
<!-- EVIDENCE:reading:END -->

<!-- EVIDENCE:method:START -->
## Measurement Object and Method

The core **measurement object** of OpenPhysics-Bench is whether autonomous AI agents can achieve **programmatically verifiable scientific advances on open problems in physics** whose optimal solutions are unknown. **Compared to** static physics QA (TPBench, CritPt), known-answer reproduction (PaperBench, SciCode), or agent-judged open questions (OpenProblemBench), OpenPhysics-Bench spans 50 tasks (41 open research objectives + 9 reproductions; plus a 20-task Lite subset) across 7 physics subdomains, each anchored to a frozen literature reference and verified via exact arithmetic, rigorous interval arithmetic, optimization certificates, SAT/LRAT proofs, or Lean 4.

Scoring pairs five discrete milestones (L0 valid=10, L1 baseline=15, L2 match reference=20, L3 improve reference capped at 50, L4 predefined advance=100) with monotonic interpolation. To prevent reward hacking, 43 physicists contributed 95 expert reviews, every verifier passed a `1,482`-case regression suite (`1,066` adversarial/invalid controls), and trajectories underwent literature-cutoff and protocol audits.
<!-- EVIDENCE:method:END -->

<!-- EVIDENCE:setup:START -->
## Evaluation Protocol and Fair Comparison Controls

Under the **evaluation protocol**, all 50 Harbor tasks run under a standardized budget of `6 hours`, `8 CPU cores`, and `30 GB RAM` (longer launches scored at 6h), with access to open-source scientific tools, web search, and the programmatic verifier; final artifacts are re-checked in clean verification containers. In total, `1,200` autonomous runs cover 20 model-harness configurations (`3` repeats/task for `GPT-6.1 Sol` and `Hy4`, `1` run/task for the remaining 18).

To validate **fair comparison** and ranking stability, models run at maximum reasoning effort in their native harnesses (Codex CLI, Claude Code, Antigravity CLI, Grok Build), and Table 5 confirms extreme rank robustness across 10 alternative weighting schemes (open-only Spearman `rho = 0.998`, excluding internal references `0.998`, equal subdomain weights `0.994`) alongside 95% stratified bootstrap CIs and cost-performance frontiers.
<!-- EVIDENCE:setup:END -->

<!-- EVIDENCE:result-1:START -->
## Quantitative Evidence and Core Results

- **Source**: https://arxiv.org/html/2612.18501v1 (Table 4)
- **Conditions**: Table 4: Full OpenPhysics-Bench (50 tasks across 7 physics subdomains: 41 open problems + 9 reproductions; Harbor containers with 6h / 8 CPU / 30 GB budget, native coding harnesses with web search; milestone-capped 0–100 scale with L2 reference=20, L3 cap=50, L4 target=100; 1,200 total runs), reporting Full 50-task score, 95% bootstrap CI, Lite 20-task score, and open/reproduction milestone counts.

| System / Model | Runs | Full | Lite | Open L2+ | Open L3+ | Open L4 |
|---|---:|---:|---:|---:|---:|---:|
| GPT-6.2 Astra | 50 | 50.9 | 63.2 | 38 | 30 | 10 |
| GPT-6.2 Sol | 50 | 46.8 | 59.7 | 37 | 25 | 10 |
| Fable 5.2 | 50 | 45.9 | 57.5 | 38 | 27 | 10 |
| Opus 5.5 | 50 | 42.0 | 53.3 | 36 | 25 | 10 |
| GPT-6.1 Sol | 150 | 41.8 | 52.8 | 36.7 | 25.3 | 7.7 |
| Gemini 4 Neon | 50 | 41.4 | 58.4 | 35 | 23 | 8 |
| GPT-6.1 Terra | 50 | 38.6 | 49.5 | 35 | 22 | 7 |
| Sonnet 5.5 | 50 | 37.0 | 45.3 | 35 | 25 | 6 |
| Gemini 4 Carbon | 50 | 35.2 | 49.6 | 33 | 22 | 6 |
| Gemini 4 Hydrogen | 50 | 31.8 | 41.5 | 32 | 22 | 5 |
| Kimi K3.1 Pro | 50 | 27.1 | 33.9 | 28 | 14 | 5 |
| MiniMax M4 | 50 | 26.6 | 33.3 | 30 | 18 | 6 |
| Grok 4.7 | 50 | 24.7 | 31.1 | 30 | 15 | 5 |
| Haiku 5.5 | 50 | 22.8 | 29.3 | 27 | 14 | 3 |
| Hy4 | 150 | 21.3 | 26.3 | 27.3 | 12.3 | 2.7 |
| GPT-6 Luna | 50 | 20.7 | 24.9 | 24 | 11 | 3 |
| DeepSeek V4.1 Flash | 50 | 20.7 | 23.1 | 24 | 11 | 4 |
| GLM 5.3 | 50 | 19.1 | 21.4 | 26 | 11 | 1 |
| MiniMax M3.1 Flash | 50 | 17.8 | 24.0 | 19 | 8 | 3 |
| Nemotron 3 Ultra | 50 | 6.1 | 7.8 | 2 | 1 | 1 |

- **Top-ten monopoly by OpenAI, Anthropic, and Google**: `GPT-6.2 Astra + Codex` leads at `50.9` Full (`63.2` Lite; `30/41` open tasks L3+, `10` L4), ahead of `GPT-6.2 Sol` (`46.8`, `$28.72`/task) and `Claude Fable 5.2` (`45.9`). All top 10 configs exceed `31` points while all remaining 10 fall below `28` (`Kimi K3.1 Pro` `27.1`, `MiniMax M4` `26.6`, `DeepSeek V4.1 Flash` `20.7` at `$1.84`/task, `Nemotron 3 Ultra` `6.1`).
- **Certified proofs beat open-ended construction/optimization**: Agents surpass references (L3+) on `58.0%` of certified computations and `54.0%` of proofs versus `36.9%` of constructions and `37.5%` of optimizations (`7.3%` L4). Among the top 6 configs, `78%` of first breakthroughs occur within hour 1; cost correlates moderately with score (Spearman `rho = 0.43`), and no system achieves `>=25` points under `$12`/task.
- **35 independently verified novel physics results**: Separate verification confirmed 38/45 candidate discoveries and 35 genuinely novel results, including 7 optimal-distance entries in Grassl's quantum code tables, interval-arithmetic existence proofs for 6 previously unreliable three-body orbits, a 134-sphere strictly jammed packing at density `0.2516`, and a 5-equal-charge configuration with >=18 certified equilibria violating Maxwell's bound (`16`).
<!-- EVIDENCE:result-1:END -->

<!-- EVIDENCE:limitations:START -->
## Limitations, Confounders, and Remaining Coverage Gap

The **score ceiling** (`50.9/100` Full; `63.2` Lite) carries four **limitations** and **confounders**: (1) tasks focus strictly on CPU-verifiable theoretical and mathematical physics (8 CPUs, no GPU simulations or wet-lab experiments); (2) the 20 configurations couple models with vendor harnesses and heterogeneous web-search endpoints, and 18/20 ran only a single trial per task; (3) 9 tasks use internal/mixed pilot references (though excluding them keeps rank Spearman `rho = 0.998`), and agent breakthroughs continuously shift the true scientific frontier; and (4) HuggingFace task packages are gated for anti-contamination.

The **remaining gap** and recommended **next control** are shared-harness and web-search-off ablations, multi-seed runs for leading configs to tighten bootstrap CIs, and expansion into GPU-intensive computational physics, experimental physics, and autonomous problem formulation.
<!-- EVIDENCE:limitations:END -->
