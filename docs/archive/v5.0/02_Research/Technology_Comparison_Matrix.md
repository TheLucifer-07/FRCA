# Technology Comparison Matrix & Compatibility Baseline

| Document Metadata | Details |
| :--- | :--- |
| **Document ID** | `RES-TECH-001` |
| **Version** | 2.0 |
| **Status** | RESEARCHED — supporting choices remain proposed pending validation |
| **Document Owner** | Member 1 (Architect) |
| **Intended Audience** | Engineering Team, Reviewers |
| **Last Updated** | 2026-12-12 |

---

## 1. Purpose

Provides a comparative evaluation of candidate technology layers and the questions that remain before selection. The only confirmed stack elements are React, JavaScript ES6+, JSX, and Vite. All supporting libraries, backend, database, ML, operations, and test tools remain proposed; listed versions are dated research observations, not approved pins. No dependency set was installed or resolved as a whole.

---

## 2. Layer-by-Layer 14-Dimension Technology Evaluation

### 2.1 Confirmed Frontend Baseline and Proposed Supporting Libraries

| Criterion | Evaluation |
| :--- | :--- |
| **Purpose** | Staff-facing SPA for Professors, HODs, Principal, Management, and Admins (zero student portal). |
| **Alternatives** | Vue 3, SvelteKit, Next.js (TS), Angular, plain server-rendered Jinja2/HTMX. |
| **Selection Reasoning** | React + JavaScript + JSX + Vite are explicitly confirmed by the project owner. Supporting libraries and review-time targets are proposals and require accessibility, compatibility, security, and licensing review. |
| **Advantages** | Vite offers a development/build toolchain; its current version and production configuration must be rechecked before adoption; declarative server-state caching & optimistic rollbacks via TanStack Query; accessible headless primitives via Radix/shadcn (`tsx: false`); runtime schema safety via Zod `v4.6.2` + JSDoc instead of TS. |
| **Limitations** | Lack of static compile-time type checking means API payload mismatches surface at runtime unless guarded by Zod + ESLint + Vitest contract tests. |
| **Performance** | A static client build is a candidate deployment pattern; bundle size and campus network behavior require measurement. |
| **Security** | Security depends on safe rendering, context-appropriate browser controls, server-side validation and authorization, and a selected session design reviewed against the threat model. No single framework behavior is a complete XSS or CSRF control. |
| **Licensing** | License terms must be verified for the exact selected releases and any transitive dependencies. |
| **Resource Usage** | No application runtime resource usage is measured in this research. |
| **Maintenance** | Massive ecosystem; standard JS ES6+ lowers onboarding friction for future student cohorts. |
| **MVP Suitability** | Confirmed framework/build baseline; supporting tools remain proposed (`jsconfig.json` + `components.json` `"tsx": false`). |
| **Production Suitability** | Production suitability and concurrency remain unmeasured. |
| **Integration** | Consumes the reviewed human-readable API contract; implementation validation remains future work. |
| **Exit Strategy** | Feature-sliced modules (`src/features/*`) decouple UI from API client (`src/lib/apiClient.js`); individual libraries (e.g., Recharts) are wrapped behind local chart components. |

#### Frontend Library Necessity Classification
| Library | Classification | Justification |
| :--- | :--- | :--- |
| **React `19.3.x`, Vite `8.4.x`, React Router `8.5.x`** | **PROPOSED; compatibility review required** | Core UI runtime, confirmed build tool, role-protected routing. |
| **Tailwind CSS `4.3.x` + shadcn/ui (`tsx: false`)** | **PROPOSED; compatibility review required** | Accessible tables, dialogs, badges, keyboard navigation without custom CSS debt. |
| **TanStack Query `5.108.x`** | **PROPOSED; compatibility review required** | Eliminates manual `useEffect` fetch races, handles caching, polling active sessions, and mutations cleanly. |
| **React Hook Form `7.93.x` + Zod `4.6.x`** | **PROPOSED; compatibility review required** | Replaces missing TypeScript safety with runtime schema validation on forms and API responses. |
| **Vitest `5.1.x` + React Testing Library `16.3.x` + ESLint + Prettier** | **PROPOSED; compatibility review required** | Prevents JS typos, enforces zero `.ts`/`.tsx` files, verifies UI workflows. |
| **Recharts `3.11.x`** | **PROPOSED; verify accessibility and compatibility** | Consider for aggregate analytics if selected after requirements review. |
| **Playwright `1.65.x`** | **PROPOSED; accessibility and compatibility review required** | Verifies end-to-end professor review -> mock ECAP sync flows. |
| **Redux / Zustand** | **NOT EVALUATED / NOT SELECTED** | Consider only if measured client-state needs justify the added state-management dependency. |

---

### 2.2 Proposed Backend Candidates: Python 3.12+ + FastAPI + Pydantic v2 + SQLAlchemy 2.1 + Alembic + Uvicorn

| Criterion | Evaluation |
| :--- | :--- |
| **Purpose** | Modular monolith REST API, RBAC enforcement, academic scheduler, attendance state engine, and ECAP outbox integration. |
| **Alternatives** | Django + DRF, Node.js (Express/Fastify), Go (Gin/Fiber), Spring Boot. |
| **Selection Reasoning** | AI & DS team fluency in Python; FastAPI and Pydantic are candidates for request handling and validation; authorization, interoperability, package compatibility, and model integration need project-specific design and testing. |
| **Advantages** | Automatic request/response schema validation; async + sync route flexibility; explicit SQLAlchemy 2.1 ORM control over PostgreSQL locks/CTEs; clean Alembic migration history. |
| **Limitations** | Python GIL limits CPU-bound concurrency inside a single process (mitigated by offloading CV to edge workers and running multi-worker Uvicorn/Gunicorn). |
| **Performance** | Throughput has not been measured. Define a representative workload and benchmark candidate deployment before sizing. |
| **Security** | These libraries can support validation, parameterized persistence, and dependency injection; they do not automatically guarantee authorization or injection safety. Review each query and scope check. |
| **Licensing** | MIT (FastAPI, Pydantic, SQLAlchemy, Alembic, Uvicorn); LGPL-3.0-only (`psycopg` 3 package). |
| **Resource Usage** | Memory and CPU depend on runtime, workloads, concurrency, dependencies, and configuration; measure on the target system. |
| **Maintenance** | A layered separation is a candidate. Contract completeness and maintenance cost depend on implementation and review. |
| **MVP Suitability** | High velocity; zero microservice IPC overhead. |
| **Production Suitability** | Modular monolith scales horizontally behind a load balancer; background workers scale independently. |
| **Integration** | `psycopg 3` to PostgreSQL; `httpx` to ECAP adapter; The present interface specification is Markdown; generated runtime contracts, if later needed, require a separate implementation decision. |
| **Exit Strategy** | Domain logic lives in framework-agnostic Python service classes (`services/`), making framework swap low-cost. |

---

### 2.3 Proposed Database Candidate: PostgreSQL

| Criterion | Evaluation |
| :--- | :--- |
| **Purpose** | Single authoritative transactional store for academics, sessions, attendance versions, audit logs, durable jobs, and ECAP outbox. |
| **Alternatives** | MySQL 8, MongoDB, SQLite, PostgreSQL + Redis + Vector DB. |
| **Selection Reasoning** | PostgreSQL offers transactional and indexing capabilities relevant to this domain. Use of advanced constraints, queue-like locking, JSONB, and partitioning requires detailed design and evidence from the approved workload. |
| **Advantages** | Eliminates Redis/Kafka/MongoDB in MVP; prevents duplicate attendance via DB unique constraints; supports immutable append-only audit triggers. |
| **Limitations** | Concurrency and pooling requirements are unmeasured; validate with a representative workload. |
| **Performance** | No project performance benchmark is available. Establish target hardware, schema, query mix, and acceptance thresholds before measurement. |
| **Security** | TLS client connections, scram-sha-256 auth, least-privilege DB roles (`app_rw`, `app_migrator`, `audit_reader`), row/trigger guards on audit tables. |
| **Licensing** | PostgreSQL License (permissive). |
| **Resource Usage** | Resource and storage requirements remain unknown until a representative schema and workload are measured. |
| **Maintenance** | Mature tooling (`pg_dump`, `pg_basebackup`, WAL archiving, `EXPLAIN ANALYZE`). |
| **MVP Suitability** | Single container in Docker Compose handles data + jobs + analytics views. |
| **Production Suitability** | Streaming replication + PgBouncer + range partitioning by academic year/month. |
| **Integration** | SQLAlchemy 2.1 + Alembic + `psycopg 3`. |
| **Exit Strategy** | Standard ANSI SQL + Alembic migrations; zero proprietary DB stored-proc lock-in beyond standard triggers/indexes. |

---

### 2.4 Scheduling and Background Jobs: Options to Evaluate

| Criterion | PostgreSQL Durable Jobs (`SKIP LOCKED`) | APScheduler (`v3`/`v4`) | Celery + Redis |
| :--- | :--- | :--- | :--- |
| **Persistence & Crash Recovery** | **ACID in same DB** as sessions & outbox; lease timeout auto-recovers crashed workers | Job store can be PG, but state isn't transactionally atomic with attendance approval | Requires separate Redis persistence (AOF) + separate Celery Beat |
| **Duplicate Prevention** | **DB UNIQUE partial index** on `(session_id, job_type)` where active | Requires external locking | Requires external lock/dedup |
| **Holiday / Override Reactivity** | Immediate via `academic_sessions` status check inside job claim transaction | Must manually cancel/reschedule APScheduler jobs on every override | Must revoke queued broker tasks |
| **Operational Complexity** | **Zero extra containers** | Low (in-process or separate process) | **High** (Redis + Worker + Beat + Flower) |
| **Decision status** | Candidate for evaluation | Alternative to evaluate | Alternative to evaluate |

---

### 2.5 Computer Vision and Edge Candidates: OpenCV 5.1 + ONNX Runtime 1.26+/1.32 + FFmpeg 9.1 (LGPL) + RT-DETR / YOLOX (Apache-2.0)

| Criterion | Evaluation |
| :--- | :--- |
| **Purpose** | If authorized, evaluate local processing for stream quality and aggregate occupancy; no facial recognition or individual tracking is in scope. |
| **Alternatives** | Ultralytics YOLO (AGPL-3.0), PyTorch full runtime on edge, cloud video APIs (AWS Rekognition). |
| **Selection Reasoning** | Cloud video APIs violate privacy & cost constraints; Ultralytics triggers AGPL-3.0; Candidate inference runtimes and model licenses require release-specific review and target-hardware evaluation. No RAM or latency claims are established. |
| **Limitations** | CPU inference on low-power edge nodes has lower FPS (1–2 FPS sufficient for periodic occupancy snapshots, not 30 FPS tracking). |
| **Exit Strategy** | Abstract `OccupancyDetector` and `VerificationProvider` interfaces isolate model weights and inference runtime. |

---

### 2.6 Authentication: FastAPI OAuth2/JWT + Scoped RBAC + Argon2id (with OIDC/Keycloak Adapter Readiness)

- **Decision:** Use **application-managed Argon2id + short-lived JWT in `HttpOnly` cookies + optional TOTP MFA** behind an abstract `IdentityProvider` interface for the MVP/pilot, rather than deploying **Keycloak (`v26.8.2`, Apache-2.0)** immediately.
- **Justification:** Pilot has <25 staff accounts; Keycloak adds JVM memory footprint, realm backup complexity, and reverse-proxy routing overhead without institutional SSO yet. When college IT provides OIDC/Keycloak/Google Workspace SSO at Stage 3+, the `IdentityProvider` adapter swaps cleanly (`ADR-012`).

---

## 3. Dated Version Observations and Compatibility Questions

| Component | Version observed in dated research (not an approved pin) | Runtime Requirement | License observation | Compatibility Questions |
| :--- | :--- | :--- | :--- | :--- |
| **Python** | Proposed standard CPython `3.12.x` or `3.13.x`; local host `3.14.7` noted | Linux/macOS x86_64/ARM64, package-specific | PSF | Runtime and wheel compatibility are not established until selected package versions are installed and checked per target OS/CPU. Do not assume 3.14 incompatibility from older notes. |
| **FastAPI** | `>=0.165,<0.168` | Python `>=3.11` | MIT | Pairs natively with Pydantic `2.14.x` |
| **Pydantic** | `>=2.14,<2.15` | Python `>=3.11` | MIT | Rust-backed `pydantic-core` |
| **SQLAlchemy** | `>=2.1,<2.2` | Python `>=3.11` | MIT | Sync/async `psycopg 3` dialect |
| **Alembic** | `>=1.20,<1.21` | SQLAlchemy `2.x` | MIT | Nested `app/alembic/` |
| **Psycopg** | `>=3.3,<3.4` | PostgreSQL `14–19` | LGPL-3.0-only | Use `psycopg[binary]` in dev, `libpq` in prod |
| **PostgreSQL** | `17` (EOL Nov 8, 2029) or `19` (EOL Nov 19, 2031) | Linux/macOS | PostgreSQL | PGDG supports each major release for 5 years (no "LTS" tier); match `pg_dump` to server major version |
| **Node.js** | `24.x` LTS | Build/CI only | MIT | Research observation only; not a project toolchain decision |
| **React / React-DOM** | `^19.3.1` | Browser support matrix pending; React latest checked in npm registry | MIT | Pure `.jsx` / `.js`; pair React and React DOM versions |
| **Vite** | `^8.4.2` | Node `^20.19.0 || >=22.12.0` (upstream engine) | MIT | Local Node 24.20.0 satisfies engine; set `server.fs.strict: true` |
| **React Router** | `^8.5.4` | React 19 | MIT | Client SPA router |
| **TanStack Query** | `^5.108.7` | React 19 | MIT | Server-state manager |
| **Tailwind CSS** | `^4.3.5` | Vite plugin | MIT | Used with shadcn `tsx: false` |
| **Zod** | `^4.6.7` | ES6+ JS | MIT | Runtime validation without TS |
| **React Hook Form** | `^7.93.0` | React 19 | MIT | Paired with `@hookform/resolvers` |
| **Recharts** | `^3.11.3` | React 19 | MIT | Analytics charts |
| **Pytest / Vitest / RTL / Playwright** | `9.2.x` / `5.1.2` / `16.3.3` / `1.65.x` | Python / Node; Vitest Node `^22.12 || ^24 || >=26` | MIT / Apache-2.0 | Backend, FE unit, component, and E2E tests; install compatibility pending |
| **OpenCV / ONNX Runtime** | `5.1.x` / `1.26–1.32` | Python `3.12` | Apache-2.0 / MIT | Edge worker container |
| **Prometheus / Grafana** | `3.13 LTS` / `11.x` | Docker | Apache-2.0 / AGPLv3 | Internal ops monitoring only |

## 4. Revision History
| Version | Date | Author | Summary |
| :--- | :--- | :--- | :--- |
| 2.0 | 2026-12-12 | Member 1 | Complete 14-dimension stack evaluation and compatibility baseline |
