# Interview Questions — Enterprise AI Customer Support Assistant

## Requirements and scope
1. What questions should the assistant answer automatically?
2. Which actions require customer confirmation or a human agent?
3. What are the target availability, latency, and answer-quality objectives?

## Architecture
4. Why separate the orchestrator, model gateway, retrieval service, and business adapters?
5. When should the system use RAG, a live API, or both?
6. How should conversation state be stored and retrieved?

## Capacity and performance
7. Estimate average and peak RPS from a daily request volume.
8. Estimate token usage and identify the dominant cost drivers.
9. How would you control queueing latency during a traffic spike?

## Reliability
10. What happens when the LLM provider times out?
11. How do you prevent retry storms?
12. How do you avoid duplicate side effects after retries?
13. What is the safe degraded mode if retrieval is unavailable?

## Security
14. How do you prevent cross-tenant document retrieval?
15. How do you handle prompt injection in retrieved documents?
16. How do you ensure the model cannot authorize its own tool calls?
17. What should and should not be logged?

## Quality and operations
18. How do you evaluate retrieval quality independently of generation quality?
19. How do you detect a quality regression when HTTP success rates remain high?
20. What metrics would you use to calculate cost per successful resolution?

## Senior-level extensions
21. Design multi-region recovery.
22. Compare managed model APIs and self-hosted inference.
23. Design model-provider failover without silently changing safety or quality.
24. Define an evaluation and release gate for a new prompt/model version.
