# Practical Labs

Labs are optional implementation exercises that support the design case studies. Start with small, testable components; do not deploy a production system merely to complete an interview exercise.

## Suggested lab progression

1. **API skeleton:** expose a health endpoint and a chat endpoint with input validation.
2. **Retrieval prototype:** index a small set of approved documents and return source citations.
3. **Tool adapter:** implement a mock order lookup with server-side authorization checks.
4. **Evaluation harness:** compare retrieval and answer quality on a small versioned dataset.
5. **Resilience:** add deadlines, bounded retries, rate limits, and simulated dependency failures.
6. **Observability:** add request IDs, latency metrics, structured logs, and trace correlation.
7. **Containerization:** package the service and run local integration tests.
8. **Deployment:** add a minimal deployment manifest and document security assumptions.

## Lab safety

- Use synthetic data; never commit secrets or real customer records.
- Keep credentials in environment variables or a secret manager.
- Do not expose tool endpoints publicly without authentication.
- Treat model output and retrieved content as untrusted.
- Document what is mocked and what has actually been tested.
