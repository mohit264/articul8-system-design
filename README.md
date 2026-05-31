# Manufacturing Root Cause Intelligence Platform

## Design Package

This repository contains the system design artifacts for a production-grade manufacturing root cause intelligence platform inspired by the Articul8 automotive manufacturing case study.

The platform is designed to preserve expert knowledge, reduce root-cause investigation time, improve manufacturing yield, and reduce rework loops while keeping every recommendation traceable to evidence.

The core design principle is:

> AI prepares the evidence, hypotheses, rankings, explanations, and routing. Humans make consequential decisions.

---

# Artifact Map

## Phase 0: Cognitive Design

File: `phase-0-cognitive-design.md`

Defines what the system is allowed to think about and what it must not decide autonomously.

Key outputs:

- Cognitive job
- Role of AI
- Role of humans
- Human-in-the-loop level
- Autonomy boundaries
- Success definition
- Evidence standard
- Initial failure modes

Primary decision:

The system is an evidence-backed decision preparation platform. It may recommend, rank, explain, and route, but it must not independently confirm root cause, approve supplier actions, change production processes, make contractual decisions, or make safety-critical judgments.

## Phase 1: System Architecture Blueprint

File: `phase1-system-architecture.md`

Defines the production architecture views for the platform.

Key outputs:

- Domain model and entity graph
- Trust boundary design
- Data flow architecture
- Workflow architecture
- Human approval architecture
- Knowledge graph architecture
- Model mesh architecture
- Evaluation architecture
- Security architecture
- Deployment architecture inside customer VPC

Primary decision:

Use a secure, VPC-contained modular platform architecture with clear boundaries between ingestion, knowledge construction, retrieval, model orchestration, workflow execution, human approval, evaluation, audit, and security.

## Phase 2: Data and Knowledge Architecture

File: `phase2-knowledge-layer.md`

Defines the trusted manufacturing knowledge layer.

Key outputs:

- Data source map
- Entity model
- Knowledge graph schema
- Hybrid retrieval strategy
- Freshness and update plan

Primary decision:

Use a polyglot knowledge layer combining graph, vector, document/object, relational, time-series, and cache/queue stores. Recommendations must trace back to source evidence.

## Phase 3: Intelligence and Agent Design

File: `phase3-intelligence-agent-design.md`

Defines how reasoning is decomposed across agents, deterministic rules, graph traversal, classical ML, and LLMs.

Key outputs:

- Agent role table
- Agent contracts
- Orchestration topology
- Model routing table

Primary decision:

Use specialized agents coordinated by a workflow orchestrator and governed by a hybrid model mesh. Use deterministic tools where correctness must be repeatable, ML for patterns, graph traversal for relationships, and LLMs for grounded reasoning and explanation.

## Phase 4: Workflow Design

File: `phase4-workflow-design.md`

Defines the real operational workflows the system must support.

Priority workflows:

- Manufacturing incident triage
- Root cause investigation
- Emission/sensor anomaly investigation
- Supplier liability check
- Inventory/replacement part check
- Expert feedback / RLHF loop
- Knowledge graph update loop

Key outputs:

- Workflow specs
- State machines
- Failure-mode table

Primary decision:

All consequential workflows must degrade toward human review when evidence is missing, stale, contradictory, or high-risk.

## Phase 5: Evaluation and Quality Assurance

File: `phase5-evaluation-quality.md`

Defines how the platform prevents demo-quality behavior from reaching production.

Key outputs:

- Evaluation plan
- Golden dataset schema
- Metrics for precision, recall, time-to-root-cause, citation correctness, and escalation rate

Primary decision:

Evaluation is a production architecture component, not a one-time test script. Prompt, model, retrieval, graph, and routing changes must pass regression checks before deployment.

## Phase 6: Security, Governance, and Deployment

File: `phase6-security-governance-deployment.md`

Defines enterprise security, access control, auditability, and deployment boundaries.

Key outputs:

- Threat model
- Trust boundaries
- RBAC model
- Audit requirements
- Deployment topology

Primary decision:

Customer data stays inside the customer AWS VPC by default. External model/API egress must be explicitly approved, logged, policy-controlled, and redacted where required.

## Phase 7: Observability, Reliability, and Cost Control

File: `phase7-observability-reliability-cost.md`

Defines how the system runs safely in production.

Key outputs:

- Observability plan
- Cost model
- Reliability checklist
- Rollback and degradation modes

Primary decision:

The system should become slower or more human-reviewed under failure, not faster and less trustworthy.

---

# Architecture Decision Records

The ADRs capture the load-bearing decisions behind the design.

## ADR-001: Orchestration Engine

File: `ADR-001-orchestration-engine.md`

Decision:

Use LangGraph initially, wrapped behind an internal `WorkflowEngine` interface so Temporal or AWS Step Functions can replace it later if durability, scale, or customer requirements demand it.

## ADR-002: Architecture Style

File: `ADR-002-architecture-style.md`

Decision:

Use a modular platform architecture, beginning as a modular monolith or tightly governed service cluster depending on deployment scale.

## ADR-003: Knowledge Layer

File: `ADR-003-knowledge-layer.md`

Decision:

Use a polyglot knowledge layer: graph DB, vector DB, document/object store, relational DB, time-series store, and cache/queue store.

## ADR-004: Model Mesh Routing

File: `ADR-004-model-mesh-routing.md`

Decision:

Use a hybrid model mesh router: deterministic policy and rules first, learned or LLM-assisted routing only where flexibility is needed and risk is acceptable.

## ADR-005: Human-in-the-Loop Policy

File: `ADR-005-human-in-the-loop.md`

Decision:

Use the "Human Makes Decision, System Prepares Context" HITL model.

## ADR-006: Deployment Boundary

File: `ADR-006-deployment-boundary.md`

Decision:

Deploy inside the customer AWS VPC by default, with optional hybrid or air-gapped variants for stricter environments.

---

# Recommended Reading Order

Read the artifacts in this order:

1. `phase-0-cognitive-design.md`
2. `phase1-system-architecture.md`
3. `ADR-001-orchestration-engine.md`
4. `ADR-002-architecture-style.md`
5. `ADR-003-knowledge-layer.md`
6. `ADR-004-model-mesh-routing.md`
7. `ADR-005-human-in-the-loop.md`
8. `ADR-006-deployment-boundary.md`
9. `phase2-knowledge-layer.md`
10. `phase3-intelligence-agent-design.md`
11. `phase4-workflow-design.md`
12. `phase5-evaluation-quality.md`
13. `phase6-security-governance-deployment.md`
14. `phase7-observability-reliability-cost.md`

---

# Current Locked Decisions

- The AI system is advisory and preparatory, not independently authoritative.
- Humans confirm final root cause and approve supplier, production, contractual, and safety-critical outcomes.
- Recommendations must be evidence-backed and citation-traceable.
- The platform is designed for customer VPC deployment by default.
- The knowledge layer is polyglot, not a single database.
- Retrieval is hybrid: graph plus vector plus structured/document/time-series lookup.
- The model mesh is hybrid, with deterministic controls before LLM reasoning.
- Evaluation, observability, security, audit, and cost attribution are core architecture layers.

---

# Open Decisions

These decisions remain intentionally open until implementation or customer constraints make them concrete:

- Exact graph database selection
- Exact vector database selection
- Exact time-series storage technology
- Whether initial deployment is one modular service, multiple services, or a phased hybrid
- Whether external LLM providers are permitted for any workload
- Which model family is used for private LLM execution
- Initial evidence threshold for high-risk recommendations
- Initial escalation thresholds by risk class
- Golden dataset size for first production release
- Customer-specific compliance and data residency requirements

---

# Phase Gate Summary

The design is ready to move toward implementation planning when:

- Phase 0 autonomy boundaries are accepted.
- Phase 1 architecture blueprint is accepted.
- ADRs 001-006 are accepted or revised.
- Phase 2 knowledge sources and graph schema are validated with domain experts.
- Phase 3 agent contracts and model routing are agreed.
- Phase 4 workflows match real plant operations.
- Phase 5 evaluation plan has expert-labeled golden dataset ownership.
- Phase 6 security model is approved by customer/security stakeholders.
- Phase 7 operating targets are accepted by engineering and business owners.

---

# System Summary

The Manufacturing Root Cause Intelligence Platform is a production-grade AI architecture for manufacturing incident investigation. It combines structured production data, time-series machine data, multimodal documents, supplier and contract context, inventory records, historical incidents, and expert knowledge into a trusted knowledge layer.

Specialized agents and a model mesh use that knowledge layer to prepare root cause hypotheses, rank likely causes, explain evidence, and route work to the right humans. Evaluation, security, observability, audit, reliability, and human approval are built into the architecture from the beginning.

The platform's promise is not autonomous manufacturing control. Its promise is better human decision-making at production speed.
