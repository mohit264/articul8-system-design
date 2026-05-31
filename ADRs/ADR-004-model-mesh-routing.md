# ADR-004: Model Mesh Routing

## Status

Accepted

## Context

The system must route different tasks to different capabilities: deterministic rules, graph queries, vector retrieval, anomaly models, embedding models, rerankers, LLMs, and customer-specific ML models.

Using one LLM for every task would be expensive, slow, less explainable, and unsafe for deterministic or high-risk decisions.

## Options Considered

| Option | Strengths | Weaknesses |
|---|---|---|
| Rule-based router | Predictable, auditable, easy to test | Brittle as task variety grows |
| Learned router | Can adapt to patterns | Requires training data, harder to audit |
| LLM router | Flexible and expressive | Risk of unpredictable routing, harder cost/security control |
| Hybrid router | Combines policy, rules, confidence, and learned/LLM assistance | More design effort |

## Decision

Use a **hybrid model mesh router**.

Routing should begin with explicit policy and deterministic rules, then use learned or LLM-assisted routing only where flexibility is needed and risk is acceptable.

Default routing principles:

- Deterministic rules for policy, risk gates, approval requirements, and simple classifications.
- Graph queries for relationship and dependency questions.
- Vector retrieval for semantic similarity and document recall.
- Time-series/anomaly models for sensor windows and signal analysis.
- LLMs for hypothesis generation, explanation, summarization, and reasoning over grounded context.
- Rerankers for evidence ordering and retrieval quality improvement.

## Consequences

- The system avoids using LLMs where deterministic tools are safer.
- Model choice becomes observable and auditable.
- Routing rules must be versioned and evaluated.
- The platform can register customer-specific models without changing workflow logic.

## Revisit Triggers

Reopen this ADR if:

- Routing decisions become too complex for explicit policy plus rules.
- Enough production data exists to train and validate a learned router.
- Model cost or latency exceeds budget.
- Audit or compliance teams require fully deterministic routing.
- A customer forbids external or LLM-based routing decisions.

