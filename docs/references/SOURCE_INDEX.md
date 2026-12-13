# Source index and original material provenance

This index tracks original material and links to the preserved source copy. The source archive and verbatim project idea are retained; they are provenance, not current technical approval. Current requirements are governed by the v6.1 documents linked from the root index.

## Original source inventory

| ID | Source | Preserved location | Use and limits |
|---|---|---|---|
| SRC-001 | Initial project idea, supplied timetable and stakeholder context | [Verbatim project idea](./original/Attendance_Project_Idea_v1.0.md); [v5 working copy](../archive/v5.0/01_Product/Attendance_Project_Idea_v1.0.md) | Source of product context and reported timetable; current dates, policy and roster require confirmation |
| SRC-002 | Original `Attendance.zip` with 11 HEIC screenshots and metadata | [Attendance.zip](./Attendance.zip) | Screenshots cover stakeholder concerns, analytics, database options/entities, engineering principles and documentation backlog |
| SRC-003 | Timetable embedded in SRC-001 | [Verbatim timetable section](./original/Attendance_Project_Idea_v1.0.md#L77-L122); [v6.1 transcription](../01_Main/03_Academic_Domain.md) | AI & DS, III B.Tech II Semester Section 1, Monday–Saturday, seven periods, 08:30–15:45, breaks 10:10–10:35 and 13:05–14:05; effective date 07.12.2026 conflicts with AY 2025–2026 |

## Screenshot content map

The original v2 index visually inspected the screenshots on 12 December 2026. The facts below are retained as provenance; actor expectations do not independently authorize access or feature scope.

| Archive image | Recorded content | Historical extraction |
|---|---|---|
| `concern as a student.heic` | 12 user concerns, including missing evidence, late entry/start, accessibility, room changes, outages, ECAP errors, retention and unauthorized changes | [Stakeholder requirements](../archive/v5.0/01_Product/Stakeholder_Requirements.md) |
| `Professor's perspective.heic` | 19 faculty workflow concerns, including schedule, roster, correction, manual fallback, sync and reporting | [Stakeholder requirements](../archive/v5.0/01_Product/Stakeholder_Requirements.md); [functional requirements](../archive/v5.0/03_Requirements/Functional_Requirements.md) |
| `HOD's perspective.heic` | Department schedules, reports, corrections, room conflicts, academic transitions and access isolation | [Historical role matrix](../archive/v5.0/03_Requirements/Role_Permission_Matrix.md) |
| `Principal's perspective.heic` | Institution dashboards, audit, privacy, outage continuity, policy and handover concerns | [Historical project charter](../archive/v5.0/00_Project/Project_Charter.md) |
| `College management's perspective.heic` | ROI, cost, infrastructure, privacy, fallback and maintenance concerns | [Historical cost analysis](../archive/v5.0/02_Research/Cost_and_Scalability_Analysis.md) |
| `Professor analytics.heic` | Four role-specific analytics metric lists, including a Management category | [Historical analytics design](../archive/v5.0/04_Architecture/Analytics_Design.md); Management role is not carried forward without authorization |
| `Combined engineering principles.heic` | 12 engineering principles and discipline owners | [Historical team plan](../archive/v5.0/planning/Team_Responsibilities.md) |
| `Database technology.heic` | Eight storage choices; PostgreSQL recommended and Redis optional subject to benchmarking | [Historical comparison](../archive/v5.0/02_Research/Technology_Comparison_Matrix.md) |
| `Database selection.heic` | Misnamed image containing a 21-item documentation backlog, not database selection | [Historical gap analysis](../archive/v5.0/DOCUMENTATION_GAP_ANALYSIS.md) |
| `ECAP administrator's perspective.heic` | Misnamed image containing 12 database entity categories, not ECAP concerns | [Historical database design](../archive/v5.0/04_Architecture/Database_Design.md) |
| `System administrator and maintenance team's perspective.heic` | Misnamed and bottom-clipped data engineering concerns (rosters, integrity, schedule, reconciliation, retention, exports) | [Historical database design](../archive/v5.0/04_Architecture/Database_Design.md) |

## Preservation rule

Do not overwrite or delete `Attendance.zip` or `docs/references/original/`. Archived design files may be superseded but remain available for provenance and historical requirement IDs.
