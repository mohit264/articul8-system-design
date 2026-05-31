# Phase 7: Observability, Reliability, and Cost Control

## Project Name

Manufacturing Root Cause Intelligence Platform

## Phase 7 Outcome

This phase defines how the platform runs safely in production: what is observed, what costs are controlled, how failures degrade, and how rollbacks happen.

The operating principle is simple: the system should become slower or more human-reviewed under failure, not faster and less trustworthy.

---

# 1. Observability Plan

## Trace Requirements

Every investigation workflow should emit spans for:

- Incident intake
- Evidence gathering
- Graph retrieval
- Vector retrieval
- Structured queries
- Time-series analysis
- Model mesh routing decision
- LLM call
- Tool call
- Hypothesis generation
- Evidence verification
- Human review queueing
- Human decision
- Feedback capture

## Metrics

| Category | Metrics |
|---|---|
| Platform | service uptime, queue depth, workflow failures, retry count, p95/p99 latency |
| AI | model latency, model error rate, hallucination/unsupported-claim rate, routing confidence |
| Retrieval | retrieval precision, no-result rate, stale evidence rate, citation verification failure |
| Knowledge | graph update lag, vector index lag, duplicate entity rate, extraction confidence |
| Human Workflow | review queue depth, queue age, approval latency, edit/rejection rate |
| Business | time-to-root-cause, MTTR reduction, rework reduction, yield improvement, expert time saved |
| Cost | cost per incident, cost per RCA, cost per deep investigation, token usage, cache hit rate |

## Alerting

Alert on:

- p99 latency above target
- workflow failure spikes
- queue backlog above threshold
- stale graph/index above threshold
- citation verification failure spike
- unsupported-claim rate above threshold
- model cost drift
- external integration repeated failures
- human review SLA breach

---

# 2. Cost Model

## Cost Targets

| Workflow Type | Target Cost |
|---|---:|
| Simple RCA | < $0.25 |
| Complex RCA | < $2.00 |
| Deep investigation | < $10.00 |

Actual values should be calibrated with customer scale, model choice, data size, and latency requirements.

## Cost Drivers

- LLM calls
- Embedding generation
- Reranking
- Graph traversal volume
- Vector search volume
- Time-series analysis
- Document parsing and multimodal extraction
- Workflow retries
- Human review time
- Storage and index size

## Cost Controls

- Use deterministic rules before LLMs.
- Cache SOP lookups, graph traversals, and similar incident searches.
- Do not cache real-time inventory or real-time sensor data as authoritative truth.
- Route simple tasks to cheaper models.
- Enforce per-workflow cost budgets.
- Stop deep investigation when evidence is insufficient and escalate to human.
- Track cost by incident, workflow, agent, model, and customer/site.

---

# 3. Reliability Checklist

## Required Reliability Controls

- Timeouts on every model, tool, database, and retrieval call.
- Retries with exponential backoff for transient failures.
- Circuit breakers for LLM APIs, graph DB, vector DB, workflow engine, and external APIs.
- Idempotency keys for workflow steps and audit writes.
- Dead-letter queues for failed ingestion and workflow jobs.
- Checkpointing for long-running investigations.
- Partial-result handling for non-critical branches.
- Freshness checks before high-risk recommendations.
- Human escalation when evidence is incomplete, stale, or contradictory.

## Latency Targets

| Flow | Target |
|---|---:|
| Incident triage | 2-5 seconds |
| Root cause recommendation | 5-15 seconds |
| Deep investigation | 30-120 seconds |

## Failure Handling

| Failure | Degradation Mode |
|---|---|
| Stale knowledge graph | Warn, reduce confidence, escalate high-risk cases |
| Vector retrieval failure | Fall back to graph search, keyword search, human review |
| Graph DB failure | Fall back to vector/document retrieval, block relationship claims |
| LLM failure | Retry, use secondary model, produce evidence-only packet |
| Poor model routing | Compare secondary model or route to human |
| Inventory API down | Mark unavailable; do not recommend production action |
| Contract repository down | Block contractual recommendation |
| Sensor data unavailable | Avoid anomaly claims; request more evidence |
| Human queue backlog | Prioritize critical cases, adjust thresholds, add capacity |

---

# 4. Rollback and Degradation Modes

## Rollback Targets

Rollback must be possible for:

- Prompt versions
- Model versions
- Routing rules
- Graph extraction rules
- Retrieval configurations
- Evaluation thresholds
- Workflow definitions
- Approval policies

## Deployment Safety

- Run golden dataset regression before deployment.
- Shadow test major model/routing changes on real traffic when possible.
- Canary changes by site, workflow, or risk class.
- Preserve previous graph/vector snapshots for rollback.
- Keep prompt/model versions linked to audit records.

## Degradation Modes

| Mode | Behavior |
|---|---|
| Evidence-only mode | System gathers and displays evidence but generates no hypotheses |
| Retrieval-only mode | System retrieves SOPs/incidents/documents but does not synthesize RCA |
| Human-triage mode | All incidents route to human queues with context only |
| Offline-deep-analysis mode | Deep investigations are queued until dependencies recover |
| No-external-model mode | External egress disabled; private/local models or templates only |

## Phase 7 Design Gates

- Observability covers platform, AI, retrieval, knowledge, human workflow, business, and cost metrics.
- Cost is attributable per incident, workflow, agent, model, and customer/site.
- Reliability controls exist for each external dependency.
- Rollback targets are versioned and auditable.
- Degradation modes preserve safety and human accountability.

