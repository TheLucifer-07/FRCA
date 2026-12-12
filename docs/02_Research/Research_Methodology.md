# Technical Research Methodology

| Document Metadata | Details |
| :--- | :--- |
| **Document ID** | `RES-METH-001` |
| **Version** | 2.0 |
| **Status** | RESEARCHED |
| **Document Owner** | Member 1 (Technical Lead) & Member 2 (CV Research Lead) |
| **Intended Audience** | Project Team, Technical Reviewers |
| **Last Updated** | 2026-12-12 |

---

## 1. Purpose

Documents the evidence-based methodology used to evaluate open-source repositories, frameworks, computer vision feasibility, external ERP (ECAP) integration options, security standards, and Indian data protection regulations without relying on unverified assumptions.

## 2. Research Questions

1. Which backend, ORM, database, scheduling, and frontend technologies provide mature, permissively licensed, low-maintenance foundations for a 5-student team scaling from 70 to 11,000 students?
2. Does React + JavaScript (ES6+) + JSX + Vite support shadcn/ui, TanStack Query, React Hook Form, Zod, and Vitest cleanly without TypeScript?
3. What do authoritative benchmarks (NIST FRVT/FRTE, IEC 62676-4) and licensing rules reveal about classroom CCTV facial recognition vs. anonymous occupancy detection?
4. What publicly verifiable integration capabilities exist for Webpros ECAP?
5. What obligations do India's Digital Personal Data Protection (DPDP) Act, 2023 and DPDP Rules, 2025 impose on student attendance and biometric data?

## 3. Search Queries & Screening Protocol

All web and repository lookups were executed on **2026-12-12** using targeted queries across GitHub repositories, official vendor/project sites, NIST publications, OWASP ASVS, and MeitY/legal notices:

- `github fastapi/fastapi latest release license python version 2025 2026`
- `github fastapi/full-stack-fastapi-template backend app directory structure models alembic`
- `github facebook/react vitejs/vite TanStack/query remix-run/react-router latest release 2026`
- `shadcn/ui javascript jsx components.json tsx false official documentation`
- `github sqlalchemy/sqlalchemy sqlalchemy/alembic postgres/postgres latest release license 2026`
- `github agronholm/apscheduler janbjorge/pgqueuer celery/celery latest release license`
- `github frappe/education license architecture attendance module`
- `github opencv/opencv microsoft/onnxruntime FFmpeg/FFmpeg latest release license 2026`
- `ultralytics yolo AGPL-3.0 license vs Apache 2.0 RT-DETR person detection ONNX Runtime`
- `github keycloak/keycloak OWASP/ASVS prometheus/prometheus grafana/grafana pytest-dev/pytest microsoft/playwright vitest-dev/vitest latest release license 2026`
- `github Megvii-BaseDetection/YOLOX lyuwenyu/RT-DETR pydantic/pydantic psycopg/psycopg latest release license 2026`
- `github tailwindlabs/tailwindcss colinhacks/zod react-hook-form/react-hook-form recharts/recharts testing-library/react-testing-library latest release license 2026`
- `NIST FRVT face recognition surveillance camera occlusion lighting accuracy findings`
- `ECAP college ERP India attendance integration API documentation`
- `"Digital Personal Data Protection Act" 2023 India DPDP rules biometric consent educational institutions`
- `India DPDP Rules 2025 2026 notified digital personal data protection act effective date`

### Screening & Inclusion Criteria
- **Included:** Official GitHub repositories, official project docs (PyPI, npm, PostgreSQL, OWASP, NIST, shadcn, Vite), official Gazette/legal summaries for DPDP Rules 2025.
- **Excluded:** Unverified blog tutorials claiming fake benchmarks, proprietary software without public API docs (treated as unresolved dependencies rather than assumed APIs).
- **Safety Rule:** No external repository scripts were cloned or executed; no GPL/AGPL code was copied into project specifications.

## 4. Known Research Limitations (Recorded Honestly)

1. **No Direct Git Clone Inspection of Every Source File:** Network browsing was used for selected official source pages and documentation. Repository inspection was limited to the specific pages named in the research record; no local checkout, commit-SHA capture, dependency installation, or execution was performed. File paths are limited to the source pages actually inspected and dated in the relevant research record.
2. **Closed-Source ECAP:** The public material reviewed did not establish the interface installed at this institution. This does not prove that a private/vendor integration is unavailable; confirm through ECAP administrators and the vendor (`DEP-006`).
3. **Classroom Physical Conditions Unmeasured:** No physical CCTV camera feeds, lux readings, or classroom seating occlusion measurements have been captured yet (`DEP-001`).

## 5. Revision History
| Version | Date | Author | Summary |
| :--- | :--- | :--- | :--- |
| 2.0 | 2026-12-12 | Member 1 & Member 2 | Documented research queries, screening rules, and limitations |
