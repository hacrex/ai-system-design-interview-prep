# Failure Scenarios — Scalable RAG Platform

| Scenario | Detection | Safe response | Recovery / prevention |
|---|---|---|---|
| Connector authentication revoked | Sync errors, auth alerts | Pause the connector; do not delete indexed content | Token rotation, health checks, reconciliation |
| Connector rate limit | 429 responses, sync lag | Back off and prioritize incremental changes | Quotas, cursors, jittered retries |
| Poison document crashes parser | Repeated failures, dead-letter queue | Quarantine the document and continue the batch | Parser sandbox, size limits, poison-message handling |
| Parser extracts empty or garbled text | Empty-text rate, OCR confidence | Flag the document and exclude low-confidence content from answers | OCR fallback, parser quality tests, human review |
| Embedding provider outage | Error rate, queue depth | Apply backpressure, pause ingestion, serve the existing index | Batching, retries, alternate provider or model |
| Embedding model changed silently | Version mismatch, quality drift | Reject vectors with unexpected model metadata | Pin model versions, record model ID per vector |
| Index corruption | Query errors, recall drop, checksum mismatch | Fail over to a healthy replica or prior version | Replication, blue-green indexes, restore drills |
| Partial index write | Version mismatch, missing chunks | Do not publish the incomplete version | Atomic cutover, write-ahead validation |
| Stale permissions | Permission tests, audit anomaly | Fail closed and deny access | ACL sync, permission versioning, reconciliation |
| Deletion lag | Tombstone age, freshness metrics | Suppress deleted content at query time where possible | Deletion queue, tombstones, deletion SLO |
| Stale index after update | Freshness lag | Serve with timestamp or fall back to source | Incremental indexing, queue monitoring |
| Reranker timeout | Rerank latency, timeout rate | Return fusion-ranked results | Timeout, circuit breaker, bounded candidates |
| Query spike | QPS, latency, queue depth | Admission control and caching | Autoscaling, quotas, load shedding |
| Hot shard or noisy tenant | Shard latency skew | Rate-limit the tenant and route around the shard | Per-tenant quotas, sharding, isolation |
| Cache leaks stale or unauthorized results | Permission tests, cache-key audit | Invalidate cache and fail closed | Permission-aware cache keys, short TTL |
| Bad embedding or chunker release | Shadow evaluation drop | Block cutover and keep the current index | Versioned pipelines, shadow evaluation, rollback |
| Cross-tenant leak | Authorization tests, audit anomaly | Deny, contain, and notify | Pre-filtering, isolation tests, least privilege |
| Sensitive content in logs | DLP scans, audit review | Restrict access and follow incident procedure | Redaction, data minimization, retention controls |
