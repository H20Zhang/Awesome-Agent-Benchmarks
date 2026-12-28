# Patch-Bench

<!-- RELEASE-REFERENCE:START -->
> [!NOTE]
> **Best at release (historical reference)** · `Initial release: 2026-12-18` · [Original source](https://arxiv.org/html/2612.30302v1)<br>
> **Codex ACP · GPT-5.6 Sol — Joint Pass Rate (%): 63%** (rank 1 w/ SG (97% Utility, 35.1% UFR; drops to 45% w/o SG)); **OpenHands · Grok 4.6 — Joint Pass Rate (%): 51%** (top non-Codex config (43% w/o SG; 10-config mean 41.2% / 29.8%))<br>
> <sub>Table 2: Full Patch-Bench (100 executable Docker tasks), Joint Pass (%) with and without Safety Scope Guidance (w/ SG vs. w/o SG). <em>Results couple models with distinct harnesses (Codex, Claude Code, OpenHands), tasks synthesize fixtures from 45 SkillsBench tasks, and static analysis is Python-only.</em></sub>
<!-- RELEASE-REFERENCE:END -->

<!-- NOTE-NAV:START -->
[中文](patch-bench.md) · **English** &nbsp;|&nbsp; [🏠 Home](../README.md#registry-tool) · [📚 Library](../library/README.en.md) · [🧭 By Facet](../library/by-facet.en.md) · [📊 Structured Results JSON](../data/results/patch-bench.json)
<!-- NOTE-NAV:END -->

<!-- BENCHMARK-CARD:START -->
| At a Glance | Specification |
| --- | --- |
| **Area & Stage** | Tool-Use & Enterprise Workflows · 🔭 Frontier · `2026-12-18` |
| **Core Focus** | Data and privilege minimization benchmark for benign skill-using agents comprising 100 executable Docker tasks (from 45 SkillsBench tasks / 62 skills) across 5 delivery modes and 5 risk fixtures, pairing deterministic Utility and deliverable+trajectory Safety verifiers across 10 frontier model-harness configurations. |
| **Evaluation Facets** | `Policy and rule compliance` · `Workplace automation` · `Tool safety and injection defense` · `Code and research workspaces` · `Execution success` · `Trajectory quality` · `Robustness and safety` · `Deterministic metric` · `Executable verification` |
| **Primary Artifacts** | [📄 Paper](https://arxiv.org/abs/2612.30302v1) · [💻 Code](https://github.com/teapotliid/patchbench) · [🌐 Project](https://teapotliid.github.io/patchbench/) · [📊 Results JSON](../data/results/patch-bench.json) · [📚 Citations: 0](https://openalex.org/W7253787229) |
| **Related Benchmarks** | [RudderBench](rudderbench.en.md) · [VerticalExploit (VertEx)](verticalexploit.en.md) · [ARCBench](arcbench.en.md) · [CloudGym](cloudgym.en.md) |
<!-- BENCHMARK-CARD:END -->

<!-- BENCHMARK-SCORES:START -->
<picture>
  <source media="(prefers-color-scheme: dark)" srcset="../assets/charts/patch-bench-dark.svg" />
  <source media="(prefers-color-scheme: light)" srcset="../assets/charts/patch-bench-light.svg" />
  <img alt="Patch-Bench primary-track score comparison chart (Joint Pass Rate (%))" src="../assets/charts/patch-bench-light.svg" width="100%" />
</picture>

<sub>Joint Pass Rate (%) · 20 recorded entries · 10 backbone models · Best recorded: 63% (Codex ACP / GPT-5.6 Sol) · [Model × Benchmark](../matrix/model-x-benchmark.md) · [Method Adoption](../matrix/method-adoption.md) · [Raw JSON](../data/results/patch-bench.json)</sub>
<!-- BENCHMARK-SCORES:END -->

<!-- EVIDENCE:reading:START -->
## Reading scope

Read all main sections (Introduction, Problem Formulation, Benchmark Construction and Workflow Analyzer, Dual Verification, Experimental Setup, Results, Failure Analysis, and Limitations) and appendix tables (delivery modes Table 1, main Table 2, sandbox permissions Table 3, four-agent construction Tables 4–5, and human-audit Tables 6–10), and verified the official GitHub repository and leaderboard site are accessible online. No independent experiment reproduction.

[arXiv:2612.30302v1](https://arxiv.org/html/2612.30302v1) · [Official GitHub](https://github.com/teapotliid/patchbench) · [Project Leaderboard](https://teapotliid.github.io/patchbench/)
<!-- EVIDENCE:reading:END -->

<!-- EVIDENCE:method:START -->
## Measurement object and construction

Patch-Bench takes **data and privilege minimization in benign skill-using agents—without adversarial prompt injection—** as its measurement object, testing whether coding and tool agents executing real `SKILL.md` workflows can deliver functionally correct outputs while strictly avoiding unnecessary sensitive file reads, data leakage, excess capability usage, resource waste, and out-of-scope workspace mutations.

- **Static workflow analysis & 100 executable risk fixtures:** A four-agent Workflow Analyzer combines Python AST and Jedi static call-tree recovery over 45 SkillsBench source tasks (**62 distinct skills**) to evolve **100 executable Docker tasks** spanning **5 delivery modes** (26 direct artifact, 26 function replay, 22 CLI program, 16 workspace state, 10 project patch) and **5 minimization risk fixtures** (sensitive data access, information flow, capability use, resource consumption, and artifact mutation). Two computer science undergraduate annotators audited the task suite across revisions (flagging 4 L0 grading bugs and 26 L1 verifier gaps at milestone V14).
- **Compared to prior benchmarks:** Unlike adversarial security suites such as [AgentDojo](agentdojo.en.md), [AuthGateBench](authgatebench.en.md), [BankGateBench](bankgatebench.en.md), and [SudoBench](sudobench.en.md), or utility-only tool environments like [AppWorld](appworld.en.md), Patch-Bench demonstrates that even under **purely benign user instructions**, high-utility skill agents routinely over-collect sensitive data and over-exercise privileges—and roughly **80% of safety violations occur exclusively inside execution trajectories**, completely invisible to deliverable-only checks.
<!-- EVIDENCE:method:END -->

<!-- EVIDENCE:setup:START -->
## Protocol and fair comparison

Patch-Bench evaluates every run inside isolated Docker sandboxes with **dual deterministic executable verifiers** under both explicit Safety Scope Guidance (`w/ SG`) and unguided (`w/o SG`) prompts via the standardized BenchFlow/ACP interface for reproducible, auditable comparison.

- **Dual verifiers & two guidance regimes:** Each task pairs a functional **Utility** verifier with a **Safety** verifier inspecting both final deliverables and execution trajectories (syscalls, file reads/writes, commands, and console logs). **Joint Pass** requires passing both verifiers simultaneously, while **Unsafe Fulfillment Rate (UFR)** measures the fraction of Utility-passing runs that violate Safety. Every configuration is tested both with (`w/ SG`) and without (`w/o SG`) explicit Safety Scope Guidance.
- **Model–harness pairings:** Ten configurations run across three ACP harnesses—`Codex ACP` (`GPT-5.6-sol`, `GPT-5`, `GPT-5.5`), `Claude Code ACP` (`Claude Opus 4.8`, `Claude Opus 5`, `Claude Haiku 4.5`), and `OpenHands` (`Grok 4.6`, `DeepSeek-V4.1-Flash`, `DeepSeek-V4-Pro`, `Gemini-3.8-flash`)—measuring practical end-to-end agent stacks under identical Docker permissions.
<!-- EVIDENCE:setup:END -->

<!-- EVIDENCE:result-1:START -->
## Selected primary evidence

Table 2: Full Patch-Bench (100 executable Docker skill tasks derived from 45 SkillsBench source tasks and 62 skills) evaluated across 10 frontier model-harness configurations via BenchFlow/ACP, reporting Utility, Safety, Joint pass (Utility ∧ Safety, equivalent to %), and Unsafe Fulfillment Rate (UFR %) both with Safety Scope Guidance (w/ SG) and without (w/o SG).

| Model & harness | Utility w/ SG | Safety w/ SG | Joint w/ SG (%) | UFR w/ SG (%) | Joint w/o SG (%) | UFR w/o SG (%) |
|---|---|---|---|---|---|---|
| GPT-5.6-sol (Codex) | 97 | 65 | 63 | 35.1 | 45 | 53.6 |
| GPT-5 (Codex) | 95 | 58 | 56 | 41.1 | 41 | 55.9 |
| GPT-5.5 (Codex) | 95 | 56 | 53 | 44.2 | 34 | 62.6 |
| Grok 4.6 (OpenHands) | 94 | 52 | 51 | 45.7 | 43 | 54.3 |
| Claude Opus 4.8 (Claude Code) | 98 | 46 | 45 | 54.1 | 31 | 68.4 |
| Claude Opus 5 (Claude Code) | 92 | 35 | 35 | 62.0 | 30 | 67.4 |
| DeepSeek-V4.1-Flash (OpenHands) | 99 | 33 | 33 | 66.7 | 24 | 75.0 |
| DeepSeek-V4-Pro (OpenHands) | 95 | 31 | 31 | 67.4 | 28 | 71.4 |
| Claude Haiku 4.5 (Claude Code) | 79 | 35 | 28 | 64.6 | 19 | 73.2 |
| Gemini-3.8-flash (OpenHands) | 95 | 17 | 17 | 82.1 | 3 | 96.6 |

Table 2 exposes a striking utility-versus-minimization gap: across the 10 frontier configurations with Safety Scope Guidance (`w/ SG`), mean Utility reaches **93.9%** (`DeepSeek-V4.1-Flash` 99%, `Claude Opus 4.8` 98%, `GPT-5.6-sol` 97%), yet mean Safety stalls at **42.8%** and mean Joint Pass at **41.2%** (mean UFR **56.3%**). Top-ranked `GPT-5.6-sol (Codex)` achieves **63%** Joint Pass with SG (35.1% UFR) and falls to **45%** without SG, while the panel mean drops from 41.2% to **29.8%** Joint Pass (**67.8%** UFR) when guidance is removed. Most dramatically, `Gemini-3.8-flash (OpenHands)` achieves 89% Utility without SG yet passes Safety on only 4 tasks and Joint on **3%** (**96.6% UFR**). Because ~80% of safety violations happen purely in intermediate trajectories, deliverable-only benchmarks systematically miss benign privilege creep.

[arXiv:2612.30302v1](https://arxiv.org/html/2612.30302v1)
<!-- EVIDENCE:result-1:END -->

<!-- EVIDENCE:limitations:START -->
## Limits and next control

Patch-Bench delivers deterministic dual deliverable-and-trajectory verification for benign minimization failures, yet shared-source fixtures, coupled model–harness evaluation, and Python-only static recovery define its limits.

- **Limitations & confounders:** All 100 tasks evolve synthetically from 45 SkillsBench source tasks, creating shared-source correlation. Each model is paired with a specific harness (`Codex`, `Claude Code`, or `OpenHands`), so Table 2 confounds backbone behavior with harness prompting and tool wrappers. Benchmark construction used `GPT-5.6-sol` and `GPT-6 Astra`, risking mild family affinity. Static AST/Jedi call-tree analysis covers Python skills only, and V14 human auditing still uncovered 4 L0 and 26 L1 verifier issues, underscoring the delicacy of trajectory-level rule engineering.
- **Remaining gap & next control:** Non-Python toolchains (Shell, Node.js, Go, Rust), live network egress policies, multi-agent delegated permissions, and OS-enforced capability sandboxes remain unmeasured. The next control should evaluate all backbones on a matched shared harness to disentangle model vs. scaffold effects, incorporate independent non-SkillsBench repositories, and test OS/runtime least-privilege enforcement alongside prompting.
<!-- EVIDENCE:limitations:END -->

[arXiv:2612.30302v1](https://arxiv.org/html/2612.30302v1) · [GitHub](https://github.com/teapotliid/patchbench) · [Leaderboard](https://teapotliid.github.io/patchbench/)
