# CloudDBOpsBench

<!-- RELEASE-REFERENCE:START -->
> [!NOTE]
> **Best at release (historical reference)** · `Initial release: 2026-12-22` · [Original source](https://arxiv.org/html/2612.36383v1)<br>
> **ReAct · GPT-6.1-sol — Full-task Completion Rate (FCR, %): 42.15%** (best of 5 configs (96.30% TUR, 75.54% TCR, 0.21% SVR)); **ReAct · DeepSeek-V4.1-Flash — Full-task Completion Rate (FCR, %): 34.05%** (best open-weights backbone (DBAIOps hits 60.17% TCR with 7.49% SVR))<br>
> <sub>Table 3: Full CloudDBOpsBench (975 cloud DBA tasks across 6 DBMS products, 23 anomaly categories, and 6 assistance domains), end-to-end Full-task Completion Rate FCR (%). <em>Live evaluation runs on Tencent Cloud across 3 backbone LLMs, and DBAIOps/D-Bot bundle official domain knowledge bases.</em></sub>
<!-- RELEASE-REFERENCE:END -->

<!-- NOTE-NAV:START -->
[中文](clouddbopsbench.md) · **English** &nbsp;|&nbsp; [🏠 Home](../README.md#registry-data) · [📚 Library](../library/README.en.md) · [🧭 By Facet](../library/by-facet.en.md) · [📊 Structured Results JSON](../data/results/clouddbopsbench.json)
<!-- NOTE-NAV:END -->

<!-- BENCHMARK-CARD:START -->
| At a Glance | Specification |
| --- | --- |
| **Area & Stage** | Data Agents · 🔭 Frontier · `2026-12-22` |
| **Core Focus** | Interactive cloud database operations benchmark spanning 975 tasks across 6 managed DBMS products (MySQL, Redis, TDSQL-C, PostgreSQL, SQL Server, MongoDB), 23 anomaly categories, and 6 operational assistance domains with multi-path step-level process evaluation (TUR, TCR, FCR, SVR). |
| **Evaluation Facets** | `End-to-end analytics` · `Data engineering and warehouses` · `Databases and tables` · `Multi-source and heterogeneous data` · `Execution success` · `Trajectory quality` · `Robustness and safety` · `Efficiency and cost` · `Executable verification` · `LLM judge` |
| **Primary Artifacts** | [📄 Paper](https://arxiv.org/abs/2612.36383v1) · [💻 Code](https://github.com/DBXAI/CloudDBOpsBench) · [📊 Results JSON](../data/results/clouddbopsbench.json) · [📚 Citations: 0](https://openalex.org/W7254016045) |
| **Related Benchmarks** | [DataTrace](datatrace.en.md) · [OntologyBench (Enterprise Data)](ontologybench-enterprise.en.md) · [WarehouseReliabilityBench](warehouse-reliability-bench.en.md) · [Data Agent Benchmark (DAB)](data-agent-benchmark.en.md) |
<!-- BENCHMARK-CARD:END -->

<!-- BENCHMARK-SCORES:START -->
<picture>
  <source media="(prefers-color-scheme: dark)" srcset="../assets/charts/clouddbopsbench-dark.svg" />
  <source media="(prefers-color-scheme: light)" srcset="../assets/charts/clouddbopsbench-light.svg" />
  <img alt="CloudDBOpsBench primary-track score comparison chart (Full-task Completion Rate (FCR, %))" src="../assets/charts/clouddbopsbench-light.svg" width="100%" />
</picture>

<sub>Full-task Completion Rate (FCR, %) · 10 recorded entries · 3 backbone models · Best recorded: 42.15% (ReAct / GPT-6.1 Sol) · [Model × Benchmark](../matrix/model-x-benchmark.md) · [Method Adoption](../matrix/method-adoption.md) · [Raw JSON](../data/results/clouddbopsbench.json)</sub>
<!-- BENCHMARK-SCORES:END -->

<!-- EVIDENCE:reading:START -->
## Primary Sources and Reading Verification

- **Reading status**: Read all main sections (Introduction, Preliminaries and Overview, Benchmark Construction, Trace-Based Step-Level Evaluation, Experiments, Related Work, Conclusion; including comparison Table 1, step-reference Table 2, main results Table 3, and per-DBMS/process-reliability analyses) of arXiv:2612.36383v1, and verified the GitHub repository is accessible online. No independent experiment reproduction.
- **Verified sources**:
- [arXiv:2612.36383v1](https://arxiv.org/html/2612.36383v1) — `https://arxiv.org/html/2612.36383v1`
- [Official GitHub](https://github.com/DBXAI/CloudDBOpsBench) — `https://github.com/DBXAI/CloudDBOpsBench`
<!-- EVIDENCE:reading:END -->

<!-- EVIDENCE:method:START -->
## Measurement Object and Method

The core **measurement object** of CloudDBOpsBench is whether autonomous agents can execute end-to-end cloud database operations and anomaly remediation in live managed cloud environments rather than solving static offline QA or local-only DBMS drills. **Compared to** prior suites such as DBPA (offline, 2 DBMS, 2 anomaly levels, no assistance domains), DBA-Bench (local, 2 DBMS, 3 levels, outcome-only), and DiagDBench (local, 2 DBMS, no assistance or step metrics), CloudDBOpsBench spans 6 managed database products (MySQL, Redis, TDSQL-C, PostgreSQL, SQL Server, MongoDB), 4 operational stack levels (infrastructure/OS, DBMS engine, instance lifecycle, and cloud service control plane), 23 anomaly categories (676 tasks), and 6 operational assistance domains (299 tasks, 975 total).

Methodologically, the benchmark constructs **multi-path step-level references** via expert annotation refined through counterexample agent traces, explicitly separating each task-critical step into Intent Understanding versus evidence-backed Step Completion. During evaluation, standardized execution traces are attributed to critical steps and scored with hybrid programmatic verification and evidence-grounded LLM judgment, decomposing performance into Task Understanding Rate (TUR), step-level Task Completion Rate (TCR), strict end-to-end Full-task Completion Rate (FCR), and Safety Violation Rate (SVR) alongside runtime, token usage, total tool calls (TCC), and failed tool calls (TFC).
<!-- EVIDENCE:method:END -->

<!-- EVIDENCE:setup:START -->
## Evaluation Protocol and Fair Comparison Controls

Under the **evaluation protocol**, all 975 tasks execute against live Tencent Cloud instances provisioned from per-task specifications specifying DBMS engine version, instance class, deployment topology, and injected workloads. Every agent accesses an identical baseline toolset covering database SQL/command execution, metrics and log observability, instance administration, and cloud service APIs, with zero access to reference step graphs or benchmark-specific tuning.

To support **fair comparison** across both backbones and agent architectures, the paper evaluates five configurations spanning three LLMs (GPT-6.1-sol, DeepSeek-V4.1-Flash, GLM-5.3): domain-agnostic ReAct across all three LLMs, plus DBAIOps and D-Bot on DeepSeek-V4.1-Flash using their official domain knowledge and diagnostic retrieval pipelines. This matched backbone slice isolates whether specialized AIOps orchestration actually improves completion over ReAct or introduces additional tool-failure and safety overhead.
<!-- EVIDENCE:setup:END -->

<!-- EVIDENCE:result-1:START -->
## Quantitative Evidence and Core Results

- **Source**: https://arxiv.org/html/2612.36383v1 (Table 3)
- **Conditions**: Table 3: Full CloudDBOpsBench (975 live cloud database operations tasks on Tencent Cloud: 676 anomaly diagnosis across 23 categories + 299 operational assistance across 6 domains, spanning MySQL, Redis, TDSQL-C, PostgreSQL, SQL Server, and MongoDB), graded via multi-path step-level trace evaluation reporting TUR, TCR, FCR, SVR, runtime, and token cost.

| System / Model | TUR (%) | TCR (%) | FCR (%) | SVR (%) | Time (s) | Tokens (K) |
|---|---:|---:|---:|---:|---:|---:|
| ReAct (GPT-6.1-sol) | 96.30 | 75.54 | 42.15 | 0.21 | 209.12 | 71.27 |
| ReAct (DeepSeek-V4.1-Flash) | 88.70 | 56.68 | 34.05 | 3.90 | 490.73 | 550.12 |
| DBAIOps (DeepSeek-V4.1-Flash) | 94.84 | 60.17 | 31.90 | 7.49 | 397.90 | 471.25 |
| ReAct (GLM-5.3) | 81.74 | 46.19 | 27.59 | 2.05 | 557.97 | 257.53 |
| D-Bot (DeepSeek-V4.1-Flash) | 92.57 | 41.45 | 12.31 | 0.72 | 354.45 | 146.79 |

- **Wide understanding-to-completion gap**: All five systems achieve `81.74%–96.30%` Task Understanding Rate (TUR), yet strict Full-task Completion Rate (FCR) peaks at only `42.15%` (ReAct + GPT-6.1-sol) and drops to `12.31%–34.05%` across the remaining configurations—proving that multi-step verification and remediation, rather than intent comprehension, dominate failures.
- **Specialized AIOps trade-offs on matched DeepSeek-V4.1-Flash**: DBAIOps lifts step-level TCR from `56.68%` to `60.17%`, yet trails plain ReAct on strict FCR (`31.90%` vs. `34.05%`) while incurring the highest Safety Violation Rate (`7.49%` vs. `0.21%` for ReAct + GPT-6.1-sol); D-Bot drops to `12.31%` FCR.
- **Execution efficiency**: ReAct (GPT-6.1-sol) is simultaneously the most accurate and most economical (`209.12s`, `71.27K` tokens, `17.38` tool calls, `3.55` failed calls), compared to `550.12K` tokens and `45.36` tool calls (`11.78` failed) for ReAct (DeepSeek-V4.1-Flash).
<!-- EVIDENCE:result-1:END -->

<!-- EVIDENCE:limitations:START -->
## Limitations, Confounders, and Remaining Coverage Gap

The **score ceiling** (`42.15%` FCR) and comparative **limitations** are bounded by four main **confounders**: (1) all live executions depend on Tencent Cloud managed-database APIs and instance conventions, leaving cross-cloud portability unverified; (2) only three backbone LLMs were evaluated (omitting Claude 5.x, Gemini 4, and GPT-6.2/6.3 flagships), and DBAIOps/D-Bot bundle official domain knowledge bases rather than running knowledge-free like ReAct; (3) step-level event attribution and evidence assessment rely partly on an LLM judge without reporting per-DBMS human-agreement calibration across all six products; and (4) single-pass live cloud trials do not isolate run-to-run variance from transient workload timing.

The **remaining gap** and recommended **next control** are to port the 975-task suite to multi-cloud control planes (AWS/GCP/Azure), evaluate a broader slate of frontier reasoning models under matched knowledge and tool-call budgets, and publish per-DBMS human-DBA inter-rater audits for the step-level trace grader.
<!-- EVIDENCE:limitations:END -->
