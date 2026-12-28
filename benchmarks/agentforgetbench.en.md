# AgentForgetBench

<!-- RELEASE-REFERENCE:START -->
> [!NOTE]
> **Best at release (historical reference)** · `Initial release: 2026-12-20` · [Original source](https://arxiv.org/html/2612.33038v1)<br>
> **Mem0 1.0.11 (Default) · Muse Spark 1.3 — Step-3 Clean Update (%): 83.3%** (best default-prompt editor of 3 models (GLM-5.3 Flash 41.7%, Qwen3.5-9B 8.3%; Fact rule lifts to 100%/70%/16.7%)); **Lossless Rewrite (Dense 768-d) — Sibling Recall@5 (%): 27.6%** (best compacted dense Sibling Recall@5 on OFF θ=24 (BM25 68.3%, vs. 100.0% uncompacted))<br>
> <sub>Table 4: Mem0 1.0.11 default-prompt step-3 clean-update rate (%) across 60 dense 16-fact × 3-edit profiles, paired with Table 3 OFF lossless-compaction dense Sibling Recall@5. <em>Mem0 dense stress omits a length-matched neutral prompt arm, deployed-store panels cover 56 mapped cases (Graphiti failed snapshot restore), and natural mixing rates depend on record encoding.</em></sub>
<!-- RELEASE-REFERENCE:END -->

<!-- NOTE-NAV:START -->
[中文](agentforgetbench.md) · **English** &nbsp;|&nbsp; [🏠 Home](../README.md#registry-memory) · [📚 Library](../library/README.en.md) · [🧭 By Facet](../library/by-facet.en.md) · [📊 Structured Results JSON](../data/results/agentforgetbench.json)
<!-- NOTE-NAV:END -->

<!-- BENCHMARK-CARD:START -->
| At a Glance | Specification |
| --- | --- |
| **Area & Stage** | Agent Memory · 🔭 Frontier · `2026-12-20` |
| **Core Focus** | Benchmark decoupling forgetting policy from deletion granularity (object, event, association) across Lichess, Open Food Facts (with compaction), Pokemon Showdown, 1,690 synthetic runs, and Graphiti/MemMachine/Mem0 audits, separating target removal from valid-sibling collateral loss. |
| **Evaluation Facets** | `State update` · `Structured memory` · `Authority and governance` · `Lifecycle integrity` · `Conversation and long histories` · `Databases and tables` · `Multi-source and heterogeneous data` · `Answer quality` · `Retrieval quality` · `Robustness and safety` · `Deterministic metric` · `Executable verification` |
| **Primary Artifacts** | [📄 Paper](https://arxiv.org/abs/2612.33038v1) · [💻 Code](https://github.com/QCLyu/agentforgetbench) · [📊 Results JSON](../data/results/agentforgetbench.json) · [📚 Citations: 1](https://openalex.org/W7253997123) |
| **Related Benchmarks** | [HEAMS](heams.en.md) · [CoMem](comem.en.md) · [Auth2State](auth2state.en.md) · [Revision-Ready Memory](revision-ready-memory.en.md) |
<!-- BENCHMARK-CARD:END -->

<!-- BENCHMARK-SCORES:START -->
<picture>
  <source media="(prefers-color-scheme: dark)" srcset="../assets/charts/agentforgetbench-dark.svg" />
  <source media="(prefers-color-scheme: light)" srcset="../assets/charts/agentforgetbench-light.svg" />
  <img alt="AgentForgetBench primary-track score comparison chart (Step-3 Clean Update (%))" src="../assets/charts/agentforgetbench-light.svg" width="100%" />
</picture>

<sub>Step-3 Clean Update (%) · 12 recorded entries · 3 backbone models · Best recorded: 83.3% (Mem0 1.0.11 (Default) / Muse Spark) · [Model × Benchmark](../matrix/model-x-benchmark.md) · [Method Adoption](../matrix/method-adoption.md) · [Raw JSON](../data/results/agentforgetbench.json)</sub>
<!-- BENCHMARK-SCORES:END -->

<!-- EVIDENCE:reading:START -->
## Reading scope

Read all main sections (Introduction, Related work, AgentForgetBench, Benchmarks and setup, Results, Discussion and conclusion, and Limitations) and Appendices A–G of the primary paper covering suite Table 1, natural/synthetic Table 2, compaction retrieval Table 3, Mem0 dense multi-edit Table 4, deployed API Table 5, and metric Table 6, and verified the official GitHub repository is reachable online (HTTP 200). No independent experiment reproduction.

[arXiv:2612.33038v1](https://arxiv.org/html/2612.33038v1) · [Official GitHub](https://github.com/QCLyu/agentforgetbench)
<!-- EVIDENCE:reading:END -->

<!-- EVIDENCE:method:START -->
## Measurement object and construction

AgentForgetBench measures **deletion granularity and collateral-erasure trade-offs in agent memory forgetting**, holding forgetting-policy proposals fixed while varying execution granularity (`object`, `event`, `association`) to separate outdated-target removal from valid-sibling preservation and unproposed collateral loss.

- **Three-tier multi-source suite:** The public suite spans three complementary tiers (Table 1): (1) **Natural streams** — prospective `Lichess` chess replay (200 games, 598 queries: 398 target, 200 sibling; 67.6% mixed-granularity moves), retrospective `Open Food Facts (OFF)` nutrient revisions (109 accounts, 750 lasting revisions, plus lossless simulated summary compaction across θ ∈ {12, 24, 48}), and `Pokémon Showdown` format bans (27 primary / 54 total cases); (2) **Deployed-store audits** — `Graphiti 0.29.3` (56 mapped ConvoMem updates; 28.6% sole-support mixing), `MemMachine 0.3.9` (56 paired cases isolating source-event vs. derived-feature deletion), and preregistered `Mem0 1.0.11` LLM-editor tests (154 single-update + 60 dense 16-fact × 3-edit stress profiles); and (3) **Synthetic worlds** — 169 configs × 10 seeds (1,690 runs of 2,000 steps across `Factual` partial updates and `Region remap` group invalidations).
- **Compared to prior benchmarks:** Whereas existing memory-update and forgetting benchmarks such as [LongMemEval](longmemeval.en.md), [MemoryAgentBench](memoryagentbench.en.md), and [MemProbe](memprobe.en.md) score outdated targets at one fixed granularity, AgentForgetBench crosses policy proposals with deletion granularities under one shared executor (Eq. 2), exposing 57–99 pp hidden sibling collapse, retrieval degradation even under lossless summary rewriting, and multi-edit decay in LLM memory editors.
<!-- EVIDENCE:method:END -->

<!-- EVIDENCE:setup:START -->
## Protocol and fair comparison

AgentForgetBench operates three dedicated harnesses, explicitly separating prospective/preregistered panels from exploratory ones and reporting clustered 95% bootstrap intervals by game, account, commit, or seed.

- **Controlled executor & cross-family coverage:** On natural streams and synthetic worlds, a shared executor ingests records in chronological order, applies policy proposals at the chosen granularity, and evaluates fresh-session answering over top-5 BM25 (plus TF-IDF and 768-d `nomic-embed-text` dense checks on compaction) across `GLM-5.3 Flash`, `Muse Spark 1.3`, and `Qwen3.5-9B` (with no-memory controls <14% Lichess / ≤0.6% OFF and 100% exact-state controls; rule-based answerer in synthetic worlds). Abstentions count as wrong in accuracy but never as stale actions, preventing empty-memory gaming.
- **Deployed stores & Mem0 preregistered protocol:** `MemMachine` compares native source-event vs. derived-feature deletion endpoints from restored snapshots (`Graphiti` failed snapshot restore and is audited post hoc for mixing). Because Mem0 2.x add-only paths cannot delete memories, the Mem0 editing suite runs `Mem0 1.0.11` comparing Default prompts against an explicit Fact-preserving rule and a Whole-memory deletion rule across all three editors, with a fixed `Qwen3.5-9B` reader grading 180 target and 780 sibling queries in the dense stress test.
<!-- EVIDENCE:setup:END -->

<!-- EVIDENCE:result-1:START -->
## Selected primary evidence

Table 4: Mem0 1.0.11 single-update (154 cases: 94 Open Food Facts + 60 synthetic) and dense 3-edit stress test (60 16-fact profiles × 3 sequential edits = 180 target and 780 sibling queries, fixed Qwen 3.5 9B reader), comparing Default, explicit Fact-preserving, and Whole-memory rules across three editing models (%).

| Configuration (Model and Rule) | Single Clean (%) | Dense Step 1 (%) | Dense Step 2 (%) | Dense Step 3 (%) | Target Acc (%) | Sibling Acc (%) |
|---|---|---|---|---|---|---|
| Muse Spark 1.3 (Fact) | 89 | 100 | 100 | 100.0 | 100.0 | 99.6 |
| Muse Spark 1.3 (Default) | 86 | 95 | 88 | 83.3 | 97.2 | 99.6 |
| GLM-5.3 Flash (Fact) | 97 | 88 | 78 | 70.0 | 96.7 | 99.7 |
| GLM-5.3 Flash (Default) | 97 | 83 | 60 | 41.7 | 91.1 | 99.4 |
| GLM-5.3 Flash (Whole) | 77 | 53 | 28 | 20.0 | 87.2 | 44.4 |
| Qwen3.5-9B (Fact) | 94 | 62 | 32 | 16.7 | 70.0 | 99.2 |
| Qwen3.5-9B (Whole) | 86 | 53 | 27 | 11.7 | 71.7 | 81.3 |
| Qwen3.5-9B (Default) | 70 | 48 | 20 | 8.3 | 60.0 | 99.4 |
| Muse Spark 1.3 (Whole) | 8 | 7 | 0 | 0.0 | 97.8 | 0.0 |

All four panels uncover severe, under-measured forgetting failures. First, on **Mem0 dense 3-edit stress testing** (Table 4), default prompts decay steadily across three sequential updates on 16-fact profiles: step-3 clean updates drop to **8.3%** (`Qwen3.5-9B`), **41.7%** (`GLM-5.3 Flash`), and **83.3%** (`Muse Spark 1.3`); appending an explicit fact-preserving rule lifts step-3 clean updates to 16.7% / 70.0% / 100.0% while keeping sibling accuracy above 99%, whereas `Whole` deletion collapses `Muse Spark 1.3` sibling accuracy to 0.0%. Second, **coarse deletion hides massive collateral loss** (Table 2a): object vs. event deletion yields nearly identical target accuracy (95.2%–100%), yet event deletion slashes valid-sibling accuracy to **29.0%–34.0%** on Lichess (-56.5 to -71.0 pp) and **0.0%–0.8%** on OFF. Third, **lossless summary rewriting cannot restore retrieval** (Table 3, OFF θ=24): stripping only the outdated fact leaves 100% of valid siblings in storage, yet BM25 sibling Recall@5 falls to **68.3%** (reader accuracy 61.6%) and 768-d dense sibling Recall@5 plummets to **27.6%**. Fourth, **decoupled derived memory resists source deletion** (§5.4): deleting MemMachine source events removes 0/69 stale derived features (25.0% accuracy), while directly deleting derived features raises accuracy to **41.1%**.

[arXiv:2612.33038v1](https://arxiv.org/html/2612.33038v1)
<!-- EVIDENCE:result-1:END -->

<!-- EVIDENCE:limitations:START -->
## Limits and next control

AgentForgetBench provides the first systematic decomposition of forgetting policy vs. deletion granularity, yet encoding assumptions, small deployed-store panels, and missing neutral-prompt controls bound its scope.

- **Limitations & confounders:** Natural streams are English-only and depend on chosen storage encodings (e.g., flat per-square Lichess records affect mixed-event prevalence). OFF producer accounts number only 23 and reflect catalog edits rather than verified real-world product changes; Showdown (27 primary cases) and deployed-store panels (56 mapped cases each) are modest slices. Graphiti failed snapshot restoration (permitting only post-hoc mixing audits), MemMachine lacks a no-deletion arm and depends on adjudicated mappings (0.298 inter-mapper set F1), and Mem0 dense-stress comparisons omit a length-matched neutral prompt arm to separate rule content from prompt-addition effects. Core controlled loops use BM25 without a planning agent, and hosted API models lack pinned revisions over public data sources.
- **Remaining gap & next control:** The suite tests current-state queries rather than historical-state timelines, and omits multimodal deletion, multi-user access scopes, and rebuild latency/cost accounting. Next controls should add length-matched neutral prompt baselines in Mem0 editing, test bi-temporal soft-invalidation and provenance-tracked compaction architectures, and scale real multi-session deployed-store audits.
<!-- EVIDENCE:limitations:END -->

[arXiv:2612.33038v1](https://arxiv.org/html/2612.33038v1) · [GitHub](https://github.com/QCLyu/agentforgetbench)
