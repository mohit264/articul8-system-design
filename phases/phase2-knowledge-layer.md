# Phase 2: Data and Knowledge Architecture

## Project Name

Manufacturing Root Cause Intelligence Platform

## Phase 2 Outcome

The outcome of this phase is a trusted manufacturing knowledge layer that captures machine data, operational records, documents, supplier context, contractual obligations, inventory state, and decades of expert knowledge.

This layer forms the foundation for root cause analysis, hybrid retrieval, evidence-backed recommendations, and agent workflows.

## Success Criteria

At the end of Phase 2, the platform should be able to:

- Ingest all approved manufacturing knowledge sources.
- Create a unified manufacturing knowledge graph.
- Support hybrid retrieval using graph traversal and vector search.
- Trace every recommendation back to source evidence.
- Keep knowledge continuously updated as incidents and production data evolve.

---

# 1. Data Source Map

## Source Categories

| Source | Data Type | Examples | Primary Use |
|---|---|---|---|
| Incident Records | Structured + semi-structured | Failed checks, defect reports, nonconformance records, issue tickets | Root cause history, similarity search, routing |
| Quality Systems | Structured | Inspection results, check outcomes, pass/fail records | Incident trigger context |
| Manufacturing Execution System | Structured | Line, station, process step, batch, unit history | Production context |
| Sensor/Test Runs | Time-series | 30-minute test runs, emissions, voltage, temperature, torque, pressure | Anomaly detection, signal correlation |
| SOPs | Documents | Work instructions, repair procedures, safety procedures | Procedure grounding and compliance |
| Supplier Records | Structured + documents | Supplier profile, part ownership, shipment records, quality history | Supplier involvement analysis |
| Contracts | Documents + structured metadata | Warranty terms, obligations, liability clauses, SLAs | Contractual impact analysis |
| Inventory/ERP | Structured | Replacement parts, stock levels, lead times, alternate parts | Action feasibility and production impact |
| Expert Notes | Unstructured text | Historical observations, manual RCA notes, tribal knowledge | Expert knowledge preservation |
| Images/Tables/Graphs | Multimodal documents | Test plots, engineering diagrams, quality images, embedded tables | Evidence extraction and explanation |
| Human Feedback | Structured + text | Confirmed cause, rejected hypothesis, reassignment, correction | Evaluation, graph quality, future ranking |

## Ingestion Requirements

- Each ingested item must receive a stable source ID.
- Raw source snapshots must be retained where permitted.
- Ingestion time, source system, owner, version, and freshness metadata must be stored.
- Sensitive sources such as contracts and supplier records must carry access labels.
- Ingestion pipelines must be idempotent and rerunnable.
- Failed ingestion records must go to a retry/dead-letter workflow.

## Source-to-Store Mapping

| Source | Relational Store | Object Store | Vector Store | Graph Store | Time-Series Store |
|---|---:|---:|---:|---:|---:|
| Incident Records | Yes | Optional | Yes | Yes | No |
| Quality Systems | Yes | No | Optional | Yes | No |
| MES Data | Yes | No | No | Yes | No |
| Sensor/Test Runs | Metadata | Optional | Optional | Yes | Yes |
| SOPs | Metadata | Yes | Yes | Yes | No |
| Supplier Records | Yes | Yes | Optional | Yes | No |
| Contracts | Metadata | Yes | Yes | Yes | No |
| Inventory/ERP | Yes | No | No | Yes | No |
| Expert Notes | Metadata | Yes | Yes | Yes | No |
| Images/Tables/Graphs | Metadata | Yes | Yes | Yes | Optional |
| Human Feedback | Yes | Optional | Optional | Yes | No |

---

# 2. Entity Model

## Core Entities

| Entity | Description | Key Attributes |
|---|---|---|
| ManufacturingIncident | A defect, failed check, anomaly, or production event requiring investigation | incident_id, timestamp, severity, status, unit_id, line_id, station_id |
| VehicleUnit | Manufactured unit involved in production or testing | unit_id, model, batch_id, build_timestamp |
| ProductionLine | Manufacturing line, station, cell, or process area | line_id, site_id, line_name |
| ManufacturingStep | Process step where work or validation occurs | step_id, name, sequence, station_id |
| QualityCheck | Inspection or validation event | check_id, result, threshold, timestamp |
| SensorRun | Test or production run producing time-series records | run_id, unit_id, start_time, end_time |
| SensorSignal | Individual measured variable | signal_id, name, unit, sampling_rate |
| TimeWindow | Relevant interval inside a sensor run | window_id, start_second, end_second, anomaly_score |
| Part | Physical component or material | part_id, name, revision, supplier_id |
| Supplier | External supplier or vendor | supplier_id, name, risk_score, quality_score |
| ContractObligation | Contract term relevant to actions or liability | obligation_id, contract_id, type, effective_date |
| InventoryItem | Replacement part or stock record | inventory_id, part_id, quantity, location, lead_time |
| SOP | Procedure, instruction, or standard | sop_id, title, version, owner, effective_date |
| ExpertNote | Human-authored observation or historical reasoning | note_id, author, timestamp, topic |
| EvidenceItem | Source-backed fact or retrieved artifact | evidence_id, source_id, evidence_type, freshness, confidence |
| RootCauseHypothesis | Candidate explanation for an incident | hypothesis_id, incident_id, rank, confidence, status |
| Department | Responsible team or queue | department_id, name, domain |
| HumanDecision | Confirmation, rejection, reassignment, or approval | decision_id, actor_id, decision_type, timestamp |
| AuditEvent | Immutable record of system or human action | audit_id, actor, action, timestamp, object_id |

## Entity Modeling Rules

- `ManufacturingIncident` is the central investigation entity.
- `RootCauseHypothesis` is always provisional until linked to a confirming `HumanDecision`.
- `EvidenceItem` separates source-backed evidence from generated explanation.
- `Supplier`, `ContractObligation`, and `InventoryItem` require stricter authorization and audit controls.
- Every entity derived from documents, images, tables, or expert notes must retain source provenance.

---

# 3. Knowledge Graph Schema

## Graph Node Types

```mermaid
graph TD
  Incident["ManufacturingIncident"]
  Unit["VehicleUnit"]
  Line["ProductionLine"]
  Step["ManufacturingStep"]
  Check["QualityCheck"]
  Run["SensorRun"]
  Signal["SensorSignal"]
  Window["TimeWindow"]
  Part["Part"]
  Supplier["Supplier"]
  Contract["ContractObligation"]
  Inventory["InventoryItem"]
  SOP["SOP"]
  Note["ExpertNote"]
  Evidence["EvidenceItem"]
  Hypothesis["RootCauseHypothesis"]
  Dept["Department"]
  Decision["HumanDecision"]
```

## Graph Edge Types

| Edge | From | To | Meaning |
|---|---|---|---|
| AFFECTS | ManufacturingIncident | VehicleUnit | Incident affects a manufactured unit |
| OCCURRED_ON | ManufacturingIncident | ProductionLine | Incident occurred on line/station |
| OCCURRED_DURING | ManufacturingIncident | ManufacturingStep | Incident relates to process step |
| FAILED_CHECK | ManufacturingIncident | QualityCheck | Incident was triggered by failed check |
| HAS_SENSOR_RUN | VehicleUnit | SensorRun | Unit has associated test run |
| CONTAINS_SIGNAL | SensorRun | SensorSignal | Run contains measured signal |
| HAS_ANOMALY_WINDOW | SensorRun | TimeWindow | Relevant anomaly interval |
| INVOLVES_PART | ManufacturingIncident | Part | Incident may involve a part |
| SUPPLIED_BY | Part | Supplier | Part is supplied by supplier |
| GOVERNED_BY | Supplier | ContractObligation | Supplier has relevant obligation |
| REPLACED_BY | Part | InventoryItem | Inventory item can replace part |
| REFERENCES_SOP | ManufacturingStep | SOP | Step is governed by SOP |
| SUPPORTED_BY | RootCauseHypothesis | EvidenceItem | Hypothesis has supporting evidence |
| CONTRADICTED_BY | RootCauseHypothesis | EvidenceItem | Evidence weakens or contradicts hypothesis |
| SIMILAR_TO | ManufacturingIncident | ManufacturingIncident | Historical similarity relation |
| ROUTED_TO | ManufacturingIncident | Department | Incident routed to team |
| CONFIRMED_BY | RootCauseHypothesis | HumanDecision | Human confirmed hypothesis |
| REJECTED_BY | RootCauseHypothesis | HumanDecision | Human rejected hypothesis |
| PRODUCED_AUDIT | HumanDecision | AuditEvent | Decision generated audit event |

## Edge Metadata

Every graph edge should store:

- source_id
- source_system
- extraction_method
- extraction_timestamp
- confidence
- freshness_timestamp
- access_label
- version
- evidence_span or document location when applicable

## Graph Quality Rules

- No generated edge is authoritative without provenance.
- High-risk edges involving supplier liability, contracts, safety, or production changes require stricter validation.
- Contradictory evidence should be represented, not discarded.
- Graph snapshots should be versioned.
- Deletions from source systems should create tombstones or invalidation markers, not silent disappearance.

---

# 4. Retrieval Strategy

## Retrieval Goal

The retrieval layer must provide evidence-grounded context for root cause workflows by combining graph relationships, vector similarity, structured filters, time-series analysis, and source document lookup.

## Hybrid Retrieval Pattern

```mermaid
flowchart TD
  Query["Incident / User Query"] --> Planner["Retrieval Planner"]
  Planner --> Graph["Graph Traversal"]
  Planner --> Vector["Vector Search"]
  Planner --> Structured["Structured Filters"]
  Planner --> TimeSeries["Time-Series Lookup"]
  Planner --> Docs["Source Document Lookup"]
  Graph --> Merge["Evidence Merger"]
  Vector --> Merge
  Structured --> Merge
  TimeSeries --> Merge
  Docs --> Merge
  Merge --> Rerank["Reranker"]
  Rerank --> Verify["Citation + Freshness Verification"]
  Verify --> Packet["Evidence Packet"]
```

## Retrieval Modes

| Retrieval Mode | When Used |
|---|---|
| Graph Traversal | Supplier relationships, process dependencies, part lineage, historical incident links |
| Vector Search | Similar expert notes, SOP sections, incident narratives, contract passages |
| Structured Query | Incident status, inventory quantity, supplier ID, line/station filters |
| Time-Series Lookup | Sensor windows, anomaly intervals, emissions spikes, signal correlations |
| Document Lookup | Exact citations, table/image references, original source verification |
| Reranking | Final evidence ordering by relevance, recency, source quality, and risk |

## Evidence Packet Contract

Every retrieval result returned to an agent or workflow must include:

- evidence_id
- source_id
- source_type
- source_title or record name
- citation or record locator
- retrieved_text or structured fact
- graph path when relevant
- freshness timestamp
- confidence score
- access label
- retrieval method
- whether the evidence supports, contradicts, or contextualizes the hypothesis

## Retrieval Rules

- Graph retrieval and vector retrieval should be combined, not treated as competitors.
- Exact source lookup must be used before presenting evidence to humans.
- Retrieval must expose missing or stale sources.
- Similarity alone is not proof; similar cases are evidence candidates.
- High-risk recommendations require multiple evidence types where available.

---

# 5. Freshness and Update Plan

## Freshness Classes

| Data Class | Freshness Requirement | Update Pattern |
|---|---|---|
| Incident Records | Near-real-time | Event stream or frequent polling |
| Quality Checks | Near-real-time | Event stream or batch every few minutes |
| Sensor/Test Runs | Near-real-time or batch after run completion | Stream ingestion plus batch validation |
| Inventory | Near-real-time | ERP integration or scheduled sync |
| Supplier Records | Daily or on change | Batch sync plus change events |
| Contracts | On change, versioned | Document sync with approval workflow |
| SOPs | On change, versioned | Document sync with effective-date handling |
| Expert Notes | On create/update | App events or document sync |
| Human Feedback | Immediate | Transactional write to audit/evaluation stores |
| Knowledge Graph | Incremental plus scheduled rebuild | Event-driven updates and periodic reconciliation |
| Vector Index | Incremental plus periodic re-embedding | Update changed chunks; rebuild on embedding/model changes |

## Update Architecture

```mermaid
flowchart LR
  SourceChange["Source Change"] --> Ingest["Ingestion Job"]
  Ingest --> Validate["Validate + Normalize"]
  Validate --> Raw["Raw Snapshot"]
  Validate --> Canonical["Canonical Store"]
  Canonical --> Extract["Entity + Relationship Extraction"]
  Extract --> GraphUpdate["Graph Update"]
  Canonical --> Chunk["Chunk + Embed"]
  Chunk --> VectorUpdate["Vector Index Update"]
  GraphUpdate --> Reconcile["Reconciliation Job"]
  VectorUpdate --> Reconcile
  Reconcile --> Publish["Publish Knowledge Snapshot"]
  Publish --> Monitor["Freshness + Quality Monitoring"]
```

## Freshness Metadata

Every record, chunk, entity, and graph edge should store:

- source_last_modified_at
- ingested_at
- normalized_at
- indexed_at
- graph_updated_at
- vector_updated_at
- source_version
- validity_start
- validity_end
- stale_after

## Continuous Update Rules

- Updates must be idempotent.
- Reprocessing a source should not duplicate entities or edges.
- Source deletes or revocations must invalidate derived graph/vector artifacts.
- Contract and SOP changes must preserve prior versions.
- Human-confirmed root causes should update evaluation records immediately.
- Ranking behavior should not change automatically from feedback without evaluation gates.
- Freshness failures must be visible in evidence packets and human review UI.

## Monitoring

Track:

- ingestion success rate
- ingestion lag by source
- graph update lag
- vector index update lag
- stale evidence rate
- unresolved entity duplicates
- extraction confidence distribution
- retrieval no-result rate
- citation verification failure rate
- human flags for stale or incorrect evidence

---

# Phase 2 Design Gates

Phase 2 is complete when:

- All approved knowledge sources are mapped.
- Each source has an ingestion owner, cadence, and freshness expectation.
- Core entities and graph relationships are defined.
- Graph edges include provenance, confidence, and freshness metadata.
- Hybrid retrieval combines graph, vector, structured, time-series, and document lookup.
- Evidence packets provide traceability for every recommendation.
- Continuous update and invalidation flows are defined.
- Human feedback is captured for audit and evaluation without unsafe automatic learning.

## Open Decisions

- Which graph database will be used.
- Which vector database will be used.
- Which time-series storage technology will be used.
- Whether multimodal extraction is handled by private models, external approved models, or deterministic parsers first.
- How many historical incidents are needed for the initial golden dataset.
- Which source systems are authoritative when records conflict.

## Phase 2 Summary

The knowledge layer is a polyglot, evidence-grounded foundation for manufacturing root cause intelligence. It connects structured production records, time-series machine data, documents, supplier and contract context, inventory state, expert notes, and human feedback into a unified knowledge graph and hybrid retrieval system.

The platform can only make trusted recommendations if this layer remains current, source-backed, and inspectable.
