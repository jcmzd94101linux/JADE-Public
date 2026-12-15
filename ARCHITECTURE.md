# Public architecture overview

JADE is structured around separation of concerns, explicit authority boundaries and observable runtime behavior. The following describes intended subsystem responsibilities, not implementation topology or certified enforcement.

| Layer | Responsibility |
| --- | --- |
| Presentation | Native desktop interaction and status visualization |
| Orchestration | Request interpretation, context and capability coordination |
| Governance | Authorization, policy decisions and controlled execution boundaries |
| Capabilities | Scoped integrations and task-specific functionality |
| Host | Linux system interfaces and approved external dependencies |
| Observability | Timestamped observations and diagnostic feedback |

```mermaid
flowchart LR
    U[Owner] --> UI[Presentation]
    UI --> CORE[Orchestration]
    CORE --> GOV[Governance]
    GOV --> CAP[Scoped capabilities]
    CAP --> OS[Host interfaces]
    OS --> OBS[Observability]
    OBS --> CORE
```

## Architectural principles

- Keep presentation separate from authority and execution.
- Prefer local processing and storage when practical.
- Treat external dependencies as explicit trust boundaries.
- Distinguish observation from authorized state changes.
- Design extensions for isolation, validation and reversibility.
- Favor native Linux interfaces and measurable resource budgets.

See [capability status](CAPABILITIES.md) for maturity distinctions and [security](SECURITY.md) for governance philosophy.

## Conceptual interface contracts

| Boundary | Input | Expected output |
| --- | --- | --- |
| Presentation to core | User intent and relevant UI context | Request state or explanation |
| Core to inference | Bounded context and reasoning task | Candidate response or proposal |
| Core to governance | Proposed action and scope | Authorization decision |
| Governance to capability | Authorized request | Structured outcome or explicit failure |
| Host to observability | Available system readings | Timestamped observations and validity |

These are conceptual responsibilities, not implementation-level API specifications.

## Dependency and failure model

A provider outage should not automatically imply that the observation layer has failed. An unavailable observation should not be interpreted as a healthy component. A denied action should not be retried through an alternate path to evade authorization. Components should communicate dependency failures explicitly and avoid misleading success states.

Extensions should be independently versioned and evaluated against declared interfaces. Model responses, retrieved content and extension output remain inputs rather than sources of authority.

[Inference](docs/inference-architecture.md) · [Data governance](docs/data-governance.md) · [Engineering standards](docs/engineering-standards.md)
