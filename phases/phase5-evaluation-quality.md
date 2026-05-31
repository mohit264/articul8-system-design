# Phase 5: Evaluation and Quality Assurance

## Project Name

Manufacturing Root Cause Intelligence Platform

## Phase 5 Outcome

This phase defines the evaluation system that prevents demo-quality behavior from reaching production. The platform must prove that retrieval, reasoning, routing, and explanations are accurate, traceable, and useful to engineers.

## Success Metric

AI recommendations should be accepted by engineers without significant modification in more than 80% of eligible cases, while maintaining citation correctness, safe escalation, and low unsupported-claim rates.

---

# 1. Evaluation Plan

## Evaluation Levels

| Level | Purpose | Examples |
|---|---|---|
| Component Evaluation | Test individual parts | retrieval precision, anomaly detection, citation checker, routing classifier |
| Integration Evaluation | Test complete workflows | RCA packet quality, supplier liability packet, sensor anomaly report |
| Production Evaluation | Test real-world value | time saved, rework reduction, human acceptance, yield impact |

## Evaluation Cadence

| Event | Required Evaluation |
|---|---|
| Prompt change | Golden dataset regression |
| Model change | Component + integration eval |
| Retrieval index change | Retrieval benchmark + citation check |
| Knowledge graph schema change | Graph extraction and traversal eval |
| Routing rule change | Routing accuracy and escalation-rate eval |
| Release candidate | Full regression suite |
| Production drift alert | Slice-specific eval and human review |

## Hallucination and Unsupported Claim Detection

Flag output when:

- No supporting evidence exists.
- Source citation is missing.
- Graph cannot validate a claimed relationship.
- Retrieved source contradicts the claim.
- The output references stale or unauthorized evidence.
- The LLM presents a hypothesis as confirmed fact.

---

# 2. Golden Dataset Schema

## Dataset Sources

- Known incidents with confirmed root causes
- Expert-labeled sensor anomalies
- Historical quality defects
- Supplier responsibility examples
- SOP retrieval benchmarks
- Contract obligation examples
- Inventory/replacement scenarios
- Cases with insufficient evidence
- Safety-critical escalation examples

## Golden Case Schema

```yaml
golden_case:
  case_id: string
  case_type: incident_triage | root_cause | sensor_anomaly | supplier_liability | sop_retrieval | inventory_check
  source_snapshot:
    incident_records: list
    sensor_runs: list
    documents: list
    graph_entities: list
    graph_edges: list
  expected_outputs:
    expected_root_causes: list
    expected_evidence: list
    expected_citations: list
    expected_route: string
    expected_escalation: boolean
    expected_human_approval_type: string
  negative_expectations:
    claims_that_must_not_be_made: list
    incorrect_routes: list
    unsupported_causes: list
  labels:
    difficulty: easy | medium | hard | adversarial
    risk_level: low | medium | high | critical
    domain: quality | supplier | sensor | contract | inventory | safety
  scoring:
    root_cause_weight: number
    evidence_weight: number
    citation_weight: number
    routing_weight: number
```

## Dataset Governance

- Golden cases are versioned.
- Source snapshots are immutable.
- Expected outputs are reviewed by domain experts.
- High-risk slices are scored separately.
- Feedback becomes a candidate dataset entry before becoming a golden label.

---

# 3. Metrics

## Required Metrics

| Metric | Definition | Target Direction |
|---|---|---|
| Precision | Fraction of returned hypotheses/evidence items that are correct | Higher |
| Recall | Fraction of known relevant causes/evidence retrieved or generated | Higher |
| Time-to-Root-Cause | Time from incident trigger to human-ready RCA packet or confirmed cause | Lower |
| Citation Correctness | Fraction of claims with correct, source-backed citations | Higher |
| Escalation Rate | Fraction of cases sent to human review by risk/reason | Calibrated, not blindly lower |

## Additional Quality Metrics

| Metric | Purpose |
|---|---|
| Top-1 RCA Accuracy | Measures whether highest-ranked cause is correct |
| Top-3 RCA Recall | Measures whether correct cause appears in top three |
| Retrieval Precision@K | Measures quality of retrieved evidence |
| Unsupported Claim Rate | Measures hallucination risk |
| Contradiction Detection Rate | Measures whether conflicting evidence is surfaced |
| Routing Accuracy | Measures department/team assignment quality |
| Human Acceptance Rate | Measures usefulness of recommendations |
| Human Edit Rate | Measures how much correction is needed |
| Rework Loop Reduction | Measures business impact |
| Expert Satisfaction | Measures trust and usability |

## Phase 5 Design Gates

- Golden dataset schema is defined.
- At least one evaluation path exists for every priority workflow.
- Component, integration, and production metrics are separated.
- Citation correctness and unsupported-claim rate are explicit release gates.
- Human feedback is reviewed before it changes production behavior.

