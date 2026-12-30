---
name: architecture-design
description: Design maintainable software and system architectures with explicit boundaries, trade-offs, and ADRs. Use when planning new systems, major features, or structural refactors.
---

# Architecture Design

## Workflow
1. Capture functional requirements, non-functional targets (latency, throughput, availability, cost), and hard constraints.
2. Decompose into cohesive components with clear ownership, interfaces, and data flow.
3. Compare at least two viable approaches with explicit trade-offs (complexity, operability, scalability, migration cost).
4. Record key decisions as concise ADRs (Context, Decision, Alternatives, Consequences).
5. Identify failure modes, observability points, and incremental rollout milestones.

## Guardrails
- Prefer the simplest architecture that satisfies current and near-term requirements.
- Avoid speculative abstractions, premature microservices, and hidden circular dependencies.
