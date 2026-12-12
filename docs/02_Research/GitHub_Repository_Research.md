# GitHub Repository Research & Evaluation

| Document Metadata | Details |
| :--- | :--- |
| **Document ID** | `RES-GH-001` |
| **Version** | 3.0 |
| **Status** | RESEARCHED — limited source-page findings labeled by evidence depth |
| **Document Owner** | Member 1 (Architect) & Member 3 (Backend Lead) |
| **Intended Audience** | Engineering Team |
| **Last Updated** | 2026-12-12 |

---

## 1. Purpose

Evaluates candidate open-source repositories across the proposed stack. Findings distinguish official source-page inspection from README/documentation review and secondary search-index findings. Pages were accessed on **2026-12-12**; this workspace did not clone repositories, capture immutable commits for every review, resolve complete dependencies, or test software. Candidate versions are time-sensitive research observations, not selected version pins.

---

## 2. Repository Summary Matrix

| # | Repository | Purpose | License | Version observed in source review Version (2026-12-12) | Maintenance Status | Decision |
| :---: | :--- | :--- | :--- | :--- | :--- | :--- |
| 1 | `fastapi/fastapi` | Async Python REST API framework | MIT | `0.167.0` (Dec 2026; version observation from package metadata; verify before pinning) | Active | **PROPOSED** |
| 2 | `fastapi/full-stack-fastapi-template` | Reference FastAPI application structure | MIT | Moving `master` snapshot; no commit SHA captured | Active | **STRUCTURAL REFERENCE ONLY** |
| 3 | `facebook/react` | UI library | MIT | `19.3.1` (Dec 2026; version observation only) | Active | **FRAMEWORK CONFIRMED; VERSION PROPOSED** |
| 4 | `vitejs/vite` | Frontend development server and bundler | MIT | `8.4.2` (Dec 2026; version observation only) | Active | **TOOL CONFIRMED; VERSION PROPOSED** |
| 5 | `TanStack/query` | Server-state cache | MIT | `5.108.7` (Dec 2026; verify before pinning) | Active | **PROPOSED** |
| 6 | `remix-run/react-router` | Client-side routing | MIT | `8.5.4` (Dec 2026; verify before pinning) | Active | **PROPOSED** |
| 7 | `tailwindlabs/tailwindcss` | Utility-first CSS styling | MIT | `v4.3.5` (Nov 2026) | Very Active | **PROPOSED** |
| 8 | `colinhacks/zod` | Runtime schema validation | MIT | `4.6.7` (Dec 2026; verify before pinning) | Active | **PROPOSED** |
| 9 | `react-hook-form/react-hook-form` | Performant form state management | MIT | `v7.93.0` | Very Active | **PROPOSED** |
| 10 | `recharts/recharts` | Declarative React charts | MIT | `v3.11.3` (Nov 2026) | Active | **PROPOSED** |
| 11 | `sqlalchemy/sqlalchemy` | Python SQL toolkit and ORM | MIT | `2.1.10` (Dec 2026; verify before pinning) | Active | **PROPOSED** |
| 12 | `sqlalchemy/alembic` | Database schema migrations | MIT | `v1.20.1` (Oct 2026) | Very Active | **PROPOSED** |
| 13 | `postgres/postgres` | Relational database | PostgreSQL License | `19` (Nov 2026; support policy in REF-031) | Active | **PROPOSED** |
| 14 | `pydantic/pydantic` | Data validation & settings | MIT | `v2.14.4` (Nov 2026) | Very Active | **PROPOSED** |
| 15 | `psycopg/psycopg` | PostgreSQL Python 3 adapter | LGPL-3.0-only | `3.3.x` stream | Active | **PROPOSED** (dynamic pkg link) |
| 16 | `agronholm/apscheduler` | Python job scheduler | MIT | `v4.0.x` (Pre-release) / v3.x stable | Active | **OPTIONAL / EVALUATE** (PG-backed custom tick preferred for exact academic semantics) |
| 17 | `janbjorge/pgqueuer` | PostgreSQL-backed job queue | MIT | Moving repository snapshot; see dated source record | Active | **ALTERNATIVE TO EVALUATE** |
| 18 | `celery/celery` | Distributed task queue (needs broker) | BSD-3-Clause | `v5.7.0` | Active | **NOT SELECTED; REVISIT IF REQUIREMENTS JUSTIFY BROKER** (Redis/RabbitMQ overhead unnecessary) |
| 19 | `frappe/education` | Open-source Education ERP | **GPLv3** | Active | Active | **CONCEPTUAL STUDY ONLY** (Do NOT copy code due to GPLv3) |
| 20 | `opencv/opencv` | Video I/O and image processing | Apache-2.0 | `5.1.0` (Nov 2026; verify before pinning) | Active | **PROPOSED** |
| 21 | `microsoft/onnxruntime` | Cross-platform inference runtime | MIT | `1.32.0` (Nov 2026; verify before pinning) | Active | **PROPOSED** |
| 22 | `lyuwenyu/RT-DETR` | NMS-free transformer object detector | Apache-2.0 | RT-DETR / v2 / v4 | Active | **CANDIDATE; EVALUATION NOT EXECUTED** |
| 23 | `Megvii-BaseDetection/YOLOX` | Anchor-free YOLO detector | Apache-2.0 | Mature | Stable | **CANDIDATE; EVALUATION NOT EXECUTED** |
| 24 | `FFmpeg/FFmpeg` | RTSP/video decoding & frame extraction | LGPL-2.1+ (unless GPL flags) | `9.1 "Gauss"` (Nov 2026) | Very Active | **PROPOSED; license and build review required** |
| 25 | `keycloak/keycloak` | Enterprise IAM / OIDC IdP | Apache-2.0 | `v26.8.2` (Nov 2026) | Very Active | **DEFERRED; REQUIREMENTS NOT ESTABLISHED** (App OIDC/JWT first; integrate college SSO when available) |
| 26 | `OWASP/ASVS` | Application Security Verification Standard | CC BY-SA 4.0 | `v5.0.0` | Active | **PROPOSED BASELINE** |
| 27 | `prometheus/prometheus` | Metrics scraping & TSDB | Apache-2.0 | `v3.16.0` / `v3.13 LTS` | Very Active | **PROPOSED** |
| 28 | `grafana/grafana` | Metrics visualization dashboards | **AGPLv3** | `v11.x` / `v12` stream | Very Active | **PROPOSED; LICENSE REVIEW REQUIRED** |
| 29 | `pytest-dev/pytest` | Python test runner | MIT | `v9.2.0` (Oct 2026) | Very Active | **PROPOSED** |
| 30 | `vitest-dev/vitest` | Vite-native JS unit/component testing | MIT | `v5.1.x` | Very Active | **PROPOSED** |
| 31 | `testing-library/react-testing-library` | DOM behavior testing for React | MIT | `v16.3.0+` | Active | **PROPOSED** |
| 32 | `microsoft/playwright` | Cross-browser E2E testing | Apache-2.0 | `v1.65.x / v1.66` | Very Active | **PROPOSED** |

---

## 3. Deep-Dive Architectural Evaluations of Key Repositories

> **Evidence depth:** Selected official GitHub files were opened as rendered source pages during this review. There was no local checkout, commit-SHA capture, dependency install, or execution. Findings below name the exact page reviewed. Where only README, release, or documentation content was inspected, no claim of source-code analysis is made.

### 3.1 `fastapi/fastapi` & `fastapi/full-stack-fastapi-template`
- **Research Question:** How does FastAPI's reference architecture structure DB session injection, JWT verification, and Alembic migrations without leaking sessions or duplicating auth guards?
- **Exact URL & Release/Ref:** [backend `deps.py`](https://github.com/fastapi/full-stack-fastapi-template/blob/master/backend/app/api/deps.py), [backend `pyproject.toml`](https://github.com/fastapi/full-stack-fastapi-template/blob/master/backend/pyproject.toml), and [backend `models.py`](https://github.com/fastapi/full-stack-fastapi-template/blob/master/backend/app/models.py), moving `master` pages accessed `2026-12-12`; commit SHA not captured.
- **Inspected source pages (`deps.py`, `models.py`, and `pyproject.toml`):**
- The reviewed `deps.py` provides a context-managed database session dependency and a bearer-token current-user dependency. It checks that the user exists and is active and has a separate superuser dependency; this is not the project’s six-role, scope-aware authorization model.
- The reviewed model file uses SQLModel to combine Pydantic and table models. The template backend manifest currently requires Python `>=3.14` and contains its own moving dependency ranges; therefore it is a structural reference, not a version baseline for this project. Its frontend is TypeScript, which is incompatible with the confirmed JavaScript-only requirement.
- **Advantages & Limitations for Our Product:** Dependency-injected session and user guards provide a reference separation point. They do not establish our cookie policy, institutional scopes, audit controls, or dependency compatibility. No full template test or install was performed.
- **Security implication:** The reviewed pages do not establish the authentication and cookie policy required by this project. Select a session pattern through the project threat model and identity decision; do not infer browser token storage behavior from these source pages.
- **Recommended adaptation:** Evaluate dependency injection and explicit permission checks as structural patterns. The ORM, runtime versions, authentication behavior, and frontend libraries remain proposed pending compatibility and security review; retain the confirmed React + JavaScript + JSX boundary.
- **Evidence Limitation:** Three official source pages were inspected in the browser; no repository checkout, immutable commit, or execution was captured. The current manifest is a moving snapshot and must be rechecked before any later implementation plan adopts it.

### 3.2 `frappe/education` (Domain Reference Only)
- **Research Question:** How do mature open-source academic ERPs link attendance to schedules, electives, and bulk faculty marking?
- **Exact URL & License:** `https://github.com/frappe/education` | **GPLv3** (Documentation & search-index-level inspection `2026-12-12`).
- **Inspected Source:** [`education/hooks.py`](https://github.com/frappe/education/blob/develop/education/hooks.py), moving `develop` page accessed `2026-12-12`. It lists Student Attendance, Subject Schedule, Course Enrollment, Student Leave Application, and a Student portal role. The attendance DocType and controller source files were not inspected in this review, so no table or scheduling relationship is inferred from them.
- **Licensing & Failure Implications:** **GPLv3 strong copyleft** prohibits copying any Frappe code into a permissive/institutional codebase.
- **Recommended Adaptation:** Validate our domain decision to separate `academic_sessions` + `session_rosters` + bulk `<30s` professor review UI without reusing a single line of Frappe code.

### 3.3 `janbjorge/pgqueuer` vs `agronholm/apscheduler` vs `celery/celery`
- **Research Question:** How can durable scheduling and background workers achieve crash recovery and zero duplicate jobs inside PostgreSQL without Redis/RabbitMQ?
- **Evidence inspected:** PgQueuer's [official README](https://github.com/janbjorge/pgqueuer) describes transactional enqueue, concurrent claiming with row locks, notification wakeups, and an in-memory test mode; its internal source modules were not inspected. APScheduler's [abstract data-store contract](https://github.com/agronholm/apscheduler/blob/master/src/apscheduler/abc.py) describes leased schedule acquisition and release; its SQLAlchemy implementation was not inspected. Celery's repository and broker requirements were not inspected in this review and remain a documentation-level comparison only. Commit SHAs were not captured.
- **Engineering implication:** PostgreSQL row-lock claiming and transactionally coupled enqueue are viable patterns to evaluate for the scheduler and synchronization outbox. The project-specific lease duration, expired-job behavior, cancellation transition, duplicate prevention, and throughput are design requirements that need their own analysis and tests; they are not performance results from these repositories.
- **Decision status:** PostgreSQL-backed persistence is proposed. Whether to use a library, a database job table, or a scheduler remains an open technology decision; no particular queue library is selected.

### 3.4 `lyuwenyu/RT-DETR` & `Megvii-BaseDetection/YOLOX` vs Ultralytics YOLO
- **Critical Finding:** Ultralytics YOLO (`YOLOv8`/`YOLO11`) is **AGPL-3.0**, requiring full source disclosure if deployed across a network or commercialized without an Enterprise License.
- **Research direction:** RT-DETR and YOLOX are candidates only. Model architecture, export support, current licensing, target-device compatibility, and latency must be verified against the exact release before selection.
- **Decision status:** No model is selected. Any future evaluation is limited to authorized aggregate occupancy research and cannot identify individual students.

### 3.5 `keycloak/keycloak`
- **Evidence status:** Candidate identified from the official repository and license metadata; no source-level or target-hardware evaluation was performed for this revision.
- **Assessment:** Keep institutional OIDC/SSO integration as an option if the college requires it. Do not estimate resource use or rule it out without a measured deployment profile and an institutional identity requirement. Local authentication is also only a proposed option pending security review.

## 4. Revision History
| Version | Date | Author | Summary |
| :--- | :--- | :--- | :--- |
| 2.0 | 2026-12-12 | Member 1 & Member 3 | Evaluated 32 repositories with 2026-12-12 verified versions and licenses |
| 3.0 | 2026-12-12 | Engineering audit | Re-labeled evidence depth, corrected moving-template Python compatibility, and separated proposed choices from confirmed framework constraints |
