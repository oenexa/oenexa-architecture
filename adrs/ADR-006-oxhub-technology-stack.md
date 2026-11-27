# ADR-006: OXHUB & OX Engine Platform Technology Stack

- **Status**: ACCEPTED
- **Date**: 2026-11-27
- **Author**: OX Agent
- **Context**: Supersedes generic fallback defaults in the OXHUB Master Prompt (Rule 7) to align with the existing, ratified OENEXA OX Engine stack (`OX_ENGINE_AND_OENEXAHUB_ENTERPRISE_SPECIFICATION.md` and `ADR-005`).

## 1. Context
During OXHUB reverse-engineering (Phase 0), 12 `ox-*` repositories are already implemented and deployed on the bare-metal VPS using a Go + Next.js/TypeScript + PostgreSQL + Redis + Docker + Caddy stack. Meanwhile, existing business-domain AI services (`oenexa-ai-core`) run on Java. A clear ADR is required so no unintended dual-stack fragmentation occurs within OXHUB.

## 2. Decision
All OXHUB and OX Engine control-plane services standardize on the **already-active stack**:
1. **Frontend:** Next.js 15 (App Router), React 19, TypeScript 5.x, TailwindCSS, shadcn/ui patterns, TanStack Query.
2. **Backend Control Plane (`ox-*`):** Go 1.23+/1.26 microservices (`ox-engine`, `ox-api`, `ox-identity`, `ox-repository`, `ox-workflow`, `ox-runner`, `ox-security`, `ox-evidence`, `ox-governance`, `ox-monitor`, `ox-agent`) exposing REST (OpenAPI 3.1) and gRPC (Protobuf v3).
3. **Database & State:** PostgreSQL 17 (`ox_platform` database via PgBouncer, migrating all current in-memory/JSON state to ACID tables) + Redis 7 (`oenexa-redis`) for sessions, rate-limits, queues, and locks.
4. **Git Storage & Edge:** Real bare Git repositories (`git` / `git-http-backend` + SSH) behind Caddy TLS reverse proxy (`hub.oenexa.com`, `ox-api.oenexa.com`).
5. **External Ecosystem Interop:** Existing Java/Spring Boot services (such as `oenexa-ai-core`) remain independent bounded contexts communicating strictly over HTTP/gRPC contracts per `ADR-002` and `ADR-004`.

## 3. Consequences
- **Positive:** Eliminates rewriting 12 working Go modules and preserves the single `go.work` workspace, fast static Alpine Docker builds (<25 MB), and native `os/exec` Git plumbing.
- **Negative / Work Required:** Current in-memory maps (`ox-identity`) and JSON state files (`ox-repository`) must be migrated to PostgreSQL 17 and Redis 7 with zero-downtime reversible SQL migrations.
