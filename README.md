<div align="center">

# Metadata-Driven Retrieval Platform

**A Databricks Delta lakehouse that ingests real scholarly metadata (Crossref, Europe PMC, OpenAlex) with provenance, then serves permission-scoped hybrid search with source-cited answers, and refuses to answer when the evidence isn't there.**

[![CI](https://github.com/Srinivas-49/metadata-driven-ai-streaming-platform/actions/workflows/ci.yml/badge.svg)](https://github.com/Srinivas-49/metadata-driven-ai-streaming-platform/actions/workflows/ci.yml)
![Azure Databricks](https://img.shields.io/badge/Azure%20Databricks-FF3621?logo=databricks&logoColor=white)
![Delta Lake](https://img.shields.io/badge/Delta%20Lake-00ADD4?logo=delta&logoColor=white)
![PySpark](https://img.shields.io/badge/PySpark-E25A1C?logo=apachespark&logoColor=white)
![RAG](https://img.shields.io/badge/RAG-hybrid%20retrieval-DB2777)
![Azure AI Search](https://img.shields.io/badge/Azure%20AI%20Search-optional-0078D4?logo=microsoftazure&logoColor=white)
![Python](https://img.shields.io/badge/Python-3.11-3776AB?logo=python&logoColor=white)
![Tests](https://img.shields.io/badge/tests-31%20passing-brightgreen)
[![License: MIT](https://img.shields.io/badge/License-MIT-green.svg)](LICENSE)

[System design](docs/SYSTEM_DESIGN.md) · [Architecture](#architecture) · [Results](#evaluation-results) · [Quick start](#quick-start) · [Real-data track](#real-data-track-scholarly-metadata) · [Design decisions](#design-decisions)

</div>

<p align="center">
  <img src="docs/images/system_design.svg" alt="System design" width="100%"/>
</p>

> 📐 **[Read the full system design →](docs/SYSTEM_DESIGN.md)**: TL;DR, requirements and SLOs, capacity planning, consistency model, failure-mode analysis, threat model, scaling roadmap and design trade-offs.

## At a glance

| | |
|---|---|
| **Problem** | GenAI answers are only as trustworthy as the data behind them. Teams need retrieval that is traceable to its source, respects who is allowed to see what, and says "I don't know" instead of guessing. |
| **Solution** | A metadata-configured ingestion layer (bounded API paging, cursor bookmarks, SHA-256 page manifests) lands records in a **Bronze → Silver → Gold Delta lakehouse**. Retrieval combines **lexical and vector search with reciprocal rank fusion**, filters by a **trusted source allowlist**, and returns an **extractive, cited answer or abstains**. |
| **Evidence** | **31 automated tests** run in GitHub Actions. The offline evaluation reports **recall@k 1.0, MRR 1.0, 0 false positives on negative queries and 0 unauthorised evidence returned**, and CI publishes the evaluation JSON as a build artifact. These are small fixture measurements that prove the evaluation harness works; they are not a claim about production LLM quality. |

## Architecture

<p align="center"><img src="docs/images/architecture.svg" alt="Pipeline view" width="100%"/></p>

| Stage | What happens | Code |
|---|---|---|
| **Ingest** | Metadata-configured sources, bounded paging, cursor bookmarks, SHA-256 manifests for every page | `src/secure_ingestion.py`, `real_data/scholarly_sources.py`, `scripts/fetch_research_catalogues.py` |
| **Lakehouse** | Bronze raw pages → Silver record quality + DOI deduplication across sources → Gold chunks, term index and metrics | `notebooks/01–03_*.py` |
| **Retrieve** | BM25-style lexical ranking + embedding cosine similarity, fused with RRF (k = 60) | `src/metadata_rag.py`, `src/vector_retrieval.py` |
| **Authorise** | Results filtered by `allowed_sources`, supplied by a trusted service (never by the caller) | `src/retrieval_service.py` |
| **Answer** | Extractive answer with citations, or abstention when no passage supports the question | `src/retrieval_service.py` |
| **Evaluate** | Recall, reciprocal rank, negative queries and access-scope leakage checks | `src/retrieval_evaluation.py` |

## Evaluation results

```json
{
  "queries": 4, "positive_cases": 3, "negative_cases": 1,
  "recall_at_k": 1.0, "mrr_at_k": 1.0,
  "negative_false_positive_rate": 0.0,
  "unauthorized_evidence_count": 0
}
```

Every source file is recorded with its SHA-256 hash and byte count, so any answer can be traced back to the exact input it came from.

## Quick start

```bash
python -m pip install pytest
python -m pytest -q                    # 31 tests
python -m scripts.run_demo             # cited answer for a sample question
python -m scripts.run_secure_demo      # provenance + evaluation report (JSON)
```

No cloud credentials or paid services are needed: the core runs fully offline.

## Real-data track: scholarly metadata

```bash
export CROSSREF_CONTACT_EMAIL=you@example.com
python -m scripts.fetch_research_catalogues --start 2025-01-01 --end 2025-01-31 --max-pages 1 --out raw-research
```

Upload the output to a Unity Catalog Volume and run `notebooks/03_real_scholarly_metadata_lakehouse.py` for Bronze ingestion, Silver quality checks, DOI deduplication, lexical term indexing and Gold publication/term metrics.

- Only metadata and open-access-filtered records are ingested. Publisher abstracts and PDFs are excluded, which keeps licensing and provenance clean.
- OpenAlex holds 300M+ works upstream; how many are indexed here depends on the pages you fetch.
- Runbook: [docs/REAL_SCHOLARLY_KNOWLEDGE_PLATFORM.md](docs/REAL_SCHOLARLY_KNOWLEDGE_PLATFORM.md)

## Design decisions

| Decision | Why |
|---|---|
| **Abstain rather than guess** | Extractive, source-cited answers make every claim checkable. No supporting passage means no answer. |
| **Hybrid retrieval + RRF** | Lexical catches exact terms (IDs, acronyms); vectors catch paraphrases. RRF combines them without tuning score scales. |
| **Trusted allowlist** | Access scope comes from a trusted service, so a caller can't widen what they can read. Leakage is tested. |
| **Provider-independent core** | Azure OpenAI, Azure AI Search and LangChain sit behind optional adapters in `integrations/`, so evaluation runs offline and free. |
| **Metadata, not bulk full text** | Only open, attributable records are stored. |

ADR: [docs/ADR-001-RETRIEVAL-ARCHITECTURE.md](docs/ADR-001-RETRIEVAL-ARCHITECTURE.md) · Security: [docs/SECURITY_AND_EVALUATION.md](docs/SECURITY_AND_EVALUATION.md)

## Repository structure

```text
├── src/                 # ingestion, lexical + vector retrieval, service, evaluation
├── notebooks/           # Databricks: document ingestion, Spark evaluation, scholarly lakehouse
├── real_data/           # Crossref / Europe PMC / OpenAlex clients
├── integrations/        # optional Azure AI Search + Azure OpenAI/LangChain adapters
├── infra/azure/         # Bicep for an optional Azure AI Search (free tier) resource
├── deployment/          # workspace bootstrap + retrieval validation jobs
├── governance/          # Unity Catalog post-run tags
├── tests/               # 31 pytest tests
└── databricks.yml       # Databricks Asset Bundle
```

## Scope and next steps

This is a working, tested proof of concept. The demo uses local hash-based vectors rather than pretrained embeddings, and the Azure adapters are examples, not a live deployment. At 10× scale I would move to a managed vector index (Databricks Vector Search or Azure AI Search) with Unity Catalog permissions enforced at query time, re-embed incrementally from the Delta change data feed, and add online evaluation against human-labelled sets.

---

<div align="center">

**Srinivasa Reddy Medagam**, Azure Databricks Data Engineer · [Portfolio](https://srinivas-49.github.io) · [LinkedIn](https://www.linkedin.com/in/srinivasareddy-medagam/) · [GitHub](https://github.com/Srinivas-49)

</div>
