# Trading Risk, Security Compliance & Disaster Recovery (Phases 4–6)

> Part of the [Banking-Grade Custody & Trading Specification](../OENEXA_BANKING_GRADE_CUSTODY_AND_TRADING_PLATFORM_SPECIFICATION.md).

## 1. Automated Trading & Risk Controls

- **Risk Gate Flow:** Strategy Signal $\to$ Automated Risk Guard (Position + Daily Loss + Volatility) $\to$ Matching Engine (`REJECT & NOTIFY` on any breach).
- **Controls:** Hard per-pair position caps, 24h loss ceiling (`5%` equity auto-pause), gross exposure ceiling, 60s `> 5%` volatility circuit breaker, and `< 5ms` **Emergency Kill-Switch** revoking strategy tokens, canceling resting quotes, and locking read-only mode.
- **Backtesting:** Tick-level L2 replay computing PnL, Max Drawdown, Sharpe, Sortino, and win/loss ratios under slippage/fees.

## 2. Security Operations & AML Compliance

- **Tamper-Evident Audit:** OpenTelemetry + Grafana Loki logs serialized in RFC 8785 Canonical JSON into SHA-256 Merkle chains.
- **Real-Time Surveillance:** Geovelocity impossible travel (`> 900 km/h`), structuring detection (`sub-$10,000` smurfing patterns), real-time SDN/FATF sanctions checks, and FATF Travel Rule (`IVMS 101`) VASP exchange on transfers `>= $1,000`.

## 3. High Availability, PITR & SLOs

- **WAL-G PITR Drills:** Streaming PostgreSQL 17 Primary/Standby WAL archiving to S3/MinIO targeting `RTO < 10s`, `RPO = 0s`.

| Metric | Target SLO |
| :--- | :--- |
| API Availability / Latency | `>= 99.95%` / `P95 <= 300ms` |
| Matching Engine Availability / Latency | `>= 99.99%` / `P99 <= 50us` |
| Error Rate | `<= 0.1%` |
