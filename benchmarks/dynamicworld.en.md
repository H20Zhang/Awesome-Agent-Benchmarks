# DynamicWorld

<!-- RELEASE-REFERENCE:START -->
> [!NOTE]
> **Best at release (historical reference)** · `Initial release: 2026-12-18` · [Original source](https://arxiv.org/html/2612.29976v1)<br>
> **OS-native · GPT-5.4 — Overall SR (%): 78.4%** (best overall (142 calls, 2.5M tokens; 88.9% Timely, 61.9% Info)); **OS-native · Gemini 3.5 Flash — Overall SR (%): 73.9%** (second overall (170 calls, 4.5M tokens, 100.0% Routine)); **MobileClaw · Gemini 3.5 Flash — Overall SR (%): 51.9%** (best non-OS-native stack (341 calls, 5.2M tokens; MobileWorld 44.3%))<br>
> <sub>Table 2: Full DynamicWorld 88 concurrent dynamic tasks (16 scenarios, 18 GUI+AppFunctions apps, 540 windowed checks), 3-run mean Task Success (%). <em>OS-native invokes Android AppFunctions and notification streams, representing a system-level comparison against GUI-based MobileWorld/MobileClaw; user simulation uses Gemini 3.5 Flash.</em></sub>
<!-- RELEASE-REFERENCE:END -->

<!-- NOTE-NAV:START -->
[中文](dynamicworld.md) · **English** &nbsp;|&nbsp; [🏠 Home](../README.md#registry-gui) · [📚 Library](../library/README.en.md) · [🧭 By Facet](../library/by-facet.en.md) · [📊 Structured Results JSON](../data/results/dynamicworld.json)
<!-- NOTE-NAV:END -->

<!-- BENCHMARK-CARD:START -->
| At a Glance | Specification |
| --- | --- |
| **Area & Stage** | Computer-Use & GUI Agents · 🔭 Frontier · `2026-12-18` |
| **Core Focus** | Concurrent multi-task dynamic Android lifecycle benchmark comprising 88 evolving tasks across 16 timeline scenarios and 18 dual-interface apps (GUI + Android AppFunctions), evaluated via 540 windowed stage checks to expose the large gap between OS-native agents (78.4%) and GUI-centric stacks (21.2%-51.9%). |
| **Evaluation Facets** | `Mobile GUI control` · `Cross-app workflow` · `Environment state verification` · `Dynamic UI and safety robustness` · `Long-horizon UI planning` · `Conversation and long histories` · `Multimodal and GUI` · `Multi-source and heterogeneous data` · `Execution success` · `Trajectory quality` · `Efficiency and cost` · `Deterministic metric` · `Executable verification` · `LLM judge` |
| **Primary Artifacts** | [📄 Paper](https://arxiv.org/abs/2612.29976v1) · [💻 Code](https://github.com/FreedomIntelligence/OSNativeAgent) · [🌐 Project](https://qiming-zhu.github.io/OSNativeAgent-trajectories/) · [📊 Results JSON](../data/results/dynamicworld.json) · [📚 Citations: 0](https://openalex.org/W7253787702) |
| **Related Benchmarks** | [ProSeek-Bench](proseek-bench.en.md) · [DuplexGUI](duplexgui.en.md) · [OSWorld 2.0](osworld-2.en.md) · [PhoneBench](phonebench.en.md) |
<!-- BENCHMARK-CARD:END -->

<!-- BENCHMARK-SCORES:START -->
<picture>
  <source media="(prefers-color-scheme: dark)" srcset="../assets/charts/dynamicworld-dark.svg" />
  <source media="(prefers-color-scheme: light)" srcset="../assets/charts/dynamicworld-light.svg" />
  <img alt="DynamicWorld primary-track score comparison chart (Overall Task Success (%))" src="../assets/charts/dynamicworld-light.svg" width="100%" />
</picture>

<sub>Overall Task Success (%) · 9 recorded entries · 3 backbone models · Best recorded: 78.4% (OS-native (AppFunctions + GUI) / GPT-5.4) · [Model × Benchmark](../matrix/model-x-benchmark.md) · [Method Adoption](../matrix/method-adoption.md) · [Raw JSON](../data/results/dynamicworld.json)</sub>
<!-- BENCHMARK-SCORES:END -->

<!-- EVIDENCE:reading:START -->
## Reading scope

Read all main sections (Introduction, Related Work, DynamicWorld Benchmark, OS-Native Agent Architecture, Experiments including main Table 2 and ablation Table 3, Discussion & Limitations) and appendices of arXiv:2612.29976v1, and verified the official GitHub repository and trajectory showcase page are accessible online. No independent experiment reproduction.

[arXiv:2612.29976v1](https://arxiv.org/html/2612.29976v1) · [Official GitHub](https://github.com/FreedomIntelligence/OSNativeAgent) · [Trajectory Showcase](https://qiming-zhu.github.io/OSNativeAgent-trajectories/)
<!-- EVIDENCE:reading:END -->

<!-- EVIDENCE:method:START -->
## Measurement object and construction

DynamicWorld defines **concurrent multi-task mobile lifecycle management under evolving timelines** as its measurement object, breaking away from isolated, static single-episode mobile tasks to test whether agents can persistently monitor, adapt, and coordinate multiple overlapping goals as device state, time, notifications, and user plans evolve.

- **16 timeline scenarios, 88 concurrent tasks, and 18 dual-interface apps:** Hosted on an Android 17 emulator, the suite builds **18 persistent apps exposing both GUI screens and Android AppFunctions** over identical backing records. Sixteen fixed-timeline scenarios each interleave **4–6 related concurrent tasks** (**88 tasks total**): 69/88 tasks change after initial delegation, and **23 timeline events impact 2–4 tasks simultaneously** across six primary challenges—Timely action (21), Plan adaptation (22), Routine execution (5), Authorized execution (11), Intent clarification (8), and Information integration (21). Rather than a single end-of-episode check, scoring runs **540 per-window task-stage checks** (459 post-delegation).
- **Compared to prior benchmarks:** Unlike single-task reset suites such as [AndroidWorld](androidworld.en.md), [AndroidDaily](androiddaily.en.md), and [PhoneBench](phonebench.en.md), or single-interruption [DuplexGUI](duplexgui.en.md), DynamicWorld evaluates multi-task persistence over continuous timelines while directly contrasting GUI-only loops against OS-native notification and AppFunctions integration under explicit call and token budgets.
<!-- EVIDENCE:method:END -->

<!-- EVIDENCE:setup:START -->
## Protocol and fair comparison

DynamicWorld runs a controlled **3-architecture × 3-backbone × 3-run** evaluation on identical Android 17 emulator timelines, pairing resource accounting with architecture ablations for fair comparison.

- **Three architectures & verified hybrid grading:** The three stacks are screenshot-only `MobileWorld` (augmented with scheduled reviews), persistent-memory GUI+UI-tree `MobileClaw` (augmented with notification delivery), and `OS-native` (built on DeepSeek Harness with system notifications, `AppFunctions`, and GUI fallback). Each pairs with `GPT-5.4`, `GPT-5.4-mini`, and `Gemini 3.5 Flash` for **3 independent runs**. A fixed `Gemini 3.5 Flash` user simulator handles dynamic user turns; programmatic checks grade structured state while `GPT-5.6 Terra` evaluates open-ended criteria (validated at Cohen’s $\kappa=0.85$ against humans).
- **Component ablations (Table 3, GPT-5.4):** Removing proactive event wakeups (`-Proactive`) drops `OS-native` by **-18.2 pp to 60.2%**, removing persistent cross-task memory (`-Persistent`) drops it **-9.1 pp to 69.3%**, and removing AppFunctions efficiency (`-Efficient`) drops it **-6.8 pp to 71.6%** while inflating calls by **+42%** and tokens by **+70%**.
<!-- EVIDENCE:setup:END -->

<!-- EVIDENCE:result-1:START -->
## Selected primary evidence

Table 2: Full DynamicWorld 88 concurrent dynamic tasks (16 timeline scenarios, 18 persistent dual-interface Android 17 apps with GUI + AppFunctions, 540 windowed checks; Gemini 3.5 Flash user simulator, structured checks + GPT-5.6 Terra judge), reporting 3-run mean Overall SR (%), core challenge breakdown (%), mean model calls, and token usage (M) per scenario.

| Model / System | Overall SR (%) | Timely Action (%) | Plan Adaptation (%) | Info Integration (%) | Mean Calls | Tokens (M) |
|---|---|---|---|---|---|---|
| OS-native (GPT-5.4) | 78.4 | 88.9 | 83.3 | 61.9 | 142 | 2.5 |
| OS-native (Gemini 3.5 Flash) | 73.9 | 87.3 | 80.3 | 49.2 | 170 | 4.5 |
| MobileClaw (Gemini 3.5 Flash) | 51.9 | 39.7 | 68.2 | 42.9 | 341 | 5.2 |
| MobileClaw (GPT-5.4) | 47.0 | 49.2 | 57.6 | 44.4 | 291 | 3.4 |
| MobileWorld (Gemini 3.5 Flash) | 44.3 | 34.9 | 36.4 | 31.7 | 120 | 2.2 |
| OS-native (GPT-5.4-mini) | 36.7 | 46.0 | 37.9 | 19.0 | 100 | 1.6 |
| MobileWorld (GPT-5.4) | 21.2 | 20.6 | 15.2 | 15.9 | 103 | 1.5 |
| MobileClaw (GPT-5.4-mini) | 17.0 | 20.6 | 22.7 | 11.1 | 197 | 1.7 |
| MobileWorld (GPT-5.4-mini) | 4.5 | 4.8 | 0.0 | 0.0 | 61 | 0.8 |

Table 2 quantifies both the architectural leap from screen-polling to OS-native execution and the remaining capability bottlenecks:
- **OS-native dominates accuracy at half the call cost:** With `GPT-5.4`, `OS-native` leads overall at **78.4%** (±3.0, 142 calls, 2.5M tokens)—outperforming `MobileClaw` (**47.0%**, 291 calls, 3.4M tokens) by **+31.4 pp** at half the calls and `MobileWorld` (**21.2%**) by +57.2 pp. With `Gemini 3.5 Flash`, `OS-native` reaches **73.9%** (±1.1, 170 calls) versus `MobileClaw` (**51.9%**, 341 calls) and `MobileWorld` (**44.3%**).
- **Timely action and plan adaptation drive the gap:** On `Timely action` (21 tasks) and `Plan adaptation` (22 tasks), `OS-native (GPT-5.4)` attains **88.9%** and **83.3%**, whereas `MobileWorld (GPT-5.4)` stalls at **20.6%** and **15.2%**; `GPT-5.4-mini` drops sharply across all three stacks (36.7%, 17.0%, 4.5%).
- **Cross-app information integration remains the hardest bottleneck:** Even top-performing `OS-native (GPT-5.4)` scores only **61.9%** on `Information integration` (`Gemini 3.5 Flash` 49.2%), leaving every tested configuration below 80% saturation.

[arXiv:2612.29976v1](https://arxiv.org/html/2612.29976v1)
<!-- EVIDENCE:result-1:END -->

<!-- EVIDENCE:limitations:START -->
## Limits and next control

DynamicWorld moves mobile agent evaluation convincingly into concurrent evolving timelines, yet tool-surface asymmetry, compact scenario scale, and simulator overlap bound conclusions.

- **Limitations & confounders:** `OS-native` gains structured `AppFunctions` and system-notification access across all 18 custom apps—a system-level advantage over GUI-focused stacks that overestimates today’s sparse third-party `AppFunctions` coverage in production Android ecosystems. `Gemini 3.5 Flash` serves both as user simulator and evaluated model (minor same-family confounder), and the 16-scenario / 88-task scale follows scripted offline timelines.
- **Remaining gap & next control:** Open-weights backbones, partial/degraded `AppFunctions` availability, privacy-sensitive notification filtering, and real-network race conditions remain unmeasured. Next controls should separate matched-tool GUI-only vs. dual-interface leaderboards, test open-weights models, and introduce sparse-API third-party apps over longer multi-day timelines.
<!-- EVIDENCE:limitations:END -->

[arXiv:2612.29976v1](https://arxiv.org/html/2612.29976v1) · [Official GitHub](https://github.com/FreedomIntelligence/OSNativeAgent) · [Trajectory Showcase](https://qiming-zhu.github.io/OSNativeAgent-trajectories/)
