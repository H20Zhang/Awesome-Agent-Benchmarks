# DeeperSWE

<!-- RELEASE-REFERENCE:START -->
> [!NOTE]
> **Best at release (historical reference)** · `Initial release: 2026-12-18` · [Original source](https://arxiv.org/html/2612.30583v1)<br>
> **mini-swe-agent · GPT-6.2-Sol (max) — DeeperSWE Pass@1 (%): 35.9%** (best of 5 models (53.1% orig; 37.8% on Hard, +21.6 pp lead)); **mini-swe-agent · Qwen4-Max — DeeperSWE Pass@1 (%): 25.0%** (runner-up (ties #1 at 37.0% on Medium, drops to 16.2% on Hard))<br>
> <sub>Table 2: DeeperSWE 64 expanded multi-file tasks across 7 languages (α=1.0, unified mini-swe-agent, 250 steps, single-commit git reset), Pass@1 (%). <em>45 of 64 tasks derive from DeepSWE, Claude 5.5 and Gemini 4 are not yet evaluated, and public repo release is pending.</em></sub>
<!-- RELEASE-REFERENCE:END -->

<!-- NOTE-NAV:START -->
[中文](deeperswe.md) · **English** &nbsp;|&nbsp; [🏠 Home](../README.md#registry-coding) · [📚 Library](../library/README.en.md) · [🧭 By Facet](../library/by-facet.en.md) · [📊 Structured Results JSON](../data/results/deeperswe.json)
<!-- NOTE-NAV:END -->

<!-- BENCHMARK-CARD:START -->
| At a Glance | Specification |
| --- | --- |
| **Area & Stage** | Coding & SWE Agents · 🔭 Frontier · `2026-12-18` |
| **Core Focus** | Deterministic call-graph helper-carving benchmark (SWE-Carve) expanding 64 paired multi-file tasks across 51 repos and 7 languages (mean 156 removed helpers / 2,662 LOC, 91.7% full deletions) without changing issues, tests, or containers; all 5 frontier models drop 17.2–32.8 pp (top GPT-6.2-Sol 35.9%) with a Medium-vs-Hard ranking reversal and +102% trainable RL variance. |
| **Evaluation Facets** | `Issue resolution and patching` · `Repo-scale engineering and features` · `Debugging and defect repair` · `Multi-language engineering` · `Code and research workspaces` · `Execution success` · `Robustness and safety` · `Efficiency and cost` · `Deterministic metric` · `Executable verification` |
| **Primary Artifacts** | [📄 Paper](https://arxiv.org/abs/2612.30583v1) · [📊 Results JSON](../data/results/deeperswe.json) · [📚 Citations: 1](https://openalex.org/W7253843313) |
| **Related Benchmarks** | [GameSWE](gameswe.en.md) · [SWE-bench-Live](swe-bench-live.en.md) · [SWE-GPU-Bench](swe-gpu-bench.en.md) · [Multi-SWE-bench](multi-swe-bench.en.md) |
<!-- BENCHMARK-CARD:END -->

<!-- BENCHMARK-SCORES:START -->
<picture>
  <source media="(prefers-color-scheme: dark)" srcset="../assets/charts/deeperswe-dark.svg" />
  <source media="(prefers-color-scheme: light)" srcset="../assets/charts/deeperswe-light.svg" />
  <img alt="DeeperSWE primary-track score comparison chart (DeeperSWE Pass@1 (%))" src="../assets/charts/deeperswe-light.svg" width="100%" />
</picture>

<sub>DeeperSWE Pass@1 (%) · 10 recorded entries · 5 backbone models · Best recorded: 35.9% (mini-swe-agent (max) / GPT-6.2 Sol) · [Model × Benchmark](../matrix/model-x-benchmark.md) · [Method Adoption](../matrix/method-adoption.md) · [Raw JSON](../data/results/deeperswe.json)</sub>
<!-- BENCHMARK-SCORES:END -->

<!-- EVIDENCE:reading:START -->
## Reading Status

- Status: `full-text-reviewed` (2026-12-28)
- Notes: Read all main sections (Introduction, Method SWE-Carve, Dataset Construction, Specification Audit, Experiments, Related Work, Conclusion, Limitations) and Appendices A–F of the primary paper covering dataset Tables 1/6/7/15, paired leaderboard Table 2, AST adapter Table 3, probing ablation Tables 4–5, warning & git-leakage Tables 8–9, effort scaling Table 10, per-language Table 11, Medium/Hard failure Table 12, and 5-level RL calibration Tables 13–16. No independent experiment reproduction.
- Verified sources:
  - [arXiv:2612.30583v1](https://arxiv.org/html/2612.30583v1) (`arXiv:2612.30583v1`)
<!-- EVIDENCE:reading:END -->

<!-- EVIDENCE:method:START -->
## What It Actually Measures and Delta Relative to Prior Benchmarks

**Measurement object**: DeeperSWE (Ant Group) evaluates deep multi-file code reconstruction by applying **SWE-Carve**, a deterministic LLM-free call-graph carving algorithm that expands existing localized repository tasks in place while preserving the exact original human issue description, test patch, and base Docker container. The evaluation benchmark comprises `64` strictly paired tasks across `51` repositories and `7` languages (Python `25`, TypeScript `20`, Go `8`, JavaScript `4`, Rust `4`, PHP `2`, Ruby `1`; sourced from DeepSWE `45`, SWE-bench Verified Hard `9`, SWE-bench Pro v2 `7`, and SWE-bench Multilingual `3`). Each expanded task modifies `>= 3` files and removes `>= 150` lines of code, averaging `156.0` test-verified helper functions and `2,662` removed LOC (median `1,256.5`; `91.7%` full deletion `μ_del` vs. `8.3%` compiler-compatible signature stubs `μ_sig`).

**Delta compared to prior benchmarks**: PR-mined suites (SWE-bench, SWE-bench Pro, Multi-SWE-bench) remain bounded by localized commit scope, whereas LLM-synthesized task generators (SWE-smith, SWE-Flow) risk prompt–test mismatch and require building new containers. SWE-Carve probes candidate call-graph neighbors in parallel containers without any LLM, keeping only supporting functions whose removal breaks target tests, and generates continuous difficulty levels `α ∈ [0, 1]` on the same base image (also expanding `4,504` open RL seeds into `20,433` multi-level RL instances). Containers enforce zero network access and single-commit `.git` history wipes (retaining `.git` inflates Pass@1 by `+10.0 pp` via `git log -p` leakage).
<!-- EVIDENCE:method:END -->

<!-- EVIDENCE:setup:START -->
## Evaluation Protocol and Fair Comparison Contract

**Unified harness and leakage controls**: All `5` frontier models (`GPT-6.2-Sol` max, `Qwen4-Max`, `DeepSeek-V4.1-Flash-1017`, `GLM-5.3`, `Kimi-K3.1-Pro`) run inside the identical `mini-swe-agent` scaffold under matched container budgets (`4` vCPUs, `16` GiB RAM, `250`-step cap, `3,000–3,600` s timeout, zero egress, single-commit `.git` reset), enabling clean apples-to-apples paired comparisons (`α = 0` vs. `α = 1.0`).

**Specification inferability audit**: Auditing `12,550` failed assertions under a solver-visible context boundary (`100.0%` inter-auditor agreement on `342` calibration cases) verifies that `89.8%` (`11,272/12,550`) reflect requirements inferable from the unmodified issue and surviving call-site contracts; `99.2%` (`1,268`) of the `10.2%` false negatives come from one parameterized Go test suite (`< 0.3%` across the remaining 63 tasks) and are excluded from official clean benchmark scoring.
<!-- EVIDENCE:setup:END -->

<!-- EVIDENCE:result-1:START -->
## Core Quantitative Evidence

- Source: [arXiv:2612.30583v1](https://arxiv.org/html/2612.30583v1) (`Table 2; Table 10; Table 11; Table 12`)
- Experimental conditions: Table 2 (arXiv:2612.30583v1; all 64 paired multi-file tasks across 51 repos and 7 languages—>=3 modified files and >=150 removed LOC per task, averaging 156.0 removed functions and 2,662 LOC with 91.7% full deletions; unified mini-swe-agent, 4 vCPUs / 16 GiB RAM, 250-step cap, 3,000–3,600s timeout, zero network, single-commit git reset): Original (α=0) vs. SWE-Carve Expanded DeeperSWE (α=1.0) Pass@1 (%), paired drop Δ (pp), and Medium (150–999 LOC, 27 tasks) vs. Hard (>=1,000 LOC, 37 tasks) splits across 5 frontier models.

| Model | Original Pass@1 (%) | DeeperSWE Pass@1 (%) | Drop Δ (pp) | Medium Exp (%) | Hard Exp (%) | Budget Exhausted (%) |
| --- | --- | --- | --- | --- | --- | --- |
| GPT-6.2-Sol | 53.1 | 35.9 | -17.2 | 33.3 | 37.8 | 15.6 |
| Qwen4-Max | 48.4 | 25.0 | -23.4 | 37.0 | 16.2 | 39.1 |
| DeepSeek-V4.1-Flash | 51.6 | 21.9 | -29.7 | 37.0 | 10.8 | 9.4 |
| GLM-5.3 | 42.2 | 12.5 | -29.7 | 25.9 | 2.7 | 62.5 |
| Kimi-K3.1-Pro | 45.3 | 12.5 | -32.8 | 7.4 | 16.2 | 34.4 |

**Key empirical findings**:
1. **Uniform 17–33 pp drop expands model separation 7×**: On the 64 unmodified tasks, top models cluster tightly (`GPT-6.2-Sol` `53.1%`, `DeepSeek-V4.1-Flash` `51.6%`, `Qwen4-Max` `48.4%`; `#1` lead only `+1.6 pp`). After SWE-Carve expansion, Pass@1 falls by `17.2–32.8 pp` (`12.5%–35.9%`), widening `GPT-6.2-Sol`'s lead `7.0×` to `+10.9 pp`, eliminating all `10` tasks previously solved by `5/5` models (`10 -> 0`), and lifting discriminative `1–2/5`-solved tasks from `16` to `31` (`+94%`).
2. **Sharp ranking reversal between Medium and Hard tiers**: On Medium (`150–999` LOC, `27` tasks), `Qwen4-Max` and `DeepSeek-V4.1-Flash` tie for `#1` at `37.0%` ahead of `GPT-6.2-Sol` (`33.3%`). On Hard (`>= 1,000` LOC, `37` tasks), `GPT-6.2-Sol` surges to `37.8%`, beating all four peers by at least `+21.6 pp` (`2.7%–16.2%`).
3. **Dual deep-reconstruction failure modes and +102% RL variance recovery**: On Hard tasks (Table 12), `GLM-5.3` (`75.7%`), `Qwen4-Max` (`59.5%`), and `Kimi-K3.1-Pro` (`48.6%`) predominantly exhaust the 250-step/timeout budget, whereas `DeepSeek-V4.1-Flash` finishes in-budget yet submits wrong patches (`75.7%`); timeouts quadruple (`20 -> 79`) and paired turns grow `1.16×–2.24×`. On `363` sampled RL seeds, five-level expansion doubles trainable GRPO instances with nonzero reward variance (`108 -> 218`, `+102%`).
<!-- EVIDENCE:result-1:END -->

<!-- EVIDENCE:limitations:START -->
## Limitations, Confounders, and Remaining Coverage Gap

- **Score boundary and confounders**: (1) Benchmark size is `64` paired tasks dominated by DeepSWE (`45/64` overall, `35/37` of Hard), leaving PHP (`2`), Ruby (`1`), and Multilingual (`3`) very small, and Anthropic Claude 5.5/Fable and Google Gemini 4 families are not yet evaluated; (2) expansion depth is bounded by existing test-patch coverage (`T_eval`); (3) statically typed compiled languages (Go, Java, Rust) frequently require signature stubs (`μ_sig`) during large-scale RL carving rather than full deletion; (4) code and dataset links are marked "will be publicly released" in v1 without a live repo URL yet.
- **Unmeasured scope and next control**: End-to-end multi-round RL training on the `20,433` expanded instances has not yet been run to confirm downstream benchmark gains, and module-level coordinated deletion across static build graphs remains future work. The next control should publish the public repo/containers, add Claude 5.5 and Gemini 4 baselines, and run end-to-end GRPO training ablations.
<!-- EVIDENCE:limitations:END -->
