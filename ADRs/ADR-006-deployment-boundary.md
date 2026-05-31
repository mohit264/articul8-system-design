# ADR-006: Deployment Boundary

## Status

Accepted

## Context

The platform processes proprietary manufacturing data, supplier records, contracts, expert knowledge, incident histories, and potentially safety-sensitive operational information. Customers need strong control over data residency, network access, model execution, and auditability.

The deployment model must support enterprise security expectations and AWS-heavy manufacturing environments.

## Options Considered

| Option | Strengths | Weaknesses |
|---|---|---|
| SaaS-only | Easiest to operate centrally | Weak fit for sensitive customer data and VPC-bound requirements |
| Customer VPC | Strong data control, private networking, enterprise trust | More deployment complexity |
| Hybrid | Balances central control and local data | Requires careful data boundary design |
| Air-gapped | Strongest isolation | Highest operational burden, harder updates/model access |
| AWS-native managed deployment | Good integration with customer AWS estates | May reduce cloud portability |

## Decision

Deploy the production system **inside the customer AWS VPC by default**, with optional hybrid or air-gapped variants for stricter environments.

Core data stores, retrieval indexes, knowledge graph, workflow execution, model mesh routing, audit logs, and approval services should run inside the customer security perimeter. External model or API egress must be explicitly approved, logged, and policy-controlled.

## Deployment Boundary Rules

- Customer proprietary data stays inside the customer VPC unless explicit egress approval exists.
- Databases are private and not internet-exposed.
- Human access uses customer-approved identity, VPN, PrivateLink, or internal network paths.
- External LLM providers are disabled by default for sensitive workloads.
- Customer-specific models can be deployed inside private model subnets.
- Audit logs remain customer-controlled.

## Consequences

- The platform aligns with enterprise manufacturing security expectations.
- Deployment and upgrades are more complex than SaaS-only.
- Model provider choices must account for private execution, redaction, or approved egress.
- Observability and support must work without unrestricted access to customer data.

## Revisit Triggers

Reopen this ADR if:

- A customer requires fully air-gapped deployment.
- A customer explicitly accepts SaaS processing for non-sensitive data.
- Multi-cloud support becomes a contractual requirement.
- AWS-native assumptions conflict with a strategic customer environment.
- External model usage becomes necessary and approved for specific workloads.

