# Diagnostics and Recovery

System intelligence should turn observations into useful, explainable recommendations while avoiding unauthorized maintenance or unsupported diagnoses.

## Diagnostic lifecycle

```mermaid
flowchart TD
    O[Observe] --> Q[Evaluate evidence quality]
    Q --> H[Form candidate hypotheses]
    H --> R[Recommend next checks]
    R --> A[Authorization when needed]
    A --> V[Evaluate outcome]
```

## Evidence and recommendations

A recommendation should distinguish observed facts, inferred causes, alternative explanations, missing evidence and proposed next steps. A transient resource spike is not automatically a fault; an unavailable reading is not proof of device failure.

## Maintenance principles

Prefer non-destructive checks. Consequential changes should have a defined purpose, authorization, validation criteria and recovery considerations. When evidence is insufficient, preserve the current state where appropriate and request further verification.

## Resilience

Planned evaluation includes dependency loss, partial data availability, interrupted work and restoration of normal operation. Recovery should not bypass governance decisions.

**Status:** Planned expansion of system intelligence and maintenance assistance.

[Linux integration](linux-integration.md) · [AEGIS](aegis-framework.md)
