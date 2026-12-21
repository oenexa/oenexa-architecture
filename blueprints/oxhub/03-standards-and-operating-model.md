# OX Engine & OXHUB — Development Standards & Operating Model

> Part of the [OXHUB Enterprise Specification](../OX_ENGINE_AND_OENEXAHUB_ENTERPRISE_SPECIFICATION.md).

## 5. Development Standards & Repository Mandates

### 5.1 Mandatory Repository Files

Every repository in the OENEXA ecosystem must contain the following 7 standard files in its root:
1. `README.md`: Purpose, prerequisites, quickstart, architecture summary, and maintainers.
2. `CONTRIBUTING.md`: Workflow rules, branch naming (`feat/`, `fix/`, `perf/`), and PR checklist.
3. `ARCHITECTURE.md`: High-level domain boundaries, component diagram, and invariants.
4. `SECURITY.md`: Vulnerability reporting protocol, encryption standards, and security SLA.
5. `ROADMAP.md`: Versioning milestones, active deliverables, and technical backlog.
6. `CODEOWNERS`: Explicit ownership mapping defining primary reviewers for every subsystem.
7. `LICENSE`: Legal licensing declaration (e.g. Apache 2.0 or Proprietary Commercial).

### 5.2 Uniform Developer Command Structure

Every repository must support the uniform `ox` command interface:

```bash
ox validate    # Executes format check, linters, and Law 7 line ceiling validation
ox security    # Executes secret detection, SAST vulnerability scan, and OPA rules
ox test        # Executes zero-mock test suite enforcing Law 6 (100% pass rate)
ox build       # Compiles production artifacts deterministically
ox deploy      # Triggers GitOps rollout or container deployment
ox audit       # Scans for legacy artifacts (oengo) and checks Four-Eyes rules
ox evidence    # Generates RFC 8785 Canonical JSON evidence with SHA-256 hash
```

---

## 6. Engineering Organization Operating Model

To scale OX Engine and OENEXAHUB across an institutional enterprise, engineering responsibilities are structured into 6 cross-functional platform teams:

```
                         ENGINEERING LEADERSHIP COUNCIL
                     (CTO · VP Engineering · Chief Architect)
                                      │
     ┌──────────────────┬─────────────┼─────────────┬──────────────────┐
     ▼                  ▼             ▼             ▼                  ▼
┌──────────┐      ┌──────────┐  ┌──────────┐  ┌──────────┐       ┌──────────┐
│ Platform │      │DevEx Team│  │ Security │  │AI Engin. │       │  Infra   │
│   Team   │      │          │  │   Team   │  │   Team   │       │   Team   │
└──────────┘      └──────────┘  └──────────┘  └──────────┘       └──────────┘
     │                  │             │             │                  │
     ▼                  ▼             ▼             ▼                  ▼
• OX Engine        • OX CLI      • OX Security • OX Agent         • K8s / Helm
• OX Workflow      • OX UI       • OX Identity • OX Automation    • Terraform
• OX Runner        • OX SDK      • Compliance  • Autonomous Ops   • ArgoCD / SRE
```

1. **Platform Team:** Owns the OX Engine daemon, OX Workflow DAG engine, and OX Runner sandboxes.
2. **Developer Experience (DevEx) Team:** Owns the `ox` CLI, OENEXAHUB UI console, and official SDKs (`ox-sdk-go`, `ox-sdk-ts`).
3. **Security Team:** Owns OX Security, Keycloak/OX Identity, WebAuthn passkeys, OPA policies, and compliance scanning.
4. **AI Engineering Team:** Owns OX Agent autonomous swarms, automated code review agents, refactoring, and AI verification.
5. **Infrastructure & SRE Team:** Owns Kubernetes clusters, Terraform IaC, ArgoCD, Prometheus/Grafana observability, and disaster recovery drills.
6. **Governance & Audit Team:** Owns engineering standards, Four-Eyes governance approval gates, evidence ledgers, and regulatory compliance.
