# Mujaser — Verification & decision walkthrough

[Overview](../README.md) · [Architecture](architecture.md)

## Risk-based verification

The following distinguishes what was inspected in the connected lab implementation from acceptance work that still needs evidence. Reading code or test definitions is not the same as a fresh test execution.

| Risk | Expected control | Evidence for this case study |
| --- | --- | --- |
| Reserve is breached | Purchase allocation respects spending ceiling. | Constraint and result-check logic inspected. |
| Decision snapshot is modified | Invalid snapshot is rejected before use. | Negative test definition inspected. |
| Forecast changes | Existing decision retains original inputs; updated assumptions require a new version. | Version lifecycle test definition inspected. |
| Forecast provenance is inconsistent | Reject inconsistent evidence even if other result fields look valid. | Result-integrity test definition inspected. |
| Stale approval | Prevent acceptance of an outdated decision. | Negative approval test definition inspected. |
| Reference plan is missing | Do not perform comparison without required reference inputs. | Prerequisite test definition inspected. |
| Merchant data is incomplete or stale | Identify gaps; prevent unsupported recommendations. | Pilot acceptance requirement; not qualified here. |
| Real economic improvement | Evaluate real outcomes against a defined reference and time window. | Commercial validation open. |

## Illustrative decision walkthrough

All values below are fictional, using a simplified example created for this document. They are not private solver inputs, benchmark results or actual recommendations.

A merchant has SAR 1,000 in purchasing capital and needs to retain SAR 200. The spend ceiling is therefore SAR 800.

| Candidate | Proposed spend | Capital remaining | Result of reserve check |
| --- | ---: | ---: | --- |
| Plan A | SAR 750 | SAR 250 | Within the ceiling |
| Plan B | SAR 850 | SAR 150 | Reject: reserve would be breached |

Plan A passes **only this simplified reserve check**. It is not necessarily optimal or even fully feasible: product quantities, supplier rules, demand assumptions and evidence validity must be checked independently.

If a new forecast or budget arrives before approval, the recommendation must not silently inherit the new assumptions. A fresh decision version and validation are required.

## Release gates

1. **Data readiness:** required fields, source permission, reconciliation, freshness and missing-data handling.
2. **Decision integrity:** explicit constraints, independent validation, reproducible versioning and negative-path coverage.
3. **Decision usability:** merchants can understand assumptions, limitations and trade-offs.
4. **Pilot evidence:** compare recommendations against a documented reference and measure actual outcomes over an agreed period.
5. **Operational readiness:** verify access controls, monitoring, incident handling and recovery before broad merchant use.

## Status

The reviewed implementation and tests are development evidence. This publication does not assert a fresh test-suite pass, security certification, full production deployment, merchant adoption or measured revenue improvement. Private test fixtures, source and operational evidence remain undisclosed.
