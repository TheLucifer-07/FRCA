# Source Index & Original Material Provenance

| Document Metadata | Details |
| :--- | :--- |
| **Document ID** | `REF-SOURCE-INDEX-001` |
| **Version** | 2.0 |
| **Status** | RESEARCHED |
| **Owner** | Technical Documentation Lead / Team |
| **Intended Audience** | Project Team (5 Engineers), Institutional Reviewers, Auditors |
| **Last Updated** | 2026-12-12 |

---

## 1. Purpose

This index catalogs all original source artifacts supplied at the start of the Intelligent Academic Attendance Automation Platform project, preserves their exact provenance, and documents visual content mappings where archive filenames do not match the visible content.

**Preservation Policy:** Original files in `docs/references/Attendance.zip` and `docs/references/original/` must never be deleted, overwritten, or altered.

---

## 2. Primary Source Inventory

| Source ID | Original Path | Preserved Location | Format | Description |
| :--- | :--- | :--- | :--- | :--- |
| `SRC-001` | `docs/Attendance_Project_Idea_v1.0.md` | [Attendance_Project_Idea_v1.0.md](./original/Attendance_Project_Idea_v1.0.md) (verbatim copy); working baseline at [Attendance_Project_Idea_v1.0.md](../01_Product/Attendance_Project_Idea_v1.0.md) | Markdown | Initial consolidated product concept, 70-student AI & DS III B.Tech Sem II Section 1 baseline, supplied timetable, stakeholder perspectives, and initial decision register (dated 12 December 2026). |
| `SRC-002` | `docs/references/Attendance.zip` | [Attendance.zip](./Attendance.zip) | ZIP (2.03 MB uncompressed, 11 HEIC images + macOS metadata) | Archive of 11 dark-mode table screenshots capturing stakeholder concerns, analytics metrics, database technology options, database entity categories, engineering principles, and documentation backlog. |
| `SRC-003` | Timetable data (referenced in `SRC-001` §6) | Consolidated verbatim in [Attendance_Project_Idea_v1.0.md](./original/Attendance_Project_Idea_v1.0.md#L77-L122) | Embedded Markdown tables | Supplied III B.Tech II Semester Section 1 (2023 admitted batch) Monday–Saturday timetable, 7 periods (08:30–15:45), morning break (10:10–10:35), lunch break (13:05–14:05), AB-05/AB-04 room notes, and effective date `07.12.2026` vs `AY 2025–2026` discrepancy. |

---

## 3. Contents of `Attendance.zip` (`SRC-002`)

Every `.heic` screenshot inside `Attendance.zip` was visually inspected on `2026-12-12`. Three filenames inside the archive do **not** describe their actual visible table contents; they are mapped below by actual visual content.

| Archive Entry | Filename Accurate? | Actual Visible Content Summary | Extracted Into |
| :--- | :--- | :--- | :--- |
| `Attendance/concern as a student.heic` | Yes | 12 student concerns & required platform guarantees (missing camera evidence, last-row seating, 16-min late entry, late class start, lab in another building, glasses/mask accessibility, washroom break, different lunch break, camera/server failure, incorrect ECAP absence, post-graduation deletion, unauthorized attendance change). | [Stakeholder_Requirements.md](../01_Product/Stakeholder_Requirements.md), [Functional_Requirements.md](../03_Requirements/Functional_Requirements.md) |
| `Attendance/Professor's perspective.heic` | Yes | 19 professor concerns & guarantees (15-min auto-init, multi-section/subject resolution, individual registration & bulk import, audited identity edits, verify/correct undetected student, late start adjustments, faculty swaps/substitutions, extra classes, room shifts, 3-period labs, elective rosters, historical corrections, accidental submission resync, camera failure manual fallback, internet outage sync queue, ECAP outage queue, shortage reports, simple dashboard, cross-professor protection). | [Stakeholder_Requirements.md](../01_Product/Stakeholder_Requirements.md), [Functional_Requirements.md](../03_Requirements/Functional_Requirements.md) |
| `Attendance/HOD's perspective.heic` | Yes | 20 HOD concerns & guarantees (multi-year/section dashboard, independent break timings, daily dept summary, incomplete/failed submissions, shortage reports, section transfers preserving history, substitute faculty, seminars/workshops, shared lab room conflict validation, correction review without presuming misconduct, historical dispute access, unresolved records before exam deadlines, policy enforcement, repeated camera failure incidents, ECAP reconciliation mismatches, weekly/monthly filtered reports, consistent cross-section comparisons, dept access isolation, new semester transitions, principal reporting/exports). | [Stakeholder_Requirements.md](../01_Product/Stakeholder_Requirements.md), [Role_Permission_Matrix.md](../03_Requirements/Role_Permission_Matrix.md) |
| `Attendance/Principal's perspective.heic` | Yes | 20 Principal concerns & guarantees (~11,000 student scale, college-wide dashboard, dept comparative analytics, year-specific calendars/breaks, pre-exam shortages/compliance, pending dept sync status, protected audit trail, unauthorized manipulation controls, serious dispute history, prevent uncertain results becoming absent, versioned attendance policies, unexpected holiday cancellation, calendar changes, platform business continuity/manual fallback, measured faculty time savings, privacy/retention enforcement, accreditation audit exports, scale without redesign, adaptable ECAP integration layer, team graduation handover/ownership). | [Stakeholder_Requirements.md](../01_Product/Stakeholder_Requirements.md), [Project_Charter.md](../00_Project/Project_Charter.md) |
| `Attendance/College management's perspective.heic` | Yes | 20 Management concerns & guarantees (measurable ROI over manual, reuse suitable CCTV, justify GPUs/servers via benchmarks, transparent hardware/software/maintenance cost estimates, staged scaling validation, actual time saved per session, simple UI/training, grievance process, fallback/recovery, data leak security & IR, scoped permissions/audit, internet outage local continuity, low recurring cloud bills/local-first, multi-campus configurability, maintenance monitoring, developer handover/code ownership, avoid vendor lock-in, accuracy/cost/efficiency reporting, modular hardware, regulatory compliance/data governance). | [Stakeholder_Requirements.md](../01_Product/Stakeholder_Requirements.md), [Cost_and_Scalability_Analysis.md](../02_Research/Cost_and_Scalability_Analysis.md) |
| `Attendance/Professor analytics.heic` | Yes (contains 4 role tables) | Four analytics metric lists: Professor (6 metrics), HOD (6 metrics), Principal (6 metrics), Management (6 metrics). | [Analytics_Design.md](../04_Architecture/Analytics_Design.md) |
| `Attendance/Combined engineering principles.heic` | Yes | 12 engineering principles mapped to primary discipline owners (CV, Data, Architect, Backend, Cybersecurity, QA, Database, Integration, Reliability, All engineers). | [Team_Responsibilities.md](../../planning/Team_Responsibilities.md) |
| `Attendance/Database technology.heic` | Yes | 8 storage technologies evaluated against requirements and provisional decisions (PostgreSQL Recommended; Redis Optional after benchmarking; MongoDB Not required initially; Vector DB Not required for MVP; Object storage Optional; Data warehouse Future if justified; Excel/CSV Supported; SQLite Optional). | [Technology_Comparison_Matrix.md](../02_Research/Technology_Comparison_Matrix.md), [Database_Design.md](../04_Architecture/Database_Design.md) |
| `Attendance/Database selection.heic` | **NO (Mislabeled)** | Contains the **21-item Engineering Documentation Backlog** (`Document`, `Responsibility`, `Priority`: 10 P0 items, 8 P1 items, 3 P2 items) — NOT database selection! | [DOCUMENTATION_GAP_ANALYSIS.md](../../DOCUMENTATION_GAP_ANALYSIS.md), [DOCUMENTATION_INDEX.md](../../DOCUMENTATION_INDEX.md) |
| `Attendance/ECAP administrator's perspective.heic` | **NO (Mislabeled)** | Contains the **12-category Database Entity Map** (`Organization`, `Student management`, `Staff management`, `Academic management`, `Scheduling`, `Session management`, `Infrastructure`, `Attendance`, `Corrections`, `Integration`, `Security`, `Operations`) — NOT ECAP admin concerns! | [Database_Design.md](../04_Architecture/Database_Design.md) |
| `Attendance/System administrator and maintenance team's perspective.heic` | **NO (Mislabeled & bottom-clipped)** | Contains **26 Data Engineer concerns & guarantees** (ECAP ID reuse, duplicate registration, name spelling/identical names, Excel validation & error reports, dept/section transfers, elective rosters, semester preservation, year-specific schedules, timetable versioning, room changes, DB uniqueness, correction versioning, ECAP reconciliation, cancelled session exclusion, multi-period lab weighting, medical leave, data completeness, consistent calculation, no double-counting, query optimization, retention/deletion, export scope restriction, referential integrity — last row shows a scroll indicator arrow at bottom). Note: Actual SysAdmin and ECAP Admin perspectives in `SRC-001` §8.6–8.7 were derived from preceding project discussions. | [Stakeholder_Requirements.md](../01_Product/Stakeholder_Requirements.md), [Database_Design.md](../04_Architecture/Database_Design.md) |
