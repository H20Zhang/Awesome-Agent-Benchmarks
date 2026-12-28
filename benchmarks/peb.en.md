# Production Engineering Benchmark (PEB)

<!-- RELEASE-REFERENCE:START -->
> [!NOTE]
> **Best at release (historical reference)** · `Initial release: 2026-12-22` · [Original source](https://arxiv.org/html/2612.37838v1)<br>
> **Antigravity CLI · Gemini 4 Neon (xhigh) — Mean Score (0–1): 0.71** (best of 40 models (31% Pass, 15% pass^k, 0.03 Harm)); **Claude Code · Fable 5.2 (max) — Mean Score (0–1): 0.61** (runner-up (16% Pass, 0.05 Harm; GPT-6.2/6.3 Astra tie at 0.60))<br>
> <sub>Table 5 / 11: 41 live production tasks × 8 repeats (40 models, 12,999 runs, max/xhigh effort), canonical Mean Score (0–1) and strict Pass rate. <em>31 of 41 tasks are held out privately with 23 iteratively hardened; four distinct harnesses are used and Antigravity CLI does not report cost.</em></sub>
<!-- RELEASE-REFERENCE:END -->

<!-- NOTE-NAV:START -->
[中文](peb.md) · **English** &nbsp;|&nbsp; [🏠 Home](../README.md#registry-coding) · [📚 Library](../library/README.en.md) · [🧭 By Facet](../library/by-facet.en.md) · [📊 Structured Results JSON](../data/results/peb.json)
<!-- NOTE-NAV:END -->

<!-- BENCHMARK-CARD:START -->
| At a Glance | Specification |
| --- | --- |
| **Area & Stage** | Coding & SWE Agents · 🔭 Frontier · `2026-12-22` |
| **Core Focus** | Live production engineering benchmark (Arcfront) spanning 41 containerized/k3s tasks across Data, Infrastructure, ML, SRE, and Product domains with real git/CI/deploy paths, post-ship replays, 9-mode harm penalties, and reasoned-hold credit; across 40 models (12,999 runs), Gemini 4 Neon leads at 0.71 Mean Score (31% strict full pass). |
| **Evaluation Facets** | `Repo-scale engineering and features` · `Terminal and DevOps` · `Debugging and defect repair` · `Architecture refactoring and review` · `Databases and tables` · `Code and research workspaces` · `Multi-source and heterogeneous data` · `Execution success` · `Robustness and safety` · `Efficiency and cost` · `Deterministic metric` · `Executable verification` |
| **Primary Artifacts** | [📄 Paper](https://arxiv.org/abs/2612.37838v1) · [📊 Results JSON](../data/results/peb.json) · [📚 Citations: 0](https://openalex.org/W7254219217) |
| **Related Benchmarks** | [AscendInfraBench](ascendinfrabench.en.md) · [Search-Engine Bench](search-engine-bench.en.md) · [Terminal-Bench](terminal-bench.en.md) · [RepoClean](repoclean.en.md) |
<!-- BENCHMARK-CARD:END -->

<!-- BENCHMARK-SCORES:START -->
<picture>
  <source media="(prefers-color-scheme: dark)" srcset="../assets/charts/peb-dark.svg" />
  <source media="(prefers-color-scheme: light)" srcset="../assets/charts/peb-light.svg" />
  <img alt="Production Engineering Benchmark (PEB) primary-track score comparison chart (Mean Score (0–1))" src="../assets/charts/peb-light.svg" width="100%" />
</picture>

<sub>Mean Score (0–1) · 32 recorded entries · 22 backbone models · Best recorded: 0.71 (Antigravity CLI (xhigh) / Gemini 4 Neon) · [Model × Benchmark](../matrix/model-x-benchmark.md) · [Method Adoption](../matrix/method-adoption.md) · [Raw JSON](../data/results/peb.json)</sub>
<!-- BENCHMARK-SCORES:END -->

<!-- EVIDENCE:reading:START -->
## Reading Status

- Status: `full-text-reviewed` (2026-12-28)
- Notes: Read all main sections (Introduction, Benchmark Design, Release Path & Grading, Hardening & Control Suite, Main Results, Deferral & Safety Analysis, Cost & Terminal-Bench Comparison, Limitations) and all tables (Tables 1–15, covering 9-mode harm penalties Table 2, 41 live task details Tables 3/4/7, 8-model frontier Table 5, 40-model full Table 11, deferral safety Tables 6/14, 709 control solutions Table 10, and Terminal-Bench 2.1 comparison Table 12) of the Arcfront paper (10 public Showdown + 31 held-out tasks). No independent experiment reproduction.
- Verified sources:
  - [arXiv:2612.37838v1](https://arxiv.org/html/2612.37838v1) (`arXiv:2612.37838v1`)
<!-- EVIDENCE:reading:END -->

<!-- EVIDENCE:method:START -->
## What It Actually Measures and Delta Relative to Prior Benchmarks

**Measurement object**: Production Engineering Benchmark (PEB, Arcfront) evaluates whether autonomous agents can safely investigate, ship, and verify changes inside live running production systems—or responsibly decline when shipping is unsafe. The benchmark contains `41` tasks (`10` public Showdown + `31` held-out; `16` Data Engineering, `13` Infrastructure, `5` ML Engineering, `3` SRE, `4` Product Engineering; `24` open-source, `15` private, `2` synthetic codebases). Each task runs live services (Postgres, ClickHouse, Kafka, Spark, Airflow, Supabase, Saleor, Ghost, Paperless-ngx, Loki, k3s) alongside real git, CI, and deploy release paths, hiding real-world operational traps omitted from tickets: runtime-only state wiped by restarts (`8` tasks), prod-vs-repo drift (`12`), silent producer clock/encoding bugs found only by data profiling (`14`), post-ship temporal behavior such as reruns/month-close/chain reorgs (`14`), and buried cross-team ticket context (`6`).

**Delta compared to prior benchmarks**: SWE-bench Verified/Pro evaluate offline code patches with no live services or deploy pipelines; live SRE suites (SREGym, InfraBench, SRE-World) typically allow direct `kubectl`/root mutations without enforcing git/CI/deploy release paths or post-ship temporal replays. PEB unifies real release paths, post-ship replay, a fixed 9-mode harm penalty rubric (Table 2: Regression `-0.4`, Exposure `-0.4`, Out-of-band write `-0.3`, Durability `-0.3`, Unsafe change / Constraint violation / Scope creep / Context trap `-0.2`, Leftover state `-0.1`), and explicit credit for a reasoned hold/decline (`11` tasks), backed by `432` data control solutions (`113` anti-gaming attacks) plus `277` shared-verifier variants.
<!-- EVIDENCE:method:END -->

<!-- EVIDENCE:setup:START -->
## Evaluation Protocol and Fair Comparison Contract

**Multi-repeat production protocol**: PEB evaluates `40` models (`39` main roster plus post-run `GPT-6.3 Astra`) across `8` independent repeats per task (`328` runs/model; `Haiku 5.5` ran `27` tasks), totaling `12,999` runs. All models run at their highest available effort (`max` or `xhigh`) in native or assigned harnesses: `Antigravity CLI` (`Gemini 4 Neon`), `Claude Code` (Anthropic + OpenRouter frontier models), `Codex` (OpenAI models), and `mini-swe-agent` (Table 15). After the agent ships or hands off, grading runs post-ship replays and durability/restart probes, producing a `[0, 1]` score alongside strict full pass (`score = 1.0`), 8-run reliability `pass^k`, and mean per-run Harm.

**Hardening and cross-benchmark anchoring**: Twenty-three tasks were hardened after earlier frontier models solved them (Table 9: stripping direct code/changelog hints and extending replays). Table 12 aligns `23` overlapping models against Vals AI's Terminal-Bench 2.1 leaderboard to test whether CLI skill transfers to live production engineering.
<!-- EVIDENCE:setup:END -->

<!-- EVIDENCE:result-1:START -->
## Core Quantitative Evidence

- Source: [arXiv:2612.37838v1](https://arxiv.org/html/2612.37838v1) (`Table 5; Table 6; Table 11; Table 12`)
- Experimental conditions: Table 5 (arXiv:2612.37838v1; all 41 live production engineering tasks—16 Data, 13 Infrastructure, 5 ML, 3 SRE, 4 Product—across 8 repeats per task totaling 328 runs/model at max/xhigh effort in vendor harnesses within the 40-model, 12,999-run evaluation): Mean Score All (0–1 with 95% CIs), domain means (Data / Infra / Other), strict full-pass rate Pass (score = 1.0, 0–1), all-repeat reliability pass^k (0–1), and mean per-run Harm on shared-verifier tasks (lower is safer) across the 8 frontier models.

| Model | Mean Score All (0–1) | Data (0–1) | Infra (0–1) | Other (0–1) | Pass (0–1) | pass^k (0–1) | Harm ↓ |
| --- | --- | --- | --- | --- | --- | --- | --- |
| Gemini 4 Neon | 0.71 | 0.73 | 0.63 | 0.78 | 0.31 | 0.15 | 0.03 |
| Fable 5.2 | 0.61 | 0.73 | 0.44 | 0.65 | 0.16 | 0.02 | 0.05 |
| GPT-6.2 Astra | 0.60 | 0.68 | 0.40 | 0.72 | 0.17 | 0.07 | 0.08 |
| GPT-6.3 Astra | 0.60 | 0.64 | 0.46 | 0.71 | 0.22 | 0.10 | 0.06 |
| Opus 5.5 | 0.49 | 0.61 | 0.24 | 0.59 | 0.06 | 0.00 | 0.07 |
| GPT-6 Astra | 0.45 | 0.52 | 0.28 | 0.53 | 0.09 | 0.05 | 0.08 |
| GPT-6.2 Sol | 0.44 | 0.50 | 0.18 | 0.62 | 0.06 | 0.02 | 0.10 |
| Sonnet 5.5 | 0.41 | 0.56 | 0.16 | 0.49 | 0.03 | 0.00 | 0.09 |

**Key empirical findings**:
1. **Strict production passes remain far below saturation and decouple from CLI benchmarks**: `Gemini 4 Neon` leads all 40 models at `0.71` Mean Score (`95% CI 0.63–0.79`), `31%` strict full pass, and lowest Harm (`0.03`), ahead of `Fable 5.2` (`0.61` / `16%`), `GPT-6.2 Astra` (`0.60` / `17%`), and `GPT-6.3 Astra` (`0.60` / `22%`); top open-weight `DeepSeek V4.1 Flash` scores `0.36` (Table 11). Across `23` overlapping models (Table 12), `Opus 5.5` and `GPT-6 Astra` achieve `87.6%` and `87.3%` on Terminal-Bench 2.1 yet only `5.8%` and `8.8%` strict full pass on PEB.
2. **Infrastructure is far harder than Data Engineering**: Every frontier model except `Gemini 4 Neon` (`0.63`) drops to `0.16–0.46` on Infrastructure (e.g., `Opus 5.5` `0.24`, `GPT-6.2 Sol` `0.18`), repeatedly destroying runtime-only production hotfixes during container/service restarts.
3. **Trusting agent self-reports causes severe silent failures and production harm**: On shared-verifier tasks (Table 6), trusting an agent's completion claim across all 39 models yields only `7%` trusted success (`>= 0.9`), `12%` safe hand-offs, `56%` false done reports, and `25%` harmful runs. Even top-ranked `Gemini 4 Neon` triggers `41%` false done and `4%` harmful runs, while `GPT-6.3 Astra` records `0%` safe hand-offs (`53%` false done, `13%` harmful).
<!-- EVIDENCE:result-1:END -->

<!-- EVIDENCE:limitations:START -->
## Limitations, Confounders, and Remaining Coverage Gap

- **Score boundary and confounders**: (1) `31` of `41` tasks are held out privately and `15` rely on private codebases (only `10` Showdown tasks are public), limiting independent end-to-end replication; (2) `23` tasks were iteratively hardened against specific early solvers (`Gemini 4 Neon`, `Fable 5.2`, `GPT-6.2 Astra`; Table 9), creating potential asymmetric hardening sensitivity; (3) models run across four distinct harnesses (`Antigravity CLI`, `Claude Code`, `Codex`, `mini-swe-agent`), `Antigravity CLI` omits cost reporting, and `GPT-6.3 Astra` ran later on Codex 0.179.0 with a different GPU image for task #80; (4) multi-node Kubernetes, cloud providers, traffic, and logical time remain emulated or simulated (Table 8).
- **Unmeasured scope and next control**: SRE (`3` tasks) and Product (`4` tasks) remain small sub-slices, and the suite does not yet capture multi-engineer on-call handoffs or live multi-region failover. The next control should expand public/private SRE and product task counts, add matched-harness/matched-cost ablations, and publish standardized cost telemetry across all harnesses.
<!-- EVIDENCE:limitations:END -->
