# Failure Scenarios — Production-Grade AI Agent

| Scenario | Detection | Safe response | Recovery / prevention |
|---|---|---|---|
| Model provider timeout | Timeout rate, latency, deadline events | Stop at deadline; fall back only to a compatible model | Bounded retries, circuit breaker, provider health checks |
| Model returns an invalid tool call | Schema validation errors | Reject the call and ask the model to revise within budget | Strict tool schemas, constrained decoding, regression tests |
| Worker crash mid-step | Missing heartbeat, workflow timeout | Resume from the last committed checkpoint | Durable workflows, idempotent activities, replay tests |
| Duplicate write action | Duplicate idempotency key, audit anomaly | Reject duplicate and query current action status | Idempotency keys, adapter-level dedupe, reconciliation |
| Write timeout with unknown outcome | Timeout and missing result | Query the target system before retrying | Two-phase actions, status API, reconciliation job |
| Approval service unavailable | Health checks, approval queue errors | Fail closed for writes; continue read-only work or pause | Redundant approval service, signed break-glass process |
| Policy service unavailable | Policy evaluation errors | Fail closed for writes; never use a blanket cached allow | Redundant policy service, explicit safe defaults |
| Approval replay or misuse | Approval ID reuse, action hash mismatch | Deny action and alert | Single-use, expiring approvals bound to action hash |
| Runaway loop | Repeated actions, no new evidence | Stop, summarize, and escalate | Step/cost caps, loop detector, required plan revision |
| Prompt injection in tool output | Adversarial tests, anomalous proposals | Treat content as data; ignore claimed authority | Content isolation, allowlists, red-team tests |
| Provider rate limit | 429 responses, queue depth | Back off, queue, and admit only within capacity | Quotas, concurrency caps, reserved capacity |
| State store unavailable | Write failures, replication lag | Halt state-changing work and buffer audit events | Replication, backups, restore drills |
| Bad prompt or model release | Quality drop, unsafe-action attempts | Roll back to the prior version | Canary, evaluation gates, versioned prompts and models |
| Wrong environment targeted | Target validation mismatch | Deny and alert | Environment-scoped credentials, explicit target checks |
| Compromised tool credential | Anomalous tool calls, secret scanning | Revoke credentials, contain, and audit affected actions | Short-lived credentials, least privilege, rotation |
| Sensitive data in traces | DLP scans, audit review | Restrict access and follow incident procedure | Redaction, data minimization, retention controls |
