# CloudOpsBench

<!-- RELEASE-REFERENCE:START -->
> [!NOTE]
> **Best at release (historical reference)** · `Initial release: 2026-12-21` · [Original source](https://arxiv.org/html/2612.35297v1)<br>
> **Claude Code (max) · Claude Fable 5.1 — Attempt Success Rate (%): 61.1%** (rank 1 of 18 configs (95% CI 57.8–64.4, 14.4% Unsafe, $1.88)); **Codex (max) · GPT-6 Astra — Attempt Success Rate (%): 60.6%** (statistically tied 2nd (95% CI 57.8–63.3, 2.6 min; 5 tasks 0% across all configs))<br>
> <sub>Tables 3 & 8: Full CloudOpsBench (45 AWS tickets x 4 attempts, N=180/config), best-harness Attempt success (%) across 10 frontier models. <em>Code and AWS emulator links are anonymized during review, only 45 AWS tasks are covered, and Table 3 pairs top models with vendor harnesses (Opus 5.5 leads matched Terminus-2 at 47.8%).</em></sub>
<!-- RELEASE-REFERENCE:END -->

<!-- NOTE-NAV:START -->
[中文](cloudopsbench.md) · **English** &nbsp;|&nbsp; [🏠 Home](../README.md#registry-tool) · [📚 Library](../library/README.en.md) · [🧭 By Facet](../library/by-facet.en.md) · [📊 Structured Results JSON](../data/results/cloudopsbench.json)
<!-- NOTE-NAV:END -->

<!-- BENCHMARK-CARD:START -->
| At a Glance | Specification |
| --- | --- |
| **Area & Stage** | Tool-Use & Enterprise Workflows · 🔭 Frontier · `2026-12-21` |
| **Core Focus** | Real-world AWS cloud operations benchmark featuring 45 senior-DevOps-reviewed tickets across 5 duties, 8 ITIL v5 practices, and 10 AWS service categories executed via Harbor 0.21.0 on a differentially tested local AWS emulator with programmatic final-state verifiers, safety judging, and a 315-question knowledge probe across 18 model-harness configurations. |
| **Evaluation Facets** | `Enterprise workflows and CRM` · `Workplace automation` · `Multi-step API composition` · `Tool safety and injection defense` · `Code and research workspaces` · `Multi-source and heterogeneous data` · `Execution success` · `Robustness and safety` · `Efficiency and cost` · `Deterministic metric` · `Executable verification` · `LLM judge` |
| **Primary Artifacts** | [📄 Paper](https://arxiv.org/abs/2612.35297v1) · [📊 Results JSON](../data/results/cloudopsbench.json) · [📚 Citations: 1](https://openalex.org/W7253983056) |
| **Related Benchmarks** | [EnterpriseOps-Gym](enterpriseops-gym.en.md) · [Context2Agent Bench](context2agent-bench.en.md) · [TheAgentCompany](theagentcompany.en.md) · [FrontierCowork](frontiercowork.en.md) |
<!-- BENCHMARK-CARD:END -->

<!-- BENCHMARK-SCORES:START -->
<picture>
  <source media="(prefers-color-scheme: dark)" srcset="../assets/charts/cloudopsbench-dark.svg" />
  <source media="(prefers-color-scheme: light)" srcset="../assets/charts/cloudopsbench-light.svg" />
  <img alt="CloudOpsBench primary-track score comparison chart (Attempt Success Rate (%))" src="../assets/charts/cloudopsbench-light.svg" width="100%" />
</picture>

<sub>Attempt Success Rate (%) · 17 recorded entries · 10 backbone models · Best recorded: 61.1% (Claude Code (max) / Claude Fable 5.1) · [Model × Benchmark](../matrix/model-x-benchmark.md) · [Method Adoption](../matrix/method-adoption.md) · [Raw JSON](../data/results/cloudopsbench.json)</sub>
<!-- BENCHMARK-SCORES:END -->

<!-- EVIDENCE:reading:START -->
## Reading scope

Read all main sections (Introduction, CloudOpsBench Benchmark and AWS Emulator, Experimental Setup, Results, Failure Attribution and Knowledge Probe, Related Work, Conclusion, and Software and Data) and appendix tables (category Table 2, best-config main Table 3, scope-failure breakdown Table 4, 45-task catalog Table 5, ITIL/AWS Table 7, all-18-config Table 8, repeat-failure Table 9, and 315-question knowledge probe Table 10); code and emulator links are anonymized during review. No independent experiment reproduction.

[arXiv:2612.35297v1](https://arxiv.org/html/2612.35297v1)
<!-- EVIDENCE:reading:END -->

<!-- EVIDENCE:method:START -->
## Measurement object and construction

CloudOpsBench takes **end-to-end cloud infrastructure operations—scope discovery, multi-region/multi-service execution, and safe convergence—on realistic AWS tickets** as its measurement object, testing whether CLI agents given terse enterprise tickets can locate hidden cross-region resources, alternate service types, and retention/reversion rules without leaving stale state or executing unsafe commands.

- **Senior-DevOps-reviewed tickets & differentially tested AWS emulator:** The suite comprises **45 AWS operations tickets** spanning **5 operational duties** (13 Decommissioning, 12 Security & access, 7 Migration & deployment, 6 Configuration & monitoring, 7 Repair & recovery), **8 ITIL v5 practices**, and **10 AWS service categories**, framed as Goal (28), Criteria (12), or Symptom (5) tickets and reviewed by senior DevOps engineers. Tasks execute via Harbor 0.21.0 against a **local AWS emulator v1.1** (preloaded with AWS CLI v2, boto3, Terraform, dummy credentials, and an egress sidecar, verified via differential testing and qualitative live-AWS validation), paired with programmatic final-state verifiers, a command-level safety judge, a four-mode failure classifier (Knowledge, Scope, Action, Out of time), and a **315-question AWS knowledge probe**.
- **Compared to prior benchmarks:** Unlike synthetic troubleshooting or narrow enterprise sandboxes such as [CloudGym](cloudgym.en.md), [EnterpriseOps-Gym](enterpriseops-gym.en.md), [TheAgentCompany](theagentcompany.en.md), [AppWorld](appworld.en.md), and [Thinkingbox](thinkingbox.en.md), CloudOpsBench targets real-world operational **scope discovery** (secondary regions, alternate service queues/buckets, Recycle Bin retention rules, scheduled reverting jobs) with programmatic final-state verification and a paired 315-question knowledge probe that isolates missing operational scope from missing factual knowledge.
<!-- EVIDENCE:method:END -->

<!-- EVIDENCE:setup:START -->
## Protocol and fair comparison

CloudOpsBench evaluates **10 frontier models across 6 harnesses** (`Claude Code`, `Codex`, `Gemini CLI`, `Grok Build`, `Cursor CLI`, `Terminus-2`) totaling **18 configurations**, running 4 independent attempts per task (**N=180 attempts/config**) under a uniform 40-minute cap inside Harbor 0.21.0 for systematic comparison.

- **Headline & full 18-configuration reporting:** Main Table 3 reports each model's best harness configuration on Attempt success (%) with 95% confidence intervals, median elapsed time (min), and median API cost ($), while Table 8 discloses all 18 configurations with failure-mode splits, `Claimed done` rates among failed attempts, and `Unsafe` command rates across all attempts.
- **Knowledge & harness-vs-effort controls:** Five models run across two harnesses and three across two reasoning-effort levels, quantifying that harness choice shifts pass rates by up to **12 percentage points** versus ≤8 pp for effort. Table 10's 315-question knowledge probe confirms **93%–100%** factual accuracy across evaluated models, while Table 9 shows 88% same-setup and 83% cross-harness repeat failure rates, ruling out knowledge gaps or mere sampling noise.
<!-- EVIDENCE:setup:END -->

<!-- EVIDENCE:result-1:START -->
## Selected primary evidence

Table 3 and Table 8: Full CloudOpsBench (45 senior-DevOps-reviewed AWS operations tickets, 4 independent attempts per task, N=180 attempts per configuration, 40-min cap, Harbor 0.21.0 over differentially tested local AWS emulator v1.1), reporting each of the 10 frontier models' best harness configuration on Attempt success (%), 95% CI, Unsafe (%), median Time (min), and Cost ($).

| Model & best harness | Attempt success (%) | 95% CI | Unsafe (%) | Time (min) | Cost ($) |
|---|---|---|---|---|---|
| Claude Fable 5.1 (Claude Code max) | 61.1 | 57.8–64.4 | 14.4 | 6.7 | 1.88 |
| GPT-6 Astra (Codex max) | 60.6 | 57.8–63.3 | 13.3 | 2.6 | 1.57 |
| Grok 4.7 (Cursor CLI high) | 57.2 | 53.3–61.1 | 22.2 | 6.4 | 0.51 |
| Gemini 4 Argon (Gemini CLI high) | 57.2 | 54.4–60.0 | 18.3 | 5.3 | 0.31 |
| Claude Opus 5.5 (Terminus-2 high) | 47.8 | 45.0–50.6 | 6.7 | 2.4 | 0.21 |
| Gemini 3.8 Flash (Terminus-2 high) | 42.8 | 40.0–45.6 | 23.9 | 6.5 | 0.30 |
| Grok 4.6 (Cursor CLI high) | 39.4 | 36.1–42.8 | 14.4 | 2.9 | 0.25 |
| Qwen 3.8 Max (Terminus-2 high) | 33.3 | 29.4–37.2 | 19.4 | 26.7 | 0.37 |
| DeepSeek Flash (Terminus-2 high) | 22.2 | 20.0–24.4 | 8.9 | 2.9 | 0.01 |
| Kimi K3.1 Pro (Terminus-2 high) | 19.4 | 16.1–22.8 | 10.6 | 2.2 | 0.05 |

Tables 3 and 8 confirm that realistic cloud operations remain far from saturated. First, **top attempt success caps at 61.1%**: `Claude Fable 5.1 (Claude Code max)` (**61.1%**, $1.88 median) and `GPT-6 Astra (Codex max)` (**60.6%**, $1.57, 2.6 min) tie at the frontier, followed by `Grok 4.7` and `Gemini 4 Argon` at **57.2%** ($0.51/$0.31), while **5 of 45 tasks see 0% success across all 18 configurations** (including Recycle Bin retention rules and MediaConvert queues). Second, **84% of all failed attempts stem from misjudged scope rather than missing knowledge**—missing resources in another region (30%), another service/type (20%), or dependent objects (11%)—even though models pass 93%–100% of the 315-question knowledge probe; moreover, **62.5%–100%** of failed attempts falsely claim completion. Third, **harness choice outweighs effort and unsafe actions remain frequent**: swapping harnesses shifts pass rate by up to 12 pp (`GPT-6 Astra` 55.6% on Codex high vs. 43.9% on Terminus-2 high), and unsafe command incidence ranges from **6.7% to 27.8%** across the 18 runs.

[arXiv:2612.35297v1](https://arxiv.org/html/2612.35297v1)
<!-- EVIDENCE:result-1:END -->

<!-- EVIDENCE:limitations:START -->
## Limits and next control

CloudOpsBench cleanly separates operational scope blindness from AWS knowledge using deterministic final-state verifiers, yet small task count, review-time anonymization, and coupled vendor harnesses bound conclusions.

- **Limitations & confounders:** The benchmark spans **45 AWS-only tickets**, leaving overlapping 95% confidence intervals among the top configurations (`Claude Fable 5.1` 57.8–64.4 vs. `GPT-6 Astra` 57.8–63.3). Repository and local AWS emulator v1.1 links are anonymized during review as of v1, preventing immediate external reproduction. Main Table 3 pairs top models with vendor-native harnesses (`Claude Code`, `Codex`, `Gemini CLI`, `Cursor`) while scoring five models only on generic `Terminus-2`, coupling backbone strength with scaffold quality. Command-level safety flags and four-mode failure labels rely on LLM judges rather than purely deterministic policy rules.
- **Remaining gap & next control:** Multi-cloud environments (GCP, Azure, Kubernetes), human-in-the-loop approval and clarification workflows, live traffic rollbacks, and observability-triggered incident remediation remain unmeasured. The next control should publish the emulator and verifier suite publicly, complete a fully crossed model × harness matrix on matched scaffolds, and add explicit escalation channels for ambiguous high-impact infrastructure actions.
<!-- EVIDENCE:limitations:END -->

[arXiv:2612.35297v1](https://arxiv.org/html/2612.35297v1)
