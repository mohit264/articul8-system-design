# Phase 0: Cognitive Design

## Project Name

Manufacturing Root Cause Intelligence Platform

## One-Sentence System Story

The system prepares evidence-backed root cause investigations for manufacturing incidents so human experts can make faster, better, and more traceable operational decisions.

## Cognitive Job

The system's core cognitive job is to gather evidence, retrieve relevant manufacturing knowledge, generate plausible root cause hypotheses, rank those hypotheses, explain the reasoning behind them, and route incidents to the most appropriate human owners.

It does not make final operational, contractual, supplier, production, or safety-critical decisions. The system prepares the case; humans decide.

## Role of AI

- Gather evidence from incident records, sensor data, SOPs, supplier records, contracts, inventory data, expert notes, and historical cases.
- Retrieve relevant knowledge from structured databases, document stores, vector indexes, and knowledge graph relationships.
- Generate root cause hypotheses grounded in available evidence.
- Rank likely causes by confidence, evidence strength, historical similarity, operational impact, and uncertainty.
- Explain reasoning with traceable evidence, citations, source records, and model/tool outputs.
- Route incidents to the likely responsible department, expert, or review queue.

## Role of Humans

- Confirm the final root cause.
- Approve supplier actions.
- Approve production-line changes.
- Approve contractual or liability-related decisions.
- Approve safety-critical outcomes.
- Correct, reject, or refine AI-generated hypotheses.
- Provide feedback that improves future evaluations, routing, and knowledge quality.

## Human-in-the-Loop Level

This system uses the **Human Makes Decision, System Prepares Context** level of the Human-in-the-Loop spectrum.

The AI may prepare evidence, propose hypotheses, rank options, and recommend routing. Humans remain accountable for consequential decisions.

## Autonomy Boundary

The system may:

- Read and correlate approved manufacturing, operational, supplier, contract, inventory, and expert-knowledge data.
- Generate hypotheses and confidence-ranked recommendations.
- Produce evidence packets for human review.
- Route incidents to review queues or responsible teams.
- Record human feedback and decision outcomes.

The system must not:

- Declare a final root cause without human confirmation.
- Execute supplier actions without approval.
- Change production processes without approval.
- Make contractual, liability, regulatory, or safety-critical decisions.
- Hide uncertainty or present unsupported hypotheses as fact.
- Use uncited/generated claims as evidence.

## Definition of Success

Success means preserving expert knowledge, reducing root-cause investigation time, increasing manufacturing yield, and reducing rework loops while ensuring every recommendation is traceable to evidence.

The system is successful only if it improves investigation quality without weakening human accountability.

## Primary Users

- Manufacturing quality engineers
- Root cause analysis experts
- Plant operations teams
- Supplier quality teams
- Production managers
- Safety and compliance reviewers
- Knowledge management and process improvement teams

## Primary Workflow

The initial design centers on manufacturing incident root-cause investigation.

1. A manufacturing incident or failed quality check is recorded.
2. The system gathers related incident, sensor, supplier, SOP, inventory, contract, and historical data.
3. The system retrieves relevant prior cases and knowledge graph relationships.
4. The system generates candidate root cause hypotheses.
5. The system ranks hypotheses and explains supporting evidence.
6. The system routes the case to the appropriate human reviewer or team.
7. A human confirms, rejects, or modifies the root cause.
8. The decision and feedback are stored for audit, evaluation, and future improvement.

## Evidence Standard

Every recommendation must be traceable to source evidence.

Acceptable evidence may include:

- Incident records
- Manufacturing test and sensor time windows
- Historical incident patterns
- Expert notes
- Standard operating procedures
- Supplier records
- Contractual obligations
- Inventory records
- Knowledge graph relationships
- Retrieved source documents
- Deterministic model outputs
- Tool execution results

Unsupported claims must be labeled as hypotheses or omitted.

## Risk Levels

| Risk Level | Description | Required Human Involvement |
|---|---|---|
| Low | Informational routing or low-impact similarity finding | Human can audit later |
| Medium | Root cause recommendation with operational relevance | Human confirms before closure |
| High | Production impact, supplier action, or significant rework implication | Human approval required |
| Critical | Safety, contractual, regulatory, or liability-related consequence | Human approval required before any action |

## Failure Tolerance

The system should fail toward slower human review, not fast incorrect automation.

If evidence is incomplete, retrieval confidence is low, model outputs conflict, or safety/contractual implications are detected, the case must be escalated to a human with uncertainty clearly displayed.

## Key Failure Modes

### Unsupported Root Cause Hypothesis

The system proposes a plausible cause without sufficient evidence.

Mitigation:

- Require citations for every factual claim.
- Separate evidence from inference.
- Mark low-evidence hypotheses as uncertain.
- Escalate to human review before closure.

### Incorrect Incident Routing

The system routes the incident to the wrong team or department.

Mitigation:

- Track routing confidence.
- Allow humans to reassign with reason codes.
- Feed reassignment data into evaluation.
- Monitor routing accuracy by department and incident class.

### Knowledge Graph Staleness

The system reasons over outdated supplier, SOP, inventory, or incident data.

Mitigation:

- Track source freshness.
- Display freshness metadata.
- Block high-risk recommendations when required sources are stale.
- Re-run ingestion and reconciliation pipelines on a defined cadence.

### Sensor or Data Quality Problems

The system draws conclusions from missing, noisy, or misaligned sensor data.

Mitigation:

- Validate sensor coverage and time-window alignment.
- Surface missing-data warnings.
- Use deterministic anomaly checks before LLM explanation.
- Escalate cases with insufficient quantitative evidence.

### Human Bottleneck

The review queue grows faster than experts can handle it.

Mitigation:

- Track escalation rate and queue age.
- Prioritize by risk, production impact, and time sensitivity.
- Tune thresholds based on measured queue capacity.
- Preserve expert attention for high-risk and ambiguous cases.

### Feedback Loop Poisoning

Incorrect human feedback or biased historical patterns degrade future recommendations.

Mitigation:

- Separate audit logging from model-learning updates.
- Require minimum sample sizes before changing ranking behavior.
- Review feedback quality periodically.
- Keep evaluation datasets versioned and inspectable.

## Design Gates

Phase 0 is complete when:

- The cognitive job is written down.
- The autonomy level is explicit.
- Human decision boundaries are explicit.
- The primary workflow is identified.
- Success criteria are defined.
- Evidence requirements are stated.
- Initial failure modes are listed.

## Phase 0 Decision Summary

This system is an evidence-backed decision preparation platform for manufacturing root cause analysis.

It is agentic in evidence gathering, retrieval, hypothesis generation, ranking, explanation, and routing. It is not autonomous in final root cause confirmation, supplier action, production change, contractual decision-making, or safety-critical judgment.

The design must optimize for traceability, expert knowledge preservation, reduced investigation time, yield improvement, and safe human accountability.
