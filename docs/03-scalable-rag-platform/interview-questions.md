# Interview Questions — Scalable RAG Platform

## Requirements and scope

1. Which sources and content types must the platform support?
2. What are the latency, availability, and freshness objectives?
3. Which tenants require dedicated indexes or data residency?
4. What is out of scope: generation, model training, or source ownership?

## Ingestion and indexing

5. How do you backfill 20 million documents without disrupting queries?
6. How do you detect changes incrementally?
7. How do you parse PDFs, tables, and images while preserving structure?
8. How do you choose a chunking strategy?
9. How do you keep chunk IDs stable across re-indexing?
10. How do you handle poison documents and parser failures?

## Retrieval

11. Why use hybrid retrieval instead of vector-only search?
12. How do you fuse keyword and dense results?
13. When do you rerank, and how many candidates?
14. What happens when the reranker is slow or unavailable?
15. How do you return useful citations?
16. How do you avoid returning eight chunks from the same document?

## Permissions and deletion

17. How do you enforce document permissions at query time?
18. Why is post-filtering after top-k unsafe?
19. How do you propagate a permission change for a large group?
20. How do you propagate deletions to every derived store?
21. How do you prove that cross-tenant retrieval cannot happen?

## Scale and reliability

22. How do you size vector storage and replicas?
23. How do you shard the index as the corpus grows?
24. How do you isolate a noisy tenant or hot shard?
25. What is the safe degraded mode when the embedding provider is down?
26. How do you upgrade the embedding model without downtime?

## Quality and operations

27. How do you evaluate retrieval quality independently of generation?
28. Which online metrics detect a relevance regression?
29. How do you measure freshness and deletion lag?
30. How do you calculate cost per tenant and per 1,000 queries?

## Senior-level extensions

31. Design a multi-region RAG platform with data residency.
32. Compare a shared index with per-tenant silos.
33. Design a permission model that supports nested groups and inheritance.
34. Define a rollout plan for a new chunker, embedding model, and reranker.
