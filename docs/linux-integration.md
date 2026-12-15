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
