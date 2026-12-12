# Changelog

## Version 5.0 — 2026-12-12

- Established a documentation-only baseline and rewrote the README, SDE, LLD, backend architecture, academic scheduler, and ECAP integration design as human-readable specifications.
- Converted the former SQL entity model into a 47-entity/414-field Markdown data dictionary and expanded the Mermaid ER diagram to 47 entities and 104 relationships before removing executable DDL.
- Converted the former 38-path/41-operation OpenAPI inventory into a human-readable Markdown API matrix before removing the YAML contract; the inventory is not schema-validated against an implementation.
- Removed generated synthetic student/staff/timetable/attendance fixtures, CSV templates, SQL test scripts, JSON templates, SQL DDL, OpenAPI YAML, redundant implementation planning/setup documents, and `.DS_Store` files.
- Preserved historical experiment descriptions but marked former schema and API validation as historical and unreplayable from this baseline.
- Updated research evidence limits and removed unmeasured classroom, performance, capacity, and infrastructure claims from current specifications.
- Added the v5 documentation review report and replaced the stale v4 validation report with documentation-only checks.

## Version 4.0 — 2026-12-12

- Added student admission/readmission history and deferred external-identifier verification to the schema and API contract.
- Added real-roster ingestion controls, individual-presence verification boundaries, and applied-ML training, validation, lifecycle, and video-processing specifications.
- Re-audited current DDL on PostgreSQL 17.11: 47 tables, five scoped lifecycle checks, and backup/restore passed. Full historical regression, migration validation, and application implementation remain pending.
- Rechecked OpenAPI structure (38 paths, 41 operations, no broken internal references) and Markdown links (102 files, no broken relative links).
- Recorded package-source checks as partial; complete dependency resolution, platform installation, license review, and SBOM remain pending.

All notable revisions to the Intelligent Academic Attendance Automation Platform documentation repository are recorded here.

## [3.0.0] — 2026-12-12
### Added
- `docs/00_Project/Engineering_Evidence_Register.md` classifying all material claims by evidentiary tier.
- `docs/02_Research/Technology_Compatibility_Report.md` separating verified policies, local smoke tests, and unexecuted runtime installs.
- `research/Experimental_Research_Report.md` (`EXP-A` through `EXP-G`), recording **executed and passed `EXP-D` on PostgreSQL 17.11** alongside honestly marked `BLOCKED`/`NOT EXECUTED` suites.
- `docs/10_Future_Research/Version_2_Engagement_Research.md` with peer-reviewed citations (`Fredricks et al. 2004`, `Whitehill et al. 2014`, `Chi & Wylie 2014`) and ethical boundaries.
- Version 3.0 Engineering Audit table (`AUD-001..010`) in `DOCUMENTATION_GAP_ANALYSIS.md` and 6 Readiness Gates + 11 GO/CONDITIONAL GO/NO-GO decisions in `Production_Readiness_Checklist.md`.

### Changed & Fixed
- Converted all 207 internal `file://` links across 33 Markdown files to portable relative Markdown links (`0` broken links).
- Hardened `docs/04_Architecture/contracts/schema.sql` (`46` tables: added `session_attendance_units`, composite FK to `session_rosters`, classroom GiST overlap exclusion, `PENDING_REVIEW` approval `CHECK`, `attendance_jobs.eligible_until` stale guard, and `role_assignments` scope `CHECK`) and verified on PostgreSQL `17.11`.
- Expanded `docs/04_Architecture/contracts/openapi.yaml` to `38` paths / `41` operations with full schemas and structural validation.
- Corrected PostgreSQL support policy (5-year community support per major version, no "LTS" tier), added NISTIR 8173 (FIVE) findings, flagged Python `3.14` wheel caveats, and explicitly segregated `data/synthetic/` from real-world research.

## [2.0.0] — 2026-12-12
### Added
- Complete enterprise engineering documentation suite organized across `docs/00_Project/` through `docs/09_Production_Readiness/`, `research/`, `data/`, and `planning/`.
- `DOCUMENTATION_GAP_ANALYSIS.md` and `docs/references/SOURCE_INDEX.md` (preserving `Attendance.zip` and archiving verbatim `v1.0` in `docs/references/original/`).
- Evidence-based research suite (`docs/02_Research/*`) with verified 2026-12-12 library versions, licenses (`Open_Source_License_Assessment.md`), NIST FRVT/FRTE analysis, DPDP Rules 2025 timeline, and Webpros ECAP research.
- Complete SRS (`docs/03_Requirements/*`) with `BR-*`, `SCH-*`, `FR-001..025`, `NFR-001..018`, `DATA-*`, `SEC-*`, `INT-*`, `CV-*`, RBAC permission matrix, and Requirements Traceability Matrix.
- HLD v2.0, LLD v2.0 (16 worked pseudocode flows), 45-table PostgreSQL DDL (`schema.sql`) + Data Dictionary, OpenAPI 3.1 contract (`openapi.yaml`), 16 ADRs (`ADR-001..016`), and 21 Mermaid architecture diagrams (`diagrams/*.mmd`).
- Security Architecture, STRIDE Threat Model, Privacy & DPDP Governance, Incident Response Plan, Operational Runbooks (`RB-001..010`), Backup/DR, and Handover Guide.
- 32-section `Attendance_SDE_v2.0.md` implementation guide, 5-engineer backlog/roadmap, and 70-student synthetic development datasets (`data/synthetic/`).
- `DOCUMENTATION_INDEX.md` and `DOCUMENTATION_VALIDATION_REPORT.md`.

### Changed
- **Frontend Stack Override (`GAP-001` / `ADR-001`):** Replaced candidate `TypeScript` in `v1.0` §11.3 with confirmed **React + JavaScript (ES6+) + JSX + Vite** (zero TypeScript), with an explicit errata notice added to `docs/01_Product/Attendance_Project_Idea_v1.0.md`.

## [1.0.0] — 2026-12-12
### Added
- Initial baseline product concept (`Attendance_Project_Idea_v1.0.md`) and 11 stakeholder/architecture screenshots (`Attendance.zip`).
