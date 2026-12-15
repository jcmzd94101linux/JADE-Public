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
