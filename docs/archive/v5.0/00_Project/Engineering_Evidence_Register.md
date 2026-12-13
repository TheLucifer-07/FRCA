# Central Engineering Evidence Register

| Document Metadata | Details |
| :--- | :--- |
| **Document ID** | `PROJ-EVID-001` |
| **Version** | 3.0 |
| **Status** | RESEARCHED |
| **Document Owner** | Member 1 (Principal Architect) |
| **Intended Audience** | Engineering Team, Faculty Mentor, Principal, Auditors |
| **Last Updated** | 2026-12-12 |

---

## 1. Evidence Classification Taxonomy

Every material claim in this repository belongs to exactly one evidentiary tier:
- `CONFIRMED REQUIREMENT` — Explicitly fixed by project owner / baseline sources.
- `VERIFIED OFFICIAL DOCUMENTATION` — Confirmed from vendor/standards docs or package registries (`2026-12-12`).
- `VERIFIED SOURCE CODE` — Confirmed via search-index source path inspection (or local code execution where stated).
- `MEASURED EXPERIMENT` — Directly executed and observed in controlled local tooling.
- `INSTITUTIONALLY CONFIRMED` — Signed off by college authorities (none yet outside team baseline).
- `CALCULATED ESTIMATE` — Mathematical capacity/cost projection, not measured traffic.
- `PROPOSED DECISION` — Engineering recommendation subject to validation/approval.
- `UNVERIFIED ASSUMPTION` — Open assumption requiring testing/confirmation.
- `BLOCKED DEPENDENCY` — Cannot be resolved without external physical/institutional action.

---

## 2. Master Evidence Register

| Claim ID | Technical Claim | Evidence Type | Evidence Reference | Environment | Limitations | Decision Affected |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| `CLM-001` | Frontend stack fixed to React, JS (ES6+), JSX, Vite (zero TS) | `CONFIRMED REQUIREMENT` | User Baseline + `ADR-001` | Frontend | None (fixed mandate) | `ADR-001`, `Frontend_Architecture.md` |
| `CLM-002` | Intended pilot scope: approximately 70 AI & DS III-II Section A/1 students, Mon–Sat, Asia/Kolkata, no student portal; current academic year/cohort and individual enrollments remain unverified | `CONFIRMED REQUIREMENT` (scope only) | Owner-supplied project brief and `Attendance_Project_Idea_v1.0.md`; unresolved evidence `DEP-010`, `DEP-011` | Product | Timetable effective date and stated batch conflict; authorized current roster absent | `Academic_Business_Rules.md`, `Student_Enrollment_and_Readmission.md` |
| `CLM-003` | Official package metadata and compatibility docs were consulted for dated candidate releases; no project dependency set was installed or selected | `RESEARCHED OFFICIAL DOCUMENTATION` | `REF-001`, `REF-010`, `Technology_Compatibility_Report.md` | Python | Version compatibility must be rechecked when selecting exact releases; no lock/install test was run | `ADR-003`, `ADR-005` |
| `CLM-004` | PostgreSQL major releases have 5-year community support (`PG 17` EOL Nov 8, 2029; no "LTS" tier) | `VERIFIED OFFICIAL DOCUMENTATION` | `REF-031` (`postgresql.org/support/versioning`) | PostgreSQL | Major upgrades still need `pg_upgrade` plan | `ADR-004`, `Technology_Compatibility_Report.md` |
| `CLM-005` | `shadcn/ui` supports pure `.jsx` via `"tsx": false` in `components.json` + `jsconfig.json` | `VERIFIED OFFICIAL DOCUMENTATION` | `REF-007` (`ui.shadcn.com`) | Frontend | Tailwind v4 CSS integration not yet smoke-tested | `ADR-002` |
| `CLM-006` | Reviewed source pages include the FastAPI template dependency/model/manifest pages, PgQueuer README, APScheduler abstract contract, and Frappe hooks page; no local checkout or project library selection | `LIMITED OFFICIAL SOURCE-PAGE REVIEW` | `GitHub_Repository_Research.md` (`REF-002`, `REF-014`, `REF-017`) | GitHub | Inspected via search index, not local `git clone` | `ADR-005`, `ADR-008`, `Open_Source_License_Assessment.md` |
| `CLM-007` | Ultralytics YOLO is AGPL-3.0; `RT-DETR` & `YOLOX` are Apache-2.0 | `VERIFIED OFFICIAL DOCUMENTATION` | `REF-020`, `REF-021` | Edge CV | Classroom inference speed unmeasured | `ADR-013`, `Open_Source_License_Assessment.md` |
| `CLM-008` | NISTIR 8173 (FIVE) shows wide-area elevated surveillance drops to 36–87% vs 94–99%+ at constrained chokepoints | `VERIFIED OFFICIAL DOCUMENTATION` | `REF-030` (`nist.gov`), `REF-023` | Research | 2017 benchmark; still confirms ceiling CCTV limits | `Computer_Vision_Feasibility.md` |
| `CLM-009` | DPDP Act/Rules use a phased commencement schedule; specified provisions are scheduled for the 18-month tranche, while exact application and transitional interaction require legal mapping | `VERIFIED OFFICIAL DOCUMENTATION` | `REF-028` and official MeitY Gazette notifications (Nov 2025) | Legal/Privacy | Engineering summary only; institutional counsel review required (`DEP-005`) | `Privacy_and_Data_Governance.md` |
| `CLM-010` | Former SQL schema and scoped checks were executed historically on PG `17.11`; all executable SQL artifacts were removed in v5.0. Current 47-entity/414-field Markdown design is conceptual and has not been executed | `MEASURED EXPERIMENT` | `EXP-D` and `EXP-D2` (`Experimental_Research_Report.md`; historical, non-replayable results) | Isolated local PG `17.11` | Results apply only to former SQL files and do not validate the current human-readable design | `Database_Design.md`, Gate 2 |
| `CLM-011` | Former OpenAPI draft was structurally parsed across 38 paths / 41 operations; the current Markdown matrix preserves the route inventory but is not schema-validated or compared with an implementation | `HISTORICAL STRUCTURAL CHECK` | Former YAML parse documented in historical reports | Local Python/Ruby | The former YAML artifact was removed; current API contract is prose and tables | `API_Specification.md`, Gate 1 |
| `CLM-012` | Scale and capacity require a workload model based on verified enrollment, timetable, concurrency, retention and integration limits | `UNMEASURED CAPACITY MODEL` | `Cost_and_Scalability_Analysis.md` | Planning | No storage, QPS, room, hardware or performance result is established | `Campus_Scaling_Plan.md` |
| `CLM-013` | Modular monolith + PG `SKIP LOCKED` + local mini-PC edge + Argon2id auth behind adapters | `PROPOSED DECISION` | `ADR-003`..`ADR-016` | Architecture | Pending Phase 1–4 implementation & benchmarks | `Attendance_HLD_v2.0.md` |
| `CLM-014` | Campus camera/NVR streams, permissions, formats, routes, and target rooms are unverified | `BLOCKED DEPENDENCY` | `DEP-001`, `DEP-002`, `EXP-A`, `EXP-B` | Campus Rooms | Physical inspection & IT approval absent | `Edge_Worker_Design.md`, Gate 3 |
| `CLM-015` | Webpros ECAP exposes an automated attendance push/reconcile API for our college | `BLOCKED DEPENDENCY` | `DEP-006`, `REF-029`, `EXP-E` | College ECAP | Public material reviewed does not establish the interface installed at this institution; administrator/vendor confirmation is required | `ECAP_Connector_Design.md`, Gate 5 |
| `CLM-016` | Individual student verification via RFID/ID-QR kiosk + professor confirm satisfies college policy | `UNVERIFIED ASSUMPTION` | `DEP-004`, `Student_Verification_Research.md` | Institutional | Requires Principal & HOD selection | `Gate 4` |

## 3. Revision History
| Version | Date | Author | Summary |
| :--- | :--- | :--- | :--- |
| 3.0 | 2026-12-12 | Member 1 | Created central Engineering Evidence Register classifying all material claims |
