# OX Engine & OXHUB — CI/CD Pipeline & Repository Structure

> Part of the [OXHUB Enterprise Specification](../OX_ENGINE_AND_OENEXAHUB_ENTERPRISE_SPECIFICATION.md).

## 3. CI/CD Architecture: The OX Pipeline System

OX Engine replaces external CI/CD pipelines (such as GitHub Actions) with a single, sovereign execution pipeline engine: **OX Workflow**.

### 3.1 Pipeline Topology

```
                  ox.yaml Pipeline Lifecycle
  ┌─────────────────────────────────────────────────────────┐
  │ 1. VALIDATE ──► 2. SECURITY ──► 3. TEST ──► 4. BUILD    │
  │      ▲               ▲             ▲           ▲        │
  │      └───────────────┴─────────────┴───────────┘        │
  │                 Law 6 & Law 7 Guard                     │
  │                          │                              │
  │                          ▼                              │
  │ 5. PACKAGE ──► 6. DEPLOY ──► 7. VERIFY ──► 8. RELEASE   │
  │                                   ▲            ▲        │
  │                                   └────────────┘        │
  │                               Four-Eyes & Evidence Seal │
  └─────────────────────────────────────────────────────────┘
```

### 3.2 Canonical `ox.yaml` Specification

```yaml
version: "1.0.0"
name: oenexa-ecosystem-pipeline
pipeline:
  - id: validate
    name: Code Quality & Style Enforcement
    commands:
      - ox validate --strict
      - ox governance --law-7 --ceiling=384

  - id: security
    name: DevSecOps Vulnerability & Secret Audit
    commands:
      - ox security --gitleaks --semgrep --trivy
      - ox policy evaluate --opa=policies/banking.rego

  - id: test
    name: Zero-Mock Unit & Integration Suite
    environment:
      LAW_6_ZERO_MOCK: "strict"
    commands:
      - ox test --all --coverage --min=90.0

  - id: build
    name: Deterministic Production Compilation
    commands:
      - ox build --target=production --deterministic

  - id: package
    name: Container Packaging & SBOM Generation
    commands:
      - ox package --sbom --cosign-sign

  - id: deploy
    name: GitOps Environment Rollout
    target: production
    strategy: canary
    commands:
      - ox deploy --gitops --argocd --health-probe

  - id: verify
    name: Synthetic Health & SLO Compliance Check
    commands:
      - ox verify --synthetic --slo=99.99

  - id: release
    name: Evidence Sealing & Traceability Matrix Sync
    commands:
      - ox evidence generate --canonical-json --sha256
      - ox release seal --matrix-sync
```

### 3.3 Uniform Execution Targets

OX Workflow executes identically across all targets:
- **Local Developer Machine:** Fast sandbox container execution via `ox pipeline run`.
- **Docker Compose:** Isolated multi-service network for automated integration testing.
- **Kubernetes Cluster:** Scalable ephemerally provisioned pod sandboxes managed by `ox-runner`.
- **Cloud Runner Pools:** Bare-metal runners on dedicated VPS instances (`62.210.92.60`).

---

## 4. Repository Structure & Directory Conventions

### 4.1 Platform Repositories Directory (21 Dedicated Repositories)

```
OENEXA Platform Repositories
├── ox-engine          # Core operating system daemon, scheduler & kernel (Go)
├── ox-ui              # Developer portal & unified console (Next.js/React/shadcn)
├── ox-api             # Gateway OpenAPI & gRPC Protobuf definitions
├── ox-identity        # FIDO2, WebAuthn, Passkeys & SSO authority
├── ox-workflow        # Pipeline DAG parser, job engine & validator
├── ox-runner          # Sandbox job executor (Docker, K8s, gVisor)
├── ox-agent           # Autonomous AI engineering swarm service
├── ox-build           # Deterministic hermetic build orchestrator
├── ox-deploy          # GitOps deployment & rollout controller
├── ox-security        # Automated SAST, DAST, Secret & Container scanner
├── ox-governance      # Law 6, Law 7 & Four-Eyes policy enforcement
├── ox-policy          # OPA Rego policies & banking rules
├── ox-evidence        # Immutable RFC 8785 evidence collection service
├── ox-audit           # Tamper-evident SIEM and event log ledger
├── ox-monitoring      # Telemetry, OpenTelemetry collector & SLO engine
├── ox-catalog         # Microservice catalog & dependency graph
├── ox-notification    # Alerting, webhooks & Slack/PagerDuty routing
├── ox-compliance      # ISO 20022, FATF Travel Rule & MiCA validator
├── ox-cli             # Universal `ox` command-line utility
├── ox-sdk-go          # Official Golang client library
└── ox-sdk-ts          # Official TypeScript/JavaScript client library
```

### 4.2 Standard `ox-engine/` Directory Structure

```
ox-engine/
├── cmd/
│   ├── ox/                   # Universal CLI executable entrypoint
│   └── ox-server/            # Core engine gRPC / HTTP daemon
├── internal/
│   ├── config/               # Viper / environment configuration loader
│   ├── core/                 # Core engine domain entities & interfaces
│   ├── workflow/             # DAG parsing, topological sort & state machine
│   ├── runner/               # Process isolation, container runners, executor
│   ├── security/             # Token binding, policy evaluation, signatures
│   ├── governance/           # Law 7, Law 6, and Four-Eyes rule engine
│   ├── evidence/             # RFC 8785 Canonical JSON & SHA-256 hasher
│   ├── telemetry/            # Prometheus metrics, OpenTelemetry tracing
│   └── storage/              # PostgreSQL GORM/pgx, Redis, MinIO drivers
├── pkg/
│   ├── client/               # Reusable Go client library
│   └── proto/                # Compiled protobuf Go packages
├── api/                      # OpenAPI 3.1 REST specifications
├── proto/                    # Protobuf v3 gRPC definitions
├── configs/                  # Base configuration templates (yaml)
├── deployments/              # Kubernetes Helm charts & ArgoCD Application manifests
├── infrastructure/           # Terraform modules for cloud infrastructure
├── scripts/                  # Shell utilities (setup, verify, drill)
├── docs/                     # Architecture documentation and guides
├── testing/                  # Deterministic test fixtures & mock-free drivers
├── evidence/                 # Local evidence workspace before sync
├── security/                 # Semgrep, Gitleaks, and Trivy rule files
├── monitoring/               # Grafana dashboards & Prometheus alerts
└── workflows/                # Canonical pipeline definitions (ox.yaml)
```
