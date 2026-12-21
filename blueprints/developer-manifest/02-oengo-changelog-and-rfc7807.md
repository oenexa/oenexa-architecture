# Developer Manifest: OENGo Feature Milestones & RFC-7807 Contracts

> Part of the [Developer Manifest Index](./README.md).

## Engineering Invariants

1. **Atomic Balance Updates:** Mutate wallet balances strictly via atomic SQL/GORM increments inside transactions (`UPDATE wallets SET balance = balance + X`).
2. **Immutable Financial Ledger:** Never delete financial records; post compensating reverse journals.
3. **Traceable Errors:** Every API failure carries `X-Request-ID` and structured RFC-7807 problem details.

## Implemented Feature Matrix (Oct 2026)

| Feature | Summary & Key Components | Backend / API Contracts |
| :--- | :--- | :--- |
| **PostgreSQL Persistence** | Replaced `sync.RWMutex` memory maps with GORM AutoMigration across 15 models (`BankingUser`, `BankingWallet`, `LedgerAccount`, `LedgerTransaction`, `LedgerEntryRecord`, `BankingOrder`, `Restaurant`, `MenuItem`, `Order`, etc.) backed by `postgres:15-alpine` + `loadFromDB()` hydration. | `oengo-api`: `internal/db/migration.go`, `internal/repository/Postgres*`, Testcontainers verified |
| **EU Merchant KYB & Banking** | Captures EU VAT/Tax ID, SEPA IBAN, BIC/SWIFT, business address, country, PSD2 Art. 43 mandate, and GDPR consent (`BankingUser` fields); KYB uploads (Passport/ID, Commercial Registration, HACCP food safety, courier insurance). | `oengo-web`: `/register/restaurant`, `/kyc`; PSD2 / AMLD5 / GDPR |
| **Tiered Customer KYC & AMLD5 Cap** | **Tier 0** card-only checkout (€0 wallet); **Tier 1** EUR balance capped at **€150.00** (EU AMLD5 limit enforced in `DepositWallet()`); **Tier 2** unlocks unlimited EUR + **ONXC** holdings (`CustomerKYCModal.tsx`, `WalletBadge.tsx`). | `POST /api/kyc/customer/verify` |
| **Role-Isolated App Routes** | Separate surfaces for Customer (`/`), Merchant KDS (`/restaurant`), Courier Radar/PIN (`/courier`), and Admin; `/dashboard` routes dynamically by `oengo_user_role`. | `useStorefront.ts`, `StorefrontHero.tsx`, collapsible `RestaurantCard` menus |
| **Auth Separation & OAuth/Passkey** | Split Login (`/login`), Customer Sign-Up (`/register`), Partner (`/register/restaurant`), and Rider (`/register/courier`); routes normalized to `/auth/login`, `/auth/register`, and single-click `GOOGLE` / `PASSKEY` / `WEB3`. | `POST /api/auth/oauth` |
| **Multi-Language (i18n)** | Supports `en`, `it`, `de`, `fr`, `es` via `LanguageContext.tsx`, `i18n.ts`, and `LanguageSelector.tsx` with `localStorage` persistence. | Zero Turbopack/Next.js build warnings |

## Enterprise RFC-7807 Error Handling & Request Tracing

- **Backend (`oengo-api`):** `internal/apperrors/errors.go` maps PostgreSQL errors (`23505` duplicate, `23514` check violation, `gorm.ErrRecordNotFound`) to typed `AppError` codes (`ERR_BAD_REQUEST`, `ERR_VALIDATION_FAILED`, `ERR_UNAUTHORIZED`, `ERR_FORBIDDEN`, `ERR_KYC_VERIFICATION_REQUIRED`, `ERR_RESOURCE_NOT_FOUND`, `ERR_CONFLICT_DUPLICATE`, `ERR_INSUFFICIENT_FUNDS`, `ERR_LEDGER_IMBALANCE`, `ERR_INVALID_SECURITY_CODE`, `ERR_DATABASE_OPERATION`, `ERR_INTERNAL_SERVER`); `RequestIDMiddleware()` & `ErrorHandlingMiddleware()` propagate `X-Request-ID` with panic recovery inside atomic GORM ledger transactions (`internal/apperrors/errors_test.go`).
- **Frontend (`oengo-web`):** `src/lib/api.ts` implements `ApiClientError` and `parseApiError` extracting `status`, `code`, `requestId`, `timestamp`, and `details`.
