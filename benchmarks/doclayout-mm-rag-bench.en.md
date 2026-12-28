# DocLayout-MM-RAG Bench

<!-- RELEASE-REFERENCE:START -->
> [!NOTE]
> **Best at release (historical reference)** · `Initial release: 2026-12-23` · [Original source](https://arxiv.org/html/2612.38955v1)<br>
> **ColQwen2 (Rendered page) — SCov@10: 0.827** (best of 12 configs (CSR@10 0.763, RQ3 acc. 87.24% vs. 92.82% oracle)); **Dense Qwen3 (Element stream) — SCov@10: 0.788** (best text retriever (CSR@10 0.710), outperforming all structure-aware and Qwen3-VL variants (0.751–0.773))<br>
> <sub>Table 9: DocLayout-MM-RAG Bench across all 1,559 collection-scoped QA pairs (80 reports, 25,760 reference elements, k=10), principal Support Coverage SCov@10 (0–1). <em>Fixed k=10 does not equalize token/context volume across pages vs. elements, only two corporate-report families are covered, and predicted RQ1 layouts are not propagated into RQ2/RQ3.</em></sub>
<!-- RELEASE-REFERENCE:END -->

<!-- NOTE-NAV:START -->
[中文](doclayout-mm-rag-bench.md) · **English** &nbsp;|&nbsp; [🏠 Home](../README.md#registry-rag) · [📚 Library](../library/README.en.md) · [🧭 By Facet](../library/by-facet.en.md) · [📊 Structured Results JSON](../data/results/doclayout-mm-rag-bench.json)
<!-- NOTE-NAV:END -->

<!-- BENCHMARK-CARD:START -->
| At a Glance | Specification |
| --- | --- |
| **Area & Stage** | RAG / Agentic Retrieval · 🔭 Frontier · `2026-12-23` |
| **Core Focus** | Provenance-linked visual document RAG benchmark (80 corporate reports, 1,849 rendered pages, 25,760 human-refined elements, 1,559 QA pairs) connecting 4-axis layout representation, collection-level supporting-evidence retrieval (SCov@10/CSR@10), and controlled answer generation. |
| **Evaluation Facets** | `Relevance and recall` · `Multimodal retrieval` · `Corpus state and feedback` · `Documents and corpora` · `Answer quality` · `Retrieval quality` · `Deterministic metric` · `LLM judge` |
| **Primary Artifacts** | [📄 Paper](https://arxiv.org/abs/2612.38955v1) · [📦 Data](https://doi.org/10.5281/zenodo.25562830) · [📊 Results JSON](../data/results/doclayout-mm-rag-bench.json) · [📚 Citations: 0](https://openalex.org/W7254252365) |
| **Related Benchmarks** | [MC-Search](mc-search.en.md) · [EnterpriseSaga](enterprisesaga.en.md) · [Snapshot Compatibility Audit](snapshot-compatibility-audit.en.md) · [MuDABench](mudabench.en.md) |
<!-- BENCHMARK-CARD:END -->

<!-- BENCHMARK-SCORES:START -->
<picture>
  <source media="(prefers-color-scheme: dark)" srcset="../assets/charts/doclayout-mm-rag-bench-dark.svg" />
  <source media="(prefers-color-scheme: light)" srcset="../assets/charts/doclayout-mm-rag-bench-light.svg" />
  <img alt="DocLayout-MM-RAG Bench primary-track score comparison chart (SCov@10)" src="../assets/charts/doclayout-mm-rag-bench-light.svg" width="100%" />
</picture>

<sub>SCov@10 · 31 recorded entries · 1 backbone model · Best recorded: 0.827 SCov@10 (ColQwen2 (Rendered page) / ColQwen2) · [Model × Benchmark](../matrix/model-x-benchmark.md) · [Method Adoption](../matrix/method-adoption.md) · [Raw JSON](../data/results/doclayout-mm-rag-bench.json)</sub>
<!-- BENCHMARK-SCORES:END -->

<!-- EVIDENCE:reading:START -->
## Reading scope

Read all 7 main sections of the primary paper (covering benchmark comparison Table 1, corpus composition Table 2, RQ1 metrics Table 3, RQ3 evidence conditions Table 4, localisation/type Table 5, support-localisation recall Table 6, reading order Table 7, structural-depth recovery Table 8, collection-level supporting-evidence retrieval Table 9, controlled generation Table 10, and Section 6.3 limitations), and verified the Zenodo v1.0.0 dataset DOI resolves online. No independent experiment reproduction.

[arXiv:2612.38955v1](https://arxiv.org/html/2612.38955v1) · [Zenodo v1.0.0 Dataset](https://doi.org/10.5281/zenodo.25562830)
<!-- EVIDENCE:reading:END -->

<!-- EVIDENCE:method:START -->
## Measurement object and construction

DocLayout-MM-RAG Bench measures **end-to-end evidential fidelity across document-structure representation, collection-level supporting-evidence retrieval, and controlled answer generation** over visually structured corporate reports, anchored by persistent element-level provenance rather than collapsing all three stages into one opaque score.

- **Two corporate-report families & persistent provenance:** The Zenodo v1.0.0 corpus spans **80 visually structured corporate reports** (50 Annual Reports, 30 Professional Services reports), **1,849 rendered pages, 25,760 human-refined reference layout elements**, and **1,559 evidence-linked QA pairs** (868 short, 378 true/false, 313 long; provided in paired document-scoped and collection-scoped formulations, Table 2). Every question links to a designated reference support set of persistent elements so heterogeneous retrieval units—single elements, character streams, section windows, multimodal element crops, or rendered page images—can be projected onto one shared evidential ground truth.
- **Three distinct diagnostic tracks:** **RQ1 (Document-Structure Representation)** evaluates six layout detectors plus ordering and hierarchy builders separately across spatial localisation (`BBox-F1@0.50` up to 86.0%/89.3%, Table 5), element typing (`Type Macro-F1` up to 65.0%/59.9%), reading order (LLM Kendall's τ up to 0.973/0.997, Table 7), and structural-depth recovery—where LLM level accuracy collapses from 73.7%/91.2% on reference elements to **28.7%/31.3%** on predicted Docling Heron elements (Table 8). **RQ2 (Supporting-Evidence Retrieval)** scores collection-level recovery over all 80 documents simultaneously at `k=10` via principal `SCov@10`, complete support recall `CSR@10`, and `MRR` (Table 9). **RQ3 (Controlled Generation)** freezes the generator to test how retrieved evidence translates into downstream accuracy relative to no-evidence and oracle controls (Table 10).
- **Compared to prior benchmarks:** Unlike layout-only benchmarks (Comp-HRDoc, MPDocBench-Parse), visual QA/retrieval suites lacking four-axis structure provenance ([VisDocAgentBench](visdocagentbench.en.md), [CrossModalQA](crossmodalqa.en.md), [T²-RAGBench](t2-ragbench.en.md)), or image-corruption suites ([Degradis](degradis.en.md)), DocLayout-MM-RAG Bench unifies structure, retrieval, and generation on persistent element IDs (Table 1), directly distinguishing retrieval-time coverage (`SCov@10`) from context-retained coverage (`SupSCov`).
<!-- EVIDENCE:method:END -->

<!-- EVIDENCE:setup:START -->
## Protocol and fair comparison

DocLayout-MM-RAG Bench reports RQ1, RQ2, and RQ3 as separate tracks with explicit unit-granularity disclosures, a fixed downstream generator, and bounding controls.

- **RQ2 retrieval families & unit-granularity contract:** Table 9 evaluates 12 configurations across four families against the full 80-document pool: flat text (`BM25` and `Dense Qwen3` over single elements vs. 2,000-char/400-overlap element streams), structure-aware (`Dense + structure metadata` at section level 2 and hierarchical overlap), element-derived multimodal (`Qwen3-VL` text-only, table-as-text, and combined), and page retrieval (`Dense Qwen3` page text, `ColPali`, and `ColQwen2` over full rendered pages). The authors explicitly note that fixed `k=10` fixes ranked output slots rather than equal token or context volume across single elements, streams, and full pages.
- **RQ3 fixed generator & blinded judging:** Table 10 fixes `gemini-3.8-flash` across a no-evidence control (22.19%, parametric knowledge allowed), five representative retrieval conditions (74.86%–87.24%), and a reference-support oracle (92.82%, `SupSCov=1.0000`). True/false items first pass deterministic grading; remaining responses are scored by `gpt-5.6-luna` given only the question, reference answer, expected form, and generated answer (blinded to retrieved context, page images, and condition identity).
<!-- EVIDENCE:setup:END -->

<!-- EVIDENCE:result-1:START -->
## Selected primary evidence

Table 9: Collection-level supporting-evidence retrieval across all 80 corporate reports (1,849 rendered pages, 25,760 human-refined reference elements, 1,559 collection-scoped QA pairs) at prespecified primary depth k=10; persistent element-level provenance projects heterogeneous retrieval units onto common reference support sets, reporting MRR, SCov@1, SCov@5, primary SCov@10, and complete support recall CSR@10 (0–1 scale).

| Retrieval configuration | MRR | SCov@1 | SCov@5 | SCov@10 | CSR@10 |
|---|---|---|---|---|---|
| ColQwen2 (Rendered page) | 0.648 | 0.446 | 0.722 | 0.827 | 0.763 |
| Dense Qwen3 (Element stream) | 0.562 | 0.327 | 0.652 | 0.788 | 0.710 |
| Qwen3-VL text only (Hierarchical overlap) | 0.552 | 0.329 | 0.640 | 0.773 | 0.686 |
| Dense + structure metadata (Hierarchical overlap) | 0.555 | 0.323 | 0.644 | 0.769 | 0.681 |
| Qwen3-VL table-as-text (Hierarchical overlap) | 0.549 | 0.324 | 0.635 | 0.764 | 0.670 |
| Dense + structure metadata (Section level 2) | 0.542 | 0.309 | 0.637 | 0.761 | 0.670 |
| Qwen3-VL combined (Hierarchical overlap) | 0.536 | 0.313 | 0.628 | 0.751 | 0.661 |
| ColPali (Rendered page) | 0.559 | 0.320 | 0.597 | 0.726 | 0.664 |
| Dense Qwen3 text (Page) | 0.480 | 0.266 | 0.572 | 0.700 | 0.611 |
| BM25 (Element stream) | 0.502 | 0.306 | 0.566 | 0.675 | 0.592 |
| Dense Qwen3 (Single element) | 0.315 | 0.159 | 0.309 | 0.374 | 0.287 |
| BM25 (Single element) | 0.209 | 0.106 | 0.175 | 0.222 | 0.149 |

Tables 9 and 10 yield three diagnostic findings. First, **retrieval-unit construction dominates while evaluated structure-aware and element-multimodal variants fail to beat flat dense element streams**: moving from single elements to 2,000-char streams lifts `SCov@10` from 0.222 to 0.675 for BM25 and 0.374 to **0.788** for Dense Qwen3 (`CSR@10` 0.710), whereas structure-metadata chunks (0.761–0.769) and `Qwen3-VL` hierarchical variants (0.751–0.773) all trail flat `Dense Qwen3` streams. Second, **rendered-page late interaction leads yet leaves nearly a quarter of queries without complete support**: `ColQwen2` achieves the highest `SCov@10` (**0.827**) and `CSR@10` (**0.763**), well above `ColPali` (0.726) and page text (0.700). Third, **downstream accuracy tracks retained context support monotonically while leaving a residual non-retrieval gap**: in Table 10, `Direct page image (ColQwen2)` hits **87.24%** (`SupSCov` 0.8267), followed by `Dense element stream` (82.23%, 0.7884), `Dense hierarchical overlap` (81.85%, 0.7686), `Multimodal hierarchical` (81.01%, 0.7516), `Lexical element stream` (74.86%, 0.6753), and `No evidence` (22.19%), still 5.58 pp below the `Reference-support oracle` (**92.82%**, where 7.18% still fail semantic match even with complete support).

[arXiv:2612.38955v1](https://arxiv.org/html/2612.38955v1)
<!-- EVIDENCE:result-1:END -->

<!-- EVIDENCE:limitations:START -->
## Limits and next control

DocLayout-MM-RAG Bench establishes persistent element-level provenance across layout, retrieval, and generation, yet corpus scope, unmatched context budgets, and unpropagated RQ1 predictions bound interpretation.

- **Limitations & confounders:** Only two corporate-report families are covered (with all 30 Professional Services reports drawn from a single publisher); human-refined reference layouts reflect two-stage QA rather than independently adjudicated ground truth with measured inter-reviewer reliability, and each question records one designated sufficient support set rather than every valid evidence subset. Fixed rank `k=10` does not equalize token or compute budgets across 10 full rendered pages vs. 10 element chunks. Crucially, RQ1 predicted layouts (where LLM structural depth drops to 28.7%–31.3%) are not propagated into RQ2/RQ3 in the main study, and RQ3 relies on a single hosted `gemini-3.8-flash` endpoint (no immutable revision ID) and one `gpt-5.6-luna` judge.
- **Remaining gap & next control:** Multilingual documents, degraded scans/handwriting, interactive multi-step document agents, and latency/memory accounting remain unmeasured. Next controls should propagate predicted RQ1 structures directly through matched retrievers into generation, evaluate cross-stage error propagation causally, and enforce matched token/latency budgets across rerankers and page-image models.
<!-- EVIDENCE:limitations:END -->

[arXiv:2612.38955v1](https://arxiv.org/html/2612.38955v1) · [Zenodo v1.0.0 Dataset](https://doi.org/10.5281/zenodo.25562830)
