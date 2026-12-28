# MobiCLI

<!-- RELEASE-REFERENCE:START -->
> [!NOTE]
> **Best at release (historical reference)** · `Initial release: 2026-12-22` · [Original source](https://arxiv.org/html/2612.37049v1)<br>
> **Kimi K2.6 + MobiMux — GUI+CLI SR (%): 57.4%** (overall best (24.0 steps, 99.2% SA, with frozen experience pool)); **Claude Opus 4.8 — GUI+CLI SR (%): 55.7%** (best zero-shot (7.4% GUI-only; 68.3% CLI vs. 42.4% hybrid)); **UI-Venus-1.5 / GUI-Owl-1.5 — GUI+CLI SR (%): 1.6%** (specialized phone models collapse (MAI-UI-8B & GELab-Zero-4B 0.8%))<br>
> <sub>Table 3: Full MobiCLI 122 offline Android tasks (63 CLI + 59 hybrid, 50-step cap, deterministic verification), GUI+CLI Success Rate (%). <em>MobiMux distills an experience pool on a matched separate training split before freezing, making it a system-level comparison against zero-shot baselines; offline emulator grants full shell access.</em></sub>
<!-- RELEASE-REFERENCE:END -->

<!-- NOTE-NAV:START -->
[中文](mobicli.md) · **English** &nbsp;|&nbsp; [🏠 Home](../README.md#registry-gui) · [📚 Library](../library/README.en.md) · [🧭 By Facet](../library/by-facet.en.md) · [📊 Structured Results JSON](../data/results/mobicli.json)
<!-- NOTE-NAV:END -->

<!-- BENCHMARK-CARD:START -->
| At a Glance | Specification |
| --- | --- |
| **Area & Stage** | Computer-Use & GUI Agents · 🔭 Frontier · `2026-12-22` |
| **Core Focus** | Offline Android GUI+CLI hybrid mobile agent benchmark spanning 122 tasks (63 CLI, 59 hybrid GUI-CLI) across 18 real apps and 5 CLI-advantaged workflow scenarios, demonstrating that shell integration lifts frontier models from 7.4% to 55.7% while specialized phone-use models collapse below 2%. |
| **Evaluation Facets** | `Mobile GUI control` · `Cross-app workflow` · `Environment state verification` · `Long-horizon UI planning` · `Code and research workspaces` · `Multimodal and GUI` · `Multi-source and heterogeneous data` · `Execution success` · `Efficiency and cost` · `Deterministic metric` · `Executable verification` |
| **Primary Artifacts** | [📄 Paper](https://arxiv.org/abs/2612.37049v1) · [💻 Code](https://github.com/jhaozeng/MobiCLI) · [📊 Results JSON](../data/results/mobicli.json) · [📚 Citations: 0](https://openalex.org/W7254144222) |
| **Related Benchmarks** | [DynamicWorld](dynamicworld.en.md) · [OS-Omni](os-omni.en.md) · [PhoneBench](phonebench.en.md) · [ProSeek-Bench](proseek-bench.en.md) |
<!-- BENCHMARK-CARD:END -->

<!-- BENCHMARK-SCORES:START -->
<picture>
  <source media="(prefers-color-scheme: dark)" srcset="../assets/charts/mobicli-dark.svg" />
  <source media="(prefers-color-scheme: light)" srcset="../assets/charts/mobicli-light.svg" />
  <img alt="MobiCLI primary-track score comparison chart (GUI+CLI Success Rate (%))" src="../assets/charts/mobicli-light.svg" width="100%" />
</picture>

<sub>GUI+CLI Success Rate (%) · 18 recorded entries · 7 backbone models · Best recorded: 57.4% (MobiMux (GUI+CLI, frozen experience pool) / Kimi-K2.6) · [Model × Benchmark](../matrix/model-x-benchmark.md) · [Method Adoption](../matrix/method-adoption.md) · [Raw JSON](../data/results/mobicli.json)</sub>
<!-- BENCHMARK-SCORES:END -->

<!-- EVIDENCE:reading:START -->
## Reading scope

Read all main sections (Introduction, Related Work, MobiCLI Benchmark, MobiMux Framework, Experiments, Conclusion) and appendices of the primary paper covering the 18-app taxonomy, 5 CLI-advantaged scenarios, main Table 3, CLI vs. Hybrid breakdown Table 4, and MobiMux ablations, and verified the official GitHub repository is accessible online. No independent experiment reproduction.

[arXiv:2612.37049v1](https://arxiv.org/html/2612.37049v1) · [Official GitHub](https://github.com/jhaozeng/MobiCLI)
<!-- EVIDENCE:reading:END -->

<!-- EVIDENCE:method:START -->
## Measurement object and construction

MobiCLI defines **hybrid mobile GUI-plus-CLI execution competence** as its measurement object, testing whether Android agents can move beyond fragile pixel tapping to invoke shell commands and coordinate them with touchscreen actions on batch, file, compute, data, and system workflows.

- **122 offline Android tasks across 5 CLI-advantaged scenarios:** Deployed on a reproducible offline Android emulator hosting **18 real applications** across 7 domains, the test suite comprises **122 deterministically verified tasks** split into **63 CLI tasks** (completable directly through shell/filesystem/database commands) and **59 Hybrid GUI-CLI tasks** (requiring tightly interleaved screen interaction and shell execution). Tasks span five scenarios where pure GUI interaction scales poorly: Batch Operations, File Management, Computational Tasks, Data Processing, and System Operations. Six on-demand skill manuals document local tool conventions so evaluation targets workflow synthesis rather than rote trivia.
- **Compared to prior benchmarks:** Unlike touchscreen-only mobile suites such as [AndroidWorld](androidworld.en.md), [AndroidDaily](androiddaily.en.md), and [PhoneBench](phonebench.en.md), or desktop-focused [ShellOrScreen](shellorscreen.en.md), MobiCLI pairs matched GUI-only and GUI+CLI evaluations on identical Android tasks while logging Shell Adoption (SA) and CLI-vs-Hybrid breakdowns, exposing how GUI-specialized mobile models fail to generalize when a shell tool is introduced.
<!-- EVIDENCE:method:END -->

<!-- EVIDENCE:setup:START -->
## Protocol and fair comparison

MobiCLI establishes a fair comparison protocol by running every model on identical offline Android emulator snapshots under a 50-step cap and deterministic state/output verification, separating zero-shot baselines from experience-augmented systems.

- **Paired action spaces & deterministic grading:** In the `GUI-only` protocol, agents execute only standard touchscreen actions; in `GUI+CLI`, agents additionally gain Android shell execution and six on-demand skill documents. Every task is graded deterministically against final filesystem, SQLite database, or system-state predicates (no LLM judge), while tracking mean step count (`Avg. Steps`) and Shell Adoption rate (`SA`).
- **Zero-shot vs. MobiMux comparability contract:** Table 3 compares four general-purpose models (`Claude Opus 4.8`, `Kimi K2.6`, `Seed2.0 Pro`, `Qwen3.5-35B-A3B`) and four specialized phone-use models (`UI-Venus-1.5-30B-A3B`, `GUI-Owl-1.5-32B-Think`, `MAI-UI-8B`, `GELab-Zero-4B`) zero-shot alongside two `MobiMux` configurations (`Kimi K2.6 + MobiMux`, `Seed2.0 Pro + MobiMux`) that distill a frozen experience pool on an equally sized separate training split; `MobiMux` should be read as a system-level comparison rather than a pure zero-shot model score.
<!-- EVIDENCE:setup:END -->

<!-- EVIDENCE:result-1:START -->
## Selected primary evidence

Table 3: Full MobiCLI 122 offline Android tasks (63 CLI + 59 hybrid GUI-CLI across 18 apps, 5 CLI-advantaged scenarios, 6 on-demand skill docs, 50-step cap, deterministic state/output verification), comparing GUI-only SR (%), GUI+CLI SR (%), GUI+CLI Avg Steps, and Shell Adoption SA (%) across 8 base models and 2 MobiMux configurations.

| Model / System | GUI-only SR (%) | GUI+CLI SR (%) | GUI+CLI Avg Steps | Shell Adoption (%) |
|---|---|---|---|---|
| Kimi K2.6 + MobiMux | – | 57.4 | 24.0 | 99.2 |
| Claude Opus 4.8 | 7.4 | 55.7 | 16.7 | 100.0 |
| Kimi K2.6 | 7.4 | 43.4 | 18.5 | 99.2 |
| Seed2.0 Pro + MobiMux | – | 42.6 | 35.2 | 88.5 |
| Seed2.0 Pro | 11.5 | 26.2 | 24.3 | 84.4 |
| Qwen3.5-35B-A3B | 2.5 | 13.9 | 27.7 | 75.4 |
| UI-Venus-1.5-30B-A3B | 1.6 | 1.6 | 45.1 | 0.0 |
| GUI-Owl-1.5-32B-Think | 1.6 | 1.6 | 41.2 | 39.3 |
| MAI-UI-8B | 2.5 | 0.8 | 45.9 | 13.9 |
| GELab-Zero-4B | 0.8 | 0.8 | 40.4 | 0.0 |

Tables 3 and 4 provide three clear quantitative findings:
- **Shell access unlocks dramatic gains while halving steps:** Under GUI-only execution, all 8 base models score **11.5% or below** (`Claude Opus 4.8` and `Kimi K2.6` both stall at **7.4%**). Enabling CLI boosts `Claude Opus 4.8` by **+48.3 pp to 55.7%** while cutting steps from 32.7 to **16.7** (100.0% SA), lifts `Kimi K2.6` by +36.0 pp to **43.4%** (18.5 steps), and raises `Seed2.0 Pro` to **26.2%**.
- **Specialized phone-use models collapse under hybrid execution:** All four GUI-specialized mobile models score just **0.8%–1.6%** even with CLI access (`UI-Venus-1.5-30B-A3B` and `GELab-Zero-4B` register **0.0%** shell adoption, and `MAI-UI-8B` drops from 2.5% to 0.8%), demonstrating severe overfitting to pure-tap trajectories.
- **Hybrid GUI–CLI orchestration remains the frontier gap:** Table 4 shows that `Claude Opus 4.8` reaches **68.3%** (7.4 steps) on pure CLI tasks but drops to **42.4%** (22.4 steps) on Hybrid tasks, while `Qwen3.5-35B-A3B` scores **0.0%** on Hybrid tasks. `MobiMux` pushes `Kimi K2.6` to **57.4%** and `Seed2.0 Pro` to **42.6%**, at the cost of higher step counts (24.0 and 35.2 steps).

[arXiv:2612.37049v1](https://arxiv.org/html/2612.37049v1)
<!-- EVIDENCE:result-1:END -->

<!-- EVIDENCE:limitations:START -->
## Limits and next control

MobiCLI compellingly demonstrates why mobile agents need shell-level capabilities alongside GUI interaction, yet emulator privilege assumptions and experience-pool confounding bound interpretation.

- **Limitations & confounders:** The offline emulator grants broad shell and filesystem access that consumer non-rooted Android and iOS devices restrict via app sandboxing; `MobiMux` scores (57.4%, 42.6%) benefit from experience distillation on a matched separate training split and cannot be equated with zero-shot generalists; the 122-task test set is compact, and six curated skill docs reduce cold-start environment discovery.
- **Remaining gap & next control:** Live networked apps, non-rooted permission boundaries (e.g., restricted Intents/AppFunctions), destructive shell-command safety guardrails, and on-device latency/battery budgets remain unmeasured. Next controls should separate zero-shot and experience-augmented leaderboards, enforce non-root permission tiers, and pair hybrid tasks with state-safety invariants.
<!-- EVIDENCE:limitations:END -->

[arXiv:2612.37049v1](https://arxiv.org/html/2612.37049v1) · [Official GitHub](https://github.com/jhaozeng/MobiCLI)
