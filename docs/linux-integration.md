# Linux integration and system intelligence

JADE is designed for native Linux operation and evidence-based system awareness.

## Target observation domains

| Domain | Intended visibility |
| --- | --- |
| CPU and memory | Utilization, capacity and pressure |
| Graphics | Resource usage and supported device metrics |
| Storage | Capacity, utilization and available health indicators |
| Runtime | Component availability and lifecycle status |
| System health | Contextual diagnostic observations |

Metrics depend on host capabilities, permissions and available data sources. Missing readings should be represented as unavailable rather than fabricated.

## Design objectives

Prefer native interfaces, bounded sampling, nonblocking collection and timestamped observations. Diagnostics should distinguish evidence from hypotheses; maintenance actions should remain subject to authorization.

[Interface Platform](interface-platform.md) · [Performance validation](performance-validation.md)

## Observation semantics

An observation should distinguish value, unit, collection time, validity and source category. A metric can be available, stale, unsupported or unavailable. The interface should avoid substituting zero for an unknown reading.

| Example | Interpretation |
| --- | --- |
| Memory utilization | Resource consumption in context of available capacity |
| CPU utilization | Activity over a stated measurement interval |
| Storage capacity | Used and available space, distinct from device health |
| GPU utilization | Supported activity observations, distinct from memory usage |
| Runtime availability | Observed component state, distinct from functional correctness |

Topology awareness is a planned extension: relate components and dependencies without assuming that every device exposes equivalent health signals. Observations should support diagnostics rather than unsupported conclusions.

[Diagnostics](diagnostics-and-recovery.md) · [Data governance](data-governance.md)
