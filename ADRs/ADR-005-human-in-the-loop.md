# ADR-005: Human-in-the-Loop Policy

## Status

Accepted

## Context

The platform supports manufacturing root cause investigation where wrong decisions may affect production, suppliers, contracts, safety, yield, and rework. Phase 0 established that the system prepares context and recommendations, while humans make consequential decisions.

The HITL policy must be explicit so approval behavior is not improvised later.

## Options Considered

| Option | Strengths | Weaknesses |
|---|---|---|
| Full automation | Fastest throughput | Unsafe for production, supplier, contractual, and safety outcomes |
| Human reviews every output | Safest early posture | Can create bottlenecks and reduce automation value |
| Human handles exceptions | Good for mature low-risk workflows | Requires proven confidence and monitoring |
| Human makes decision, system prepares context | Strong fit for expert decision support | Requires high-quality review packets and feedback capture |
| Full human with AI assistance | Low risk | Leaves too much investigation burden on experts |

## Decision

Use **Human Makes Decision, System Prepares Context** as the default HITL level.

The AI may gather evidence, retrieve knowledge, generate hypotheses, rank causes, explain reasoning, and route incidents. Humans must confirm final root cause and approve supplier actions, production changes, contractual decisions, and safety-critical outcomes.

## Approval Rules

| Action | Human Approval |
|---|---|
| Evidence gathering | Not required |
| Knowledge retrieval | Not required |
| Hypothesis generation | Not required |
| Hypothesis ranking | Not required |
| Low-risk routing | Audit or optional review |
| Final root cause confirmation | Required |
| Supplier action | Required |
| Production change | Required |
| Contractual decision | Required |
| Safety-critical outcome | Required |

## Feedback Rules

Human feedback is captured in four separate paths:

- Audit trail: every decision is recorded immutably.
- Evaluation dataset: confirmed/rejected outcomes become labeled examples.
- Knowledge quality: stale or incorrect evidence can be flagged.
- Ranking behavior: future model/ranking updates require evaluation gates before deployment.

Feedback must not automatically change production behavior without regression evaluation.

## Consequences

- Human accountability is preserved.
- The system can safely reduce investigation effort without silently automating high-risk decisions.
- Review queues and approval UX become core architecture components.
- Escalation rate and human bottlenecks must be monitored.

## Revisit Triggers

Reopen this ADR if:

- Low-risk workflows achieve sustained high accuracy and low rejection rates.
- Human review queues become a production bottleneck.
- Safety or compliance teams require stricter approval rules.
- Customers request more automation for specific low-risk actions.
- A major incident shows current approval thresholds are too permissive.

