# Decision & Unresolved Dependency Register

| Document Metadata | Details |
| :--- | :--- |
| **Document ID** | `PROJ-DEC-001` |
| **Version** | 2.0 |
| **Status** | PENDING VALIDATION |
| **Document Owner** | Member 1 (Architecture & Technical Lead) |
| **Intended Audience** | Project Team, HOD, Principal, Management, ECAP Admin |
| **Last Updated** | 2026-12-12 |

---

## 1. Purpose

Separates **confirmed requirements** from **proposed architectural choices** and **critical unresolved institutional dependencies**. No unresolved institutional policy or hardware fact may be silently assumed as resolved.

## 2. Confirmed Baseline Decisions

| Decision ID | Decision | Authority | Reference |
| :--- | :--- | :--- | :--- |
| `CONF-001` | Frontend built with **React, JavaScript (ES6+), JSX, Vite** — zero TypeScript | Project Owner | [ADR-001](../04_Architecture/decisions/ADR-001-frontend-react-javascript.md) |
| `CONF-002` | ECAP remains the authoritative official system; no student-facing portal | Team & Product Baseline | [Project_Scope.md](./Project_Scope.md) |
| `CONF-003` | Intended pilot scope: AI & DS, III B.Tech Sem II, Section A/1, approximately 70 students, Mon–Sat and Asia/Kolkata. The academic year, current student cohort and official section roster are **not institutionally verified**; supplied timetable and enrollment information conflict. | Project planning baseline only | [Project_Scope.md](./Project_Scope.md), `DEP-010`, `DEP-011` |
| `CONF-004` | Missing camera/automated evidence never produces automatic absence | Core Fairness Principle | [Attendance_Engine_Design.md](../04_Architecture/Attendance_Engine_Design.md) |

## 3. Critical Unresolved Institutional Dependencies

| Dep ID | Dependency | Why It Matters | Responsible Stakeholder | Required Evidence | Affected Components & Reqs | Safe Temporary Assumption (Mock/Dev) | Proposed Alternative | Blocks Dev? | Blocks Pilot? | Blocks Prod? |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- | :---: | :---: | :---: |
| `DEP-001` | **CCTV hardware specs, coverage & lab cameras** | Existing cameras may be analog, low-res, unlit, or absent in AB-05/AB-04 | College IT / Maintenance + Member 2 | Physical site survey checklist (`CCTV_Infrastructure_Assessment.md`) | Edge Worker, CV Pipeline (`CV-001..008`) | No camera data; use abstract design scenarios only | Dedicated edge camera or non-video credential check | No | **YES** | **YES** |
| `DEP-002` | **Authorized RTSP/ONVIF video access** | Accessing campus NVR/DVR requires network VLAN & credentials | Maintenance / Security Admin | Written IT authorization + scoped read-only RTSP user | Edge Worker (`INT-005`) | No campus stream or generated footage | Isolated edge sensor without NVR access | No | **YES** | **YES** |
| `DEP-003` | **Available campus compute hardware** | Determines CPU vs ONNX edge inference throughput & concurrency | Management / IT | Hardware inventory (RAM, CPU cores, iGPU/GPU, LAN) | Deployment, Edge Worker (`NFR-005`) | Local laptop/desktop Docker Compose | Low-cost mini-PC edge nodes (e.g., N100/ARM) | No | **YES** | **YES** |
| `DEP-004` | **Approved individual verification method** | Anonymous room headcount cannot identify individuals; facial ID requires strict consent/legal sign-off | Principal, HOD, Legal, Team | Signed verification policy decision | Verification Adapter (`FR-010`, `SEC-004`) | Abstract `VerificationProvider` interface + Professor manual confirm | Authenticated college RFID/NFC card tap or signed QR + professor confirm | No | **YES** | **YES** |
| `DEP-005` | **Institutional authorization & privacy/legal review** | Applicable privacy duties, commencement, processing roles, lawful basis, children, breach response, retention, and transitional requirements need counsel-specific assessment | Principal, Management, Legal Counsel | Written legal assessment, privacy notice, retention schedule, processor terms, authorized pilot protocol | Security, registry, video and retention controls (`SEC-008..012`) | No personal-data processing or video access | Institution-approved, privacy-minimized shadow pilot after legal and operational sign-off | No (documentation-only work may proceed) | **YES** | **YES** |
| `DEP-006` | **ECAP vendor (Webpros), installed version & API/import mechanism** | Public material reviewed does not establish the installed institution’s interface; vendor and ECAP administrator confirmation is required | ECAP Admin + Webpros Solutions | Vendor API spec OR approved batch/DB/CSV interface doc | ECAP Adapter (`INT-001..006`) | Isolated non-personal test boundary plus only the institution-authorized exchange contract | Authorized CSV batch export uploaded by ECAP Admin | No | Shadow: No / Live: **YES** | **YES** |
| `DEP-007` | **Official student, faculty & subject identifiers** | Prevents duplicate/mismatched sync records | ECAP Admin / Dept Office | Official exported mapping table schema | Student Registry, DB (`DATA-001..004`) | No identifiers; design unresolved mappings as pending | Authorized reconciliation against official records | No | **YES** | **YES** |
| `DEP-008` | **Lab (`DL LAB` P3-P5) & special slot (`AB-04 NLP`, `Weekly`, `Tech Paper`, `Soft Skills`, `Sports`, `Counselling`) policies** | Determines whether a 3-hour block counts as 1 unit or 3 period units in ECAP | HOD (AI & DS) + Principal | Signed academic unit rules table | Scheduler, Attendance Engine, Analytics (`SCH-006`, `BR-004`) | Configurable `attendance_unit_mode` defaulting to 1 unit per slot unless merged | Explicit per-subject ECAP unit mapping | No | **YES** | **YES** |
| `DEP-009` | **Late-arrival, early-departure & correction window policies** | Defines grace minutes (e.g., 16-min arrival) and professor vs HOD approval cutoffs | Principal + HOD | Written academic attendance policy | Attendance Engine, Approvals (`FR-014..018`) | Configurable policy table (e.g., 7-day professor window) | Configurable institution-wide defaults | No | **YES** | **YES** |
| `DEP-010` | **Official Academic Calendar & Timetable AY discrepancy** | Supplied timetable says `AY 2025–2026` with effective date `07.12.2026` | HOD (AI & DS) | Official corrected timetable & holiday calendar | Academic Calendar (`SCH-001..005`) | Preserve both metadata fields flagged in `timetable_versions` | Manual calendar entry per semester | No | **YES** | **YES** |
| `DEP-011` | **Authorized student roster, current enrollment and admission-history reconciliation** | Project brief's provisional regular/lateral/readmitted counts and timetable's 2023 batch do not establish each student's current level, pathway, readmission or ECAP identity; the supplied PDF records internship submission flags only | Department Office / Registrar / ECAP Admin | Approved roster and crosswalk containing authorized official IDs, current section/semester, effective dates, and verified admission/readmission events | Student import, enrollment model, session rosters, all real-data/pilot gates | No roster in this repository; keep identifiers and classifications unresolved | Reconcile in authorized dry-run and obtain written department approval | No (documentation-only work may proceed) | **YES** | **YES** |

## 4. Revision History
| Version | Date | Author | Summary |
| :--- | :--- | :--- | :--- |
| 2.0 | 2026-12-12 | Member 1 | Consolidated all 10+ unresolved institutional dependencies and impact gates |
