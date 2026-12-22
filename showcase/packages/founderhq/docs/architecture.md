# FounderHQ — Architecture & engineering decisions

[Overview](../README.md) · [Verification](verification.md)

## Logical architecture

```mermaid
flowchart TD
    A[Human operator] --> B[Task and approval interface]
    B --> C[Orchestration control plane]
    C --> D{Authorization and resource checks}
    D -->|Admitted| E[Scoped execution plane]
    D -->|Denied or deferred| F[Record decision]
    E --> G[Execution outcome and evidence]
    G --> H[Human review]
    C <--> I[Durable lifecycle state]
    D <--> I
    G <--> I
```

This is an intentionally generalized architectural view. Private runtime internals, security configuration, deployment topology and model-provider connection details are excluded.

## Separation of responsibilities

| Layer | Purpose |
| --- | --- |
| Task and approval interface | Capture the requested work, show its lifecycle and obtain authorized human decisions. |
| Control plane | Resolve the task scope, enforce policy and coordinate an eligible execution path. |
| Resource admission | Decide whether a bounded attempt is authorized and resources are available. |
| Execution plane | Carry out an admitted task within its assigned scope; report the outcome. |
| Durable lifecycle state | Record admission, outcome and decisions across interruption or restart. |
| Human review | Evaluate work quality and accept, reject or request further work. |

## Engineering invariants

- Approval must correspond to the intended work and policy.
- Unknown or insufficient resource authorization must not be treated as success.
- Repeated requests must not turn one approved attempt into multiple effects.
- If execution may have occurred but its outcome is unknown, preserve uncertainty and reconcile before authorizing another attempt.
- A result is an input to human review, not proof of business acceptance.

## Design decisions and trade-offs

| Decision | Why | Trade-off |
| --- | --- | --- |
| Separate control and execution | Keeps policy enforcement distinct from model-generated output. | More lifecycle boundaries and coordination. |
| Govern model eligibility and resources | Constrains execution to authorized, supported conditions. | A task can be deferred even when technically executable. |
| Durable admission and reconciliation | Reduces replay risk when workers restart or responses disappear. | Requires carefully managed state and recovery testing. |
| Explicit human review | Makes task quality and accountability visible. | Introduces review latency; human capacity matters. |

A replay fence or single-use admission record is not a general exactly-once guarantee for all external systems. External effects and uncertain results require independent reconciliation.

## Enterprise pilot considerations

Start with one low-risk workflow, explicit scope, test data and human acceptance. Agree on data access, allowed actions, success criteria and stop conditions before expansion.

**Proposed pilot measures:** accepted work rate, review effort, time to accepted outcome, resource usage per accepted task, policy-denial reasons and incidents involving duplicate or out-of-scope activity. These are measurement proposals, not published production measurements.
