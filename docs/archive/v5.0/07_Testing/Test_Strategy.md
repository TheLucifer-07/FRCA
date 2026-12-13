# Software Testing & Validation Strategy

| Document Metadata | Details |
| :--- | :--- |
| **Document ID** | `QA-STRAT-001` |
| **Version** | 2.0 |
| **Status** | PROPOSED |
| **Document Owner** | Member 5 (QA & Reliability Lead) |
| **Intended Audience** | All 5 Engineers, QA, Institutional Evaluators |
| **Last Updated** | 2026-12-12 |

---

## 1. Purpose

Defines the 17-layer quality assurance strategy covering unit, integration, contract, database integrity, scheduler, React+JS frontend, E2E, RBAC security, load, concurrency, failure-injection, recovery, accessibility, UAT, and shadow-mode validation.

## 2. Test Pyramid & Tooling Matrix

| Layer | Scope | Tooling | Execution Environment | CI Gate? |
| :--- | :--- | :--- | :--- | :---: |
| **1. Unit Tests (Backend)** | Trigger math, late/leave rules, CSV sanitizer, HMAC verification | `Pytest 9.2` | In-memory | Every PR |
| **2. Unit/Component Tests (Frontend)** | React JS/JSX components, Zod schemas, `<30s` review interactions, ErrorBoundary | `Vitest 5.1` + `RTL 16.3` | JSDOM | Every PR |
| **3. DB Integrity & Migration Tests** | `UNIQUE`, `CHECK`, GiST non-overlap, `audit_logs` & break triggers, Alembic up/down | `Pytest` + real `PostgreSQL 17` | Docker PG container | Every PR |
| **4. API Contract Tests** | Every endpoint matches the human-readable `API_Specification.md` contract and approved error model | Contract checks against reviewed Markdown-derived expectations and implementation schema when available | FastAPI `TestClient` | Every PR |
| **5. Scheduler & Concurrency Tests** | 7 IST triggers, multi-year breaks, `SKIP LOCKED` multi-worker race, `409` optimistic lock | `Pytest` + threaded workers | Docker PG | Every PR |
| **6. Integration & Fault Injection** | ECAP boundary failure and reconciliation cases in an isolated approved test double or vendor-authorized test environment | Future integration test tooling, pending dependency selection | Docker Compose | Every PR |
| **7. Authorization & Security Tests** | Cross-dept BOLA, `SYS_ADMIN` academic block, XSS/CSP, CSV injection, `bandit`, `ZAP` | `Pytest` + `OWASP ZAP` + `gitleaks` | CI / Staging | PR + Nightly |
| **8. End-to-End (E2E) & Accessibility** | Staff login, authorized roster preview, review, and reconciliation workflow + `axe-core` WCAG AA | Proposed browser and accessibility validation tooling | Docker Compose | Every PR |
| **9. Performance & Scale Bench** | Parametric non-personal workload based on an approved model; no persistent synthetic roster | `k6` / `Locust` | Staging | Pre-Release |
| **10. Recovery & Chaos Tests** | `kill -9` worker mid-sync, PG backup restore drill (`RB-010`) | Shell + Docker chaos | Staging | Monthly / Pre-Pilot |
| **11. UAT & 30-Day Shadow Mode** | Timed `<30s` professor review UAT + live parallel ground-truth audit | Campus Pilot Host | Campus Pilot | Gate 4 |

## 3. Honesty & Reporting Rule
- **Zero Fabricated Results:** Unexecuted test cases MUST remain marked **`NOT EXECUTED`**.
- **Separate Automated vs Finalized Metrics:** Shadow mode reports pre-review automated accuracy independently from post-professor finalized accuracy.

## 4. Revision History
| Version | Date | Author | Summary |
| :--- | :--- | :--- | :--- |
| 2.0 | 2026-12-12 | Member 5 | Complete 11-layer / 17-discipline test strategy |
