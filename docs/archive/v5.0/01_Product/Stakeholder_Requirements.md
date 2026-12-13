# Stakeholder Requirements Specification

| Document Metadata | Details |
| :--- | :--- |
| **Document ID** | `PROD-STK-001` |
| **Version** | 2.0 |
| **Status** | PROPOSED (Derived from `SRC-001` & `SRC-002`; pending live staff interviews) |
| **Document Owner** | Product Lead / Entire 5-Member Team |
| **Intended Audience** | Engineering Team, Faculty, HOD, Principal, Management, ECAP Admin |
| **Last Updated** | 2026-12-12 |

---

## 1. Purpose & Source Traceability

Consolidates all stakeholder concerns and platform guarantees extracted directly from the 11 reference screenshots (`docs/references/Attendance.zip`) and `Attendance_Project_Idea_v1.0.md`, mapping every stakeholder concern to formal Business Requirements (`BR-*`) and Functional/Non-Functional Requirements (`FR-*`, `NFR-*`, `SCH-*`, `SEC-*`, `DATA-*`, `INT-*`).

**Boundary Note:** Requirements are derived from team stakeholder analysis (`SRC-001`, `SRC-002`) and require validation interviews with college faculty, HOD, Principal, Management, and ECAP Admin prior to Stage 1 Pilot.

## 2. Stakeholder Groups & Access Posture

| Stakeholder | Platform Access? | Primary Goal | Scope Boundary |
| :--- | :---: | :--- | :--- |
| **Student** | **NO** (ECAP only) | Accurate, fair attendance; dispute path via college channels | Views official records exclusively in ECAP |
| **Professor** | **YES** (Staff Web App) | Zero roll-call time loss, fast review (<30s), safe corrections | Assigned subjects, sections, and sessions only |
| **HOD** | **YES** (Staff Web App) | Dept oversight, shortage alerts, room conflict check, escalations | Assigned department across years/sections |
| **Principal / Vice Principal** | **YES** (Staff Web App) | College-wide compliance, policy governance, audit integrity | Institution-wide read + policy/escalation approvals |
| **College Management** | **YES** (Staff Web App) | ROI, faculty time saved, infrastructure cost control | Aggregate institutional & cost metrics (no raw PII) |
| **System / Maintenance Admin** | **YES** (Admin Console) | Users, RBAC, devices, health, backups, incident recovery | Technical ops only; **no silent academic edits/audit erasure** |
| **ECAP Administrator** | **YES** (Integration Console) | ID integrity, authorized sync, conflict reconciliation | Integration config, mapping, reconciliation |

## 3. Consolidated Concern-to-Requirement Mapping

### 3.1 Student Perspective (12 Concerns from `concern as a student.heic`)
| ID | Student Concern | Required Platform Guarantee | Mapped Requirement IDs |
| :--- | :--- | :--- | :--- |
| `STK-STU-01` | Present, but camera cannot see me | Missing camera evidence never equals automatic absence | `BR-001`, `FR-011`, `CV-004` |
| `STK-STU-02` | Sitting in the last row | Seating position must not disadvantage student | `BR-001`, `CV-002`, `FR-011` |
| `STK-STU-03` | Arrive 16 minutes late | Apply official college late-entry policy | `BR-002`, `SCH-007`, `FR-013` |
| `STK-STU-04` | Professor starts class late | Account for approved actual session start time | `SCH-004`, `FR-008` |
| `STK-STU-05` | Attend laboratory in another building | Associate attendance with actual room & session (`AB-05`, `AB-04`) | `SCH-006`, `FR-007` |
| `STK-STU-06` | Wear glasses or mask / accessibility needs | Provide accessible non-biometric/alternative verification | `BR-003`, `FR-010`, `NFR-009` |
| `STK-STU-07` | Go to washroom during collection | Allow legitimate exceptions and professor corrections | `FR-013`, `FR-015` |
| `STK-STU-08` | Class has different lunch break | Respect academic-year-specific timetable and breaks | `SCH-002`, `SCH-003` |
| `STK-STU-09` | Camera or server fails | Preserve attendance opportunity via manual fallback | `FR-012`, `NFR-002` |
| `STK-STU-10` | ECAP displays incorrect absence | Clear correction workflow via professor & college channels | `FR-015`, `FR-017`, `INT-004` |
| `STK-STU-11` | Leave college after graduation | Apply approved retention and deletion/anonymization policy | `SEC-010`, `DATA-006` |
| `STK-STU-12` | Someone changes attendance | Maintain complete, immutable authorized correction history | `SEC-007`, `DATA-005`, `FR-016` |

### 3.2 Professor Perspective (19 Concerns from `Professor's perspective.heic`)
- `STK-PRF-01`..`19`: 15-min auto trigger (`SCH-003`), auto-identify subject/section (`FR-006`), single registration & bulk Excel/CSV import (`FR-002`, `FR-003`), audited identity edits (`FR-004`), verify/correct undetected student (`FR-011`, `FR-014`), late start adjustments (`FR-008`), faculty swaps/substitutions (`SCH-005`, `FR-009`), extra classes (`FR-009`), room change + device remapping (`FR-008`), 3-period lab policy (`SCH-006`), elective rosters (`FR-005`), historical corrections in scope (`FR-015`), accidental submission resync (`FR-017`, `INT-004`), camera failure manual fallback (`FR-012`), internet/ECAP outage durable queueing (`INT-002`, `NFR-004`), shortage reports (`FR-020`), simple unified dashboard (`NFR-010`), cross-professor edit isolation (`SEC-002`).

### 3.3 HOD Perspective (20 Concerns from `HOD's perspective.heic`)
- `STK-HOD-01`..`20`: Multi-year/section dept dashboard (`FR-021`), independent year break timings (`SCH-002`), today's dept summary (`FR-021`), pending/incomplete/failed submissions (`FR-021`), shortage reports (`FR-021`), section transfers preserving history (`DATA-003`, `FR-005`), substitute faculty (`SCH-005`), seminars/workshops (`SCH-008`), shared lab room conflict validation (`SCH-009`), review correction frequency without presuming misconduct (`FR-021`), historical dispute & escalated approvals (`FR-018`), unresolved highlights before exams (`FR-021`), consistent versioned policy enforcement (`FR-022`), repeated camera incident visibility (`FR-024`), ECAP reconciliation mismatches (`INT-005`), weekly/monthly filtered reports (`FR-021`), consistent cross-section comparisons (`DATA-007`), dept isolation (`SEC-002`), semester transitions (`FR-005`), principal report exports (`FR-021`).

### 3.4 Principal, Management, Admin, ECAP Admin & Data Engineer Perspectives
- **Principal (`STK-PRI-01`..`20`):** ~11k scalability (`NFR-006`), college-wide dashboard (`FR-022`), dept comparisons (`FR-022`), pre-exam compliance (`FR-022`), pending dept sync (`FR-022`), protected audit trail (`SEC-007`), anti-manipulation approvals (`FR-018`), prevent uncertain->absent (`BR-001`), versioned policies (`FR-022`), unexpected holiday job cancellation (`SCH-010`), calendar updates (`SCH-001`), continuity/manual fallback (`NFR-002`), faculty time savings (`FR-023`), privacy/retention (`SEC-008..010`), accreditation exports (`FR-022`), adaptable ECAP layer (`INT-001`), team handover (`NFR-011`).
- **Management (`STK-MGT-01`..`20`):** ROI & time saved (`FR-023`), reuse suitable CCTV (`CV-001`), benchmark before GPU spend (`NFR-005`), transparent TCO (`NFR-014`), staged scaling (`NFR-006`), simple UI/training (`NFR-010`), grievance/auditability (`FR-016`), security breach IR (`SEC-011`), offline local continuity (`NFR-002`), low cloud bill/local-first (`NFR-014`), multi-campus config (`DATA-001`), zero vendor lock-in (`ADR-004`).
- **SysAdmin & ECAP Admin (`STK-ADM-01`..`17`):** Device registry/health (`FR-024`), NTP clock validation (`CV-006`), concurrency control (`SCH-011`), crash recovery (`NFR-004`), ECAP reconciliation & rate-limit compliance (`INT-002`, `INT-005`), DB backup/restore (`NFR-013`), RBAC revocation (`SEC-002`), staged rollback (`NFR-011`), conflict detection for direct ECAP edits (`INT-005`), ECAP lock respect (`INT-006`).
- **Data Engineer (`STK-DAT-01`..`26` from `System administrator...heic`):** Authoritative ECAP ID reuse, unique identifiers, ID-based (not name-based) association, Excel pre-validation & error report, effective-dated enrollment/section transfers, elective rosters, semester history preservation, timetable versioning, DB uniqueness per attendance unit, record versioning, reconciliation, cancelled session exclusion, lab weighting, medical leave rules, completeness indicators, zero double-counting, query indexing, retention/deletion, scoped exports, referential integrity (`DATA-001..010`).

## 4. Revision History
| Version | Date | Author | Summary |
| :--- | :--- | :--- | :--- |
| 2.0 | 2026-12-12 | Product Lead / Team | Consolidated all 7 stakeholder groups from `SRC-001` and `SRC-002` |
