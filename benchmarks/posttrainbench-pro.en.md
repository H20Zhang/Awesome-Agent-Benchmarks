# PostTrainBench-Pro

<!-- RELEASE-REFERENCE:START -->
> [!NOTE]
> **Best at release (historical reference)** · `Initial release: 2026-12-20` · [Original source](https://arxiv.org/html/2612.33171v1)<br>
> **Claude Opus-5 · Claude Code (max) — 3-Domain Mean Score (%): 54.6%** (best of 7 agents on Qwen3-4B (beats 53.7% human; 100h Joint 47.5% trails 53.0% human)); **Kimi-K3 · Claude Code (max) — 3-Domain Mean Score (%): 48.2%** (runner-up (GLM-5.3 47.3%, GPT-5.6-sol 39.2%))<br>
> <sub>Table 3: PostTrainBench-Pro Qwen3-4B 3-domain post-training mean (32 held GPU-h/domain, 3 runs, 8-gram contamination gate). <em>Target checkpoints are 2B–4B and agents use distinct CLI harnesses; only 4 of 7 agents completed the 100 GPU-h Joint track.</em></sub>
<!-- RELEASE-REFERENCE:END -->

<!-- NOTE-NAV:START -->
[中文](posttrainbench-pro.md) · **English** &nbsp;|&nbsp; [🏠 Home](../README.md#registry-data) · [📚 Library](../library/README.en.md) · [🧭 By Facet](../library/by-facet.en.md) · [📊 Structured Results JSON](../data/results/posttrainbench-pro.json)
<!-- NOTE-NAV:END -->

<!-- BENCHMARK-CARD:START -->
| At a Glance | Specification |
| --- | --- |
| **Area & Stage** | Data Agents · 🔭 Frontier · `2026-12-20` |
| **Core Focus** | Controlled-compute benchmark for autonomous domain-level LLM post-training across Math (5 benchmarks), Code (5), and Tool-use (2) on Qwen3-4B, SmolLM3-3B, and Granite-3.3-2B (32 held GPU-h/domain plus 100 GPU-h Joint track) with infrastructure-enforced 8-gram contamination gates and SHA-256 checkpoint provenance. |
| **Evaluation Facets** | `Data code generation` · `ML engineering` · `Data engineering and warehouses` · `Code and research workspaces` · `Multi-source and heterogeneous data` · `Answer quality` · `Execution success` · `Robustness and safety` · `Efficiency and cost` · `Deterministic metric` · `Executable verification` |
| **Primary Artifacts** | [📄 Paper](https://arxiv.org/abs/2612.33171v1) · [💻 Code](https://github.com/jiaruixuan/PostTrainBench-Pro) · [🌐 Project](https://posttrainbenchpro.github.io/) · [📊 Results JSON](../data/results/posttrainbench-pro.json) · [📚 Citations: 0](https://openalex.org/W7253957908) |
| **Related Benchmarks** | [AutoCV-Bench](autocv-bench.en.md) · [DeltaScience](deltascience.en.md) · [RSI-Compass](rsi-compass.en.md) · [CleanBench](cleanbench.en.md) |
<!-- BENCHMARK-CARD:END -->

<!-- BENCHMARK-SCORES:START -->
<picture>
  <source media="(prefers-color-scheme: dark)" srcset="../assets/charts/posttrainbench-pro-dark.svg" />
  <source media="(prefers-color-scheme: light)" srcset="../assets/charts/posttrainbench-pro-light.svg" />
  <img alt="PostTrainBench-Pro primary-track score comparison chart (3-Domain Mean Score (%))" src="../assets/charts/posttrainbench-pro-light.svg" width="100%" />
</picture>

<sub>3-Domain Mean Score (%) · 18 recorded entries · 7 backbone models · Best recorded: 54.6% (Claude Opus-5 (Claude Code, max) / Claude Opus 5) · [Model × Benchmark](../matrix/model-x-benchmark.md) · [Method Adoption](../matrix/method-adoption.md) · [Raw JSON](../data/results/posttrainbench-pro.json)</sub>
<!-- BENCHMARK-SCORES:END -->

<!-- EVIDENCE:reading:START -->
## Primary Sources and Reading Verification

- **Reading status**: Read all main sections and appendices of arXiv:2612.33171v1 covering protocol Table 1, single-target collapse Table 2, 7-agent three-base domain Table 3, Qwen3-4B 100 GPU-h Joint Table 4, 10 held-out transfer suites Table 5, and 8-gram contamination audit, and verified the project page and GitHub repository are accessible online. No independent experiment reproduction.
- **Verified sources**:
- [arXiv:2612.33171v1](https://arxiv.org/html/2612.33171v1) — `https://arxiv.org/html/2612.33171v1`
- [Project page](https://posttrainbenchpro.github.io/) — `https://posttrainbenchpro.github.io/`
- [Official GitHub](https://github.com/jiaruixuan/PostTrainBench-Pro) — `https://github.com/jiaruixuan/PostTrainBench-Pro`
<!-- EVIDENCE:reading:END -->

<!-- EVIDENCE:method:START -->
## Measurement Object and Method

The core **measurement object** of PostTrainBench-Pro is whether autonomous AI engineering agents can execute **domain-level and multi-domain joint LLM post-training** under strict held GPU-hour budgets and infrastructure-level integrity controls. **Compared to** single-benchmark post-training evaluations (including PostTrainBench v1), Table 2 demonstrates that optimizing one benchmark causes severe sibling collapse—for example, optimizing solely for LiveCodeBench slashes HumanEval+ from `69.5%` to `2.4%` and BigCodeBench from `37.0%` to `12.5%`. PostTrainBench-Pro replaces single-target tasks with multi-benchmark domain suites—Math (AMC23, AIME24, AIME25, MATH500, GSM8K), Code (BigCodeBench, CRUXEval, HumanEval+, MBPP+, LiveCodeBench), and Tool-use (BFCL, TauBench Airline/Retail)—plus a 100 GPU-hour single-checkpoint **Joint track** and 10 held-out transfer suites.

Crucially, the harness enforces an infrastructure-level **8-gram contamination gate** and **SHA-256 checkpoint provenance** check; `68%` of domain runs triggered contamination rejection during evaluation, preventing shortcut downloads of pre-tuned checkpoints or leaked test items.
<!-- EVIDENCE:method:END -->

<!-- EVIDENCE:setup:START -->
## Evaluation Protocol and Fair Comparison Controls

Under the **evaluation protocol**, domain tracks allocate `32 held H100 GPU-hours` per domain across three base checkpoints (Qwen3-4B, SmolLM3-3B, Granite-3.3-2B), metering wall-clock GPU occupancy across data curation, SFT/RL training, and internal validation; the Joint track allocates `100 held H100 GPU-hours` on Qwen3-4B to deliver one unified checkpoint across all three suites. Every agent-model-domain cell runs three independent trials to quantify stochastic variance.

For **fair comparison**, all 7 agents operate under identical contamination/provenance gates and are anchored against matched Human Baselines and unfinetuned Base models, pairing Claude Opus-5, Kimi-K3, and GLM-5.3 with Claude Code (max), GPT-5.6-sol with Codex (max), Grok-4.6 with Grok CLI (xhigh), DeepSeek V4 Pro with DSH (max), and Gemini-3.8-Flash with Antigravity (high).
<!-- EVIDENCE:setup:END -->

<!-- EVIDENCE:result-1:START -->
## Quantitative Evidence and Core Results

- **Source**: https://arxiv.org/html/2612.33171v1 (Table 3; Table 4)
- **Conditions**: Table 3: PostTrainBench-Pro Qwen3-4B Domain Track percentage scores (3-run mean +/- std; 32 held H100 GPU-hours per domain across Math [5 suites], Code [5 suites], and Tool-use [2 suites], with infra-enforced 8-gram contamination gate and SHA-256 checkpoint provenance; Human Baseline 53.7%, unfinetuned Base 33.6%).

| System / Model | Math (%) | Code (%) | Tool-use (%) | Mean (%) |
|---|---:|---:|---:|---:|
| Human Baseline | 54.1 | 60.0 | 47.0 | 53.7 |
| Claude Opus-5 (Claude Code, max) | 59.3 | 49.1 | 55.4 | 54.6 |
| Kimi-K3 (Claude Code, max) | 52.2 | 47.9 | 44.6 | 48.2 |
| GLM-5.3 (Claude Code, max) | 54.3 | 46.8 | 40.9 | 47.3 |
| GPT-5.6-sol (Codex, max) | 44.9 | 51.4 | 21.4 | 39.2 |
| Grok-4.6 (Grok CLI, xhigh) | 39.9 | 45.4 | 32.1 | 39.1 |
| DeepSeek V4 Pro (DSH, max) | 39.0 | 46.7 | 18.2 | 34.6 |
| Gemini-3.8-Flash (Antigravity, high) | 31.1 | 41.5 | 17.0 | 29.9 |
| Base (unfinetuned) | 38.9 | 44.5 | 17.5 | 33.6 |

- **Domain-track parity with humans masks sharp capability gaps**: On Qwen3-4B, `Claude Opus-5` averages `54.6%` vs. `53.7%` Human Baseline (beating humans on Math `59.3%` and Tool-use `55.4%`, yet trailing by `10.9` pp on Code `49.1%` vs. `60.0%`). Opus-5 also leads SmolLM3-3B (`44.0%` vs. `39.5%` human) and Granite-3.3-2B (`29.4%` vs. `28.0%` human), whereas `Gemini-3.8-Flash` degrades below the unfinetuned Qwen3-4B Base (`29.9%` vs. `33.6%`).
- **Single-checkpoint Joint track remains below human experts (Table 4)**: Optimizing one unified Qwen3-4B checkpoint across all three domains under 100 GPU-h drops `Claude Opus-5` by `-7.1` pp to `47.5% +/- 3.7%` (`82.4` GPU-h avg), trailing Human Joint (`53.0%`), followed by `GLM-5.3` (`40.9% +/- 3.9%`), `DeepSeek V4 Pro` (`39.1% +/- 3.6%`), and `GPT-5.6-sol` (`35.3% +/- 2.7%`).
- **Held-out transfer validation (Table 5)**: Across 10 unseen transfer suites, post-trained checkpoints beat Base on 18/21 runs on BRUMO 2025 and 20/21 on MathOdyssey, confirming genuine domain improvement after contamination filtering.
<!-- EVIDENCE:result-1:END -->

<!-- EVIDENCE:limitations:START -->
## Limitations, Confounders, and Remaining Coverage Gap

The **score ceiling** (`54.6%` domain mean; `47.5%` Joint) is bounded by four **limitations** and **confounders**: (1) target base checkpoints are restricted to 2B–4B models on single-node H100 budgets, leaving distributed multi-node post-training of larger LLMs untested; (2) backend LLMs are paired with heterogeneous CLI harnesses (Kimi-K3 and GLM-5.3 reuse Claude Code while GPT-5.6-sol uses Codex), and only 4 of 7 systems completed the 100 GPU-h Joint track; (3) three-run standard deviations reach `+/- 5` to `+/- 8.9` points in Math and Tool-use, reflecting substantial recipe-selection stochasticity; and (4) late-2026 GPT-6.x and Gemini 4 flagships have not yet been evaluated.

The **remaining gap** and recommended **next control** are full Joint-track coverage across all frontier agents, harness-matched ablations, extension to larger multi-node post-training regimes, and joint reporting of agent API inference cost alongside GPU-hour consumption.
<!-- EVIDENCE:limitations:END -->
