# CDBFlow

<!-- RELEASE-REFERENCE:START -->
> [!NOTE]
> **Best at release (historical reference)** · `Initial release: 2026-12-11` · [Original source](https://arxiv.org/html/2612.17886v1)<br>
> **GPT-6.1-Sol — Overall Answer Score (0–100): 55.21** (best of 9 systems (Hard 47.25, Unanswerable 89.67)); **CIR-SQL · Qwen3.8-27B — Overall Answer Score (0–100): 48.77** (best Text-to-SQL method (+18.04 over base Qwen3.8-27B 30.73))<br>
> <sub>Table 3: Full CDBFlow 1,000-question held-out-table Chinese DB QA test set (5-run mean, GPT-6.2-Sol judge), Overall score (0–100). <em>Final answers are scored by GPT-6.2-Sol (+0.023 to +0.035 bias vs. humans), and all 5 SQL frameworks are tested only on Qwen3.8-27B.</em></sub>
<!-- RELEASE-REFERENCE:END -->

<!-- NOTE-NAV:START -->
[中文](cdbflow.md) · **English** &nbsp;|&nbsp; [🏠 Home](../README.md#registry-data) · [📚 Library](../library/README.en.md) · [🧭 By Facet](../library/by-facet.en.md) · [📊 Structured Results JSON](../data/results/cdbflow.json)
<!-- NOTE-NAV:END -->

<!-- BENCHMARK-CARD:START -->
| At a Glance | Specification |
| --- | --- |
| **Area & Stage** | Data Agents · 🔭 Frontier · `2026-12-11` |
| **Core Focus** | Chinese end-to-end database QA workflow benchmark spanning 14 SQLite databases (152 tables, 7.89M rows), 40,000 train and 1,000 held-out-table test questions across single-table, within-DB multi-table, cross-DB, and unanswerable requests with step-level executable SQL and intermediate results (top GPT-6.1-Sol 55.21/100). |
| **Evaluation Facets** | `Text-to-SQL` · `End-to-end analytics` · `Business semantics and delivery` · `Databases and tables` · `Multi-source and heterogeneous data` · `Answer quality` · `Execution success` · `Robustness and safety` · `Executable verification` · `LLM judge` |
| **Primary Artifacts** | [📄 Paper](https://arxiv.org/abs/2612.17886v1) · [💻 Code](https://github.com/WisdomShell/CDBFlow) · [📦 Data](https://huggingface.co/collections/WisdomShell/cdbflow) · [📊 Results JSON](../data/results/cdbflow.json) · [📚 Citations: 0](https://openalex.org/W7251523868) |
| **Related Benchmarks** | [WarehouseReliabilityBench](warehouse-reliability-bench.en.md) · [OntologyBench (Enterprise Data)](ontologybench-enterprise.en.md) · [Spider 2.0](spider-2.en.md) · [Data Agent Benchmark (DAB)](data-agent-benchmark.en.md) |
<!-- BENCHMARK-CARD:END -->

<!-- BENCHMARK-SCORES:START -->
<picture>
  <source media="(prefers-color-scheme: dark)" srcset="../assets/charts/cdbflow-dark.svg" />
  <source media="(prefers-color-scheme: light)" srcset="../assets/charts/cdbflow-light.svg" />
  <img alt="CDBFlow primary-track score comparison chart (Overall Answer Score (0–100))" src="../assets/charts/cdbflow-light.svg" width="100%" />
</picture>

<sub>Overall Answer Score (0–100) · 9 recorded entries · 4 backbone models · Best recorded: 55.21 (Direct · GPT-6.1 Sol) · [Model × Benchmark](../matrix/model-x-benchmark.md) · [Method Adoption](../matrix/method-adoption.md) · [Raw JSON](../data/results/cdbflow.json)</sub>
<!-- BENCHMARK-SCORES:END -->

<!-- EVIDENCE:reading:START -->
## Primary Sources and Reading Verification

- **Reading status**: Read all main sections and appendices of arXiv:2612.17886v1 covering dataset Table 1, Chinese benchmark comparison Table 2, 9-system 5-run main Table 3, unanswerable gap Table 4, human-judge agreement Table 5, cross-DB gap Table 6, and execution-failure Table 7, and verified the GitHub repo and HuggingFace collection are accessible online. No independent experiment reproduction.
- **Verified sources**:
- [arXiv:2612.17886v1](https://arxiv.org/html/2612.17886v1) — `https://arxiv.org/html/2612.17886v1`
- [Official GitHub](https://github.com/WisdomShell/CDBFlow) — `https://github.com/WisdomShell/CDBFlow`
- [HuggingFace Collection](https://huggingface.co/collections/WisdomShell/cdbflow) — `https://huggingface.co/collections/WisdomShell/cdbflow`
<!-- EVIDENCE:reading:END -->

<!-- EVIDENCE:method:START -->
## Measurement Object and Method

The core **measurement object** of CDBFlow is end-to-end **Chinese database question-answering workflows** spanning open catalog source discovery across 152 tables, multi-step SQL execution, cross-database aggregation, unanswerable gap refusal, and final Chinese synthesis. **Compared to** prior Chinese Text-to-SQL suites (TableQA, CSpider, DuSQL, CHASE, SeSQL, Falcon) that pre-specify target schemas and focus on single SQL queries without intermediate execution traces, CDBFlow builds 14 SQLite databases (152 tables, 7.89M rows from AKShare finance, Alibaba cluster traces, and Tianchi) with a table-disjoint split of 40,000 train questions (110 tables) and 1,000 test questions (42 held-out tables).

The test split covers 659 single-table, 171 within-DB multi-table, and 170 cross-DB questions (`80.0%` requiring >=2 SQL steps), plus 52 unanswerable cases distinguishing missing data from missing relational links. Every example ships with reference DBs, reference tables, step-level SQL, intermediate query outputs, and final Chinese answers.
<!-- EVIDENCE:method:END -->

<!-- EVIDENCE:setup:START -->
## Evaluation Protocol and Fair Comparison Controls

Under the **evaluation protocol**, every system receives the full 152-table catalog for all 1,000 held-out-table Chinese questions, chooses sources, executes SQL (up to 1 retry per failed query), and writes the final Chinese answer. Answers are scored `0–100` by `GPT-6.2-Sol` averaged across 5 independent runs; human audit (Table 5) confirms judge-vs-human MAE of `0.0553–0.0603` (`+0.023` to `+0.035` bias) compared to `0.0397` inter-human MAE.

For **fair comparison**, the benchmark pairs 4 general-purpose LLMs against 5 Text-to-SQL frameworks all standardized on `Qwen3.8-27B` (SDE-SQL, GBV-SQL, BASE-SQL LoRA-tuned 1 epoch on the 40K train split; FGCSQL and CIR-SQL run inference-only), cleanly measuring workflow engineering gains over base `Qwen3.8-27B`.
<!-- EVIDENCE:setup:END -->

<!-- EVIDENCE:result-1:START -->
## Quantitative Evidence and Core Results

- **Source**: https://arxiv.org/html/2612.17886v1 (Table 3)
- **Conditions**: Table 3: Full CDBFlow test set (1,000 Chinese database QA workflow questions on 42 held-out tables across 8 SQLite DBs: 659 single-table, 171 within-DB multi-table, 170 cross-DB; 948 answerable + 52 unanswerable; 80% requiring >=2 SQL steps; 1 SQL retry, 5-run mean per system, GPT-6.2-Sol 0–100 judge).

| System / Model | Easy | Medium | Hard | Single | Within-DB | Cross-DB | Unans. | Overall |
|---|---:|---:|---:|---:|---:|---:|---:|---:|
| GPT-6.1-Sol | 66.58 | 67.72 | 47.25 | 46.04 | 57.77 | 88.20 | 89.67 | 55.21 |
| CIR-SQL (Qwen3.8-27B) | 68.74 | 62.29 | 37.60 | 42.49 | 41.23 | 80.71 | 88.06 | 48.77 |
| BASE-SQL (Qwen3.8-27B) | 64.09 | 58.66 | 37.08 | 39.87 | 44.36 | 76.09 | 58.73 | 46.80 |
| FGCSQL (Qwen3.8-27B) | 63.06 | 57.27 | 35.72 | 38.59 | 43.56 | 74.21 | 63.94 | 45.50 |
| SDE-SQL (Qwen3.8-27B) | 65.87 | 52.99 | 34.76 | 38.16 | 33.73 | 80.66 | 49.90 | 44.63 |
| GBV-SQL (Qwen3.8-27B) | 62.61 | 54.53 | 34.57 | 39.11 | 32.98 | 75.07 | 63.17 | 44.17 |
| DeepSeek-v4.1-flash | 57.73 | 51.93 | 33.46 | 35.93 | 39.68 | 67.95 | 58.77 | 42.01 |
| GPT-6-luna | 52.92 | 56.75 | 29.41 | 35.64 | 43.77 | 50.65 | 77.69 | 39.58 |
| Qwen3.8-27B | 35.23 | 32.80 | 28.54 | 25.65 | 36.06 | 45.05 | 32.65 | 30.73 |

- **Substantial headroom on Hard multi-step analytics**: `GPT-6.1-Sol` leads at `55.21` overall yet reaches only `47.25` on Hard questions (`60%` of the test set). On `Qwen3.8-27B`, structured Text-to-SQL workflows add `+13.4` to `+18.0` points over the base model (`30.73`), led by inference-only `CIR-SQL` (`48.77`) and LoRA-tuned `BASE-SQL` (`46.80`), outperforming direct `DeepSeek-v4.1-flash` (`42.01`) and `GPT-6-luna` (`39.58`).
- **Step dependency depth and missing-link unanswerables drive failures (Tables 4 & 7)**: Shared execution failures climb from `1.0%` (zero dependencies) to `6.9%` (>=2 dependency levels), spiking to `30.3%` on peak-date period phrasings. On unanswerable cross-DB queries, `78.0%` of missing-link cases still execute plausible SQL and feed misleading non-empty outputs (`68.0%`) into answer generation.
- **Deep single-table reasoning is harder than shallow cross-DB joins (Table 6)**: Even after difficulty adjustment, all 9 systems score higher on cross-DB than single-table subsets (`+3.04` to `+37.21` lower bound), highlighting multi-step analytical depth as the true bottleneck.
<!-- EVIDENCE:result-1:END -->

<!-- EVIDENCE:limitations:START -->
## Limitations, Confounders, and Remaining Coverage Gap

The **score ceiling** (`55.21/100`) is bounded by four **limitations** and **confounders**: (1) final answer grading uses a single `GPT-6.2-Sol` judge with a `+0.023` to `+0.035` positive bias vs. humans (Table 5) and potential same-family preference for `GPT-6.1-Sol`; (2) all five Text-to-SQL methods are benchmarked only on `Qwen3.8-27B`, omitting Claude 5.x, Gemini 4, Qwen4-Max, and GPT-6.2/6.3; (3) execution is restricted to SQLite with a single retry per SQL query rather than multi-dialect warehouses or open-ended agent debugging loops; and (4) template-assisted question construction creates uneven difficulty profiles between single-table and cross-DB splits.

The **remaining gap** and recommended **next control** are evaluating multi-family frontier models under multi-turn agentic SQL loops, adding cross-family judges or deterministic checks over intermediate step outputs, and incorporating non-templated multilingual enterprise queries.
<!-- EVIDENCE:limitations:END -->
