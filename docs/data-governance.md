# Data Governance

Local-first architecture is intended to support data minimization, explicit boundaries and owner control. Local storage alone is not a guarantee of privacy.

## Information categories

| Category | Design consideration |
| --- | --- |
| User requests | Relevance, purpose and context boundaries |
| System observations | Freshness, validity and appropriate retention |
| External content | Provenance and untrusted-input treatment |
| Derived recommendations | Evidence linkage and uncertainty |
| Operational records | Access restrictions and minimization |

## Handling principles

Collect only information necessary for a defined purpose. Distinguish current observations from historical context. Define retention and deletion behavior appropriate to the data category. Avoid placing sensitive content in unnecessary diagnostic records. External transfer should be visible and subject to applicable authorization.

## Provenance

Information should carry enough source and time context to support interpretation. Derived conclusions should not overwrite supporting observations. Missing provenance should limit confidence.

**Status:** Architectural objectives; no claim of completed compliance certification.

[Security](../SECURITY.md) · [Inference architecture](inference-architecture.md)
