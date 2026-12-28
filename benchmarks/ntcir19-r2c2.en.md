# NTCIR-19 R2C2

<!-- RELEASE-REFERENCE:START -->
> [!NOTE]
> **Best at release (historical reference)** · `Initial release: 2026-12-23` · [Original source](https://arxiv.org/html/2612.38304v1)<br>
> **hit-u-PO-2 (Hitotsubashi Univ.) — PR nDCG@20 (Direct Qrels): 0.4375** (best of 22 official PR runs (Q@20 0.3798, significantly beating bottom 16 runs and default BM25 0.2545)); **BITEM-PG-2 (SIB) — PR nDCG@20 (Direct Qrels): 0.4217** (top team-generated PG run (Q@20 0.3582) and retrieval pool powering AC leaders retrank-AC-{1..3})<br>
> <sub>Table 9: NTCIR-19 R2C2 Passage Retrieval (PR) subtask across 64 topics over the 551,663-doc WikiWookiee corpus using 27,477 official direct qrels, nDCG@20 (0–1). <em>Pilot covers only 64 English movie topics; AC runs freely pooled 1–20 shared PR runs, and direct qrels plus bogus-nugget checks rely on LLM judges.</em></sub>
<!-- RELEASE-REFERENCE:END -->

<!-- NOTE-NAV:START -->
[中文](ntcir19-r2c2.md) · **English** &nbsp;|&nbsp; [🏠 Home](../README.md#registry-rag) · [📚 Library](../library/README.en.md) · [🧭 By Facet](../library/by-facet.en.md) · [📊 Structured Results JSON](../data/results/ntcir19-r2c2.json)
<!-- NOTE-NAV:END -->

<!-- BENCHMARK-CARD:START -->
| At a Glance | Specification |
| --- | --- |
| **Area & Stage** | RAG / Agentic Retrieval · 🔭 Frontier · `2026-12-23` |
| **Core Focus** | Official NTCIR-19 pilot shared task (8 international teams, 22 PR and 25 AC runs over the 551,663-doc WikiWookiee corpus and 64 movie topics) jointly evaluating passage retrieval (0.4375 max direct-qrels nDCG@20), nugget groundedness (NP), and RAG confidence modesty (HMR/OB). |
| **Evaluation Facets** | `Relevance and recall` · `Reasoning-intensive retrieval` · `Reliability and robustness` · `Documents and corpora` · `Answer quality` · `Retrieval quality` · `Robustness and safety` · `Deterministic metric` · `LLM judge` |
| **Primary Artifacts** | [📄 Paper](https://arxiv.org/abs/2612.38304v1) · [📦 Data](https://waseda.box.com/r2c2topics-and-goldanswers) · [🌐 Project](https://sakailab.com/r2c2) · [📊 Results JSON](../data/results/ntcir19-r2c2.json) · [📚 Citations: 0](https://openalex.org/W7254208418) |
| **Related Benchmarks** | [EnterpriseRAG-Bench](enterpriserag-bench.en.md) · [SpreadRAG](spreadrag.en.md) · [RELEVER](relever.en.md) · [T²-RAGBench](t2-ragbench.en.md) |
<!-- BENCHMARK-CARD:END -->

<!-- BENCHMARK-SCORES:START -->
<picture>
  <source media="(prefers-color-scheme: dark)" srcset="../assets/charts/ntcir19-r2c2-dark.svg" />
  <source media="(prefers-color-scheme: light)" srcset="../assets/charts/ntcir19-r2c2-light.svg" />
  <img alt="NTCIR-19 R2C2 primary-track score comparison chart (PR nDCG@20 (Direct Qrels))" src="../assets/charts/ntcir19-r2c2-light.svg" width="100%" />
</picture>

<sub>PR nDCG@20 (Direct Qrels) · 27 recorded entries · Best recorded: 0.4375 nDCG@20 (hit-u-PO-2) · [Model × Benchmark](../matrix/model-x-benchmark.md) · [Method Adoption](../matrix/method-adoption.md) · [Raw JSON](../data/results/ntcir19-r2c2.json)</sub>
<!-- BENCHMARK-SCORES:END -->

<!-- EVIDENCE:reading:START -->
## Reading scope

Read all 4 main sections of the primary overview paper (covering participating teams Table 1, timeline Table 2, example topics Table 3, qrels label distributions Table 4, Qwen-GPT and derived-direct inter-rater agreement Tables 5–7, derived-qrels PR Table 8, official direct-qrels PR main Table 9, Kendall tau correlations Table 10, AC accuracy and Nugget Precision Table 11, AC Modesty HMR and Overconfidence Bias OB Table 12, and Section 4 conclusions), and verified the official task homepage (sakailab.com/r2c2) is accessible online. No independent experiment reproduction.

[arXiv:2612.38304v1](https://arxiv.org/html/2612.38304v1) · [Official Task Page](https://sakailab.com/r2c2) · [Topics & Gold Answers](https://waseda.box.com/r2c2topics-and-goldanswers)
<!-- EVIDENCE:reading:END -->

<!-- EVIDENCE:method:START -->
## Measurement object and construction

NTCIR-19 R2C2 (*RAG Responses: Confident and Correct?*) is an international shared task measuring **passage retrieval accuracy (`PR`), supporting-nugget groundedness (`NP`), and answer confidence calibration/modesty (`HMR` / `OB`)** for RAG systems—testing not only whether a system retrieves relevant evidence and answers correctly, but whether its stated confidence matches its correctness and whether cited nuggets genuinely entail support.

- **WikiWookiee corpus & two-subtask design:** The target `WikiWookiee` collection spans **551,663 documents** (332,378 Wikipedia + 219,285 Wookieepedia) paired with **64 evaluated single-answer movie topics** (excluding revised topic 0025; covering simple, conditional, comparison, aggregation, multi-hop, and post-processing-heavy types, Table 3). **Eight teams across seven countries** submitted **22 PR runs** and **25 AC runs** (Table 1): `PR` returns up to 20 ranked passages per query (using organizer passages `PO` or team-generated passages `PG`), while `AC` consumes one or more shared PR runs to output an answer, a 0–100 confidence score, and passage-linked supporting nuggets.
- **Direct qrels & three-part AC auditing:** For `PR`, organizers built **27,477 official direct qrels** (Qwen vs. GPT linear-weighted κ=0.7982, Tables 4–6) alongside 27,037 AC-derived qrels (Tables 7–8); Kendall's τ between derived and direct system rankings is only **0.437** (Table 10), establishing direct qrels (Table 9) as the sole reliable PR evaluation. For `AC`, runs are scored on 64-topic accuracy (`acc`), `GPT-5.4`-verified **Nugget Precision (`NP`)** catching bogus unentailed nuggets (Table 11), and **Modesty (`HMR`)** plus **Overconfidence Bias (`OB`)** (Table 12).
- **Compared to prior benchmarks:** Unlike provenance-only suites ([KILT](kilt.en.md)), hallucination corpora ([RAGTruth](ragtruth.en.md), [RAGBench](ragbench.en.md)), or isolated claim checkers ([ClaimProbe](claimprobe.en.md)), NTCIR-19 R2C2 brings multi-team blind shared-task evaluation to RAG confidence modesty (`HMR`/`OB`) alongside passage retrieval and bogus-nugget auditing, while empirically refuting AC-derived qrels as a retrieval shortcut.
<!-- EVIDENCE:method:END -->

<!-- EVIDENCE:setup:START -->
## Protocol and fair comparison

NTCIR-19 R2C2 ran as a staged shared task (corpus release Nov 2025, topics Mar 2026, PR due Apr 2026, AC due May 2026, NTCIR-19 conference Dec 2026, Table 2) with randomized Tukey HSD significance testing (`α=0.05`).

- **PR protocol & organizer controls:** All 22 PR runs are evaluated on the same 64 topics and 27,477 official direct qrels via `nDCG@20` and `Q@20` (Table 9). Two organizer baselines anchor difficulty: default Anserini BM25 (`ORG-PO-3`) reaches only `0.2545 nDCG@20`, and even an oracle-query BM25 run with manually modified queries using gold-answer knowledge (`ORG-PO-4`) reaches just `0.3085`.
- **Shared PR pool in AC (comparability boundary):** After PR submission, organizers shared PR outputs so AC teams could focus on answering, nugget extraction, and calibration. Consequently, AC runs vary widely in how many PR runs they fuse (from 1–2 top runs such as `BITEM-PG-{1,2}` up to 20 runs, Table 12): `retrank` placed near the bottom in PR (`retrank-PG-1` 0.1137) yet swept AC by reading `BITEM-PG-{1,2}`.
<!-- EVIDENCE:setup:END -->

<!-- EVIDENCE:result-1:START -->
## Selected primary evidence

Table 9: Official NTCIR-19 R2C2 Passage Retrieval (PR) subtask results across 64 evaluated movie topics (excluding 0025) over the 551,663-document WikiWookiee corpus using 27,477 official direct qrels (Qwen vs. GPT inter-rater kappa=0.7982), listing 11 representative runs spanning all participating PR teams plus organizer BM25 baselines by official nDCG@20 and Q@20 (0–1 scale).

| Run | nDCG@20 | Q@20 |
|---|---|---|
| hit-u-PO-2 | 0.4375 | 0.3798 |
| hit-u-PO-3 | 0.4295 | 0.3689 |
| hit-u-PO-4 | 0.4231 | 0.3708 |
| BITEM-PG-2 | 0.4217 | 0.3582 |
| BITEM-PG-1 | 0.3509 | 0.2677 |
| Error404-PG-4 | 0.3458 | 0.2652 |
| Waterloo-PO-1 | 0.3182 | 0.2288 |
| ORG-PO-4 (Oracle-query BM25) | 0.3085 | 0.2290 |
| Waseda-PO-1 | 0.2885 | 0.2161 |
| ORG-PO-3 (Default BM25) | 0.2545 | 0.1846 |
| retrank-PG-1 | 0.1137 | 0.0674 |

Official direct-qrels results reveal an unsaturated retrieval frontier and sharp divergence across AC groundedness and calibration. First, **passage retrieval tops out at 0.4375 nDCG@20**: Hitotsubashi University's `hit-u-PO-2` leads all 22 runs at **0.4375 nDCG@20** (`Q@20` 0.3798, significantly outperforming the bottom 16 runs), followed closely by `hit-u-PO-3` (0.4295), `hit-u-PO-4` (0.4231), and Swiss Institute of Bioinformatics' `BITEM-PG-2` (0.4217)—all beating oracle-query BM25 (`0.3085`) and default BM25 (`0.2545`) yet leaving wide headroom. Second, **high AC answer accuracy masks major gaps in nugget precision and confidence calibration (Tables 11–12)**: reading `BITEM-PG-(1, 2)`, `retrank-AC-3` reaches 0.9688 accuracy and top `NP` (**0.8398**), while `retrank-AC-1` leads Modesty `HMR` (**0.9744**, `OB` 0.0023); yet several other high-accuracy runs (0.81–0.94 `acc`) drop to 0.42–0.69 `NP` (with 26–81 bogus/unentailed nuggets) and 0.49–0.76 `HMR` (`ORG-AC-3` 0.7596, `slr2c2-AC-4` 0.7288, `BITEM-AC-2` 0.4915).

[arXiv:2612.38304v1](https://arxiv.org/html/2612.38304v1)
<!-- EVIDENCE:result-1:END -->

<!-- EVIDENCE:limitations:START -->
## Limits and next control

NTCIR-19 R2C2 establishes an international shared-task protocol for RAG confidence modesty and bogus-nugget auditing, yet its pilot topic size, narrow movie domain, and unstandardized AC retrieval inputs constrain generalization.

- **Limitations & confounders:** Evaluation covers only **64 English movie/Star Wars-heavy single-answer questions**, limiting statistical power and cross-domain transfer. Allowing AC runs to select arbitrary subsets of 1–20 shared PR runs decouples answering from end-to-end retrieval (e.g., `retrank` topped AC using `BITEM-PG-{1,2}` despite 0.1137 own PR, and `Error404-AC-{1,2}` left 8 topics unscored so Table 12 uses `|Q'|=56` vs. 64). Bogus-nugget verification relies on a single `GPT-5.4` judge, and direct qrels were constructed via Qwen/GPT dual-LLM labeling rather than full human annotation. Furthermore, derived qrels failed (`κ=0.1130`, `τ=0.437` vs. direct qrels) and will be abandoned in NTCIR-20 R2C3.
- **Remaining gap & next control:** Multi-turn conversational follow-ups, unanswerable/abstention queries, long-form multi-claim calibration, and fixed-retrieval-pool AC controls remain unmeasured. Next controls (R2C3 and potential TREC AutoJudge collaboration) should scale to hundreds of cross-domain topics, separate fixed-PR-pool AC from strict end-to-end RAG tracks, and validate LLM qrels/judges against human assessments.
<!-- EVIDENCE:limitations:END -->

[arXiv:2612.38304v1](https://arxiv.org/html/2612.38304v1) · [Official Task Page](https://sakailab.com/r2c2) · [Topics & Gold Answers](https://waseda.box.com/r2c2topics-and-goldanswers)
