# Mujaser — Architecture & engineering decisions

[Overview](../README.md) · [Verification](verification.md)

## Logical architecture

```mermaid
flowchart TD
    subgraph Inputs[Decision inputs]
        A[Budget and reserve]
        B[Product and supplier constraints]
        C[Demand scenarios and assumptions]
    end
    A --> D[Validation and versioned decision snapshot]
    B --> D
    C --> D
    D --> E[Optimization engine]
    E --> F[Candidate allocation and modeled comparison]
    D --> G[Independent result verifier]
    F --> G
    G --> H{Result and input version valid?}
    H -->|Yes| I[Recommendation for review]
    H -->|No| J[Reject or return for new evaluation]
    I --> K[Human approval]
```

This is a sanitized abstraction of the decision pipeline. It omits private schemas, numerical policies, infrastructure, credentials and integration topology.

## Responsibilities

| Component | Responsibility | Failure behavior |
| --- | --- | --- |
| Decision contract | Validate input shape, monetary bounds and aligned evidence. | Reject malformed or inconsistent input. |
| Snapshot | Keep the assumptions associated with the decision version. | Do not substitute new inputs into an existing decision. |
| Optimizer | Search for a feasible allocation and compare modeled outcomes. | Surface an unsupported or unverified result rather than representing it as proven. |
| Result verifier | Check consistency between the returned allocation, original inputs and decision evidence. | Reject a result that cannot be independently reconciled. |
| Review workflow | Distinguish recommendations from accepted decisions. | Require a new evaluation or review when the input version changes. |

## Generalized formulation

The allocation decision chooses non-negative integer purchase quantities across eligible products.

- Available purchasing capital = total budget − protected reserve.
- Total modeled purchase spend must not exceed available purchasing capital.
- Quantity choices must obey applicable product and supplier constraints.
- Compare the modeled value of feasible plans under demand scenarios, using a reference plan for interpretation.

The commercial objective, forecasting method and private solver design are intentionally omitted. A mathematically feasible or optimal solution under stated assumptions is not proof of actual future sales or profit.

## Design trade-offs

| Decision | Rationale | Trade-off |
| --- | --- | --- |
| Constrained optimization instead of a free-form AI answer | Enforce financial constraints with explicit logic. | Requires reliable inputs and a defensible objective. |
| Keep decision inputs versioned | Support auditability and reproducible interpretation. | Requires lifecycle management when assumptions change. |
| Verify the returned result separately | Do not trust the optimizer output merely because it reports success. | Additional validation and integration complexity. |
| Keep the merchant in control | Avoid confusing recommendation with execution authority. | Additional review steps before commercial action. |

## Customer deployment considerations

Start with discovery and read-only data assessment: product identifiers, inventory evidence, historical demand, cost and supplier requirements. Check data coverage and freshness before pilot recommendations; initially avoid autonomous purchases.

**Proposed pilot measures:** input coverage, constraint-valid recommendation rate, time to reach a purchase decision, forecast error and modeled comparison versus the merchant's reference plan. Commercial outcomes would require a separately designed evaluation with real observations. No production metrics are disclosed or claimed.
