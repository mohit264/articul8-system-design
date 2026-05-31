# ADR-001: Orchestration Engine

## Status

Accepted

## Context

The platform needs to coordinate long-running manufacturing investigation workflows. A single incident may require evidence gathering, graph retrieval, vector retrieval, time-series analysis, hypothesis generation, ranking, verification, routing, human review, and feedback capture.

The workflow must support retries, timeouts, checkpointing, human pauses, audit events, and future replay for evaluation.

## Options Considered

| Option | Strengths | Weaknesses |
|---|---|---|
| LangGraph | Strong fit for agentic workflows, graph-shaped orchestration, human checkpoints, fast iteration | Younger ecosystem, durability depends on checkpointer design |
| Temporal | Excellent durable workflow engine, strong retry/replay semantics, mature production model | More infrastructure, steeper learning curve, heavier operational footprint |
| AWS Step Functions | AWS-native, visible state machines, IAM integration | Can become verbose for agentic flows, less natural for dynamic model/agent routing |
| Custom workflow engine | Maximum control | High risk, likely to recreate known workflow-engine failure modes |

## Decision

Use **LangGraph for the initial orchestration engine**, wrapped behind an internal `WorkflowEngine` interface.

LangGraph fits the system's agentic workflow shape: evidence gathering, parallel retrieval, model/tool routing, hypothesis generation, verification, and human review loops.

The rest of the platform must not depend directly on LangGraph types. Workflow execution should be accessed through internal contracts so the engine can later be replaced by Temporal or AWS Step Functions if durability or scale requirements change.

## Consequences

- Agentic workflow development remains fast and expressive.
- Human-in-the-loop states can be modeled directly in the workflow.
- The workflow layer must implement durable checkpointing, idempotency, and audit logging carefully.
- The architecture preserves an escape hatch for Temporal if workflows become longer-lived or cross-service.

## Revisit Triggers

Reopen this ADR if:

- Workflows must reliably pause for days or weeks.
- Cross-service orchestration becomes a core requirement.
- Workflow volume exceeds the reliability envelope of the LangGraph deployment.
- A workflow failure causes unacceptable state loss despite checkpointing.
- Customer requirements mandate AWS-native-only orchestration.

