# Production Readiness Gates & Final Engineering Decisions

| Document Metadata | Details |
| :--- | :--- |
| **Document ID** | `PROD-READY-001` |
| **Version** | 4.0 |
| **Status** | PENDING VALIDATION — no implementation-plan review or institutional approval recorded |
| **Document Owner** | Member 1 (Principal Architect) & Member 5 (SRE/QA Lead) |
| **Intended Audience** | Engineering Team, Faculty Mentor, HOD, Principal, Management, ECAP Admin |
| **Last Updated** | 2026-12-12 |

---

## 1. Six Independent Production Readiness Gates

*(Gates remain independent. The supplied engineering brief requires the resulting implementation plan to be reviewed before full application implementation; no such review is recorded. Phase 0 documentation and planning can continue, but implementation starts only after that review.)*

### Gate 1 — Documentation Readiness (`STATUS: PENDING VALIDATION`)
- [ ] Requirements catalog present; scope, timetable, policy, and acceptance criteria require owner/institution review.
- [ ] Architecture documents and diagrams are present; cross-document and stakeholder consistency review remains pending.
- [x] Current v5 database design and field catalogue are human-readable; no executable DDL is retained or validated.
- [x] Former route inventory is retained as 38 paths and 41 operations in Markdown; former YAML validation is historical and does not validate this contract.
- [x] Decision register lists institutional dependencies; current Markdown path scan found zero broken local targets.
- [ ] Cross-document review, full schema regression, rendered diagram review, and stakeholder review complete.

### Gate 2 — Internal Engineering Readiness (`STATUS: BLOCKED — no implementation or current schema validation`)
- [ ] Current Markdown data model reviewed; no executable schema or current database validation exists in v5.0.
- [ ] Previous eight SQL invariants, concurrency behavior, and migration upgrade/downgrade revalidated on current schema.
- [ ] Dependencies installed & smoke-tested in Docker (`uv sync`, `npm ci`, `RT-DETR`/`YOLOX` ONNX).
- [ ] Scheduler behavior tested against code (`EXP-C`, `TC-SCH-001..016`).
- [ ] Attendance & correction rules validated (`TC-ATT-001..008`, `TC-COR-001..004`).
- [ ] Integration failure scenarios validated against an approved isolated test boundary or authorized test environment (`TC-INT-001..007`).

### Gate 3 — Authorized Classroom Research Readiness (`STATUS: BLOCKED`)
- [ ] Institutional written authorization obtained (`DEP-005`).
- [ ] Approved isolated local research environment provisioned (no Git/cloud uploads of footage/PII).
- [ ] Actual CCTV hardware inspected in `LH-301`, `AB-05`, `AB-04` (`EXP-A`, `camera_assessment_template.csv`).
- [ ] Institutional counsel maps the phased privacy-law requirements and approves notices, retention, access and data handling.
- [ ] Ground-truth recording process approved (`Shadow_Mode_Test_Plan.md`).
- [ ] Authorized classroom footage available for `EXP-B` evaluation.

### Gate 4 — Shadow-Mode Pilot Readiness (`STATUS: BLOCKED`)
- [ ] Authorized current roster, identifiers, cohort, section, admission pathways and readmissions verified (`DEP-007`, `DEP-011`).
- [ ] Individual verification mechanism approved (`DEP-004` — e.g. RFID/QR kiosk + professor confirm).
- [ ] Professor `<30s` review workflow UAT passed (`TC-UAT-001`).
- [ ] Actual timetable AY discrepancy (`AY 2025-2026` vs `07.12.2026`) & lab/special slot rules resolved (`DEP-008`, `DEP-010`).
- [ ] Manual fallback verified for every eligible session; monitoring & runbooks active.

### Gate 5 — Official ECAP Integration Readiness (`STATUS: BLOCKED`)
- [ ] Actual Webpros ECAP vendor version & supported mechanism verified (`DEP-006`).
- [ ] Authorized non-production ECAP test integration completed (`EXP-E`).
- [ ] Attendance unit & submission semantics confirmed (`DEP-008`).
- [ ] Reconciliation (`UNKNOWN_OUTCOME`, `CONFLICT_DETECTED`) & correction resync validated against test ECAP.
- [ ] ECAP Administrator & Principal written approval obtained.

### Gate 6 — Production Readiness (`STATUS: BLOCKED`)
- [ ] 30-teaching-day Shadow-Mode Pilot completed (`Pilot_Evaluation_Template.md`).
- [ ] Pilot acceptance targets met (`>= 99.9%` finalized agreement, `0` duplicates, `0` break triggers, `< 30s` review).
- [ ] Security assessment (`OWASP ZAP`, RBAC, `Bandit`) & backup restoration drill (`RB-010`) passed.
- [ ] Operational ownership assigned, staff training completed, and institutional handover/IR plan active.

---

## 2. Final Engineering Decisions (11 Separate Verdicts)

| # | Workstream | Decision | Supporting Evidence | Remaining Risks & Missing Dependencies | Required Approvals / Experiments to Progress |
| :---: | :--- | :---: | :--- | :--- | :--- |
| 1 | **Core Application Development** | **CONDITIONAL GO (planning only until plan review)** | SRS/HLD/LLD/SDE plus current 47-table DDL and 38-path OpenAPI contract | No implementation-plan review recorded; app source, lockfiles, migrations and tests absent | Review the detailed implementation roadmap; only then begin approved implementation slices |
| 2 | **Academic Scheduling Implementation** | **CONDITIONAL GO (after plan review)** | Business rules and scheduler design; database trigger evidence is historical/current scoped only | Official timetable year, holidays, break rules and lab counting remain unresolved (`DEP-008`, `DEP-010`) | Review plan with non-personal tests; secure institutional rules before roster import or scheduling |
| 3 | **Database Implementation** | **CONDITIONAL GO (after plan review)** | Current data model is conceptual; former executable DDL results are historical and non-replayable | Prior eight invariants, migrations and concurrency unverified against current DDL | Review plan; create reviewed migration and rerun full regression before integration |
| 4 | **Staff Frontend Development** | **CONDITIONAL GO (after plan review)** | Confirmed React + JavaScript + JSX + Vite and pure-JS component requirements | `npm ci`, Tailwind/shadcn build and lockfile compatibility not tested | Review plan; build only approved JS/JSX scope and enforce zero `.ts`/`.tsx` |
| 5 | **Authorized Classroom Footage Research** | **NO-GO until approvals** | CV model design, ground-truth and edge-video specs; candidate models are not selected or measured | Physical camera specs, authorized RTSP, legal assessment and data protocol missing (`DEP-001..005`) | Obtain written authorization, complete site survey and approve protocol before any footage access |
| 6 | **Individual Presence Verification** | **NO-GO until method approval** | Dedicated verification specification separates individual evidence from anonymous occupancy | Method, accessibility fallback and institutional policy not approved (`DEP-004`, `DEP-009`) | Obtain written method and accessibility approval; then implement after plan review |
| 7 | **Real Classroom Shadow-Mode Testing** | **NO-GO (CURRENTLY BLOCKED)** | Ground-truth protocol and shadow plan are design documents only | Blocked by Gates 2–4 (`DEP-001..005`, `DEP-007..011`; software unbuilt) | Complete reviewed plan, software, site survey, roster reconciliation and approvals |
| 8 | **Actual ECAP Integration** | **NO-GO (CURRENTLY BLOCKED)** | `ECAPAdapter` + Outbox/Reconciler designed (`ADR-009`, `ADR-011`) | Webpros ECAP has no public API (`DEP-006`, `DEP-007`); Mock != real ECAP | Obtain Webpros SLA specs / test sandbox from ECAP Admin (`Gate 5`) |
| 9 | **Official Attendance Deployment** | **NO-GO (CURRENTLY BLOCKED)** | Safety controls (`BR-001`, `BR-005`) designed | Cannot write official academic records without 30-day shadow proof & Gate 5–6 | Pass `EXP-G` (`>=99.9%` agreement) + Gate 5 + Gate 6 sign-off |
| 10 | **Campus-Wide Scaling (`11,000` Students)** | **NO-GO (PREMATURE)** | Analytical estimates in `Cost_and_Scalability_Analysis.md` & `Campus_Scaling_Plan.md` | Zero real traffic or representative, preregistered capacity benchmark executed (`EXP-F`) | Prove 70-student pilot + pass staged `500 -> 2k -> 5k -> 11k` benchmarks |
| 11 | **Version 2 Engagement Research** | **CONDITIONAL GO (Literature/Design Only — NO IMPLEMENTATION)** | Peer-reviewed analysis (`Fredricks 2004`, `Whitehill 2014`, `Chi & Wylie 2014`) in `Version_2_Engagement_Research.md` | Risk of surveillance/surrogate-attention harm if misused; Version 1 unproven | Keep strictly research-only until Version 1 passes Gate 6 |

## 3. Revision History
| Version | Date | Author | Summary |
| :--- | :--- | :--- | :--- |
| 2.0 | 2026-12-12 | Member 5 & Member 1 | Initial gated checklist |
| 3.0 | 2026-12-12 | Member 1 & Member 5 | Formalized 6 Readiness Gates & 11 separate GO/CONDITIONAL GO/NO-GO engineering verdicts |
| 4.0 | 2026-12-12 | Engineering audit | Re-scored readiness after current schema, enrollment, CV lifecycle and privacy-law review; implementation-plan review remains prerequisite |
