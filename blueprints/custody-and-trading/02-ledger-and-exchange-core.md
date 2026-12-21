# Financial Core, Double-Entry Ledger & Exchange Engine (Phases 2–3)

> Part of the [Banking-Grade Custody & Trading Specification](../OENEXA_BANKING_GRADE_CUSTODY_AND_TRADING_PLATFORM_SPECIFICATION.md).

## 1. Double-Entry Accounting Invariants

1. **No Direct Balance Mutation:** Balances are projections derived strictly from immutable journal entries.
2. **Conservation Equation:** Every journal posts balanced legs: $\sum \text{Debits} \equiv \sum \text{Credits}$.
3. **External Lineage:** Every entry references a verified external event ID (tx hash, trade ID, or wire ref).
4. **Proof of Reserves (PoR):** Continuously verifies $\text{On-Chain Hot/Warm/Cold Reserves} \ge \sum \text{User Liabilities}$ via Merkle Solvency Sum Trees.

| Code Range | Category | Canonical Accounts |
| :--- | :--- | :--- |
| `1000–1999` | Assets | `1010` Hot Vault, `1020` Warm Treasury, `1030` Cold Vault, `1040` Exchange Clearing |
| `2000–2999` | Liabilities | `2010` Spot User Deposits, `2020` Institutional Custody, `2030` Pending Withdrawals |
| `3000–3999` | Equity | `3010` Retained Capital, `3020` Treasury Reserves |
| `4000–4999` | Revenue | `4010` Trading Fees, `4020` Withdrawal Fees |
| `5000–5999` | Expenses | `5010` Network / Gas Fees |

## 2. OMS, Matching Engine & Post-Trade Settlement

- **OMS Lifecycle:** `NEW` $\to$ `VALIDATED` $\to$ `RISK_CHECKED` $\to$ `RESTING` $\to$ `FILLED` / `PARTIALLY_FILLED` / `CANCELED`.
- **Pre-Trade Risk Collars:** Unencumbered balance verification, max nominal size cap, $\pm 10\%$ mid-price collar, `200 req/s` per API key.
- **L2/L3 Matching Engine:** $O(1)$ price-level linked-list order book with Price-Time (FIFO) matching (`P99 < 50us`, `> 50,000 trades/sec`).
- **Real-Time Settlement:** Each fill posts atomic journals debiting/crediting buyer and seller Spot balances plus Exchange Fee Revenue.
