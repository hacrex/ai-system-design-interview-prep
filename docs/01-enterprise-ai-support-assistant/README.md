# Case Study 01: Design an Enterprise AI Customer Support Assistant

> AI System Design Interview Prep — Part 1

## Problem statement

Design a customer support assistant that accepts natural-language questions, answers from approved company knowledge, retrieves current customer-specific information through authorized business APIs, and escalates unresolved or sensitive cases to human agents.

The assistant must not invent live order/payment data or bypass business authorization because a model requests it.

### Scope

In scope:
- Answering support questions from approved knowledge and authorized customer data.
- Read-only order, billing, and subscription lookups, plus policy-controlled actions such as rescheduling or refunds.
- Escalating to a human agent with the relevant conversation context.

Out of scope:
- General-purpose chat unrelated to supported products.
- Unbounded autonomous actions without customer confirmation or policy approval.
- Training or fine-tuning foundation models.

## 1. Requirements

### Functional
- Accept queries from web and mobile clients.
- Authenticate users and maintain sessions.
- Retrieve approved company knowledge using RAG.
- Access live business data through narrowly scoped APIs.
- Maintain bounded conversation context.
- Stream responses where supported.
- Escalate unresolved and sensitive requests.
- Record feedback and audit events.

### Non-functional
- Define latency targets for first token and completed response.
- Define availability and recovery objectives.
- Isolate tenant and customer data.
- Measure answer quality and retrieval relevance.
- Control inference and infrastructure costs.
- Support graceful degradation when dependencies fail.

Targets must be agreed with stakeholders and validated; example numbers are assumptions, not universal benchmarks.

## 2. Example workload assumptions

For practice, assume:
- 100,000 conversations/day
- 6 turns/conversation
- 600,000 user requests/day
- Peak-to-average factor: 10×
- Average input: 1,500 tokens/request
- Average output: 300 tokens/request
- Metadata: 2 KB/turn, excluding message bodies and indexes
- Retention: 90 days

Approximate average throughput:

`600,000 / 86,400 ≈ 6.94 user requests/second`

Illustrative peak:

`6.94 × 10 ≈ 69.4 user requests/second`

Daily token volume:
- Input: 900 million tokens
- Output: 180 million tokens

Metadata storage: `600,000 turns/day × 2 KB ≈ 1.2 GB/day`, or about 108 GB over 90 days before indexes, replicas, backups, and message bodies.

The 600,000 figure counts user turns, not model calls. A single turn may fan out to classification, embedding, reranking, and generation calls, so size the model gateway from measured call counts rather than turn counts alone.

At 70 RPS and 3 seconds average time in system, Little's Law estimates about 210 in-flight requests. Validate all assumptions through load testing and provider/model benchmarks.

## 3. Architecture

Source: [`architecture.mmd`](architecture.mmd).

```mermaid
flowchart TD
    U[Customer Web / Mobile] --> EDGE[WAF and API Gateway]
    EDGE --> AUTH[Identity and Session Validation]
    AUTH --> ORCH[AI Orchestrator]

    ORCH --> POLICY[Policy and Tool Authorization]
    ORCH --> RETR[Retrieval Service]
    ORCH --> MGW[Model Gateway]
    ORCH --> STATE[(Conversation State)]

    RETR --> SEARCH[Hybrid Search and Reranking]
    SEARCH --> KB[(Approved Knowledge Index)]

    POLICY --> TOOLS[Scoped Business API Adapters]
    TOOLS --> CRM[CRM / Ticketing]
    TOOLS --> ORDERS[Orders / Billing]

    MGW --> MODEL[LLM Provider or Inference Service]

    ORCH --> GUARD[Output Validation and Guardrails]
    GUARD --> U

    ORCH -. telemetry .-> OBS[Metrics / Logs / Traces / Evaluations]
    TOOLS -. audit events .-> OBS
    RETR -. retrieval metrics .-> OBS
```

Retrieved content, model output, and external API responses are untrusted input. They inform the orchestrator but never authorize an action.

Core components:
1. WAF/API gateway: edge protection, authentication, quotas, rate limits.
2. Orchestrator: intent/context handling, routing, tool execution, response assembly.
3. Retrieval service: permission-aware hybrid search, vector retrieval, reranking.
4. Business adapters: authorized access to order, billing, CRM, and ticket systems.
5. Model gateway: routing, timeouts, usage limits, and compatible fallback.
6. State store: conversation metadata and bounded context.
7. Observability: traces, metrics, logs, evaluation results, and audit events.

## 4. Example request flow

Customer asks: “Where is my order, and will it arrive tomorrow?”

1. Authenticate the user and validate the session.
2. Identify the intent and resolve the order reference.
3. Authorize access to that order; an order ID is not proof of ownership.
4. Fetch status and estimated delivery from the authoritative order API.
5. Pass only authorized, necessary data to the model.
6. Validate the response and return it to the user.
7. Record operational telemetry without unnecessarily logging sensitive data.

RAG is appropriate for approved policy and help content. Live business APIs are appropriate for current transactional facts. Some requests require both.

## 5. Security boundaries

- Authenticate users and authorize every customer-specific operation.
- Enforce tenant filters before retrieved content reaches the model.
- Treat user prompts, retrieved documents, and model outputs as untrusted.
- Give tools least-privilege credentials and allowlisted operations.
- Require confirmation or human approval for consequential actions as policy dictates.
- Validate all tool arguments and business rules server-side.
- Apply retention/deletion controls to primary stores, indexes, caches, and logs.

Prompt instructions are not an authorization mechanism.

## 6. Failure handling

| Failure | Handling |
|---|---|
| Model timeout | Deadline, bounded retry, compatible fallback if safe |
| Provider rate limit | Backoff, concurrency control, admission control |
| Retrieval unavailable | Approved degraded path or transparent handoff |
| Business API unavailable | Do not fabricate live facts |
| Malformed tool call | Schema validation and rejection |
| Duplicate action | Idempotency and business-side safeguards |
| Low-confidence retrieval | Abstain, clarify, or escalate |
| Traffic spike | Scale stateless services, bound queues, shed nonessential load |
| Stale index | Versioned index publication and rebuild/rollback process |

## 7. Observability

Track:
- API RPS, error rate, p95/p99 latency
- First-token and completion latency
- Retrieval latency, relevance, and empty-result rate
- Model token usage, timeouts, and fallback rate
- Tool authorization failures and execution outcomes
- Answer quality, citation correctness, escalation rate
- Cost per conversation and per successful resolution

An HTTP 200 does not prove the answer is correct.

## 8. Trade-offs

- Managed LLM API vs self-hosted inference
- Vector-only retrieval vs hybrid retrieval
- Synchronous calls vs asynchronous jobs
- Single model provider vs multi-provider routing
- Full conversation history vs bounded context and summaries
- More retrieval/reranking vs latency and cost

Choose based on measured workload and requirements, not trend or familiarity alone.

## 9. Interview questions

1. How would the architecture change at 10× traffic?
2. What happens if the model is healthy but retrieval is unavailable?
3. How do you prevent cross-tenant retrieval?
4. When do you use RAG versus a live API?
5. How do you prevent duplicate refunds after a timeout?
6. How would you measure hallucinations and retrieval quality?
7. What can safely be cached?
8. When does self-hosted inference become worthwhile?
9. How do you reduce cost without degrading outcomes?
10. What is the safe behavior if all model providers are unavailable?

## 10. Follow-up exercises

- Draw the design without looking at the reference.
- Add a human-agent handoff workflow.
- Add a multi-region recovery strategy.
- Estimate model cost from actual provider pricing.
- Define an evaluation set for retrieval and answer quality.
- Threat-model prompt injection and tool misuse.
- Load-test a prototype and report measured results.

## Interview takeaway

**Let the AI interpret and generate. Let trusted services authorize, validate, and execute. Let observability prove whether the system works.**

## References

- OWASP Top 10 for LLM Applications — https://genai.owasp.org/llm-top-10/
- NIST AI Risk Management Framework — https://www.nist.gov/itl/ai-risk-management-framework
- Google SRE Book — https://sre.google/sre-book/table-of-contents/
- Mermaid documentation — https://mermaid.js.org/
