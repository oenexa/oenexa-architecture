# Developer Manifest: OENEXA AI Core & Web Frontend

> Part of the [Developer Manifest Index](./README.md).

## 🤖 5. OENEXA AI Core (`oenexa-ai-core`) Deep Dive

### 🏛️ Architecture: Clean Hexagonal Modular Monolith
* **Why it exists:** Provides an enterprise-grade AI Operating System backend rivaling Claude, ChatGPT, Gemini, Copilot, and DeepSeek.
* **How it works:** Structured into 4 decoupled Java 25 modules:
  - `domain`: Pure business records, sealed types, and boundary interfaces with zero framework lock-in.
  - `application`: Use-case orchestrators for 10-Agent collaboration, 7-layer memory, MCP runtime, AST analysis, voice/media processing, and subscriptions.
  - `infrastructure`: PostgreSQL persistence, zero-copy NVMe SSD `MappedByteBuffer` context buffers, Redis caches, and event publishers.
  - `api`: Spring MVC REST controllers running on Java 25 virtual threads and MCP v1.0 JSON-RPC endpoints (`/api/v4/mcp/*`).

### 🤖 10-Agent Autonomous Ecosystem
* **Why it exists:** Complex enterprise software engineering requires multi-disciplinary specialization rather than single-prompt LLM generation.
* **The 10 Autonomous Personas:**
  1. `SOFTWARE_ENGINEER`: Code synthesis, AST analysis, multi-file atomic diffs.
  2. `SYSTEM_ARCHITECT`: C4 Level 1-3 modeling, hexagonal boundary enforcement.
  3. `DEVOPS_SPECIALIST`: Dockerfiles, Kubernetes manifests, CI/CD pipelines.
  4. `SECURITY_SPECIALIST`: SAST audits, secret detection, Argon2id validation.
  5. `RESEARCH_SPECIALIST`: Semantic literature retrieval, vector knowledge search.
  6. `PRODUCT_MANAGER`: PRD generation, INVEST user stories, Gherkin BDD specs.
  7. `DATA_ENGINEER`: Flyway schemas, `pgvector` indexes, NVMe mmap buffers.
  8. `QA_VERIFICATION`: Zero-mock test suites, JaCoCo coverage enforcement.
  9. `FINANCIAL_ANALYST`: Token consumption optimization, subscription quotas.
  10. `CUSTOMER_SUPPORT`: Release notes, interactive API documentation.
* **ReAct Self-Healing:** Failed test runs trigger automatic reflection cycles with root cause analysis and patch iteration until verification succeeds with exit code 0.

### 🧠 7-Layer Memory Hierarchy
* **L1 Thread Context:** Java 25 Scoped Values / Virtual Thread Local (< 1 µs).
* **L2 Turn Memory:** In-process concurrent LRU cache for 50 sliding turns (< 10 µs).
* **L3 Scratchpad:** Blackboard working memory cleared on goal completion (< 50 µs).
* **L4 Fast Context Buffer:** Zero-copy NVMe SSD `MappedByteBuffer` (< 500 µs).
* **L5 Relational Store:** PostgreSQL 15 ACID persistence (< 5 ms).
* **L6 Semantic Vector Space:** `pgvector` / in-memory cosine store (< 20 ms).
* **L7 Cold Storage Archive:** MinIO / S3 encrypted archive (< 100 ms).

### 🔌 Model Context Protocol (MCP v1.0)
* Exposes standardized JSON-RPC 2.0 endpoints at `/api/v4/mcp/*` for tools, resources, and prompt templates, allowing seamless interoperability with Claude Desktop, Cursor, and IDE extensions.

### ⚖️ Quality Invariants
* **Zero-Mock Policy:** 100% in-process real verification without Mockito.
* **Single Responsibility Principle:** Strict limit of under 400 lines per file.

---

## 💻 6. OENEXA AI Web (`oenexa-ai-web`) Deep Dive

### 🎨 Architecture & Interactive Studios
* **Why it exists:** Delivers a world-class developer workspace combining Monaco code editing with autonomous agent orchestration and memory telemetry.
* **How it works:**
  - **10-Agent DAG Inspector:** Visualizes multi-agent plan execution with live status badges, tool outputs, and ReAct reflection drawers.
  - **7-Layer Memory Telemetry Modal:** Real-time visual gauges tracking memory hit rates, eviction stats, and NVMe SSD mmap cache latency.
  - **Monaco Code Editor:** Integrated `@monaco-editor/react` with Java/TypeScript syntax highlighting, dark/light theme syncing, and one-click patch application.
  - **Multimodal Studios:** Real-time microphone audio transcription, SVG architecture diagram visualizer, and subscription quota gauges.
* **Testing & Verification:** 10/10 Vitest tests running against real JSDOM component mounts with zero mocks; production bundle compiles cleanly via Vite 5.
