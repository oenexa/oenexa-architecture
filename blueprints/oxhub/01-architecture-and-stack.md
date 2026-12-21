# OX Engine & OXHUB — Executive Mandate & Technology Stack

> Part of the [OXHUB Enterprise Specification](../OX_ENGINE_AND_OENEXAHUB_ENTERPRISE_SPECIFICATION.md).

## 1. Executive Summary & Architectural Mandate

**OX Engine** is the engineering operating system powering **OENEXAHUB**. Following patterns established by industry-defining engineering organizations—**Google** (Borg/Piper), **GitHub** (Actions/Octokit), **GitLab** (AutoDevOps), **Backstage** (Service Catalog), **Stripe** (Sorbet/Internal DevX), **Coinbase** (Odin/Bifrost), and **Cloudflare** (Workers Runtime)—OX Engine unifies repository management, continuous verification, infrastructure management, automated security, compliance, autonomous agents, and release evidence into a single cohesive control plane.

OX Engine replaces fragmented third-party CI/CD runners (such as external GitHub Actions runners) with a completely self-hosted, sovereign, deterministic execution environment adhering to banking-grade safety laws:
- **Law 6 (Zero-Mock Invariant):** 100% deterministic test execution against real services or immutable state fixtures.
- **Law 7 (Code Brevity Ceiling):** Strictly $< 385$ lines of code per implementation file across `.ts`, `.tsx`, `.sol`, and `.go`.
- **Four-Eyes Governance:** Non-negotiable separation: $\text{Creator} \neq \text{Reviewer} \neq \text{Approver}$.
- **Zero Legacy Presence:** Guaranteed absence of legacy artifacts across code, configs, and schemas.

---

## 2. Technology Stack & Component Architecture

### 2.1 Technology Stack Matrix

| Domain | Technology Selection | Architectural Rationale & Standards |
| :--- | :--- | :--- |
| **Frontend Portal** | React 19, TypeScript 5.7+, Next.js 15, TailwindCSS v4, TanStack Query v5, shadcn/ui | Server-side rendering (SSR), streaming hydration, zero-localStorage token architecture, dark/light theme tokens. |
| **Backend Core** | **Go (Golang 1.23+)** | Ultra-high throughput, static single-binary compilation, sub-millisecond GC pauses, zero external runtime dependency, native concurrency primitives (`goroutines`, `channels`). |
| **Inter-Service IPC** | gRPC (HTTP/2), Protobuf v3, REST / OpenAPI v3 | Strongly typed contracts, binary wire serialization, backwards-compatible schema evolution, high-performance streaming. |
| **Primary Persistence** | PostgreSQL 17 (WAL-G PITR Enabled) | ACID-compliant transactional persistence, row-level security (RLS), relational integrity, JSONB semi-structured event logs. |
| **Cache & State** | Redis 7.4 (In-Memory Cluster) | Distributed locking (Redlock), pipeline execution lease arbitration, ephemeral session storage, rate limiting. |
| **Message Streaming** | Apache Kafka (Event Sourcing) | Durable append-only event logs, CNCF CloudEvents v1.0 standard, consumer group rebalancing, audit trail replayability. |
| **Log & Search** | OpenSearch 2.17 | Distributed full-text search, audit trail querying, SIEM log parsing, real-time developer search index. |
| **Object Storage** | MinIO (Self-Hosted) / S3-Compatible | S3 API-compatible immutable artifact storage, WORM (Write Once Read Many) policy, evidence sealing. |

### 2.2 Platform Infrastructure Stack

```mermaid
flowchart TD
    subgraph Ingress ["Edge & Gateway Layer"]
        Caddy["Caddy Edge TLS Router"]
        Kong["Kong / Envoy API Gateway"]
    end

    subgraph Mesh ["Service Mesh & Identity (Istio)"]
        Vault["HashiCorp Vault (Secrets/KMS)"]
        Keycloak["Keycloak / OX Identity (OIDC/FIDO2)"]
    end

    subgraph Compute ["Compute & Orchestration Layer (Kubernetes)"]
        Argo["ArgoCD GitOps Operator"]
        OXEngine["OX Engine Daemonset / Controllers"]
        OXRunners["OX Runner Sandbox Pools"]
    end

    subgraph Storage ["Persistent Infrastructure Layer"]
        Postgres["PostgreSQL 17 Primary + Replica"]
        RedisCluster["Redis Cluster (State/Cache)"]
        KafkaCluster["Kafka Brokers (Event Backbone)"]
        MinIOCluster["MinIO Distributed Storage (Artifacts)"]
    end

    Caddy --> Kong
    Kong --> Mesh
    Mesh --> Compute
    Compute --> Storage
    Argo --> Compute
```

- **Container Runtime:** Docker Engine / containerd with gVisor / Kata Containers sandboxing for arbitrary runner jobs.
- **Orchestration:** Kubernetes v1.31+ with Horizontal Pod Autoscalers (HPA) and Custom Resource Definitions (CRDs).
- **GitOps Engine:** ArgoCD with declarative pull-based synchronization and automated drift reconciliation.
- **Infrastructure as Code:** Terraform with state locking in PostgreSQL/S3 and OPA policy checking.
- **Secrets Management:** HashiCorp Vault with dynamic ephemeral credential generation and SPIFFE/SPIRE workload attestation.
- **Service Mesh:** Istio with mTLS STRICT mode, transparent traffic encryption, and circuit breaking.

### 2.3 Observability & Telemetry Stack

- **Metrics Collection:** Prometheus agent scraping OpenTelemetry exporters at 5s intervals.
- **Visualization:** Grafana dashboards with executive, operational, and regulatory views.
- **Log Aggregation:** Grafana Loki with Promtail ingestion and structured JSON querying.
- **Distributed Tracing:** Grafana Tempo receiving OpenTelemetry traces with trace-to-logs correlation.
- **Unified Telemetry:** OpenTelemetry SDK injected into all Go and TypeScript binaries.
- **Alerting & Paging:** Prometheus AlertManager with SLA breach, error budget exhaustion, and security incident routing.

### 2.4 Security & Compliance Stack

```
   ┌──────────────────────────────────────────────────────────┐
   │                  SECURITY CONTROL PLANE                  │
   └─────────────────────────────┬────────────────────────────┘
                                 │
     ┌───────────────────────────┼───────────────────────────┐
     ▼                           ▼                           ▼
┌───────────────┐       ┌─────────────────┐       ┌─────────────────┐
│ Code Scanning │       │Container Guard  │       │Policy & Runtime │
│ • Semgrep SAST│       │ • Trivy Scanner │       │ • Falco eBPF    │
│ • Gitleaks    │       │ • Syft / Grype  │       │ • OPA Gatekeeper│
│ • OWASP ZAP   │       │ • Cosign Signing│       │ • Audit SIEM    │
└───────────────┘       └─────────────────┘       └─────────────────┘
```

- **Authentication:** FIDO2 / WebAuthn Passkeys, hardware security keys (YubiKey), DPoP (RFC 9449) token binding.
- **Authorization:** Fine-grained Attribute-Based Access Control (ABAC) with Open Policy Agent (OPA) Rego rules.
- **Vulnerability Management:** Semgrep (SAST), Trivy (Container & SBOM), Gitleaks (Secret Prevention), OWASP ZAP (DAST).
- **Runtime Threat Detection:** Falco kernel-level eBPF monitoring for privilege escalation, unexpected syscalls, or container escapes.
- **Dependency Health:** Renovate bot automated dependency updates with Dependency-Track vulnerability monitoring.
- **Regulatory Frameworks:** Automated checks for ISO 20022 messaging, FATF Travel Rule IVMS 101, and EU MiCA crypto-asset standards.
