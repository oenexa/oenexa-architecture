# OENEXA Banking-Grade Custody & Trading Platform

Master specification (Phases 1–6) arranged by domain feature under [`blueprints/custody-and-trading/`](./custody-and-trading/):

```mermaid
flowchart LR
    Hub["OENEXAHUB Control Plane"] --> Custody["01 — Custody & Key Management"]
    Hub --> Ledger["02 — Ledger & Matching Core"]
    Hub --> Ops["03 — Risk, Compliance & DR"]
```

| Phase | Domain | Specification |
| :--- | :--- | :--- |
| **Phase 1** | 3-Tier Treasury, GG20 MPC, FIPS 140-3 HSM, WebAuthn FIDO2 | [`01-custody-and-key-management.md`](./custody-and-trading/01-custody-and-key-management.md) |
| **Phases 2–3** | Double-Entry Ledger, PoR Solvency, OMS, `<50us` Matching | [`02-ledger-and-exchange-core.md`](./custody-and-trading/02-ledger-and-exchange-core.md) |
| **Phases 4–6** | Risk Guards, Kill-Switch, AML/Travel Rule, PITR & SLOs | [`03-trading-risk-compliance-and-dr.md`](./custody-and-trading/03-trading-risk-compliance-and-dr.md) |
