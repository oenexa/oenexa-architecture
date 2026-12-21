# OENEXA Unified Ecosystem — Master Enterprise Architecture & Governance Charter

> **Authority:** OENEXA Engineering Executive & Architecture Board (`v3.0.0`, Ratified)
> **Entry Points:** Portal `https://app.oenexa.com` | Identity `https://identity.oenexa.com`
> **Detailed Specs (Deliverables 01–24):** [`deliverables/README.md`](../deliverables/README.md)

## 1. Non-Negotiable Architecture Rules

1. **Zero Shared Databases:** Services own dedicated schemas/volumes and communicate strictly via versioned REST, gRPC, JSON-RPC, or Kafka CloudEvents ([ADR-002](../adrs/ADR-002-zero-shared-databases-domain-isolation.md), [ADR-004](../adrs/ADR-004-pure-autonomous-polyrepo-and-api-only-inter-service-communication.md)).
2. **Centralized Zero-Trust Identity:** All authentication delegates to `identity.oenexa.com` via OAuth 2.1 / OIDC (in-memory PKCE, RS256/EdDSA, rotating JWKS; [ADR-003](../adrs/ADR-003-zero-localstorage-in-memory-oauth2-pkce.md)).
3. **Single Portal Entrypoint:** Customer journeys mount under `app.oenexa.com` (`/exchange`, `/wallet`, `/pay`, `/blockchain`, `/ai`, `/oengo`, `/settings`; [ADR-001](../adrs/ADR-001-pure-gitops-and-single-portal-entrypoint.md)).
4. **Pure GitOps:** Zero manual SSH, `kubectl apply`, or console drift; ArgoCD reconciles Dev, Staging, and Production continuously.
5. **Contract & IaC Completeness:** Every API publishes OpenAPI 3.1 / AsyncAPI schemas; infrastructure is declarative Terraform / OpenTofu.
6. **Runtime Secret Injection:** Zero committed keystores or symmetric HMAC secrets; secrets flow from Vault / Scaleway Secret Manager via ExternalSecrets.

## 2. System Topology

```mermaid
flowchart LR
    Clients["Clients (Web / Mobile / Algo API)"] --> WAF["Cloudflare WAF + Caddy TLS"]
    WAF --> Shell["Portal Shell (app.oenexa.com)"]
    WAF --> Id["Identity (identity.oenexa.com)"]
    Shell --> GW["API Gateway (api.oenexa.com)"]
    GW --> Domains["Isolated Domain Services (Identity, Wallet, Exchange, Pay, L1 Node, Explorer, AI, OENGO)"]
    Domains <--> Kafka["Kafka / Strimzi (Outbox + Schema Registry + DLQ)"]
```

## 3. Repository Tiers & Deliverables Map

| Tier | Repositories | Detailed Specification |
| :--- | :--- | :--- |
| **Governance & Tooling** | `oenexa-architecture`, `oenexa-standards`, `ox-engine` | [Target Architecture & Repo Strategy](../deliverables/01_TARGET_ENTERPRISE_ARCHITECTURE.md) (D01–D04) |
| **Platform & Infra** | `oenexa-platform`, `oenexa-devops`, `oenexa-infra`, `oenexa-docs` | [Platform, DevOps & Infra](../deliverables/02_PLATFORM_AND_DEVOPS_ARCHITECTURE.md) (D05–D07) |
| **Security & Data** | `oenexa-security`, `oenexa-identity`, `oenexa-database` | [Security, Identity & Data](../deliverables/03_SECURITY_AND_IDENTITY_ARCHITECTURE.md), [Domain & API](../deliverables/04_DOMAIN_DATA_AND_INTEGRATION_ARCHITECTURE.md) (D08–D13) |
| **GitOps & SRE** | All deployable services (`oenexa-*`, `oengo-*`, `ox-*`) | [GitOps & Deployment](../deliverables/05_GITOPS_AND_DEPLOYMENT_GOVERNANCE.md), [SRE & DR](../deliverables/06_SRE_INCIDENT_AND_DISASTER_RECOVERY.md) (D14–D20) |
| **Compliance & Roadmap** | Ecosystem-wide audit, migration, and risk register | [Compliance, Debt & Roadmap](../deliverables/07_COMPLIANCE_DEBT_AND_ROADMAP.md) (D21–D24) |

## 4. RACI & Sign-Off Gates

| Area | Responsible | Accountable | Consulted | Informed |
| :--- | :--- | :--- | :--- | :--- |
| **Enterprise Blueprint & ADRs** | Enterprise Architect | CTO | Domain Leads | All Engineers |
| **GitOps, CI & Deployments** | Platform / SRE | VP Engineering | Security Lead | Product Owners |
| **Security, IAM & Secret Controls** | Security Engineer | CISO | Compliance / Legal | CTO |
| **Domain Code & Zero-Mock Tests** | Domain Squads | Tech Lead | QA / Architecture | Release Manager |
