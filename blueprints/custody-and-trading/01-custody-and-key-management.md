# Custody, Key Management & Asset Transfers (Phase 1)

> Part of the [Banking-Grade Custody & Trading Specification](../OENEXA_BANKING_GRADE_CUSTODY_AND_TRADING_PLATFORM_SPECIFICATION.md).

## 1. Three-Tier Treasury Architecture

| Tier | Allocation | Signing Policy | Operational Controls |
| :--- | :--- | :--- | :--- |
| **Hot Wallet** | 3–5% reserves | 2-of-3 MPC Threshold (`GG20` / Lindell '17) | Intraday payouts `< $25,000`, rate limits, auto-sweep above cap |
| **Warm Treasury** | 10–15% reserves | 3-of-5 Multisig (FIPS 140-3 Level 4 HSM + Multi-Party Auth) | Batch withdrawals & hot refills; mandatory **4h timelock** |
| **Cold Air-Gapped Vault** | 80–85% reserves | M-of-N Shamir shards across air-gapped Faraday HSMs | Core reserve custody; **24h+ timelock** & C-level Four-Eyes quorum |

## 2. Cryptographic & Device Controls

- **MPC Threshold Signing:** Ed25519 (RFC 8032) and ECDSA (`secp256k1`) with proactive secret resharing — full private keys never assemble in memory, disk, or network transit.
- **Hardware Attestation:** FIPS 140-3 Level 4 HSMs handle key generation, attestation, and verification.
- **Zero-Trust Authorization:** Hardware WebAuthn / FIDO2 Passkeys with strict origin binding, monotonic `signCount` clone detection, and PRF key derivation.

## 3. Deposit & Withdrawal Pipelines

- **Deposit Ingestion:** `BlockchainDepositListener` monitors mempool/confirmations (`12` EVM, `1` Solana, `3` ONX Chain L1) and emits `com.oenexa.wallet.deposit.confirmed.v1`.
- **Withdrawal Pipeline:** Passkey challenge $\to$ device geovelocity / structuring / OFAC screening $\to$ timelocked hold in `DoubleEntryLedgerService` $\to$ MPC signing ceremony $\to$ broadcast & ledger settlement event.
