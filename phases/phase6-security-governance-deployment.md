# Phase 6: Security, Governance, and Deployment

## Project Name

Manufacturing Root Cause Intelligence Platform

## Phase 6 Outcome

This phase defines the security, governance, access control, audit, and deployment architecture required for enterprise manufacturing environments.

The default deployment model keeps customer data inside the customer AWS VPC.

---

# 1. Threat Model

## Protected Assets

- Manufacturing incident records
- Sensor and test-run data
- SOPs and process documentation
- Supplier records
- Contracts and obligations
- Inventory and ERP data
- Expert knowledge and human feedback
- Knowledge graph and vector indexes
- Audit logs and reasoning traces
- Model prompts, outputs, and evaluation datasets

## Threat Actors

| Actor | Risk |
|---|---|
| Unauthorized internal user | Accesses incidents, contracts, supplier data outside role |
| External attacker | Attempts API abuse, credential theft, data exfiltration |
| Malicious document/input | Prompt injection through notes, SOPs, contracts, or incident text |
| Misconfigured integration | Sends proprietary data outside approved boundary |
| Over-trusted AI output | Unsupported recommendation affects production or supplier decision |
| Poisoned feedback | Incorrect labels degrade future ranking or retrieval |
| Cross-tenant access bug | One customer sees another customer's data |

## Key Mitigations

- Customer VPC isolation
- Tenant-separated graph, vector, storage, and embeddings
- RBAC and least-privilege tool access
- Prompt injection defenses
- Egress allowlists
- Immutable audit trail
- Human approval gates for consequential decisions
- Evaluation gates before learning or routing changes

---

# 2. Trust Boundaries

| Boundary | Contents | Rule |
|---|---|---|
| Customer VPC | App, data stores, model endpoints, audit logs | Default home for all customer data |
| Private App Subnets | API, workflow workers, model mesh, approval service | No public database access |
| Private Data Subnets | Relational, graph, vector, object, time-series stores | Access only through approved services |
| Model Execution Zone | Private LLM gateway, embeddings, anomaly models | No raw data leaves unless approved |
| Human Access Zone | Dashboard and approval UI | SSO/RBAC required |
| External Egress Zone | Optional external models/APIs | Redaction, policy, logging, approval required |

## External Model Policy

Default: no raw manufacturing data leaves the VPC.

If external model providers are used:

- Apply redaction and PII/proprietary-data filtering.
- Route through controlled egress.
- Log request metadata and policy decision.
- Block safety, contract, and supplier-sensitive payloads unless explicitly approved.

---

# 3. RBAC Model

| Role | Allowed Access | Restricted Actions |
|---|---|---|
| Plant Engineer | Incident data, RCA recommendations, SOPs, sensor summaries for assigned site | Contract decisions, supplier liability approval |
| Quality Manager | Trends, escalations, RCA packets, quality metrics | Raw contracts unless granted |
| Supplier Manager | Supplier-related investigations, supplier history, contract summaries | Production process changes |
| Contract/Legal Reviewer | Contract clauses, supplier obligations, liability packets | Production action execution |
| Safety Reviewer | Safety-critical cases, safety evidence, escalation approval | Supplier/commercial approval unless granted |
| Operations Manager | Production impact, inventory feasibility, approved RCA outcomes | Contractual liability decisions |
| Data Steward | Ingestion health, graph quality, source freshness | Business approvals |
| System Admin | Platform configuration and integrations | Domain decision approval unless separately assigned |
| Auditor | Read-only audit logs, traces, decisions | No mutation |

## RBAC Rules

- Access is scoped by customer, site, department, and data class.
- Contract and supplier liability data require explicit role grants.
- Approval authority is separate from data visibility.
- Every privileged action creates an audit event.

---

# 4. Audit Requirements

Every recommendation and approval must record:

- User or system actor
- Timestamp
- Incident ID
- Question/request
- Retrieved data and citations
- Graph paths used
- Models and model versions used
- Tools called
- Reasoning trace summary
- Confidence and uncertainty
- Human decision
- Edits, rejection reasons, or reassignment reasons
- Approval type and authority
- Data freshness warnings

## Audit Rules

- Audit logs are append-only.
- Audit records must be searchable by incident, actor, model, source, and decision.
- Audit storage is customer-controlled.
- Human decisions are linked to the evidence packet reviewed at the time.

---

# 5. Deployment Topology

```mermaid
flowchart TD
  subgraph VPC["Customer AWS VPC"]
    subgraph Access["Human Access"]
      SSO["SSO / IAM Federation"]
      UI["Approval + Investigation UI"]
    end
    subgraph App["Private App Subnets"]
      API["API Service"]
      Workers["Workflow Workers"]
      Mesh["Model Mesh Router"]
      Eval["Evaluation Service"]
      Ingest["Ingestion Workers"]
    end
    subgraph Data["Private Data Subnets"]
      RDB["Relational DB"]
      Graph["Graph DB"]
      Vector["Vector DB"]
      TS["Time-Series Store"]
      Obj["Object Store"]
      Queue["Queue / Cache"]
    end
    subgraph Model["Private Model Zone"]
      LLM["Private LLM Gateway"]
      Embed["Embedding Service"]
      ML["Anomaly / Customer ML Models"]
    end
    subgraph Ops["Ops + Security"]
      Secrets["Secrets Manager"]
      Audit["Immutable Audit Store"]
      Logs["Logs / Metrics / Traces"]
      Egress["Controlled Egress"]
    end
  end

  SSO --> UI
  UI --> API
  API --> Workers
  Workers --> Mesh
  Workers --> Data
  Ingest --> Data
  Mesh --> Model
  API --> Audit
  Workers --> Audit
  Mesh --> Audit
  App --> Logs
  Mesh --> Egress
```

## Phase 6 Design Gates

- Threat model covers data, model, human, integration, and feedback risks.
- Trust boundaries are explicit.
- RBAC separates visibility from approval authority.
- Audit logs capture evidence, model, tool, reasoning, and human decision records.
- Deployment topology keeps customer data inside customer VPC by default.

