# Case Study 03: Design a Scalable RAG Platform

> AI System Design Interview Prep — Part 3

## Problem statement

Design a multi-tenant retrieval-augmented generation (RAG) platform that ingests permissioned enterprise content, keeps indexes fresh, and serves low-latency, citation-backed retrieval to many applications. It must respect source permissions and deletions, isolate tenants, and let teams evaluate retrieval quality.

The hard parts are not the first demo. They are permission correctness, deletion propagation, index freshness, embedding upgrades, and cost at scale.

## Scope

In scope:
- Connectors and incremental sync from common enterprise sources.
- Parsing, OCR, chunking, embedding, and indexing.
- Hybrid retrieval, reranking, and context assembly with citations.
- Permission-aware filtering, deletion propagation, and index versioning.
- Evaluation, observability, and cost controls.

Out of scope:
- Training or fine-tuning foundation models.
- Building or owning the source systems.
- General document management or editing.
- A single answer-generation policy for every downstream application. The platform returns evidence; applications decide how to generate.

## 1. Requirements

### Functional
- Register tenants, sources, connectors, and retention policies.
- Run an initial backfill and incremental synchronization.
- Parse text, tables, and images while preserving structure.
- Chunk, embed, and index documents with stable identifiers.
- Store metadata and permissions for filtering.
- Serve hybrid search with reranking and citations.
- Propagate updates, permission changes, and deletions within a freshness objective.
- Version embedding models and indexes; support rollback.
- Provide evaluation datasets and per-tenant quality metrics.

### Non-functional
- Meet a retrieval latency target for top-k plus reranking.
- Remain available and degrade gracefully when optional components fail.
- Isolate tenants and prevent cross-tenant leakage.
- Meet freshness objectives for updates and deletions.
- Scale horizontally with corpus size, tenants, and query volume.
- Expose cost per tenant, source, and query.
- Make index builds reproducible.

Illustrative targets, to validate with stakeholders:
- p95 retrieval latency below 300 ms; p99 below 600 ms.
- 99.9% availability for the retrieval API.
- Updates visible within 5 minutes; deletions within 15 minutes.
- Zero cross-tenant results in authorization tests.

Targets are assumptions, not benchmarks.

## 2. Workload assumptions and capacity

For practice, assume:
- 20 million documents, about 50 KB of text each.
- 40 chunks per document on average.
- Embedding dimension: 768, float32.
- 200,000 document updates/day.
- 10 million queries/day.
- Average query: 30 tokens for embedding, top-50 candidates retrieved, 8 chunks returned.
- Peak-to-average factor: 5×.
- Raw text retention: source-defined; index retention follows source permissions.

Corpus size:

`20,000,000 × 50 KB ≈ 1 TB of text`

Chunk count:

`20,000,000 × 40 = 800 million chunks`

Raw vector storage:

`800,000,000 × 768 × 4 bytes ≈ 2.46 TB`

With graph/index and metadata overhead of about 1.5×, a replica needs roughly 3.7 TB. Two replicas need roughly 7.4 TB before backups.

Query throughput:

`10,000,000 / 86,400 ≈ 116 queries/second`

Illustrative peak:

`116 × 5 ≈ 580 queries/second`

Ingestion throughput:

`200,000 / 86,400 ≈ 2.3 documents/second`; at peak `≈ 11.6 documents/second`.

Chunk and embedding rate at peak:

`11.6 × 40 ≈ 464 chunks/second`

Daily embedding tokens:
- Updates: `8 million chunks × 500 tokens ≈ 4 billion tokens/day`
- Queries: `10 million × 30 ≈ 300 million tokens/day`

These are planning assumptions. Chunk size, token counts, overhead, and query distribution must be measured on real content.

## 3. Architecture

Source: [`architecture.mmd`](architecture.mmd).

```mermaid
flowchart TD
    SRC[Enterprise Sources] --> CONN[Connectors and Sync]
    CONN --> Q[(Ingestion Queue)]
    Q --> PARSE[Parse / OCR / Normalize]
    PARSE --> CHUNK[Structure-Aware Chunking]
    CHUNK --> EMB[Embedding Workers]
    EMB --> WRITE[Index Writers]
    WRITE --> VEC[(Vector Index)]
    WRITE --> KW[(Keyword Index)]
    WRITE --> META[(Metadata and ACL Store)]

    APP[Applications] --> API[Retrieval API]
    API --> AUTH[Auth and Tenant / ACL Filter]
    AUTH --> PLAN[Query Planner]
    PLAN --> VEC
    PLAN --> KW
    PLAN --> META
    VEC --> FUSE[Fusion and Rerank]
    KW --> FUSE
    FUSE --> CTX[Context Builder with Citations]
    CTX -->|results and citations| API

    CTRL[Index Control Plane] --> WRITE
    CTRL --> VEC
    CTRL --> META

    CONN -. sync status .-> OBS[Traces / Metrics / Evals]
    WRITE -. indexing metrics .-> OBS
    API -. query traces .-> OBS
```

Core components:
1. Connector and sync service: OAuth, cursors, change detection, source rate limits, and reconciliation.
2. Ingestion queue: durable work items, per-tenant quotas, retries, and dead-letter handling.
3. Parser and normalizer: PDFs, HTML, Office files, OCR, tables, and structure extraction.
4. Chunker: structure-aware splitting with stable chunk IDs and source anchors.
5. Embedding service: batched calls, versioned models, retries, and token accounting.
6. Index writers: vector index, keyword index, and metadata/ACL store with atomic version cutover.
7. Retrieval API: authentication, permission filters, hybrid search, fusion, reranking, and citations.
8. Index control plane: backfills, re-embedding, index versions, evaluation, and rollback.
9. Observability and evaluation: ingestion lag, query latency, quality metrics, and cost.

## 4. Example query and ingest flows

### Query flow

1. An application calls the retrieval API with tenant, user token, query, and optional filters.
2. The API authenticates the caller and resolves the effective tenant and permissions.
3. The query planner runs keyword and dense retrieval in parallel using pre-filters.
4. Results are fused, deduplicated, and reranked.
5. Permissions are re-checked on the final candidates as defense in depth.
6. The context builder returns chunks with source URL, page/section, timestamp, and score.
7. The response includes a trace ID; logs record metrics without document content.

### Ingest flow

1. A connector detects a new or changed document and enqueues a versioned work item.
2. The parser extracts text and structure; the chunker creates stable chunk IDs.
3. Embedding workers batch requests and write vectors for the new index version.
4. Index writers commit atomically; the previous version remains readable until cutover.
5. Permission changes update metadata and invalidate affected cached results.
6. Deletions create tombstones and remove content from all derived stores.

## 5. Component choices and alternatives

| Concern | Options | Trade-off |
|---|---|---|
| Vector store | Managed service vs self-hosted (pgvector, OpenSearch, Milvus, Qdrant, Weaviate) | Managed reduces operations; self-hosted can improve control and cost at scale |
| Keyword search | Dedicated BM25 engine vs sparse vectors in the vector store | Dedicated engines are strong for exact terms; one system is simpler to operate |
| Embeddings | Provider API vs self-hosted model | APIs are simple and strong; self-hosting can reduce marginal cost and improve control |
| Reranking | Cross-encoder API or self-hosted vs no reranking | Reranking improves precision but adds latency and cost |
| Chunking | Fixed-size vs structure-aware or semantic | Structure-aware improves citations and coherence; more complex to build |
| Sync | Polling vs webhooks or change data capture | Webhooks reduce lag; polling is simpler and easier to reconcile |
| Index updates | In-place vs blue-green index versions | Blue-green enables safe model and analyzer changes at higher storage cost |
| Permissions | Pre-filter vs post-filter | Pre-filter prevents leakage and wasted work; post-filter is unsafe as the only control |
| Multi-tenancy | Shared index with filters vs silo per tenant | Shared is efficient; silos provide stronger isolation for premium or regulated tenants |
| Serving | CPU vs GPU for embeddings and reranking | GPUs improve throughput; CPUs are simpler for low or bursty load |

Start with a managed vector store, hybrid retrieval, and pre-filtering. Add custom sharding or self-hosted inference only when measurements justify the operational cost.

## 6. Deep dives

### Permission-aware retrieval

- Synchronize source ACLs and store effective principals or group mappings.
- Apply tenant and permission filters inside the index query, not after top-k.
- Use filter-aware approximate nearest neighbor search; verify recall under selective filters.
- Fail closed when permission state is stale, missing, or inconsistent.
- Re-check final candidates before returning them.
- Never rely on the model or prompt to enforce access.
- Test cross-tenant access, revoked access, and group-membership changes.

### Freshness and deletion propagation

- Track source version, updated time, permission version, and deletion tombstones.
- Define freshness objectives per source; measure source-change-to-query-visibility lag.
- Remove deleted content from vector, keyword, cache, and derived summaries.
- Do not mass-delete on a transient connector authentication failure.
- Preserve tombstones across backfills and re-embeds.
- Run periodic reconciliation between source inventory and indexed inventory.

### Chunking and citations

- Prefer structure-aware chunks with heading, page, and section anchors.
- Use modest overlap, for example 10–20%, for continuity across boundaries.
- Derive stable chunk IDs from document ID, version, and position.
- Keep source URL, page, section, and timestamp for citations.
- Handle tables, code, and OCR text explicitly; record OCR confidence.
- Avoid chunks that mix unrelated sections or bury the answer in boilerplate.

### Embedding model versioning

- Store model ID, version, dimension, and normalization with every vector.
- Never mix incompatible embedding spaces in one index.
- Re-embedding requires a new index or a dual-write period.
- Shadow-evaluate the new index before cutover; keep the old index for rollback.
- Budget for the full re-embedding cost and temporary duplicate storage.

### Hybrid retrieval and reranking

- Use keyword search for identifiers, names, and exact phrases; use dense retrieval for paraphrase.
- Fuse results with reciprocal rank fusion or tuned weights.
- Deduplicate by document and section before reranking.
- Rerank a bounded candidate set, such as 30–50 chunks, with a strict timeout.
- Fall back to fusion order when the reranker is unavailable.
- Diversify results so one long document does not dominate the context.
- Cache query embeddings and hot results with tenant- and permission-aware keys.

### Scaling the index

- Shard by tenant or collection; replicate for query throughput and availability.
- Use quantization and tuned HNSW parameters to trade recall for memory and latency.
- Watch high-cardinality filters, which can defeat index pruning.
- Enforce per-tenant quotas and isolate noisy neighbors.
- Reserve capacity for rebuilds, re-embeds, and failover.
- Measure recall after any index or quantization change.

### Evaluation

- Maintain versioned datasets per tenant or domain.
- Measure recall@k, nDCG, mean reciprocal rank, and citation correctness.
- Test freshness, deletion, and permission behavior, not only relevance.
- Track empty-result rate, user feedback, escalation rate, and latency online.
- Shadow new embeddings or rerankers before rollout.
- Keep a regression suite for parser and chunker changes.

## 7. Failure scenarios

| Scenario | Detection | Safe response | Recovery / prevention |
|---|---|---|---|
| Connector authentication revoked | Sync errors, auth alerts | Pause the connector; do not delete indexed content | Token rotation, connector health checks, reconciliation |
| Poison document crashes parser | Repeated failures, dead-letter queue | Quarantine the document and continue the batch | Parser sandbox, size limits, poison-message handling |
| Embedding provider outage | Error rate, queue depth | Apply backpressure; pause ingestion; serve existing index | Batching, retries, alternate provider or model |
| Index corruption | Query errors, recall drop, checksum mismatch | Fail over to a healthy replica or prior version | Replication, blue-green indexes, restore drills |
| Stale permissions | Permission tests, audit anomaly | Fail closed and deny access | ACL sync, permission versioning, reconciliation |
| Deletion lag | Tombstone age, freshness metrics | Suppress deleted content at query time if possible | Deletion queue, tombstones, deletion SLO |
| Stale index after update | Freshness lag | Serve with timestamp or fall back to source | Incremental indexing, queue monitoring |
| Reranker timeout | Rerank latency and timeout rate | Return fusion-ranked results | Timeout, circuit breaker, bounded candidate set |
| Query spike | QPS, latency, queue depth | Admission control and caching | Autoscaling, quotas, load shedding |
| Hot shard or noisy tenant | Shard latency skew | Rate-limit the tenant and route around the shard | Per-tenant quotas, sharding, isolation |
| Bad embedding model release | Shadow eval drop | Block cutover and keep the current index | Versioned models, shadow evaluation, rollback |
| Cross-tenant leak | Authorization tests, audit anomaly | Deny, contain, and notify | Pre-filtering, tenant isolation tests, least privilege |

## 8. Security and observability

### Security

- Isolate tenants at ingestion, index, cache, and query layers.
- Apply permissions before retrieval and verify again before returning results.
- Encrypt data in transit and at rest; use per-tenant keys where required.
- Keep connector tokens in a secret manager; scope and rotate them.
- Redact sensitive fields and enforce retention and deletion policies.
- Treat documents as untrusted content; prompt-injection defenses also belong downstream.
- Audit administrative actions and access to sensitive collections.
- Pin parser and model versions; scan images and sign build artifacts.

### Observability

Track:
- Documents ingested, failed, retried, and dead-lettered.
- Ingestion lag, chunk throughput, embedding throughput, and queue depth.
- Index size, shard balance, rebuild status, and recall proxies.
- Query QPS, p95/p99 latency, empty-result rate, filter selectivity, and cache hit rate.
- Rerank timeout rate and fallback rate.
- Freshness and deletion lag; permission-sync lag.
- Evaluation scores, citation correctness, and user feedback.
- Cost per 1,000 queries and per million chunks.

A successful query does not prove the retrieved content was relevant, current, or permitted. Measure all three.

## 9. Cost considerations

Cost drivers:
- Raw text, vector, replica, and backup storage.
- Initial embedding backfill.
- Ongoing embedding for updates and queries.
- Reranking per query and candidate.
- Parser, embedding worker, and vector-node compute.
- Network egress and provider API calls.

Illustrative calculations, to replace with current prices:
- Initial embedding: `800M chunks × 500 tokens = 400B tokens`; at $0.02 per million tokens, about $8,000 one-time.
- Daily update embeddings: `4B tokens`; at $0.02 per million, about $80/day.
- Daily query embeddings: `300M tokens`; at $0.02 per million, about $6/day.
- Reranking: `10M queries × 50 candidates = 500M candidate pairs/day`; cost depends on the reranker’s pricing unit.
- Storage: roughly 7.4 TB with replicas and overhead; at an illustrative $0.10 per GB-month, about $740/month.

Ways to reduce cost:
- Quantize vectors and tune index parameters.
- Avoid re-embedding unchanged chunks.
- Cache query embeddings and hot, permission-safe results.
- Rerank fewer candidates for low-risk queries.
- Tier storage and retention by tenant and content class.
- Use cheaper models for bulk embeddings when quality permits.

## 10. Trade-offs

- Recall versus latency and cost: larger top-k and deeper reranking improve quality but add work.
- Freshness versus ingestion cost: near-real-time sync is more expensive and complex than batch sync.
- Shared index versus tenant silo: sharing is efficient; silos offer stronger isolation.
- Managed versus self-hosted vector search: operations versus control and marginal cost.
- Dense versus hybrid retrieval: dense handles paraphrase; hybrid handles exact terms and identifiers.
- Larger chunks versus precision: larger chunks preserve context but dilute relevance and citations.
- Frequent re-embedding versus cost: model upgrades improve quality but require full rebuilds.
- Pre-filtering versus post-filtering: pre-filtering is required for security and efficiency.

Choose based on measured quality, latency, isolation requirements, and total cost.

## 11. Interview questions

1. How do you enforce document permissions at query time?
2. How do you propagate deletions to vector and keyword indexes?
3. How would you re-embed 800 million chunks without downtime?
4. Why use hybrid retrieval instead of vector-only search?
5. How do you evaluate retrieval quality independently of generation?
6. What happens when the reranker times out or is unavailable?
7. How do you isolate a noisy tenant or a hot shard?
8. How do you size the vector index and its replicas?
9. What is your freshness objective, and how do you measure it?
10. How do you prevent prompt injection from retrieved documents?
11. How do you handle permission changes for a large group?
12. When would you give a tenant a dedicated index?

## 12. Follow-up exercises and rubric

- Draw the design without looking at the reference.
- Add a connector for a new source with rate limits and reconciliation.
- Design a blue-green re-embedding rollout for a new model.
- Add a deletion SLO and test it with a failing connector.
- Threat-model a cross-tenant retrieval bug.
- Build a small evaluation set and measure recall@k before and after reranking.
- Score your answer with the [mock interview scorecard](../../templates/mock-interview-scorecard.md).

## References

- Retrieval-Augmented Generation for Knowledge-Intensive NLP Tasks — https://arxiv.org/abs/2005.11401
- Efficient and Robust Approximate Nearest Neighbor Search Using HNSW — https://arxiv.org/abs/1603.09320
- OpenSearch documentation — https://opensearch.org/docs/latest/
- pgvector documentation — https://github.com/pgvector/pgvector
- OWASP Top 10 for LLM Applications — https://genai.owasp.org/llm-top-10/
- NIST AI Risk Management Framework — https://www.nist.gov/itl/ai-risk-management-framework
- Mermaid documentation — https://mermaid.js.org/

## Interview takeaway

**Retrieval quality is necessary but not sufficient. The platform must prove that the right content was found, was current, and was allowed to be seen.**
