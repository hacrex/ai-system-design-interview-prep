# Failure Scenarios — Enterprise AI Customer Support Assistant

| Scenario | Detection | Safe response | Recovery / prevention |
|---|---|---|---|
| Model provider timeout | Timeout rate and latency | Stop at deadline; fallback only if compatible | Circuit breaker, provider health checks, load tests |
| Provider quota exhausted | Rate-limit responses | Backoff or route within policy | Quotas, concurrency caps, capacity reservations |
| Retrieval index unavailable | Dependency health and query errors | Do not invent policy facts; explain limitation or escalate | Redundancy, versioned indexes, recovery runbook |
| Stale knowledge | Freshness checks and user feedback | Cite known source/update time where appropriate | Incremental indexing, deletion propagation, index validation |
| Cross-tenant retrieval bug | Authorization tests and audit anomalies | Deny access; contain incident | Server-side filters, isolation tests, least privilege |
| Prompt injection in document | Adversarial evaluation and alerts | Treat content as untrusted; block unsafe tool actions | Content handling, policy enforcement, red-team tests |
| Business API outage | Dependency errors | Do not fabricate live status | Deadlines, circuit breaker, human handoff |
| Duplicate refund/cancellation | Idempotency/audit events | Reject duplicate execution | Idempotency keys and transactional business safeguards |
| Traffic spike | Queue depth, RPS, latency | Admission control and bounded queue | Load testing, autoscaling, capacity planning |
| Quality regression | Evaluation scores and feedback | Roll back or disable affected route | Versioned prompts/models and release gates |
| Sensitive data in telemetry | DLP scans and audit | Restrict access and follow incident procedure | Redaction, data minimization, retention controls |
