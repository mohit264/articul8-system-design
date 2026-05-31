# ADR-003: Knowledge Layer

## Status

Accepted

## Context

The platform must reason over heterogeneous manufacturing knowledge: incidents, sensor windows, SOPs, supplier records, contracts, inventory, expert notes, tables, images, and historical outcomes.

No single database model efficiently supports all required access patterns: structured queries, semantic retrieval, graph traversal, raw document provenance, and time-series analysis.

## Options Considered

| Option | Strengths | Weaknesses |
|---|---|---|
| Unified database | Simpler vendor footprint | Poor fit for graph, vector, document, and time-series workloads together |
| Graph DB only | Strong relationship reasoning | Weak for raw document retrieval, embeddings, and time-series analytics |
| Vector DB only | Strong semantic retrieval | Weak entity relationships, provenance semantics, structured joins |
| Document store only | Good raw source retention | Weak graph reasoning and semantic similarity |
| Polyglot knowledge layer | Each store matches its access pattern | More operational complexity and consistency management |

## Decision

Use a **polyglot knowledge layer** combining:

- Graph database for entities and relationships
- Vector database for semantic retrieval
- Document/object store for raw source artifacts and provenance
- Relational database for incidents, decisions, audit metadata, workflow state, and evaluation records
- Time-series store for sensor and test-run data
- Cache/queue store for short-lived workflow state and idempotency

The platform should expose these through a unified retrieval interface so agents and workflows do not directly couple to database implementation details.

## Consequences

- Retrieval can combine graph traversal, vector similarity, structured filters, and source document citations.
- Every derived entity and edge must carry provenance back to source data.
- Data freshness and schema evolution must be designed explicitly.
- Operational complexity increases, but the architecture matches the domain's real access patterns.

## Revisit Triggers

Reopen this ADR if:

- A customer requires a reduced database footprint.
- One platform vendor can satisfy graph, vector, document, relational, and time-series needs without unacceptable trade-offs.
- Synchronization between stores becomes the dominant failure mode.
- Knowledge graph usage proves unnecessary for the first production workflow.

