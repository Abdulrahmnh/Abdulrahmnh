# Mujaser (مجسر) — Capital & Inventory Optimization

**Engineering case study | Commerce Decision Intelligence | Product in development**

Mujaser explores how e-commerce merchants can allocate limited purchasing capital to inventory using demand evidence and explicit business constraints, rather than relying on intuition alone. This public case study focuses on the current Capital & Inventory Optimizer direction.

[Architecture & design decisions](docs/architecture.md) · [Verification & illustrative walkthrough](docs/verification.md) · [Portfolio](../README.md)

## The customer problem

A merchant has a finite purchasing budget, multiple SKUs competing for that budget, uncertain future demand, supplier restrictions and a cash reserve that must remain available. Maximizing inventory volume is not necessarily the right goal: the decision should balance likely commercial value, risk and cash constraints.

| Business requirement | Engineering response |
| --- | --- |
| Use capital more effectively | Compare a constrained allocation against a reference purchasing plan. |
| Protect working capital | Treat the reserve and spending limit as hard constraints. |
| Handle uncertain demand | Evaluate demand scenarios instead of treating a point forecast as certainty. |
| Explain decisions to the merchant | Present a decision with inputs, assumptions, modeled effects and review status. |
| Avoid acting on invalid evidence | Validate inputs and reject stale or inconsistent decision artifacts. |

These are design objectives, not claims of demonstrated customer ROI.

## From requirement to system

```mermaid
flowchart LR
    A[Merchant purchasing goals] --> B[Validated decision inputs]
    B --> C[Constrained optimization]
    C --> D[Independent result checks]
    D --> E[Reviewable recommendation]
    E --> F[Human decision]
```

The connected research prototype uses TypeScript for decision orchestration and validation, and Python for the optimization workflow. The public diagram describes the functional responsibilities, not the private integration or deployment structure.

## My contribution

As the independent product founder, I defined the problem and decision workflow, translated constraints into engineering requirements, directed AI-assisted implementation and reviewed optimization, integration and test evidence. My QA/UAT background informs acceptance criteria, negative testing and release gates.

## What makes this technically interesting

- **Constrained decision-making:** feasibility is separate from modeled economic value.
- **Evidence integrity:** the recommendation is associated with the input version and forecast evidence; later changes must not silently alter the original decision.
- **Verification:** an optimizer result is checked before it can become an approvable recommendation.
- **Human control:** recommendation and approval are distinct from real procurement.

## Evidence boundary

A connected optimizer and integrity test definitions exist in the private engineering implementation examined for this case study. Synthetic testing has informed development. The tests were not rerun for this publication; real merchant benefit, production readiness and commercial validation are not established here.

This is an engineering documentation showcase, not an open-source release, live purchasing service or investment-performance claim. No private source code, merchant records or production configuration is included.
