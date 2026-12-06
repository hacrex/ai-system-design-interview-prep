# 15-Part AI System Design Roadmap

Each case study should include requirements, capacity planning, architecture, trade-offs, failure modes, security, observability, cost, and interview questions. Start from the [case study template](../templates/case-study-template.md) and use the [interview framework](interview-framework.md) for structure.

## Phase 1 — AI Application Architecture

### 01. [Enterprise AI Customer Support Assistant](01-enterprise-ai-support-assistant/README.md)
Design a support assistant that combines RAG for approved knowledge with live business APIs for current order, billing, or subscription data.

**Deep dives:** retrieval quality, tenant isolation, tool authorization, conversation state, human escalation, model gateway, cost per resolution.

### 02. [Production-Grade AI Agent](02-production-grade-ai-agent/README.md)
Design a bounded agent that plans tasks, invokes tools, stores state, recovers from failures, and requests human approval for sensitive actions.

**Deep dives:** durable workflows, checkpoints, idempotency, permissions, loop detection, tool sandboxing.

### 03. [Scalable RAG Platform](03-scalable-rag-platform/README.md)
Design document ingestion and retrieval for large collections of permissioned enterprise content.

**Deep dives:** chunking, embeddings, hybrid search, reranking, index freshness, evaluation, deletion propagation.

### 04. Multi-Model AI Gateway
Route requests across models/providers based on capability, latency, policy, and cost.

**Deep dives:** quotas, routing, circuit breakers, streaming, caching, provider differences, fallback behavior.

### 05. Multimodal AI Application
Process text, image, audio, and video with suitable storage, preprocessing, model routing, and asynchronous jobs.

**Deep dives:** media pipelines, streaming, storage lifecycle, GPU capacity, privacy.

## Phase 2 — AI Platform & Infrastructure

### 06. CI/CD for AI Agents and LLM Applications
Release code, prompts, tools, models, and evaluation data safely.

**Deep dives:** versioning, evaluation gates, adversarial tests, canaries, rollback, artifact integrity.

### 07. High-Throughput AI Inference Stack
Serve LLMs under latency, throughput, memory, and cost constraints.

**Deep dives:** prefill/decode, KV cache, batching, quantization, parallelism, admission control.

### 08. Kubernetes-Native AI Platform
Operate model-serving and training workloads on shared Kubernetes infrastructure.

**Deep dives:** GPU scheduling, operators, node pools, autoscaling, tenancy, model startup.

### 09. Distributed AI Training Infrastructure
Train models across multiple accelerators and recover from worker failures.

**Deep dives:** data/tensor/pipeline parallelism, networking, RDMA, checkpointing, scaling efficiency.

### 10. Data Infrastructure for AI
Support RAG, training, analytics, and governed access with reliable data pipelines and storage.

**Deep dives:** data lake, vector and analytical stores, lineage, quality, dataset versioning, retention.

## Phase 3 — Production, Security & Scale

### 11. AI Observability
Diagnose technical and behavioral regressions in AI systems.

**Deep dives:** traces, token telemetry, retrieval quality, drift, SLOs, privacy-aware logs.

### 12. Secure AI Platform
Protect data and systems from prompt injection, unauthorized tool calls, secrets exposure, and supply-chain risk.

**Deep dives:** threat modeling, least privilege, sandboxing, tenant-aware retrieval, audit.

### 13. Multi-Cloud AI Architecture
Deploy AI workloads across managed services, public cloud, private cloud, and on-premises environments.

**Deep dives:** portability, data locality, provider failover, networking, DR, total cost.

### 14. FinOps for AI Infrastructure
Optimize AI cost without compromising quality, latency, or availability.

**Deep dives:** cost per successful task, GPU utilization, routing, caching, capacity planning, chargeback.

### 15. Enterprise AI Platform: Zero to Production
Combine application, data, model serving, platform, security, observability, recovery, and cost management into a coherent reference design.

**Deep dives:** end-to-end architecture, operating model, platform boundaries, SLOs, rollout plan.

## Suggested publication order

Publish in sequence so readers move from application behavior to infrastructure and then production operations. Treat every design as a scenario with explicit assumptions; update estimates when workload constraints change.
