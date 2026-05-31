# ADR-002: Architecture Style

## Status

Accepted

## Context

The platform contains many architectural concerns: ingestion, retrieval, knowledge graph construction, model mesh routing, workflow orchestration, human approval, evaluation, audit, and security.

The system must run inside customer-controlled environments and may need future service extraction for high-scale data processing, model execution, or customer-specific deployment constraints.

## Options Considered

| Option | Strengths | Weaknesses |
|---|---|---|
| Modular monolith | Simple deployment, fast development, strong internal boundaries, easy local testing | Limited independent scaling at first |
| Microservices | Independent scaling and team ownership | Premature network complexity, distributed tracing/retries/versioning from day one |
| Service mesh | Strong service-to-service controls and observability | Operationally heavy, only justified after true service sprawl |
| Unstructured monolith | Fastest initial coding | High coupling, poor auditability, difficult future extraction |

## Decision

Use a **modular platform architecture**, beginning as a modular monolith or tightly governed service cluster depending on customer deployment scale.

The key decision is not the initial process count; it is the internal boundary discipline. The platform must define clear modules for:

- Ingestion
- Knowledge construction
- Retrieval
- Workflow orchestration
- Model mesh
- Human approval
- Evaluation
- Security and authorization
- Observability and audit

Dependencies should flow inward toward shared domain contracts, models, and policies. Infrastructure frameworks, model providers, databases, and AWS services remain outer details.

## Consequences

- The team can build the first production version without microservice overhead.
- Clear module boundaries preserve future extraction options.
- Import/dependency rules must be documented and enforced.
- If one module becomes a scaling bottleneck, it can later become an independent service with the same interface.

## Revisit Triggers

Reopen this ADR if:

- Ingestion, model execution, graph construction, or workflow processing needs independent scaling.
- Customer deployment requires separate services for security review.
- Multiple teams need independent deployment ownership.
- A module's resource profile is materially different from the rest of the system.
- Network isolation between modules becomes a compliance requirement.

