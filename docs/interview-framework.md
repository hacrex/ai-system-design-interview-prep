# AI System Design Interview Framework

Use this framework during a 45–60 minute interview. Adjust timing to the interviewer and problem complexity.

## 1. Clarify the problem (5 minutes)
- Who are the users and clients?
- What is in scope and explicitly out of scope?
- Which operations are read-only and which create side effects?
- What data is sensitive or tenant-specific?
- What does success mean?

## 2. Establish requirements (5 minutes)
Separate functional requirements from non-functional requirements:
- Latency and throughput
- Availability and recovery
- Quality and correctness
- Security and privacy
- Cost and operational complexity
- Compliance and retention

## 3. Estimate workload (5–10 minutes)
State assumptions before calculating:
- Requests per second and peak-to-average ratio
- Concurrency and request duration
- Input/output tokens and model calls per request
- Storage growth and retention
- Retrieval QPS and index size
- GPU memory and throughput if self-hosted

Use ranges when inputs are uncertain. Do not imply estimates are benchmarks.

## 4. Draw the high-level design (10 minutes)
Show:
- Client and edge/API layer
- Authentication and authorization
- Application/orchestration layer
- Model gateway and inference
- Retrieval and data stores
- Tool/business integrations
- Queues and background workers if needed
- Observability and security boundaries

Label synchronous versus asynchronous flows and mark trust boundaries.

## 5. Deep dive (10–15 minutes)
Choose the two or three highest-risk areas:
- Bottlenecks
- Data consistency and freshness
- Retrieval or model quality
- Tool authorization
- Capacity and scaling
- Failure handling
- Cost control

## 6. Discuss failures and operations (5–10 minutes)
For each critical dependency, explain timeout behavior, retry policy, circuit breaking, fallback, degraded mode, alerting, and recovery.

## 7. Summarize trade-offs (2 minutes)
State why the design meets the requirements, what it deliberately does not optimize, and what would change at 10× scale.

## Evaluation rubric (100 points)
- Requirements and assumptions: 15
- Architecture and data flow: 20
- Capacity and cost reasoning: 15
- Trade-offs and bottlenecks: 15
- Reliability and recovery: 10
- Security and privacy: 10
- AI quality and evaluation: 10
- Communication and prioritization: 5

A strong answer is explicit about uncertainty and explains decisions. Naming many technologies is not a substitute for reasoning.
