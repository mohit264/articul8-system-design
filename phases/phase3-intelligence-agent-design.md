# Phase 3: Intelligence and Agent Design

## Project Name

Manufacturing Root Cause Intelligence Platform

## Phase 3 Outcome

This phase defines how intelligence is decomposed across deterministic logic, graph traversal, classical ML, LLM reasoning, specialized agents, and human approval.

The design goal is to use the simplest reliable capability for each task: rules where answers must be exact, ML where patterns must be detected, graph traversal where relationships matter, and LLMs where grounded reasoning and explanation are needed.

## Core Decision

Use a specialized multi-agent architecture coordinated by a workflow orchestrator and governed by a hybrid model mesh.

Agents do not make final consequential decisions. They prepare evidence, hypotheses, explanations, and routing recommendations for human review.

---

# 1. Agent Role Table

| Agent | Primary Role | Inputs | Outputs | Uses | Human Approval Needed |
|---|---|---|---|---|---|
| Orchestrator | Coordinates investigation workflow and state transitions | Incident, workflow state, risk level | Evidence packet, agent tasks, final review packet | Workflow engine, policy gates | For final decision only |
| RCA Agent | Generates and ranks root cause hypotheses | Incident summary, evidence packet, similar cases, sensor findings | Ranked root cause hypotheses with evidence | LLM, graph, vector retrieval, historical cases | Root cause confirmation required |
| Knowledge Agent | Retrieves and validates relevant manufacturing knowledge | Query, incident context, entity references | SOPs, expert notes, similar incidents, graph paths | Graph traversal, vector search, document lookup | Not normally |
| Analytics Agent | Detects anomalies and analyzes machine/sensor patterns | Sensor runs, time windows, quality thresholds | Anomaly windows, correlated variables, risk signals | Classical ML, time-series tools, deterministic checks | Required if safety/production impact |
| Supplier Agent | Determines possible supplier/component involvement | Incident, part, supplier, historical defects | Supplier involvement candidates and evidence | Graph traversal, supplier records, rules | Supplier action approval required |
| Contract Agent | Retrieves obligations and contractual implications | Supplier, part, incident, contract metadata | Relevant clauses, obligation summary, risk flags | Contract retrieval, rules, LLM summary | Contractual decision approval required |
| Inventory Agent | Checks replacement part availability and operational feasibility | Part IDs, location, production need | Inventory status, lead time, alternatives | ERP/inventory API, deterministic rules | Production action approval required |
| Evidence Verifier | Checks whether claims are supported by cited evidence | Hypotheses, explanation, citations | Supported/unsupported/contradicted claim report | Citation checker, graph validation, LLM verifier | Escalates unsupported high-risk claims |
| Routing Agent | Recommends responsible team or review queue | Incident class, entities, risk, department map | Routing recommendation and confidence | Rules, classifier, graph | Optional for low risk; required for high risk |

## Agent Design Rules

- Keep agents specialized.
- Prefer 5-10 agents per orchestrator; beyond that, add hierarchy or split workflows.
- Agents must consume and produce structured contracts.
- Agents cannot directly execute supplier, production, contractual, or safety actions.
- Every agent output must include confidence, evidence references, and uncertainty.
- Agents should call tools through the model mesh/tool registry, not through ad hoc integrations.

---

# 2. Agent Contracts

## Common Agent Input

```yaml
agent_input:
  workflow_id: string
  incident_id: string
  task_id: string
  risk_level: low | medium | high | critical
  incident_context:
    summary: string
    unit_id: string
    line_id: string
    station_id: string
    timestamp: string
  evidence_packet:
    evidence_items: list
    graph_paths: list
    retrieved_documents: list
    sensor_windows: list
  constraints:
    allowed_tools: list
    max_latency_ms: integer
    max_cost_usd: number
    data_access_scope: list
  output_schema: string
```

## Common Agent Output

```yaml
agent_output:
  workflow_id: string
  task_id: string
  agent_name: string
  status: success | partial | failed | escalated
  findings: list
  confidence: number
  evidence_refs: list
  unsupported_claims: list
  contradictions: list
  uncertainty_notes: string
  recommended_next_action: string
  human_review_required: boolean
  trace:
    model_used: string
    tools_used: list
    latency_ms: integer
    cost_usd: number
```

## Root Cause Hypothesis Contract

```yaml
root_cause_hypothesis:
  hypothesis_id: string
  incident_id: string
  title: string
  explanation: string
  rank: integer
  confidence: number
  supporting_evidence: list
  contradicting_evidence: list
  related_entities: list
  affected_process_steps: list
  supplier_implications: list
  safety_implications: list
  required_human_approval: boolean
```

## Evidence Contract

```yaml
evidence_item:
  evidence_id: string
  source_id: string
  source_type: incident | sop | contract | sensor | supplier | inventory | expert_note | graph_edge
  citation: string
  freshness_timestamp: string
  access_label: string
  retrieval_method: graph | vector | structured | timeseries | document
  relationship_to_claim: supports | contradicts | contextualizes
  confidence: number
```

---

# 3. Orchestration Topology

## Recommended Topology

Use an **orchestrator-worker topology** with parallel specialist branches and a verification gate before human review.

```mermaid
flowchart TD
  Incident["Incident Trigger"] --> Orchestrator["Workflow Orchestrator"]
  Orchestrator --> Gather["Evidence Gathering"]
  Gather --> Parallel["Parallel Specialist Analysis"]
  Parallel --> Knowledge["Knowledge Agent"]
  Parallel --> Analytics["Analytics Agent"]
  Parallel --> Supplier["Supplier Agent"]
  Parallel --> Contract["Contract Agent"]
  Parallel --> Inventory["Inventory Agent"]
  Knowledge --> RCA["RCA Agent"]
  Analytics --> RCA
  Supplier --> RCA
  Contract --> RCA
  Inventory --> RCA
  RCA --> Verify["Evidence Verifier"]
  Verify --> Route["Routing Agent"]
  Route --> Human["Human Review Queue"]
```

## Topology Rules

- Evidence gathering runs first so downstream agents are grounded.
- Knowledge, analytics, supplier, contract, and inventory work can run in parallel when inputs are available.
- RCA synthesis waits for specialist evidence.
- Evidence verification runs before routing to humans.
- Human review is the final gate for consequential decisions.
- Every branch has timeout, retry, and partial-result handling.

---

# 4. Model Routing Table

| Task | Primary Method | Secondary/Fallback | Notes |
|---|---|---|---|
| Incident classification | Deterministic rules or trained classifier | LLM classification with schema | Use rules where taxonomy is stable |
| Supplier lookup | Graph traversal / structured query | Human review if ambiguous | Must be deterministic and auditable |
| Contract clause retrieval | Document retrieval + structured metadata | LLM summary after retrieval | LLM cannot invent obligations |
| Inventory check | ERP/inventory API | Human review if stale or unavailable | Do not cache real-time stock as truth |
| SOP retrieval | Vector + keyword + metadata filter | Graph link from process step | Must cite exact SOP version |
| Similar incident retrieval | Vector search + graph similarity | Keyword search | Similarity is candidate evidence, not proof |
| Sensor anomaly detection | Classical ML / statistical methods | Human analyst review | LLM explains results, does not detect raw anomaly alone |
| Failure risk scoring | Classical ML | Rules fallback | Calibrate and monitor drift |
| Root cause hypothesis generation | LLM with evidence packet | Human expert if insufficient evidence | Requires citations and uncertainty |
| Hypothesis ranking | Hybrid score: evidence, history, model confidence, risk | Human ranking | Ranking logic must be versioned |
| RCA report generation | LLM with citation constraints | Template-based summary | No uncited factual claims |
| Routing recommendation | Rules + classifier + graph | Human triage | Auto-route only low-risk if permitted |
| Evidence verification | Citation checker + graph validation + LLM verifier | Human review | Blocks unsupported high-risk claims |

## Phase 3 Design Gates

- Each agent has a single clear responsibility.
- Agent inputs and outputs are structured.
- Model routing chooses deterministic tools before LLMs where correctness requires repeatability.
- Human approval boundaries are preserved.
- Orchestration topology has explicit parallel branches, verification, and human review.
- Every model call is traceable by task, version, cost, latency, and evidence.

