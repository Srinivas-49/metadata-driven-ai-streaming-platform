# Metadata-Driven Retrieval Platform: System Design

> **Status:** working proof of concept with 31 automated tests and offline evaluation in CI · **Owner:** Srinivasa Reddy Medagam
> **Reading guide:** **Measured** values come from this repository's fixtures and CI. **Design target** values describe the production shape this design is built to grow into.

<p align="center"><img src="images/system_design.svg" alt="Retrieval platform system design" width="100%"/></p>

## TL;DR

| | |
|---|---|
| **What** | A governed retrieval-augmented generation (RAG) platform. Scholarly metadata (Crossref, Europe PMC, OpenAlex) lands in a Delta lakehouse with provenance; a retrieval service answers questions with citations |
| **Hardest problem** | Trust: every answer must be traceable to a source, must respect who may see what, and must say "no answer" rather than guess |
| **Core idea** | Treat retrieval as a **data product**. Provenance-tracked ingestion → **permission pre-filter** → hybrid lexical + vector retrieval → **RRF fusion** → **extractive, cited answer or abstention** |
| **Safety net** | Allowlist resolved by a trusted service (never the caller), leakage tests, negative queries, release gate in CI |
| **Proof** | **Measured (fixture set):** recall@k 1.0, MRR 1.0, 0 false positives on negative queries, 0 unauthorised passages; 31 tests green |
| **Portability** | Embeddings and the vector store are behind interfaces: offline hash vectors by default, Azure OpenAI / Azure AI Search as adapters |

---

## 1. Context and goals

Teams want to ask natural-language questions over a governed corpus. The failure modes that matter in production are not "the model is a bit wrong". They are:

1. an answer with **no traceable source**;
2. an answer built from a document the user **was not allowed to see**;
3. a confident answer when the **evidence is absent**.

| Goals | Non-goals |
|---|---|
| Every answer cites its sources, and every source traces to a hashed input page | Generative paraphrase (answers are extractive by design) |
| Access control enforced **before** ranking | Storing licensed full text or PDFs (metadata + open-access only) |
| Abstain when evidence is insufficient | Fine-tuning models |
| Retrieval quality measured and gated in CI | Real-time ingestion (daily batch is sufficient for scholarly metadata) |

## 2. Requirements

### Functional
- Metadata-configured sources with bounded paging, cursor bookmarks (resumable) and rate-limit backoff.
- Bronze → Silver → Gold in Delta:
  - Bronze keeps raw pages.
  - Silver applies quality checks and **DOI deduplication across sources**.
  - Gold holds chunks, the term index and publication/term metrics.
- Hybrid retrieval: lexical (BM25-style) and vector (cosine, minimum score 0.2), fused with reciprocal rank fusion (k = 60).
- Extractive answer with citations, or abstention.

### Non-functional: service levels

| SLI | SLO (design target) |
|---|---|
| Retrieval latency (p95, 1M chunks, managed index) | < 300 ms |
| recall@5 on the curated eval set | ≥ 0.90 (release blocked below) |
| Unauthorised passages returned | **0**, a hard gate |
| Negative-query false-positive rate | ≤ 5% |
| Ingestion freshness | daily, ≤ 26 h |
| Provenance coverage | 100% of answers trace to (source, page, SHA-256) |

## 3. Capacity and sizing (design estimate)

| Dimension | Estimate |
|---|---|
| Corpus | 2M works (filtered subset of 300M+ OpenAlex works) |
| Chunks | ~2 chunks/work (title + abstract metadata, 50 words, 10 overlap) → ~4M chunks |
| Vector storage | 4M × 1,536 dims × 4 B ≈ **24.6 GB** raw float32 (≈ 6 GB with int8 quantisation) |
| Daily delta | ~20K new/updated works → ~40K chunks re-embedded incrementally |
| Embedding cost driver | ~40K chunks/day × ~120 tokens ≈ 5M tokens/day |

These numbers are why the design moves from local normalized vectors (fine for tests) to a **managed vector index** at scale (§9).

## 4. Architecture

Two independent paths share one governed store.

- **Ingest path (batch):** manifest → bounded fetcher → UC Volume (raw page + SHA-256) → Bronze → Silver (dedupe) → Gold (chunks, term index) → embedding job → vector index.
- **Query path (online):** caller → trusted scope service → **pre-filtered corpus** → lexical ∥ vector → RRF → cited answer | abstain.

```mermaid
sequenceDiagram
  autonumber
  participant C as Caller
  participant A as Trusted scope service
  participant R as Retrieval service
  participant L as Lexical index
  participant V as Vector index
  C->>R: question + identity
  R->>A: resolve allowed_sources(identity)
  A-->>R: {sources the caller may read}
  R->>R: filter corpus to allowed sources (before any ranking)
  par hybrid retrieval
    R->>L: BM25-style top-k
    R->>V: cosine top-k (score ≥ 0.2)
  end
  R->>R: reciprocal rank fusion (k = 60)
  alt supporting passages found
    R-->>C: extractive answer + citations (source, page hash)
  else no evidence
    R-->>C: abstain ("not enough evidence")
  end
```

## 5. Why these retrieval choices

| Decision | Alternative | Reasoning |
|---|---|---|
| **Pre-filter** by allowlist | post-filter results | post-filtering can leak through scores, snippets or "k minus filtered" gaps; pre-filtering makes leakage structurally impossible |
| **Hybrid** lexical + vector | vector only | exact identifiers, acronyms and DOIs fail in pure embedding search; paraphrases fail in pure lexical |
| **RRF** fusion | weighted score sum | lexical and cosine scores live on different scales; rank fusion needs no calibration |
| **Extractive** answers | generative synthesis | every sentence is checkable against its source; no hallucinated claims |
| **Abstain** | always answer | in regulated or research settings a wrong confident answer costs more than no answer |
| Provider-independent core | build on one vendor SDK | evaluation runs offline and free in CI; providers are swappable adapters |

## 6. Data governance and provenance

- Every fetched page is stored immutably with its **SHA-256 hash and byte count**. Every chunk keeps (source, record id, page hash), so an answer can be traced to the exact bytes it came from.
- Only metadata and open-access-filtered records are stored. Publisher abstracts and PDFs are excluded, which keeps licensing clean.
- Unity Catalog tags are applied after each run (`governance/POST_RUN_TAGS.sql`): source, licence and owner.

## 7. Evaluation as a release gate

| Metric | Meaning | Gate |
|---|---|---|
| recall@k | correct passage in the top k | block release if it drops below target |
| MRR | how high the correct passage ranks | tracked trend |
| negative false-positive rate | answers given when it should abstain | block on regression |
| unauthorised evidence count | passages outside the caller's scope | **block on any non-zero value** |

CI runs the offline evaluation on every PR and publishes the JSON report as a build artifact.

## 8. Failure-mode analysis

| # | Failure | Impact | Mitigation |
|---|---|---|---|
| F1 | Source API rate-limits or pages out | partial ingest | bounded paging, backoff, resumable cursor bookmarks; next run continues |
| F2 | Same work from 3 sources | duplicate chunks bias ranking | DOI dedupe in Silver |
| F3 | Caller forges scope | data leak | scope resolved by trusted service from identity, never accepted from request |
| F4 | Embedding provider outage | vector leg unavailable | lexical leg still answers; RRF degrades gracefully |
| F5 | Index drift after re-embedding | silent quality drop | eval gate on recall/MRR before promoting a new index |
| F6 | Question outside the corpus | hallucination risk | abstention; measured by negative queries |
| F7 | Corrupted / partial page | bad records | SHA-256 manifest; rejected records with page hash |

## 9. Scaling roadmap (10×–100×)

1. **Managed vector index** (Databricks Vector Search or Azure AI Search) with **Unity Catalog permissions enforced at query time**.
2. **Incremental re-embedding** from the Delta change data feed instead of full rebuilds.
3. **Online evaluation:** sampled answers scored by an LLM judge and checked against human-labelled sets.
4. **Per-tenant allowlists** issued by the identity provider.
5. Optional **re-ranker** (cross-encoder) on the fused top-k when latency budget allows.

## 10. Security

| Threat | Control |
|---|---|
| Scope escalation via request parameters | allowlist only from trusted service; leakage tests in CI |
| Prompt injection through documents | extractive answers. No document text is executed or used as instructions |
| Secrets for optional Azure services | Key Vault / environment, never in code; Bicep deploys the free-tier search resource |
| Licensing / PII | metadata-only ingestion; no personal data fields stored |

## 11. Risks and honest limits

- The demo uses local hash-based vectors, not pretrained embeddings. Quality numbers come from a small fixture set that proves the **harness**. They do not represent production LLM quality.
- The Azure adapters are examples, not a live deployment.
- Latency SLOs are design targets and need a load test against a managed index.
