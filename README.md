# Core State & Persistence Engine (R02_core_state)

**Repository ID:** `R02`  
**Architectural Layer:** `Layer 1`  
**Status:** `INITIALIZED`  
**Frozen Blueprint:** [`01_FROZEN_RELEASE/v1.0.0/FROZEN_SPEC_CANDIDATE/03_repo_blueprints/R02_CORE_STATE.md`](file:////Applications/XAMPP/xamppfiles/htdocs/AGENTIC/AVF_SPEC_REVIEW/01_FROZEN_RELEASE/v1.0.0/FROZEN_SPEC_CANDIDATE/03_repo_blueprints/R02_CORE_STATE.md)

---

## 1. Responsibility & Domain Boundaries

### OWNS:
- PostgreSQL relational schema migrations and database connection pools.
- Prisma / Drizzle ORM domain models, query repositories, and transactional boundaries.
- Canonical state machine transition engine and transition validation rules.
- Deterministic idempotency key store (`SHA256`) and mutation deduplication tables.
- Entity CRUD REST/gRPC service interfaces for upstream domain engines.

### DOES NOT OWN:
- Creative generation, story ideation, or LLM prompting (owned by `R03_creative`).
- Temporal workflow orchestration or saga compensation logic (owned by `R06_workflow`).
- Direct browser automation, worker execution, or provider protocols (owned by `R08_google_flow_adapter`, `R09_browser_worker`, `R10_flowkit_bridge`).
- Media processing, transcoding, or FFmpeg pipelines (owned by `R12_media`).

---

## 2. Primary Contracts & Schemas
- `domain-entities.schema.json`
- `event-envelope.schema.json`

---

## 3. Dependency Envelopes & Architectural Constraints

- **Allowed Inbound Dependencies:** `R03`, `R04`, `R05`, `R06`, `R13`, `R15`
- **Allowed Outbound Dependencies:** `R01`, `R14`

### Forbidden Dependencies:
- `R03` through `R13`
- `R15`
- Circular dependencies

---

## 4. Expected Deliverables & Artifacts
PostgreSQL schema migrations, Prisma/Drizzle models, State Machine transition engine, Idempotency store.

---

## 5. Invariants, Conformance & Testing

- **Invariants:** Must preserve system invariants INV-001 through INV-012.
- **Error Taxonomy:** Emits errors mapped to the 9 standard AVF error codes (`PROVIDER_RATE_LIMIT`, `AUTH_REQUIRED`, `SECURITY_CHALLENGE`, `UI_CHANGED`, `BUDGET_EXHAUSTED`, `UNSUPPORTED_CAPABILITY`, `NETWORK_TIMEOUT`, `BAD_REQUEST`, `PROVIDER_INTERNAL_ERROR`).
- **Test Coverage:** Branch coverage >= 85% with unit, migration, and transactional integration tests.
- **Observability:** Emits OpenTelemetry traces, SQL metrics, and structured logs via `R14_platform_observability`.

---
*Initialized as an independent polyrepo in accordance with AVF Architecture Baseline v1.0.0.*
