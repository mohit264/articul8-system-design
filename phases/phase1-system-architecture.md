# Phase 1: System Architecture Blueprint

## Project Name

Manufacturing Root Cause Intelligence Platform

## Architecture Intent

This blueprint defines the production architecture for an evidence-backed manufacturing root cause intelligence system. The system gathers operational evidence, builds a manufacturing knowledge layer, generates and ranks root cause hypotheses, explains reasoning with traceable evidence, and prepares decisions for human experts.

The system is designed for deployment inside a customer-controlled AWS VPC. It augments human experts; it does not independently make supplier, contractual, production, regulatory, or safety-critical decisions.

## Phase 1 Architecture Decision

Use a **secure, VPC-contained, modular platform architecture** with clear internal boundaries between ingestion, knowledge construction, retrieval, model orchestration, workflow execution, human approval, evaluation, and audit.

The architecture should start as a modular monolith or tightly governed service cluster depending on deployment scale, but the module boundaries must be drawn as if future service extraction is likely.

## Core Architecture Principles

- Human accountability remains explicit for high-impact decisions.
- Every recommendation must be traceable to source evidence.
- LLMs generate hypotheses and explanations, not unverified facts.
- Deterministic tools and retrieval systems provide grounding.
- Data freshness and source provenance are first-class architecture concerns.
- Model routing is controlled by a model mesh, not scattered across agents.
- Evaluation, observability, security, and audit are platform layers, not optional add-ons.
- The system fails toward slower human review, not faster unsafe automation.

---

# 1. Domain Model and Entity Graph

## Core Domain Entities

| Entity | Description |
|---|---|
| ManufacturingIncident | A quality failure, test failure, anomaly, defect, or production event requiring investigation. |
| VehicleUnit | The manufactured unit involved in an incident or test run. |
| ProductionLine | The line, station, or cell where the event occurred. |
| ManufacturingStep | A discrete step in the production process. |
| QualityCheck | Inspection, validation, or manufacturing control check. |
| SensorRun | Time-series data generated during a test run or production process. |
| SensorSignal | A measured variable such as pressure, voltage, temperature, emissions, torque, or timing. |
| TimeWindow | A bounded interval within a sensor run relevant to an anomaly or hypothesis. |
| RootCauseHypothesis | A candidate explanation for the incident. |
| EvidenceItem | A source-backed fact, retrieved record, document excerpt, graph edge, tool result, or model output. |
| ExpertNote | Human-authored observation or prior expert reasoning. |
| SOP | Standard operating procedure or manufacturing instruction. |
| Supplier | External supplier associated with parts, components, processes, or obligations. |
| ContractObligation | Supplier, warranty, liability, service-level, or replacement obligation. |
| InventoryItem | Replacement part, component stock, or material availability record. |
| Department | Responsible team, function, or queue. |
| HumanDecision | Human confirmation, rejection, edit, escalation, or approval. |
| AuditEvent | Immutable event recording system and human actions. |
| EvaluationCase | Labeled case used to test retrieval, routing, root cause quality, and explanation correctness. |

## Entity Graph Relationships

```mermaid
graph TD
  Incident["ManufacturingIncident"] --> Vehicle["VehicleUnit"]
  Incident --> Line["ProductionLine"]
  Incident --> Step["ManufacturingStep"]
  Incident --> Check["QualityCheck"]
  Incident --> SensorRun["SensorRun"]
  SensorRun --> Signal["SensorSignal"]
  SensorRun --> Window["TimeWindow"]
  Incident --> Hypothesis["RootCauseHypothesis"]
  Hypothesis --> Evidence["EvidenceItem"]
  Evidence --> SOP["SOP"]
  Evidence --> ExpertNote["ExpertNote"]
  Evidence --> Supplier["Supplier"]
  Evidence --> Contract["ContractObligation"]
  Evidence --> Inventory["InventoryItem"]
  Hypothesis --> Department["Department"]
  Department --> Decision["HumanDecision"]
  Decision --> Audit["AuditEvent"]
  Incident --> EvalCase["EvaluationCase"]
```

## Domain Modeling Decisions

- `ManufacturingIncident` is the central aggregate for investigation workflows.
- `RootCauseHypothesis` is never treated as confirmed until linked to a `HumanDecision`.
- `EvidenceItem` separates source-backed facts from generated reasoning.
- `HumanDecision` is a domain entity, not just a UI action.
- `AuditEvent` is append-only and should not be mutated.

---

# 2. Trust Boundary Design

## Trust Zones

| Zone | Boundary | Contents |
|---|---|---|
| Customer Security Perimeter | Customer AWS account and VPC | All customer data, production services, storage, queues, model endpoints, audit logs |
| Application Trust Zone | Private subnets | API services, workflow workers, model mesh, retrieval services, approval services |
| Data Trust Zone | Isolated private subnets | Databases, vector store, graph store, document store, object storage |
| Model Execution Zone | Private compute or managed private endpoints | LLM gateways, embedding models, anomaly models, rerankers, domain models |
| Human Access Zone | Authenticated internal network or VPN | Dashboards, approval queue, admin tools |
| External Integration Zone | Egress-controlled path | Optional model providers, supplier APIs, enterprise systems, notification services |

## Trust Boundary Rules

- Customer proprietary data remains inside the customer VPC unless an explicit approved egress path exists.
- External model calls are disabled by default for sensitive workloads.
- All external integrations pass through controlled egress, logging, and policy enforcement.
- Human approvals require authenticated identity and role-based authorization.
- Tool execution and model calls must be logged as auditable actions.
- No high-risk action crosses from recommendation to execution without human approval.

---

# 3. Data Flow Architecture

## Data Flow Overview

```mermaid
flowchart LR
  Sources["Data Sources"] --> Ingestion["Ingestion Pipelines"]
  Ingestion --> Normalize["Validation + Normalization"]
  Normalize --> Stores["Operational Stores"]
  Stores --> Knowledge["Knowledge Construction"]
  Knowledge --> Retrieval["Retrieval Layer"]
  Retrieval --> Workflow["Investigation Workflow"]
  Workflow --> Approval["Human Approval"]
  Approval --> Audit["Audit + Feedback"]
  Audit --> Evaluation["Evaluation Datasets"]
  Audit --> Knowledge
```

## Data Sources

- Incident management systems
- Manufacturing execution systems
- Quality control systems
- Sensor and test-run time-series systems
- SOP/document repositories
- Supplier management systems
- Contract repositories
- Inventory and ERP systems
- Expert notes and investigation history

## Storage Responsibilities

| Store | Responsibility |
|---|---|
| Relational Store | Incidents, decisions, workflow state, users, roles, audit metadata |
| Object Store | Raw documents, images, PDFs, tables, graph artifacts, source snapshots |
| Vector Store | Semantic retrieval over documents, notes, incident narratives, SOPs, and code-like procedures |
| Graph Store | Entity relationships, supplier links, process dependencies, incident similarities |
| Time-Series Store | Sensor runs, signal windows, anomaly intervals, test records |
| Cache / Queue Store | Short-lived workflow state, idempotency keys, job queues, rate limits |

## Data Flow Decisions

- Raw source snapshots are retained for provenance.
- Normalized records must keep source IDs and ingestion timestamps.
- Derived knowledge graph entities must reference source evidence.
- Retrieval results must carry source citations and freshness metadata.
- Data pipelines must be idempotent and rerunnable.

---

# 4. Workflow Architecture

## Primary Workflow: Manufacturing Incident Investigation

```mermaid
stateDiagram-v2
  [*] --> IncidentReceived
  IncidentReceived --> EvidenceGathering
  EvidenceGathering --> Retrieval
  Retrieval --> HypothesisGeneration
  HypothesisGeneration --> Ranking
  Ranking --> EvidenceVerification
  EvidenceVerification --> Routing
  Routing --> HumanReview
  HumanReview --> Confirmed
  HumanReview --> Rejected
  HumanReview --> NeedsMoreEvidence
  NeedsMoreEvidence --> EvidenceGathering
  Confirmed --> AuditAndFeedback
  Rejected --> AuditAndFeedback
  AuditAndFeedback --> [*]
```

## Workflow Components

| Component | Responsibility |
|---|---|
| Intake Handler | Receives incident trigger and creates investigation job |
| Evidence Gatherer | Fetches related records from approved sources |
| Retrieval Planner | Decides which stores and tools to query |
| Knowledge Retriever | Retrieves graph, vector, document, and time-series evidence |
| Hypothesis Generator | Produces candidate causes using grounded context |
| Hypothesis Ranker | Scores candidates by confidence, evidence strength, similarity, and risk |
| Evidence Verifier | Checks citations, source freshness, and claim support |
| Router | Sends incident packet to responsible human queue |
| Human Approval Service | Captures confirmation, edits, rejection, escalation, and approvals |
| Feedback Writer | Stores outcome for audit, evaluation, and future learning |

## Workflow Gate Rules

- No hypothesis advances without linked evidence.
- No critical or high-risk case bypasses human review.
- Conflicting model/tool outputs trigger human escalation.
- Missing required sources trigger `NeedsMoreEvidence` or human review.
- Retries must be idempotent and must not duplicate audit events or external actions.

---

# 5. Human Approval Architecture

## Approval Levels

| Decision Type | AI Allowed? | Human Required? |
|---|---:|---:|
| Gather evidence | Yes | No |
| Retrieve related knowledge | Yes | No |
| Generate hypotheses | Yes | No |
| Rank hypotheses | Yes | No |
| Route low-risk incidents | Yes | Audit or review |
| Confirm final root cause | No | Yes |
| Approve supplier action | No | Yes |
| Approve production change | No | Yes |
| Approve contractual decision | No | Yes |
| Approve safety-critical outcome | No | Yes |

## Human Review Packet

Every review packet should include:

- Incident summary
- Affected vehicle/unit/process/line
- Ranked hypotheses
- Evidence table with citations and source freshness
- Sensor windows and anomaly explanations
- Supplier/contract/inventory implications
- Confidence and uncertainty indicators
- Recommended routing and responsible department
- Model/tool trace summary
- Required approvals
- Human decision controls

## Feedback Outcomes

Humans can:

- Confirm root cause
- Reject hypothesis
- Edit explanation
- Request more evidence
- Reassign department
- Escalate risk level
- Approve or deny follow-up actions
- Mark evidence as stale, irrelevant, or incorrect

---

# 6. Knowledge Graph Architecture

## Knowledge Graph Purpose

The knowledge graph connects incidents, manufacturing steps, suppliers, parts, SOPs, contracts, sensor anomalies, inventory items, expert notes, and historical outcomes. It supports explainable retrieval and helps discover non-obvious relationships that pure keyword or vector search would miss.

## Knowledge Graph Layers

| Layer | Description |
|---|---|
| Source Layer | Raw documents, records, tables, images, sensor windows |
| Extraction Layer | Entities, attributes, relationships, descriptions, metadata |
| Canonical Entity Layer | Deduplicated domain entities with stable IDs |
| Relationship Layer | Links between incidents, steps, suppliers, parts, symptoms, causes, and obligations |
| Evidence Layer | Source-backed edges and citations |
| Reasoning Layer | Graph traversal, similarity, dependency chains, causal candidates |

## Graph Construction Pipeline

1. Ingest raw source data.
2. Parse documents, tables, images, and structured records.
3. Extract candidate entities and relationships.
4. Normalize and deduplicate entities.
5. Attach provenance and confidence to every edge.
6. Link entities to vector chunks and source documents.
7. Validate graph quality with sampling and human review.
8. Publish graph snapshot for retrieval.

## Graph Design Rules

- Every entity and edge must carry provenance.
- Generated descriptions are useful, but not authoritative unless source-backed.
- Contractual and safety relationships require stricter validation.
- Graph updates should be versioned.
- Stale graph data must be visible to downstream reasoning.

---

# 7. Model Mesh Architecture

## Model Mesh Purpose

The model mesh routes each task to the right reasoning or analysis capability: LLMs, embedding models, rerankers, graph queries, anomaly models, deterministic rules, or customer-specific models.

## Model Mesh Components

```mermaid
flowchart TD
  Request["Investigation Task"] --> Router["Model Mesh Router"]
  Router --> Policy["Policy + Risk Gate"]
  Policy --> LLM["LLM Reasoning Models"]
  Policy --> Embed["Embedding Models"]
  Policy --> Rerank["Rerankers"]
  Policy --> Graph["Graph Query Tools"]
  Policy --> TimeSeries["Anomaly / Time-Series Models"]
  Policy --> Rules["Deterministic Rules"]
  Policy --> CustomerModels["Customer ML Models"]
  LLM --> Scorer["LLM IQ / Evaluation Scorer"]
  TimeSeries --> Scorer
  Graph --> Scorer
  Rules --> Scorer
  CustomerModels --> Scorer
  Scorer --> Result["Grounded Result"]
```

## Routing Decisions

| Task | Preferred Capability |
|---|---|
| Incident classification | Deterministic rules or trained classifier |
| Similar incident retrieval | Vector search + graph traversal |
| Sensor spike detection | Time-series/anomaly model |
| Supplier obligation lookup | Graph query + contract retrieval |
| Hypothesis generation | LLM with grounded context |
| Hypothesis ranking | Hybrid score: retrieval evidence, historical outcomes, model confidence, risk |
| Explanation generation | LLM with citation constraints |
| Evidence verification | Deterministic citation checker + LLM verifier |

## Model Mesh Rules

- Model choices must be logged per span.
- High-risk outputs require stricter model and evidence gates.
- Cheap deterministic methods should run before expensive LLM reasoning when possible.
- The router must support customer-specific model registration.
- Model outputs are not evidence unless tied to source data or validated tools.

---

# 8. Evaluation Architecture

## Evaluation Goals

The evaluation system ensures that the platform improves root cause investigation without increasing unsafe automation, unsupported reasoning, hallucination, or routing errors.

## Three-Level Evaluation

| Level | What It Tests |
|---|---|
| Component Evaluation | Retrieval quality, graph extraction, anomaly detection, citation validity, routing classification |
| Integration Evaluation | End-to-end incident packet quality, hypothesis ranking, explanation correctness |
| Production Evaluation | Human confirmation rate, time-to-root-cause, rework reduction, escalation rate, yield impact |

## Golden Dataset

The golden dataset should include:

- Historical incidents with confirmed root causes
- Known sensor anomalies and relevant time windows
- Supplier responsibility examples
- SOP lookup examples
- Contractual obligation examples
- Cases with insufficient evidence
- Cases where similar symptoms had different causes
- Safety-critical examples requiring escalation

## Core Metrics

- Root cause hypothesis recall
- Top-1 and top-3 root cause ranking accuracy
- Citation correctness
- Unsupported-claim rate
- Routing accuracy
- Human confirmation rate
- Human rejection/edit rate
- Time-to-root-cause
- Escalation rate
- Evidence freshness failure rate
- Cost per investigation
- p95 and p99 investigation latency

## Evaluation Gates

- No prompt, model, retrieval, or graph extraction change deploys without regression evaluation.
- LLM-as-judge scoring must be calibrated against human-labeled examples.
- High-risk slices must be reported separately, not hidden in average scores.
- Human feedback updates evaluation datasets before changing ranking behavior.

---

# 9. Security Architecture

## Security Goals

- Protect customer proprietary manufacturing data.
- Prevent unauthorized access to incidents, contracts, supplier data, and safety decisions.
- Prevent prompt injection and tool abuse.
- Maintain immutable auditability of AI and human actions.
- Keep model and data access within customer-approved boundaries.

## Security Controls

| Control | Design |
|---|---|
| Identity | Enterprise SSO / IAM federation |
| Authorization | RBAC by role, site, department, data class, and action type |
| Network Isolation | Private subnets, security groups, no public database exposure |
| Data Encryption | Encryption in transit and at rest |
| Secrets | Managed secrets store with rotation |
| Egress Control | Explicit allowlist for external APIs/model providers |
| Audit | Append-only audit log for data access, model calls, tool calls, approvals |
| Prompt Injection Defense | Treat all retrieved documents and incident text as untrusted data |
| Tool Authorization | Capability grants per agent/workflow |
| Data Residency | Customer-controlled storage region and retention policy |

## AI-Specific Threats

| Threat | Mitigation |
|---|---|
| Prompt injection from documents or notes | Instruction hierarchy, content sanitization, retrieval isolation, output verification |
| Data leakage to external models | Private endpoints, local models, redaction, egress policy |
| Unsupported model claims | Citation requirement and verification gate |
| Tool misuse | Tool registry, scoped credentials, approval gates |
| Feedback poisoning | Separate feedback capture from learning updates; review before model behavior changes |
| Cross-tenant leakage | Customer VPC isolation and tenant-scoped indexes |

---

# 10. Deployment Architecture Inside Customer VPC

## AWS VPC Deployment View

```mermaid
flowchart TD
  subgraph VPC["Customer AWS VPC"]
    subgraph Public["Public / Controlled Access"]
      ALB["Internal or Private ALB"]
      VPN["VPN / PrivateLink / Corporate Network"]
    end

    subgraph App["Private App Subnets"]
      API["API Service"]
      Workflow["Workflow Workers"]
      ModelMesh["Model Mesh Router"]
      HITL["Human Approval Service"]
      Eval["Evaluation Service"]
    end

    subgraph Data["Private Data Subnets"]
      RDB["Relational DB"]
      GraphDB["Graph DB"]
      VectorDB["Vector DB"]
      TSDB["Time-Series Store"]
      ObjectStore["Object Storage"]
      Cache["Queue / Cache"]
    end

    subgraph Model["Private Model Subnets"]
      LLMGateway["LLM Gateway"]
      Embeddings["Embedding Service"]
      Anomaly["Anomaly Models"]
      CustomerML["Customer ML Models"]
    end

    subgraph Ops["Security + Ops"]
      Secrets["Secrets Manager"]
      Logs["Logs / Traces / Metrics"]
      Audit["Immutable Audit Store"]
      IAM["IAM / SSO"]
    end
  end

  VPN --> ALB
  ALB --> API
  API --> Workflow
  Workflow --> ModelMesh
  Workflow --> HITL
  ModelMesh --> LLMGateway
  ModelMesh --> Embeddings
  ModelMesh --> Anomaly
  ModelMesh --> CustomerML
  Workflow --> RDB
  Workflow --> GraphDB
  Workflow --> VectorDB
  Workflow --> TSDB
  Workflow --> ObjectStore
  Workflow --> Cache
  API --> Logs
  Workflow --> Logs
  HITL --> Audit
  ModelMesh --> Audit
```

## Deployment Components

| Component | Deployment Notes |
|---|---|
| API Service | Private application endpoint for dashboards, integrations, and workflow triggers |
| Workflow Workers | Run investigation workflows asynchronously |
| Model Mesh Router | Central routing layer for model/tool selection |
| Ingestion Workers | Batch and streaming ingestion of records, documents, and sensor data |
| Knowledge Graph Builder | Offline/nearline graph extraction and update pipeline |
| Retrieval Service | Unified access to vector, graph, document, and time-series evidence |
| Human Approval Service | Review queues, approvals, edits, escalations |
| Evaluation Service | Golden dataset runs, regression gates, slice metrics |
| Observability Stack | Traces, metrics, logs, model-call spans, cost attribution |
| Audit Store | Immutable record of AI and human actions |

## Deployment Decisions

- All core data stores run in private subnets.
- Human access occurs through authenticated private network paths.
- External model/API egress is disabled unless explicitly approved.
- Each workflow step emits traces with latency, cost, model, tool, and evidence metadata.
- Infrastructure must support customer-specific model endpoints and data residency requirements.

---

# Phase 1 Design Gates

Phase 1 is complete when:

- Architecture style is chosen and justified.
- Domain model and entity graph are defined.
- Trust boundaries are explicit.
- Data flow is documented from source to decision feedback.
- Primary workflow architecture is defined.
- Human approval boundaries are explicit.
- Knowledge graph architecture is defined.
- Model mesh architecture is defined.
- Evaluation architecture is defined.
- Security architecture is defined.
- Customer VPC deployment architecture is defined.
- Future ADRs are identified for unresolved load-bearing decisions.

## Required ADRs After Phase 1

- ADR-001: Orchestration Engine
- ADR-002: Architecture Style and Module Boundaries
- ADR-003: Knowledge Graph and Retrieval Architecture
- ADR-004: Model Mesh Routing Strategy
- ADR-005: Human Approval and Escalation Policy
- ADR-006: Customer VPC Deployment Model
- ADR-007: Evaluation and Golden Dataset Strategy
- ADR-008: Security, Trust Boundary, and Egress Policy

## Open Decisions

- Whether incident routing may be automatic for low-risk cases or always human-approved.
- Which graph database and vector database should be used.
- Whether LLM execution is fully private, external-provider based, or hybrid.
- Whether workflow orchestration should use LangGraph, Temporal, AWS Step Functions, or another engine.
- Whether the initial deployment is a modular monolith, service cluster, or phased hybrid.
- How strict the first production evidence threshold should be for high-risk recommendations.

## Phase 1 Summary

The production architecture is a secure, evidence-grounded, human-approved intelligence platform deployed inside the customer VPC. It combines structured operational data, multimodal documents, time-series signals, knowledge graph reasoning, vector retrieval, deterministic tools, domain models, and LLM-based explanation to prepare root cause decisions for human experts.

The core architectural constraint remains unchanged from Phase 0: the AI prepares evidence and recommendations; humans make consequential decisions.
