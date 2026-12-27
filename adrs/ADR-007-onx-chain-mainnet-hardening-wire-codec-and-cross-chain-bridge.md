# ADR-007: ONX Chain Mainnet Hardening, Canonical `ONXTX01` Codec, Cross-Chain `WrappedONXC` & Edge Proxy Topology

- **Status**: ACCEPTED (Code & Specifications Implemented on `feat/mainnet-production-readiness`; Live Mainnet, Bridge & Trading Deployment **GATED / BLOCKED** Pending Independent Audits & Governance Sign-Off)
- **Date**: 2026-12-27
- **Author**: OENEXA Blockchain & Enterprise Architecture Team
- **Scope**: `oenexa-node`, `oenexa-explorer`, `oenexa-contracts`, `oenexa-liquidity`, `oenexa-infra`, `oenexa-docs`

## 1. Context
Preparing ONX Chain (`Chain ID: 1`, native coin `ONXC`, `9` decimals, NIST FIPS 204 `ML-DSA-65` + FIPS 203 `ML-KEM-768` + FIPS 202 `SHA-3-256`) for external security auditing, institutional exchange custody, and future cross-chain liquidity revealed six cross-repository architectural gaps:

1. **Consensus & Recovery Hardening:** Multi-validator sync required explicit `>2/3` `CommitVotes` quorum certificates, `ChainID` domain separation on BFT votes, polka re-proposal liveness, streaming backup/restore pre-verification, and a disk-persisted validator signing floor (`EnsureHWMFloor`).
2. **Polyglot SDK & Wire Interoperability:** Go `encoding/gob` alone blocked zero-dependency non-Go SDKs, and all node packages were confined to `internal/`.
3. **Monetary Precision Across Polyrepos:** JavaScript `Number` loses integer precision above $2^{53}-1$ while `MaxSupply = 10^{17}` nano-ONXC; genesis sub-allocations (`5M` Treasury / `3M` Liquidity / `2M` Staking) needed explicit enforcement inside the `10M` premine.
4. **Cross-Chain Token Boundary:** `internal/rollup/l1_bridge.go` (L1↔L2 prototype) and `contracts/ONXCToken.sol` (standalone fixed-cap ERC-20) lacked 1:1 native backing; EVM DeFi requires a dedicated 18-decimal wrapped asset with exact `10^9` scaling.
5. **DeFi AMM Safety:** `OenexaLiquidityPool.sol` lacked `removeLiquidity`, `nonReentrant`, `MINIMUM_LIQUIDITY`, slippage bounds, and deadlines; `oenexa-liquidity` used floating-point arithmetic.
6. **Edge JSON-RPC Routing:** `oenexa-infra/caddy/Caddyfile` issued an HTTP `301` redirect on `rpc/node/chain.oenexa.com`, breaking JSON-RPC `POST` request bodies.

## 2. Decision
Standardize the ONX Chain production architecture across the six repositories as follows:

1. **L1 Consensus, DR & Supply (`oenexa-node` @ `8a1c899`):**
   - Enforce `"OENEXA_VOTE_V1" || ChainID(8 BE)` vote domain separation, polka re-proposal liveness, `>2/3` `CommitVotes` certificates on block/snapshot sync, and `EnsureHWMFloor` on `validator_hwm.json`.
   - Enforce `core.NewMainnetGenesisConfig` splitting the `10M` premine into `5M` Treasury + `3M` Liquidity Reserve + `2M` Staking Bootstrap (zero double-allocation) and mathematically verified integer-shift ceiling `99,999,999.969 ONXC < 100M ONXC`.
   - Maintain fail-closed `[zk] enabled = false` + `require_audit_manifest = true`, loopback RPC/metrics defaults (`127.0.0.1:8545`, `127.0.0.1:9090`), `bootstrap_peers = []` validated via `oenexa-node config validate`, and `7` Prometheus alert rules.
2. **Canonical `ONXTX01` Codec & Dual SDKs (`oenexa-node`):**
   - Adopt big-endian `ONXTX01` binary codec (`internal/core/tx_codec.go`) with legacy `gob` decode fallback.
   - Expose public Go SDK (`github.com/oenexa/oenexa/pkg/sdk`) and strict zero-dependency TypeScript SDK (`@oenexa/onx-sdk`) locked by shared vectors (`sdk/test-vectors/tx-vectors.json`), alongside Rosetta v1.4.14 conformance (`conformance_v14_test.go`) and `42`-method OpenAPI 3.1 parity.
3. **Stateless Explorer & Exact `BigInt` Accounting (`oenexa-explorer` @ `a753c73`):**
   - Keep `oenexa-explorer` strictly stateless (zero database per `ADR-002` / `ADR-004`), consuming `onxc_getAddressTransactions` finalized history and exact `*_nano_str` `BigInt` fields with `42`-method OpenAPI parity.
4. **Cross-Chain & Hardened DeFi (`oenexa-contracts` @ `830dbc7`, `oenexa-liquidity` @ `7aba3cd`):**
   - Adopt Phase 1 **Validator-Attested Threshold ECDSA / Multi-Sig** bridge architecture (Phase 2 target: ZK light client) paired with native L1 escrow (`TxBridgeLock`/`TxBridgeUnlock`, gated pending custody sign-off).
   - Introduce dedicated 18-decimal `WrappedONXC.sol` (`wONXC`, `1 nano-ONXC = 10^9 wONXC wei`, `amountWei % 1e9 == 0` dust-rejecting burns, role separation, replay protection, per-tx/24h epoch rate caps) while leaving `ONXCToken.sol` distinct.
   - Harden `OenexaLiquidityPool.sol` (`removeLiquidity`, `nonReentrant`, `MINIMUM_LIQUIDITY`, `deadline`, slippage, balance deltas) and migrate `oenexa-liquidity` AMM math to exact `BigInt` nano-ONXC.
5. **Direct TLS RPC Edge Proxy (`oenexa-infra` @ `164d957`):**
   - Reverse-proxy `rpc.oenexa.com`, `node.oenexa.com`, and `chain.oenexa.com` directly to `oenexa-node:8545` while returning `403` on `/metrics*` and `/actuator/*`.

## 3. Consequences & Release Gates
- **Positive:** Achieves cross-language SDK parity, exact integer monetary invariants from L1 through Explorer and AMM, verified BFT finality proofs on sync, and zero-redirect JSON-RPC TLS ingress.
- **External Release Gates (Remain BLOCKED):** Independent third-party L1, ZK-circuit, and bridge/contract audits; public MPC trusted setup ceremony; legal/MiCA review; production genesis ceremony & seed multiaddrs; and explicit multi-sig governance authorization for bridge deployment, liquidity funding, and public trading.
