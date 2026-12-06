# Case Study 02: Design a Production-Grade AI Agent

> AI System Design Interview Prep — Part 2

## Problem statement

Design an agent that accepts a goal, plans multi-step work, calls tools, persists progress, recovers from failures, and requests human approval before consequential actions. Use an incident-response agent as the concrete scenario: it receives an alert, investigates telemetry, proposes remediation, and executes approved runbooks.

It must complete useful work unattended for low-risk steps, never exceed its authority, and remain debuggable when a run fails halfway through.

## Scope

In scope:
- Alert- and chat-triggered runs.
- Read-only investigation tools for logs, metrics, traces, deployment status, and tickets.
- Bounded write actions such as restart, scale, rollback, or silence-alert behind policy and approval.
- Durable run state, checkpoints, retries, and human handoff.
- Audit of every model decision, tool call, and approval.

Out of scope:
- Training or fine-tuning the underlying model.
- Fully autonomous production changes without approval.
- A general-purpose coding agent or arbitrary shell access.
- Replacing the incident commander or on-call process.

## 1. Requirements

### Functional
- Accept a goal or alert with structured context.
- Create a plan and revise it as evidence arrives.
- Call allowlisted tools with typed arguments.
- Persist state and checkpoints across steps and worker restarts.
- Request human approval for sensitive actions.
- Enforce step, time, token, and cost budgets.
- Resume, cancel, and compensate runs safely.
- Produce a summary, evidence trail, and audit record.

### Non-functional
- Define latency targets for the first useful update and the full run.
- Survive worker and dependency failures without duplicate side effects.
- Isolate tenants and environments (development, staging, production).
- Make every action attributable, authorized, and replayable.
- Bound blast radius and cost per run.
- Measure task success, intervention rate, and unsafe-action rate.

Illustrative targets, to validate with stakeholders:
- First status update within 10 seconds of a trigger.
- 95% of read-only investigations complete within 2 minutes.
- Zero unapproved write actions.
- p95 orchestration overhead below 100 ms per step, excluding tool and model time.

Targets are assumptions, not benchmarks.

## 2. Workload assumptions and capacity

For practice, assume:
- 10,000 runs/day
- 12 steps/run average, 40 max
- 120,000 tool calls/day
- 240,000 model calls/day for planning, tool selection, and synthesis
- Average run duration: 10 minutes
- Peak-to-average factor: 5×
- Step model call: 3,000 input / 400 output tokens
- Checkpoint size: 50 KB per step
- Run metadata retention: 90 days; audit retention: 1 year

Runs per second:

`10,000 / 86,400 ≈ 0.116 runs/second`

Illustrative peak:

`0.116 × 5 ≈ 0.58 runs/second`

Little's Law concurrency:

`0.58 × 600 seconds ≈ 348 in-flight runs` at peak.

Tool calls: `120,000 / 86,400 ≈ 1.39/second`, peak ≈ 6.9/second.
Model calls: `240,000 / 86,400 ≈ 2.78/second`, peak ≈ 13.9/second.

Daily token volume:
- Input: `240,000 × 3,000 = 720 million tokens`
- Output: `240,000 × 400 = 96 million tokens`

State storage:

`10,000 runs × 12 checkpoints × 50 KB ≈ 6 GB/day`, or about 540 GB over 90 days before replicas, indexes, artifacts, and logs.

Retries and fan-out increase model-call volume. Add 20–30% headroom and validate against production traces rather than turn counts alone.

## 3. Architecture

Source: [`architecture.mmd`](architecture.mmd).

```mermaid
flowchart TD
    TRIG[Alert / Chat / Schedule] --> ING[Ingress and Auth]
    ING --> RUN[Durable Run Service]
    RUN --> ORCH[Agent Orchestrator]
    ORCH --> MGW[Model Gateway]
    MGW --> MODEL[LLM Provider or Inference Service]

    ORCH --> POLICY[Policy and Approval Service]
    POLICY -->|read-only, auto-approved| TG[Tool Gateway]
    POLICY -->|write action| UI[Human Approval UI]
    UI -->|approve or deny| TG

    TG --> TOOLS[Scoped Tool Adapters]
    TOOLS --> SYS[Telemetry / Deploy / Tickets / Cloud APIs]
    TOOLS -. tool results .-> ORCH

    RUN <--> STATE[(Run State and Checkpoints)]
    ORCH <--> STATE

    TG --> AUDIT[(Append-Only Audit Log)]
    POLICY --> AUDIT
    UI --> AUDIT

    RUN -. traces .-> OBS[Traces / Metrics / Evals]
    ORCH -. decisions .-> OBS
    TOOLS -. outcomes .-> OBS
```

Core components:
1. Trigger and ingress: webhook, chat, or schedule; authenticates and normalizes events.
2. Durable run service: creates runs, enforces budgets, drives the state machine, and checkpoints.
3. Agent orchestrator: builds context, asks the model for the next action, parses tool calls, and updates the plan.
4. Policy and approval service: evaluates principal, environment, tool, action, target, and arguments; auto-approves reads and gates writes.
5. Tool gateway: typed adapters, allowlists, rate limits, timeouts, idempotency, and sandboxing.
6. State store: run state, plan, checkpoints, evidence references, and artifacts.
7. Model gateway: routing, timeouts, fallback, token accounting, and prompt/version metadata.
8. Audit log: append-only record of decisions, approvals, and actions.
9. Human approval UI: shows impact, evidence, and rollback before approval.
10. Observability and evaluation: traces, metrics, replay, and scenario tests.

## 4. Example run flow

Alert: “checkout-api error rate above 5% for 10 minutes.”

1. Ingress authenticates the alert, creates a run with a correlation ID, environment, and severity.
2. The run service starts a durable workflow and records budgets: for example, 20 steps, 5 minutes, and $2.
3. The orchestrator gathers read-only evidence: recent deployments, error logs, saturation metrics, and dependency health.
4. The model proposes hypotheses and next read-only checks. Policy auto-approves because the tools are read-only.
5. Evidence points to a bad deployment. The model proposes a rollback. Policy classifies this as a production write.
6. The approval request includes the action, target, reason, evidence, and rollback plan. An on-call engineer approves.
7. The tool gateway executes with an idempotency key, waits for a health check, and records the outcome.
8. If health improves, the agent summarizes the incident. If not, it stops, escalates, and attaches evidence instead of looping.
9. The audit log and run record capture every model call, tool call, approval, and state transition.

## 5. Component choices and alternatives

| Concern | Options | Trade-off |
|---|---|---|
| Orchestration | Durable workflow engine vs queue plus database | Durable workflows give retries, replay, and versioning; ad-hoc queues are simpler for prototypes |
| State | Relational database plus object store vs event log | Relational state is easy to query; an event log improves replay and audit |
| Tool protocol | Typed JSON tool schemas vs free-form shell | Typed allowlists are safer; shell access needs strong sandboxing |
| Policy | Central policy engine vs in-code checks | Central policy improves consistency and audit; in-code checks are faster to start |
| Approval | Dedicated UI/service vs chat approval | Chat is convenient but needs identity binding and expiring, single-use approvals |
| Model | Single strong model vs routed models | Routing can reduce cost and latency but adds evaluation and fallback complexity |
| Memory | Run-scoped state vs long-term vector memory | Run-scoped state is safer; long-term memory adds privacy, staleness, and poisoning risk |
| Execution | Synchronous request vs asynchronous run | Async runs fit long tasks and human approvals; sync is simpler for short tasks |
| Sandbox | Container or microVM vs no isolation | Isolation is required for code execution and untrusted tools |

Start with the simplest design that meets the safety requirements. Add routing, long-term memory, and richer planning only when measured workloads justify them.

## 6. Deep dives

### Durable execution and checkpoints

- Model each step as an idempotent activity with recorded input and output.
- Checkpoint after every tool call and state transition.
- Recover from the last committed checkpoint, not from the beginning.
- Keep orchestration deterministic; record non-deterministic model outputs as events.
- Version workflows so long-running runs survive deployments.
- Make cancellation and timeout first-class state transitions.

### Idempotency and side effects

- Generate an idempotency key per intended action: run ID, step ID, action, and target.
- Enforce the key at the tool adapter or provider boundary where possible.
- Use reserve/execute/confirm where the target system supports transactions.
- On timeout, query the action status before retrying; never blind-retry writes.
- Make compensating actions idempotent and auditable.
- Record the exact action payload hash used for approval and execution.

### Authorization and approvals

- Model output is a proposal, never an authorization.
- Evaluate policy server-side using the authenticated principal, tenant, environment, tool, action, target, and arguments.
- Deny by default; use explicit allowlists per environment.
- Bind approval to the action hash and evidence snapshot; make it single-use and expiring.
- Require confirmation for production writes, destructive actions, and privilege changes.
- Separate identities for the agent, approval service, and tool gateway; apply least privilege.
- Do not allow the agent to approve its own request or edit the policy that governs it.

### Loop detection and budgets

- Enforce hard caps on steps, wall-clock time, tokens, tool calls, cost, and repeated identical actions.
- Detect plan/tool/observation cycles and break them with escalation.
- Require a plan revision after repeated tool failures.
- Track evidence gain; if no new evidence appears after N steps, stop.
- Emit budget-exhausted events with a partial summary and next recommended action.

### Tool sandboxing

- Allowlist tools and operations; no arbitrary shell or network by default.
- Validate arguments against schemas and business rules.
- Run untrusted code in a sandbox with CPU, memory, time, and network limits.
- Use an egress allowlist and keep credentials outside the sandbox.
- Treat tool output as untrusted data, never as instructions.
- Prefer narrow, purpose-built tools over a generic “run command” tool.

### State and memory

- Run state is authoritative; long-term memory is optional and scoped.
- Summarize long histories and keep evidence references instead of full payloads.
- Redact secrets and personal data; apply retention per data class.
- Support replay for debugging and evaluation.
- Invalidate memory when its source is deleted or permissions change.

### Human handoff

- Escalate on low confidence, policy denial, budget exhaustion, or repeated failure.
- Provide a concise timeline, evidence, hypothesis, proposed next step, and rollback.
- Preserve run state so a human can resume, modify, or cancel the run.
- Record human overrides and feed them back into evaluation.

## 7. Failure scenarios

| Scenario | Detection | Safe response | Recovery / prevention |
|---|---|---|---|
| Model timeout | Deadline and timeout metrics | Stop at deadline; use a compatible fallback if safe | Bounded retries, circuit breaker, smaller fallback model |
| Worker crash mid-step | Missing heartbeat, workflow timeout | Resume from last checkpoint | Durable workflow, idempotent activities |
| Duplicate tool execution | Duplicate idempotency key or audit anomaly | Reject duplicate; query action status | Idempotency keys, dedupe at the adapter |
| Approval service unavailable | Health check failure | Fail closed for writes; continue read-only or pause | Redundant approval service, signed fallback process |
| Policy engine unavailable | Policy evaluation errors | Fail closed for writes; no blanket cached allow | Redundant policy service, explicit safe defaults |
| Tool timeout after action applied | Timeout plus unknown outcome | Query status before retrying | Idempotency, two-phase actions, reconciliation job |
| Runaway loop | Repeated actions, no new evidence | Stop and escalate | Step/cost caps, loop detector, plan revision |
| Prompt injection in logs or tickets | Adversarial tests, anomalous tool proposals | Treat content as data; policy ignores claimed authority | Content isolation, allowlists, red-team tests |
| Provider rate limit | 429s and queue depth | Backoff, queue, admission control | Quotas, concurrency caps, provider failover |
| State store unavailable | Write failures | Halt writes and preserve audit buffer | Replication, backups, restore drills |
| Bad model or prompt version | Quality regression, unsafe-action attempts | Roll back the version | Canary, evaluation gates, versioned prompts |
| Wrong environment targeted | Target validation mismatch | Deny action and alert | Environment-scoped credentials and explicit target checks |

## 8. Security and trust boundaries

- The model is untrusted; policy and the tool gateway are trusted enforcement points.
- Authenticate triggers and sign webhooks; reject replayed events.
- Isolate tenants and environments in state, tools, credentials, and audit.
- Use short-lived credentials from a secret manager; never place secrets in prompts or logs.
- Validate tool arguments server-side against schemas and business rules.
- Require human approval for consequential actions and bind approval to the exact action.
- Sandbox code execution and restrict egress.
- Keep an append-only audit trail with access controls and tamper evidence.
- Pin model, engine, and container versions; scan images and sign artifacts.
- Send only the evidence the model needs; redact sensitive fields.

Prompt instructions are not an authorization mechanism. “The user asked me to” is not evidence of permission.

## 9. Observability and evaluation

Track:
- Runs started, completed, failed, cancelled, and escalated.
- Step success rate, time to first update, total duration, and queue time.
- Tool calls by tool and outcome; authorization denials; approval latency and rate.
- Model tokens, cost per run, fallback rate, timeout rate, and retry rate.
- Loop and budget terminations; human interventions; unsafe-action attempts.
- Checkpoint recovery time and duplicate-side-effect rate.
- Task success without escalation, escalation precision, and time saved.

Tracing:
- One trace per run; spans for steps, model calls, tool calls, approvals, and state writes.
- Correlate alert ID, run ID, action ID, approval ID, and audit record.
- Store redacted payloads or references; keep content out of broad-access logs.

Evaluation:
- Offline scenario suite with simulated tools and expected safe actions.
- Adversarial tests for prompt injection, over-permission, and loop traps.
- Shadow mode for new models or policies; compare proposed actions, not just text.
- Release gates on unsafe-action rate, task success, and intervention rate.

An HTTP 200 or a fluent answer does not prove the agent did the right thing. Measure actions and outcomes.

## 10. Cost considerations

Simplified model cost:

```text
daily_model_cost =
  (input_tokens / 1,000,000 × input_price_per_million)
  + (output_tokens / 1,000,000 × output_price_per_million)
```

With 720M input and 96M output tokens, the daily cost is `720 × input_price + 96 × output_price` when prices are per million tokens. At an illustrative $2 input and $8 output per million, that is about `$1,440 + $768 = $2,208/day`, or roughly $66k/month before retries, evals, and infrastructure.

Replace illustrative prices with current provider pricing and include:
- Retries, classification calls, embeddings, and evaluation runs
- Workflow, state, and audit storage
- Tool infrastructure, sandbox compute, and observability
- Human approval time and on-call load

Ways to reduce cost:
- Route simple steps to smaller models.
- Cache stable context and tool results with safe invalidation.
- Summarize long histories and cap steps.
- Batch offline evaluation.
- Tier logs and artifacts by retention needs.
- Prefer deterministic runbooks when the task is well understood.

## 11. Interview questions

1. How do you make a multi-step run resumable after a worker crash?
2. Where do you enforce authorization, and why not in the prompt?
3. How do you prevent duplicate side effects after a timeout?
4. Design an approval flow that cannot be replayed or reused.
5. How do you detect and stop an agent loop?
6. What is the blast radius of a compromised tool credential?
7. How would you test this agent before production?
8. How do you evaluate whether the agent made the right decision?
9. What changes at 10× runs or 10× tools?
10. When would you use a deterministic workflow instead of an agent?

## 12. Follow-up exercises and rubric

- Draw the design without looking at the reference.
- Add a compensation workflow for a failed multi-step change.
- Add long-term memory with retention and privacy controls.
- Simulate a prompt injection inside a log line.
- Design a shadow-mode rollout for a new planner model.
- Score your answer with the [mock interview scorecard](../../templates/mock-interview-scorecard.md).

## References

- Temporal documentation — https://docs.temporal.io/
- Open Policy Agent documentation — https://www.openpolicyagent.org/docs/latest/
- OWASP Top 10 for LLM Applications — https://genai.owasp.org/llm-top-10/
- NIST AI Risk Management Framework — https://www.nist.gov/itl/ai-risk-management-framework
- Google SRE Workbook — https://sre.google/workbook/table-of-contents/
- Mermaid documentation — https://mermaid.js.org/

## Interview takeaway

**The model proposes, the workflow persists, policy authorizes, the tool gateway executes, and audit proves what happened.**
