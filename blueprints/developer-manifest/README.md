# OENEXA Ecosystem — AI Developer Manifest & Feature Knowledge Base

> Split by product and feature from the legacy `OENEXA_AI_DEVELOPER_MANIFEST.md` monolith.

## Feature Manifests

- [01 — OENGo Commerce Web & API Architecture](./01-oengo-web-and-api.md)
- [02 — OENGo Changelog, Compliance & RFC-7807 Notes](./02-oengo-changelog-and-rfc7807.md)
- [03 — OENEXA AI Core & Web Architecture](./03-oenexa-ai-core-and-web.md)
- [04 — OENEXA AI Core Tier-1 Central Intelligence Upgrade](./04-oenexa-ai-tier1-intelligence.md)

---

## 🏗️ 1. Global Architecture Overview
The Oenexa Ecosystem follows a Workspace Umbrella / Polyrepo Architecture comprising three decoupled system pairs:
1. **AI Operating System Platform**:
   - `oenexa-ai-core`: Clean Hexagonal Modular Monolith backend (Java 25, Spring Boot 4.1.1, Spring AI 2.0.1, 10-Agent Autonomous DAG, 7-Layer Memory Hierarchy, MCP v1.0).
   - `oenexa-ai-web`: High-performance AI Operating System web frontend (React 18, Vite 5, TypeScript, Monaco Editor, 10-Agent DAG Inspector, Memory Telemetry).
2. **Blockchain & Ledger Platform**:
   - `oenexa-node`: Layer-1 Post-Quantum blockchain daemon (Go 1.26, ML-DSA-65, Wazero WASM VM, JSON-RPC 8545).
   - `oenexa-explorer`: Network explorer and visual block dashboard (React 18, Vite 6).
3. **Commerce & Banking Stack**:
   - `oengo-api`: Enterprise food delivery & banking relayer gateway (Go 1.26, Gin, GORM, PostgreSQL).
   - `oengo-web`: Multi-role consumer food ordering storefront (Next.js 16, React 19).
