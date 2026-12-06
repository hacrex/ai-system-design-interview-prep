# AI System Design Interview Prep

> Design, build, secure, and scale production-grade AI systems.

A practical, open learning repository for AI System Design interviews and production engineering. It connects AI application architecture with Cloud, DevOps, Platform Engineering, SRE, AI Infrastructure, security, and FinOps.

## Who is this for?

- AI/ML and software engineers preparing for system-design interviews
- Cloud, DevOps, Platform, and SRE engineers moving into AI infrastructure
- Engineers who want to understand how AI systems behave in production
- Interviewers looking for structured scenarios, trade-offs, and evaluation criteria

## Learning path

### Phase 1 — AI Application Architecture
1. [Design an Enterprise AI Customer Support Assistant](docs/01-enterprise-ai-support-assistant/README.md)
2. [Design a Production-Grade AI Agent](docs/02-production-grade-ai-agent/README.md)
3. [Design a Scalable RAG Platform](docs/03-scalable-rag-platform/README.md)
4. Design a Multi-Model AI Gateway
5. Design a Multimodal AI Application

### Phase 2 — AI Platform & Infrastructure
6. Design CI/CD for AI Agents and LLM Applications
7. Design a High-Throughput AI Inference Stack
8. Design a Kubernetes-Native AI Platform
9. Design Distributed AI Training Infrastructure
10. Design Data Infrastructure for AI

### Phase 3 — Production, Security & Scale
11. Design Observability for AI Systems
12. Design a Secure AI Platform
13. Design a Multi-Cloud AI Architecture
14. Design FinOps for AI Infrastructure
15. Design an Enterprise AI Platform from Zero to Production

See the [complete roadmap](docs/ROADMAP.md), or browse the [documentation index](docs/README.md) for guides, templates, and case studies.

## What each case study includes

Each design should cover:
1. Problem statement and scope
2. Functional and non-functional requirements
3. Workload assumptions and capacity estimates
4. High-level architecture diagram
5. Request/data flow
6. Component choices and alternatives
7. Deep dives into bottlenecks
8. Failure scenarios and recovery
9. Security and observability
10. Cost considerations
11. Interview follow-up questions
12. Evaluation rubric and further exercises

## Repository structure

```text
.
├── README.md
├── CONTRIBUTING.md
├── LICENSE
├── docs/
│   ├── README.md
│   ├── ROADMAP.md
│   ├── interview-framework.md
│   ├── capacity-estimation.md
│   ├── architecture-decision-record-template.md
│   ├── 01-enterprise-ai-support-assistant/
│   │   ├── README.md
│   │   ├── architecture.mmd
│   │   ├── interview-questions.md
│   │   └── failure-scenarios.md
│   ├── 02-production-grade-ai-agent/
│   │   ├── README.md
│   │   ├── architecture.mmd
│   │   ├── interview-questions.md
│   │   └── failure-scenarios.md
│   └── 03-scalable-rag-platform/
│       ├── README.md
│       ├── architecture.mmd
│       ├── interview-questions.md
│       └── failure-scenarios.md
├── templates/
│   ├── case-study-template.md
│   └── mock-interview-scorecard.md
└── labs/
    └── README.md
```

## Suggested study method

- **Understand:** Read the problem and clarify requirements before looking at the solution.
- **Design:** Spend 25–35 minutes drawing your own architecture.
- **Estimate:** State assumptions and calculate order-of-magnitude capacity.
- **Defend:** Explain trade-offs and failure handling.
- **Review:** Compare your answer with the case study and score yourself.
- **Build:** Implement a small part of the architecture in a lab when useful.

## Principles

- Start with requirements, not tools.
- State assumptions; do not present illustrative numbers as measured facts.
- Separate model-generated suggestions from trusted authorization and execution.
- Treat retrieved content and tool output as untrusted input.
- Measure quality as well as uptime.
- Prefer the simplest architecture that meets the requirements.
- Make trade-offs explicit.
- Avoid claiming that a system is production-ready without evidence and testing.

## Status

This repository is a learning resource. The initial case studies are design exercises, not certified reference architectures or guarantees of performance, security, or cost.

## Contributing

See [CONTRIBUTING.md](CONTRIBUTING.md). Corrections, diagrams, alternative designs, interview questions, and implementation labs are welcome.

## License

MIT. See [LICENSE](LICENSE).
