# Developer Manifest: OENGo Commerce Frontend & Backend

> Part of the [Developer Manifest Index](./README.md).

## 🌐 2. Frontend (`oengo-web`) Deep Dive

### 📂 File: `src/app/dashboard/page.tsx`
* **Why it exists:** We needed a single unified entry point for all authenticated users to prevent routing fragmentation.
* **How it works:** It reads the `oengo_user_role` from `localStorage` and dynamically mounts the correct portal (`<CustomerPortal>`, `<MerchantPortal>`, `<AdminPortal>`, `<RiderPortal>`).
* **Known Bugs/Issues Checked & Solved:** Previously, roles were hardcoded and disjointed. The single-page architecture solved memory leaks and improved component reuse.

### 📂 File: `src/hooks/useStorefront.ts`
* **Why it exists:** `page.tsx` became a massive 500+ line monolith. We needed separation of concerns between UI (React Components) and Business Logic (State Management).
* **How it works:** It encapsulates all cart logic, API fetching (`getWallet`, `getRestaurants`), and checkout processing. It exposes a clean interface (`cart`, `wallet`, `handleAddToCart`) to the UI.
* **Deep Bug Fixes Applied:** Fixed critical TypeScript signatures where `itemId` (string) was incorrectly passed as an array `index` (number). Mapped the Wallet schema strictly to `crypto` rather than the deprecated `web3`.

### 📂 File: `src/lib/api.ts`
* **Why it exists:** Centralized HTTP fetch client. Prevents scattered `fetch()` calls across components, allowing centralized Error handling and Auth Token injection.
* **How it works:** Exports async functions (`loginUser`, `registerUser`, `checkoutCart`) that communicate with `API_BASE_URL`.

---

## ⚙️ 3. Backend (`oengo-api`) Deep Dive

### 📂 File: `internal/models/banking_models.go`
* **Why it exists:** The original memory map used `float64` for fiat balances, violating strict FinTech constraints (causing floating-point loss). We needed a true banking standard schema.
* **How it works:** Uses `github.com/shopspring/decimal` for zero-loss `numeric(28,8)` arithmetic. Implements Double-Entry Bookkeeping (`LedgerTransaction` + `LedgerEntryRecord`).
* **Deep Bug Fixes Applied:** 
  1. *Race Conditions:* Disabled `float64` and memory math.
  2. *Mutable Ledgers:* Added `BeforeUpdate` GORM hooks to prevent tampering.
  3. *Idempotency:* Added `IdempotencyKey` to prevent duplicate checkout billing.

### 📂 File: `internal/services/ledger_service.go`
* **Why it exists:** The database needs a secure, atomic gateway to execute financial transfers.
* **How it works:** The `RecordTransaction(tx)` function validates that `Debits == Credits`. It utilizes `SHA-256` hashing to chain transactions securely together. It executes pessimistic atomic balance updates (`gorm.Expr`).

### ⚠️ CURRENT KNOWN ARCHITECTURAL DEBT (THE IN-DEPTH AUDIT)
* **CRITICAL ISSUE IDENTIFIED (Oct 2026):** The backend `main.go` and `internal/store/store.go` are **still using the deprecated `sync.RWMutex` memory map**.
* **Why this is a bug:** If the Go server restarts, all financial and user data is wiped. The new `banking_models.go` PostgreSQL logic is built but NOT wired into the live HTTP handlers.
* **The Required Fix (Next Step for AI):** 
  1. Initialize GORM in `main.go`.
  2. Call `db.AutoMigrateBankingSchema()`.
  3. Replace the interfaces in `services.NewServices(st, cfg)` to accept a GORM Postgres DB instead of the memory map.
