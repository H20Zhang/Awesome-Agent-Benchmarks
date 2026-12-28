# TwIntent-Bench

<!-- RELEASE-REFERENCE:START -->
> [!NOTE]
> **Best at release (historical reference)** · `Initial release: 2026-12-23` · [Original source](https://arxiv.org/html/2612.39366v1)<br>
> **Claude Code MCP · Claude Haiku 5.5 — Intent Accuracy Macro Avg (%): 89.0%** (rank 1 of 17 models (79.5% All-Three, 88.4% Task Success; Sonnet 5.5 89.3% Task Success)); **GLM-5.3-Flash — Intent Accuracy Macro Avg (%): 84.9%** (top open-weight model (76.6% All-Three, 85.8% Task Success; 43.2% on B dis.))<br>
> <sub>Table 2: TwIntent-Bench main set (742 multimodal intents x 3 phrasings = 2,226 items, 17 models), Intent Accuracy Macro Avg (%). <em>Closed models run via Claude Code MCP while open models run directly, native audio/video access varies across models, and public dataset/code release is pending as of v1.</em></sub>
<!-- RELEASE-REFERENCE:END -->

<!-- NOTE-NAV:START -->
[中文](twintent-bench.md) · **English** &nbsp;|&nbsp; [🏠 Home](../README.md#registry-tool) · [📚 Library](../library/README.en.md) · [🧭 By Facet](../library/by-facet.en.md) · [📊 Structured Results JSON](../data/results/twintent-bench.json)
<!-- NOTE-NAV:END -->

<!-- BENCHMARK-CARD:START -->
| At a Glance | Specification |
| --- | --- |
| **Area & Stage** | Tool-Use & Enterprise Workflows · 🔭 Frontier · `2026-12-23` |
| **Core Focus** | Multimodal tool-grounded intent classification and simulated execution benchmark pairing 2,644 real MCP tools (262 servers) + 160 built-in tools (mean 66.2/item, 225 single-property twin distractors) with 742 intents across 3 phrasings (2,226 test items), 4 decision types, and 4 modalities across 17 models. |
| **Evaluation Facets** | `Function and API calling` · `MCP and multi-tool orchestration` · `Policy and rule compliance` · `Multi-turn user collaboration` · `Conversation and long histories` · `Multimodal and GUI` · `Multi-source and heterogeneous data` · `Execution success` · `Trajectory quality` · `Robustness and safety` · `Deterministic metric` · `Executable verification` · `LLM judge` |
| **Primary Artifacts** | [📄 Paper](https://arxiv.org/abs/2612.39366v1) · [📊 Results JSON](../data/results/twintent-bench.json) · [📚 Citations: 0](https://openalex.org/W7254267266) |
| **Related Benchmarks** | [MultiVerse](multiverse.en.md) · [Thinkingbox](thinkingbox.en.md) · [CRM-Agent-Bench](crm-agent-bench.en.md) · [CareCall-Bench](carecall-bench.en.md) |
<!-- BENCHMARK-CARD:END -->

<!-- BENCHMARK-SCORES:START -->
<picture>
  <source media="(prefers-color-scheme: dark)" srcset="../assets/charts/twintent-bench-dark.svg" />
  <source media="(prefers-color-scheme: light)" srcset="../assets/charts/twintent-bench-light.svg" />
  <img alt="TwIntent-Bench primary-track score comparison chart (Intent Accuracy Macro Avg (%))" src="../assets/charts/twintent-bench-light.svg" width="100%" />
</picture>

<sub>Intent Accuracy Macro Avg (%) · 24 recorded entries · 17 backbone models · Best recorded: 89% (Claude Code MCP / Claude Haiku 5.5) · [Model × Benchmark](../matrix/model-x-benchmark.md) · [Method Adoption](../matrix/method-adoption.md) · [Raw JSON](../data/results/twintent-bench.json)</sub>
<!-- BENCHMARK-SCORES:END -->

<!-- EVIDENCE:reading:START -->
## Reading scope

Read all main sections (Introduction, Benchmark Construction and Twin Tools, Simulated Execution, Experimental Setup, Main Results, Distractor and Phrasing Ablations, Cross-Benchmark Analysis, and Limitations) and core tables (comparison Table 1, main Table 2, distractor ablation Table 3, modality access Table 4, cross-benchmark Table 5, decision-type Table 6, tool-call FPR Table 7, reasoning Table 8, and property/size Tables 9–10); authors note data and code will be released, with no public repository URL live as of v1. No independent experiment reproduction.

[arXiv:2612.39366v1](https://arxiv.org/html/2612.39366v1)
<!-- EVIDENCE:reading:END -->

<!-- EVIDENCE:method:START -->
## Measurement object and construction

TwIntent-Bench takes **multimodal tool-grounded intent classification and simulated execution under everyday indirect phrasings and single-property twin-tool distractors** as its measurement object, testing whether agents exposed to dozens of real MCP and harness tools correctly decide when to call a tool (A), refuse as unable (B), answer directly (C), or ask a follow-up question (D) without falling for near-miss twin tools.

- **Real MCP catalog, 225 twin pairs, and 3-phrasing multimodal items:** The suite gathers **2,644 real MCP tools from 262 pinned open-source servers** plus **160 built-in tools from 11 agent harnesses** (averaging **66.2 candidate tools per item**), organizes them into 777 categories, and extracts **225 twin-tool pairs differing along exactly one of 7 properties** (input type, output type, direction, result form, action, object, location; 80 ordered pairs in test). The test set pairs **742 intents × 3 phrasings (Explicit, Natural, Indirect) = 2,226 test items** across 4 decision types (A Tool call, B Unable, C Direct answer, D Follow-up) and 4 modalities (58% carrying real image, video, or audio attachments from public datasets), evaluated in code-simulated worlds with a `Qwen3.8-Flash-Next` user simulator.
- **Compared to prior benchmarks:** Unlike explicit-command or synthetic-API suites such as [BFCL](bfcl.en.md), [ToolSandbox](toolsandbox.en.md), [MCP-Atlas](mcp-atlas.en.md), [MCP-Universe](mcp-universe.en.md), and [MultiVerse](multiverse.en.md), TwIntent-Bench combines **real released MCP twin distractors**, **matched Explicit/Natural/Indirect user phrasings**, and **four-way multimodal routing (including abstention and clarification)**, sharply separating frontier open models that look saturated on single-turn function calling.
<!-- EVIDENCE:method:END -->

<!-- EVIDENCE:setup:START -->
## Protocol and fair comparison

TwIntent-Bench benchmarks **17 frontier closed and open multimodal models** on identical 2,226 paired items, supplementing main results with distractor-replacement ablations, reasoning-mode controls, and cross-benchmark rank correlations.

- **17-model protocol & paired metrics:** Two closed models (`Claude Haiku 5.5`, `Claude Sonnet 5.5`) run via `Claude Code` MCP while 15 open-source models run directly at `T=0` with reasoning off or minimal. Main Table 2 reports first-decision Intent Accuracy macro-averaged across all three phrasings (`Macro Avg`), strict all-three-phrasings consistency (`All-Three`), per-phrasing accuracies (`Explicit`, `Natural`, `Indirect`), and multi-turn simulated `Task Success`.
- **Ablations & modality disclosure:** Table 3 confirms replacing twin distractors boosts intent accuracy while leaving most of the Explicit-to-Indirect gap intact; Table 4 documents exact native modality access per model (only `Nemotron-3-Nano-Omni`, `Gemma-4-12B`, and `Gemma-4-E4B` ingest native audio directly, while others receive file paths to call tools); and Table 8 shows enabling reasoning raises mean accuracy without closing the phrasing gap.
<!-- EVIDENCE:setup:END -->

<!-- EVIDENCE:result-1:START -->
## Selected primary evidence

Table 2: TwIntent-Bench main test set (742 multimodal intents × 3 phrasing styles = 2,226 test items, mean 66.2 real MCP/built-in tools per item with single-property twin distractors), evaluating 17 models (2 closed via Claude Code MCP, 15 open directly at T=0 with reasoning off/minimal) on Intent Accuracy Macro Avg (%), All-Three Phrasings (%), Explicit / Natural / Indirect (%), and end-to-end Task Success (%).

| Model | Macro Avg (%) | All-Three (%) | Explicit (%) | Natural (%) | Indirect (%) | Task Success (%) |
|---|---|---|---|---|---|---|
| Claude Haiku 5.5 | 89.0 | 79.5 | 90.6 | 88.5 | 87.8 | 88.4 |
| Claude Sonnet 5.5 | 86.1 | 76.7 | 89.0 | 85.9 | 83.5 | 89.3 |
| GLM-5.3-Flash | 84.9 | 76.6 | 87.4 | 85.8 | 81.6 | 85.8 |
| DeepSeek-V4.1-Flash | 82.7 | 71.4 | 86.1 | 82.5 | 79.5 | 82.5 |
| Gemma-4-31B | 80.9 | 71.9 | 82.4 | 81.1 | 79.2 | 85.8 |
| Nemotron-3.5-Super | 79.8 | 68.9 | 83.5 | 79.1 | 76.8 | 80.2 |
| Kimi-K3.1-Pro | 78.7 | 69.2 | 81.8 | 78.5 | 75.6 | 81.0 |
| Qwen3.6-35B-A3B | 78.4 | 67.5 | 82.1 | 78.1 | 75.1 | 81.0 |
| Qwen4-35B-A3B | 77.9 | 64.5 | 83.4 | 77.5 | 72.8 | 78.0 |
| Qwen3.8-Flash-Next | 73.3 | 57.2 | 76.9 | 74.4 | 68.6 | 76.6 |
| Qwen3.8-27B | 72.9 | 61.8 | 75.9 | 72.8 | 69.9 | 79.1 |
| Qwen3.5-9B | 72.4 | 57.9 | 77.8 | 75.6 | 63.8 | 75.2 |
| Gemma-4-26B-A4B | 68.6 | 55.8 | 70.8 | 67.8 | 67.1 | 78.7 |
| Muse-Glimmer-30B | 68.0 | 55.0 | 71.8 | 68.6 | 63.6 | 76.7 |
| Gemma-4-12B | 67.9 | 54.8 | 72.5 | 67.8 | 63.4 | 79.2 |
| Gemma-4-E4B | 63.1 | 51.0 | 68.2 | 63.5 | 57.8 | 81.2 |
| Nemotron-3-Nano-Omni | 50.8 | 30.1 | 56.5 | 53.6 | 42.2 | 51.5 |

Tables 2, 6, and 7 establish three sharp findings. First, **every single model drops on indirect phrasings (by 2.8–14.3 pp), and no model reaches 80% on strict All-Three consistency**: `Claude Haiku 5.5` leads Intent Accuracy Macro Avg at **89.0%** (All-Three **79.5%**), while `Claude Sonnet 5.5` edges ahead on end-to-end Task Success (**89.3%** vs. 88.4%, Macro Avg 86.1%), and `GLM-5.3-Flash` (**84.9%**, All-Three 76.6%) leads open weights ahead of `DeepSeek-V4.1-Flash` (**82.7%**). Second, **abstaining when a twin distractor is present (`B dis.`) is the sharpest failure mode**: Table 6 shows first-decision accuracy on the 128 distractor-unable items collapses to 72.1% (`Claude Haiku 5.5`), 66.1% (`Claude Sonnet 5.5`), 43.2% (`GLM-5.3-Flash`), 31.5% (`Kimi-K3.1-Pro`), and **26.3%** (`Qwen3.8-Flash-Next`). Third, **unnecessary tool calls are widespread**: Table 7 reports non-tool-call false positive rates between **7.8% and 39.6%** across the 17 models, driven heavily by surface similarity to twin tools.

[arXiv:2612.39366v1](https://arxiv.org/html/2612.39366v1)
<!-- EVIDENCE:result-1:END -->

<!-- EVIDENCE:limitations:START -->
## Limits and next control

TwIntent-Bench exposes phrasing fragility and twin-tool over-calling across real MCP schemas, yet simulated execution, closed-vs-open harness mismatch, modality asymmetry, and pending code release qualify external validity.

- **Limitations & confounders:** Execution uses precomputed code-simulated worlds rather than live stateful MCP servers. `Qwen3.8-Flash-Next` participates in both request generation and user simulation, risking mild family coupling. Closed models run through `Claude Code` MCP whereas open models run directly, confounding model capability with harness formatting. Native video and audio access differs across models (Table 4), forcing non-audio/video models onto file-path tool indirection. Code, dataset, and run artifacts are promised but not yet publicly linked as of v1.
- **Remaining gap & next control:** The suite is English-only and single-user, omitting multilingual indirect requests, live mutating MCP services, safety/authorization refusals, and token-cost tradeoffs. The next control should publish the benchmark code and test set, evaluate closed and open backbones under one shared MCP harness and aligned modality pipeline, and verify invariance with a non-Qwen user simulator.
<!-- EVIDENCE:limitations:END -->

[arXiv:2612.39366v1](https://arxiv.org/html/2612.39366v1)
