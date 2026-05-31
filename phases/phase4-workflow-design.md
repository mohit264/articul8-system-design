# Phase 4: Workflow Design

## Project Name

Manufacturing Root Cause Intelligence Platform

## Phase 4 Outcome

This phase defines the real operational workflows the platform must support. Each workflow specifies trigger, inputs, steps, parallel branches, human checkpoints, outputs, failure modes, and metrics.

The system is designed to automate context preparation while preserving human control over final root cause, supplier, production, contractual, and safety decisions.

---

# 1. Workflow Specs

## Workflow 1: Manufacturing Incident Triage

| Field | Design |
|---|---|
| Trigger | New failed quality check, defect report, anomaly alert, or nonconformance record |
| Inputs | Incident record, unit ID, line/station, timestamp, severity, quality check result |
| Steps | Validate incident, classify incident type, gather basic context, retrieve similar incidents, estimate risk, recommend department routing |
| Parallel Branches | Similar incident retrieval, line/station lookup, SOP lookup, prior owner/routing lookup |
| Human Checkpoints | Required for high/critical routing; optional audit for low-risk routing |
| Output | Triage packet with incident class, risk level, likely owner, similar cases, and recommended next workflow |
| Failure Modes | Missing incident fields, stale routing map, no similar cases, conflicting classification |
| Metrics | triage latency, routing accuracy, escalation rate, missing-data rate, human reassignment rate |

## Workflow 2: Root Cause Investigation

| Field | Design |
|---|---|
| Trigger | Triage packet requiring RCA or human requests investigation |
| Inputs | Incident, evidence packet, similar cases, SOPs, sensor windows, supplier/part context, expert notes |
| Steps | Gather evidence, retrieve graph/vector context, analyze sensor data, generate hypotheses, rank hypotheses, verify evidence, prepare human review packet |
| Parallel Branches | Knowledge retrieval, anomaly analysis, supplier analysis, inventory lookup, contract lookup |
| Human Checkpoints | Human confirms root cause; human approves any follow-up action |
| Output | Ranked root cause hypotheses with evidence, uncertainty, impact, and recommended owner |
| Failure Modes | Unsupported hypothesis, contradictory evidence, stale graph, retrieval failure, model timeout |
| Metrics | top-1/top-3 RCA accuracy, time-to-root-cause, citation correctness, human confirmation rate, edit/rejection rate |

## Workflow 3: Emission/Sensor Anomaly Investigation

| Field | Design |
|---|---|
| Trigger | Sensor spike, test-run failure, anomaly detector alert, engineer query |
| Inputs | Sensor run, signal list, time range, unit ID, thresholds, historical baselines |
| Steps | Validate sensor completeness, identify anomaly windows, correlate variables, retrieve related incidents, generate explanation, attach source plots/data |
| Parallel Branches | Time-series anomaly detection, historical pattern retrieval, graph lookup for affected parts/steps |
| Human Checkpoints | Required when anomaly affects safety, production change, regulatory, or emissions outcome |
| Output | Anomaly report with time window, contributing variables, related incidents, and RCA workflow recommendation |
| Failure Modes | Missing signals, clock misalignment, noisy data, model drift, false positives |
| Metrics | anomaly precision/recall, time-window accuracy, false positive rate, engineer acceptance rate |

## Workflow 4: Supplier Liability Check

| Field | Design |
|---|---|
| Trigger | RCA hypothesis implicates supplier, component, material batch, or recurring supplier defect |
| Inputs | Incident, part/component, supplier record, contract metadata, historical quality data |
| Steps | Identify parts involved, traverse supplier relationships, retrieve supplier history, retrieve contract obligations, summarize evidence and uncertainty |
| Parallel Branches | Supplier graph traversal, contract lookup, incident similarity search, inventory impact check |
| Human Checkpoints | Supplier accountability decision always requires human approval |
| Output | Supplier implication packet with evidence, contract references, confidence, and recommended next review owner |
| Failure Modes | Ambiguous part ownership, missing contract, stale supplier record, unsupported blame assignment |
| Metrics | supplier attribution accuracy, contract citation correctness, human approval/rejection rate, dispute rate |

## Workflow 5: Inventory / Replacement Part Check

| Field | Design |
|---|---|
| Trigger | RCA or supplier workflow indicates part replacement, repair, or inventory impact |
| Inputs | Part ID, unit/site, inventory records, lead times, alternate parts, production demand |
| Steps | Query inventory, check replacement compatibility, calculate availability/lead time, flag shortages, prepare recommendation |
| Parallel Branches | Inventory lookup, alternate part lookup, production demand check, supplier lead-time lookup |
| Human Checkpoints | Production changes and replacement actions require human approval |
| Output | Inventory feasibility packet with availability, lead time, alternatives, and risk |
| Failure Modes | Stale inventory, unavailable ERP, mismatched part revisions, incorrect alternate part mapping |
| Metrics | inventory lookup latency, stale inventory rate, recommendation acceptance rate, shortage prediction accuracy |

## Workflow 6: Expert Feedback / RLHF Loop

| Field | Design |
|---|---|
| Trigger | Human confirms, edits, rejects, reassigns, or escalates system output |
| Inputs | Human decision, original evidence packet, hypotheses, route, final outcome, comments |
| Steps | Store audit event, label outcome, update evaluation case candidate, flag knowledge quality issues, queue ranking/retrieval improvement review |
| Parallel Branches | Audit write, eval dataset candidate creation, graph quality flagging, model/routing analytics |
| Human Checkpoints | Feedback affecting production behavior requires review and evaluation gate |
| Output | Versioned feedback record and evaluation candidate |
| Failure Modes | Low-quality feedback, biased feedback, accidental training from bad labels, duplicate labels |
| Metrics | feedback capture rate, confirmed/partial/incorrect distribution, dataset growth, post-feedback regression results |

## Workflow 7: Knowledge Graph Update Loop

| Field | Design |
|---|---|
| Trigger | New/changed incident, SOP, contract, supplier record, inventory update, sensor batch, or expert note |
| Inputs | Source change event, raw source object, metadata, source version |
| Steps | Ingest, validate, normalize, extract entities/edges, deduplicate, attach provenance, update graph/vector indexes, publish snapshot |
| Parallel Branches | Document parsing, entity extraction, embedding, structured normalization, quality checks |
| Human Checkpoints | Required for high-risk contract/safety edges or low-confidence extraction samples |
| Output | Updated knowledge graph, vector index, freshness metadata, and quality report |
| Failure Modes | Extraction error, duplicate entities, stale index, conflicting source systems, failed embedding |
| Metrics | ingestion lag, graph update lag, duplicate rate, extraction confidence, stale evidence rate |

---

# 2. State Machines

## Root Cause Investigation State Machine

```mermaid
stateDiagram-v2
  [*] --> Received
  Received --> EvidenceGathering
  EvidenceGathering --> SpecialistAnalysis
  SpecialistAnalysis --> HypothesisGeneration
  HypothesisGeneration --> EvidenceVerification
  EvidenceVerification --> HumanReview
  HumanReview --> Confirmed
  HumanReview --> Rejected
  HumanReview --> NeedsMoreEvidence
  NeedsMoreEvidence --> EvidenceGathering
  Confirmed --> FeedbackCaptured
  Rejected --> FeedbackCaptured
  FeedbackCaptured --> [*]
```

## Knowledge Graph Update State Machine

```mermaid
stateDiagram-v2
  [*] --> SourceChanged
  SourceChanged --> Ingesting
  Ingesting --> Validating
  Validating --> Extracting
  Extracting --> Deduplicating
  Deduplicating --> Indexing
  Indexing --> QualityCheck
  QualityCheck --> Published
  QualityCheck --> HumanReview
  HumanReview --> Published
  Published --> [*]
```

## Human Approval State Machine

```mermaid
stateDiagram-v2
  [*] --> Queued
  Queued --> InReview
  InReview --> Approved
  InReview --> Rejected
  InReview --> Edited
  InReview --> Escalated
  InReview --> MoreEvidenceRequested
  MoreEvidenceRequested --> Queued
  Approved --> Audited
  Rejected --> Audited
  Edited --> Audited
  Escalated --> Audited
  Audited --> [*]
```

---

# 3. Failure-Mode Table

| Failure Mode | Affected Workflows | Detection | Fallback |
|---|---|---|---|
| Missing incident data | Triage, RCA | Required field validation | Request more data or route to human |
| Stale knowledge graph | RCA, Supplier, SOP, KG update | Freshness threshold | Display warning, reduce confidence, escalate |
| Vector retrieval failure | RCA, SOP, expert notes | Retrieval timeout/error | Graph search, keyword search, human review |
| Sensor data gap | Sensor anomaly, RCA | Completeness checks | Mark unavailable, avoid unsupported claims |
| Contract source unavailable | Supplier liability | Source lookup failure | Block contractual recommendation and escalate |
| Unsupported LLM claim | RCA, reports | Citation verification | Remove claim or send to human |
| Conflicting evidence | RCA, supplier | Contradiction detection | Present conflict and require human decision |
| Human review backlog | HITL workflows | Queue depth/age | Prioritize by risk, tune thresholds, add capacity |
| Feedback poisoning | Feedback loop | Label quality review, drift metrics | Quarantine feedback before learning update |
| Duplicate graph entities | KG update | Deduplication quality checks | Merge review queue and graph reconciliation |

## Phase 4 Design Gates

- Each priority workflow has trigger, inputs, steps, branches, checkpoints, output, failure modes, and metrics.
- Human approval is explicit for consequential decisions.
- State machines define pauses, retries, and feedback loops.
- Failure modes degrade to human review rather than unsafe automation.

