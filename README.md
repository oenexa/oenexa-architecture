# OENEXA Enterprise Architecture (`oenexa-architecture`)

> **Master Architecture Decision Records (ADRs), System Design & Domain Boundary Governance**  
> Governed by the Chief Technology Officer (CTO) & Chief Architect.

## 1. Authoritative Master Blueprint
The complete enterprise architecture across all 24 deliverables is maintained at:
[`blueprints/MASTER_GOVERNANCE_BLUEPRINT.md`](./blueprints/MASTER_GOVERNANCE_BLUEPRINT.md) (see also [`deliverables/README.md`](./deliverables/README.md)).

## 2. Ecosystem Blueprints & Governance Standards
- [`AI_AGENT_DEVELOPER_REPO_MAPPING.md`](./blueprints/AI_AGENT_DEVELOPER_REPO_MAPPING.md) — Autonomous polyrepo directory mapping
- [`OENEXA_ECOSYSTEM_MANIFEST.md`](./blueprints/OENEXA_ECOSYSTEM_MANIFEST.md) — Master ecosystem service & architecture manifest
- [`Developer Manifest & Feature Guides`](./blueprints/developer-manifest/README.md) — Feature-split deep dives for OENGo & OENEXA AI
- [`OENEXA_DEVELOPER_AND_AI_AGENT_GOVERNANCE_STANDARD.md`](./blueprints/OENEXA_DEVELOPER_AND_AI_AGENT_GOVERNANCE_STANDARD.md) — Engineering & AI agent governance invariants (`STD-ARC-2026-004`)
- [`DOMAIN_AND_PORTAL_DEVELOPMENT_PLAN.md`](./blueprints/DOMAIN_AND_PORTAL_DEVELOPMENT_PLAN.md) — Canonical OENEXA domain & portal routing matrix
- [`OENEXA_BANKING_GRADE_CUSTODY_AND_TRADING_PLATFORM_SPECIFICATION.md`](./blueprints/OENEXA_BANKING_GRADE_CUSTODY_AND_TRADING_PLATFORM_SPECIFICATION.md) ([feature docs](./blueprints/custody-and-trading/)) — Custody & exchange specification
- [`OX_ENGINE_AND_OENEXAHUB_BLUEPRINT.md`](./blueprints/OX_ENGINE_AND_OENEXAHUB_BLUEPRINT.md) & [`OX_ENGINE_AND_OENEXAHUB_ENTERPRISE_SPECIFICATION.md`](./blueprints/OX_ENGINE_AND_OENEXAHUB_ENTERPRISE_SPECIFICATION.md) ([feature docs](./blueprints/oxhub/)) — OX Engine & OXHUB specs

## 3. Architectural Decision Records (ADRs)
- [`ADR-001: Pure GitOps & Single Portal Entry Point (`app.oenexa.com`)`](./adrs/ADR-001-pure-gitops-and-single-portal-entrypoint.md)
- [`ADR-002: Zero Shared Databases & Strict Domain Ownership`](./adrs/ADR-002-zero-shared-databases-domain-isolation.md)
- [`ADR-003: Zero-LocalStorage Auth Architecture via In-Memory PKCE`](./adrs/ADR-003-zero-localstorage-in-memory-oauth2-pkce.md)
- [`ADR-004: Pure Autonomous Polyrepo Isolation, Database-per-Service & API-Only Communication`](./adrs/ADR-004-pure-autonomous-polyrepo-and-api-only-inter-service-communication.md)
- [`ADR-005: OX Engine & OENEXAHUB Unified Engineering Operating System`](./adrs/ADR-005-ox-engine-oenexahub-engineering-operating-system.md)
- [`ADR-006: OXHUB & OX Engine Platform Technology Stack`](./adrs/ADR-006-oxhub-technology-stack.md)

## Documentation
- [Documentation Index](docs/README.md)
- [Architecture](docs/ARCHITECTURE.md)
- [API Specification](docs/API.md)
- [Changelog](docs/CHANGELOG.md)
- [Security](docs/SECURITY.md)
- [Roadmap](docs/ROADMAP.md)
