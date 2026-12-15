# Engineering Standards

The project favors modular responsibilities, explicit dependencies, conservative capability claims and evidence-based acceptance.

## Design review

A proposed change should define its problem, scope, dependencies, expected behavior, failure modes, validation approach and recovery considerations. Architectural changes should be evaluated against existing boundaries rather than silently broadening authority.

## Test strategy

| Level | Purpose |
| --- | --- |
| Component | Validate isolated behavior and error handling |
| Contract | Validate expectations at component boundaries |
| Integration | Evaluate dependent components working together |
| Regression | Detect changes to previously accepted behavior |
| Sustained operation | Evaluate stability and resource trends |
| Recovery | Evaluate degraded behavior and restoration |

This describes intended test coverage, not executed test results.

## Publication standards

Public documentation should be independently understandable, technically accurate and limited to approved engineering information. Review filenames, diagrams, assets, links, metadata and commit messages before publication. Separate observed results from objectives, and do not publish internal operational evidence as a substitute for a public summary.

[Qualification](runtime-qualification.md) · [Roadmap](../ROADMAP.md)
