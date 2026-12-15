# Security and privacy

JADE is designed around owner control, least privilege and explicit trust boundaries. These objectives are architectural goals, not a claim of immunity, independent certification or complete implementation.

## Public principles

- Prefer local processing and minimize unnecessary external data transfer.
- Separate requests, policy decisions and execution authority.
- Restrict capabilities to their authorized purpose and scope.
- Require appropriate authorization for consequential changes.
- Preserve observable outcomes and design for recoverability.
- Treat untrusted content and integrations as potential security boundaries.
- Avoid publishing secrets, environment configuration or operational logs.

## Reporting

This repository contains project documentation only. Do not post credentials, exploit details, sensitive logs or personal data in public issues. A dedicated private vulnerability-reporting channel has not been announced.

See [AEGIS Security Framework](docs/aegis-framework.md).

## Data and execution boundaries

The design distinguishes user input, external content, model output, system observations and authorized actions. None of the first four categories independently grants execution authority. Local-first processing reduces some exposure but does not eliminate risk from dependencies, device compromise or misconfiguration.

Public material describes engineering objectives and high-level safeguards. It does not disclose operational access information or internal security configuration.

[Data governance](docs/data-governance.md) · [Diagnostics and recovery](docs/diagnostics-and-recovery.md)
