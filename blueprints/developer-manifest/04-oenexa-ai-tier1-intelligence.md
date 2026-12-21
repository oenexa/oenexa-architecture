# Developer Manifest: OENEXA AI Tier-1 Intelligence Engines

> Part of the [Developer Manifest Index](./README.md).

## Architecture Baseline

`oenexa-ai-core` serves as the ecosystem intelligence layer using the 4-module Clean Hexagonal Monolith (`:domain`, `:application`, `:infrastructure`, `:api`) in Java 25 LTS & Spring Boot 4.1.1, paired with `oenexa-ai-web`. Core invariants: Java 25 Virtual Threads, pure Java records in `:domain`, `< 385`-line files, and 100% Zero-Mock tests.

## Intelligence Subsystems (Phases 3–12)

| Phase / Engine | Purpose & Core Mechanics | Key Endpoints / Components |
| :--- | :--- | :--- |
| **Gateway & Model Router** | Multi-tenant rate/cost governance and provider-agnostic routing across Claude, Gemini, OpenAI, DeepSeek, and Ollama. | `/api/v4/gateway/*`, `/api/v1/engineer/*` |
| **Phase 3 — Enterprise RAG** | Hybrid lexical + dense vector retrieval across `REPOSITORY`, `ARCHITECTURE`, `ADR`, `POLICY`, `RUNBOOK`, `INCIDENT` scopes (`< 32k` token budget + citation faithfulness check). | `/api/v1/rag`, `/api/v1/knowledge` |
| **Phase 4 — Prompt Registry** | Versioned (`1.0.0`, `1.1.0`) YAML prompt templates for 9 engineering roles with deterministic `{{key}}` interpolation (`prompts/*.yaml`). | `/api/v4/prompts/*`, `PromptRegistryService.java` |
| **Phase 5 — Compliance & Audit** | Automated audits for `GDPR`, `EU_AMLD5_AMLD6`, `OWASP_TOP_10`, `ZERO_TRUST_RBAC`, `PQC_POST_QUANTUM` (verifying ML-DSA-65 digests & double-entry equality). | `/api/v4/governance/*` |
| **Phase 6 — Incident Triage** | Classifies severity (`P1_CRITICAL`–`P4_LOW`), root-cause category (`JVM_RESOURCE_EXHAUSTION`, `DATABASE_INFRASTRUCTURE`, etc.), and dispatches verified runbooks (`RUNBOOK-JVM-001`, etc.). | `/api/v4/incidents/triage`, `governanceObservabilityService.ts` |
| **Phase 7 — Risk & Fraud** | Pre-deploy blast-radius checks blocking unsafe DDL (`DROP`, `TRUNCATE`); real-time Sybil/credential-stuffing mitigation (`QUARANTINE_SUSPEND`, `CHALLENGE_MFA`, `THROTTLE_RATE_LIMIT`, `ALLOW`). | `/api/v4/risk/deployment/evaluate`, `/api/v4/risk/fraud/assess`, `riskFraudService.ts` |
| **Phase 8 — Docs, Analytics & Support** | Generates MADR ADRs, specs, runbooks & API contracts; tracks token/USD/p95 telemetry; answers CLI support queries (`./gradlew test`, `npm test -- --run`). | `/api/v4/documents/generate`, `/api/v4/analytics`, `/api/v4/support/query`, `documentAnalyticsService.ts` |
| **Phase 9 — Assistant UI** | `EnterpriseAssistantTab.tsx` in `oenexa-ai-web` (`Repository`, `DevOps`, `Security`, `Docs`, `Incident/SRE`, `Prompt Registry` views; `19` test files, `99/99` Vitest tests, Vite build `9.07s`). | `PlatformNavigationBar.tsx`, `EnterpriseAssistantTab.test.tsx` |
| **Phase 10 — Knowledge Standards** | Grounded enterprise templates/standards under `oenexa-ai-core/knowledge/` (`architecture`, `repository`, `coding`, `security`, `devops`, `api`, `adr-template`, `runbook-template`). | `knowledge/*.md`, `prompts/*.yaml` |
| **Phase 11 — Integrations & OpenAPI** | HMAC SHA-256 GitHub/GitLab webhook ingestion, local repo AST/coverage inspection, and OpenAPI 3.1 contract export. | `/api/v4/integrations/{webhooks,repos/inspect,openapi/export}`, `enterpriseIntegrationService.ts` |
| **Phase 12 — Swarm Orchestration** | Compiles directive DAG `SwarmExecutionPlan` and runs isolated Java 25 Virtual Threads (`oenexa-vthread-swarm-*`, speedup $S = \frac{\sum T_{seq}}{\max(T_{agent}) + T_{barrier}}$). | `/api/v4/agents/swarm/execute`, `/api/v4/agents/swarm/{planId}/status` |
