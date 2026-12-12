# Master Documentation Index (v5.0)

| Document Metadata | Details |
| :--- | :--- |
| **Document ID** | `DOC-INDEX-001` |
| **Version** | 5.0 |
| **Status** | PROPOSED — documentation-only baseline; institutional and design approvals remain pending |
| **Owner** | Principal Software Architect |
| **Last Updated** | 2026-12-12 |

---

## Recommended Reading Order

1. **Product & Scope:** `Attendance_Project_Idea_v1.0.md` -> `Project_Charter.md` -> `Project_Scope.md` -> `Decision_Register.md`
2. **Research & Feasibility:** `Attendance_TFRD_v2.0.md` -> `Technology_Comparison_Matrix.md` -> `Computer_Vision_Feasibility.md` -> `ECAP_Integration_Research.md`
3. **Requirements:** `Academic_Business_Rules.md` -> `Role_Permission_Matrix.md` -> `Attendance_SRS_v2.0.md` -> `Requirements_Traceability_Matrix.md`
4. **Architecture & Contracts:** `Attendance_HLD_v2.0.md` -> `Database_Design.md` -> `API_Specification.md` -> `Frontend_Architecture.md` -> `Attendance_LLD_v2.0.md`
5. **Security & Operations:** `Security_Architecture.md` -> `Threat_Model.md` -> `Privacy_and_Data_Governance.md` -> `Operational_Runbook.md`
6. **Implementation & QA:** `Attendance_SDE_v2.0.md` -> `Development_Roadmap.md` -> `Test_Case_Catalog.md` -> `Acceptance_Criteria.md`

---

## Complete Document Catalog

| Document | Purpose | Audience | Dependencies | Status |
| :--- | :--- | :--- | :--- | :--- |
| [README.md](./README.md) | Documentation-only purpose, boundaries, and quick links | All | None | PROPOSED |
| [CHANGELOG.md](./CHANGELOG.md) | Revision history (`v1.0` -> `v5.0`) | All | None | RESEARCHED |
| [DOCUMENTATION_GAP_ANALYSIS.md](./DOCUMENTATION_GAP_ANALYSIS.md) | Historical gap audits and v5.0 supersession record | Team, Reviewers | `SRC-001`, `SRC-002` | RESEARCHED |
| [DOCUMENTATION_VALIDATION_REPORT.md](./DOCUMENTATION_VALIDATION_REPORT.md) | Current documentation structure, links, and historical-evidence limits | Team, Reviewers | All docs | PENDING VALIDATION |
| [DOCUMENTATION_REVIEW_REPORT.md](./DOCUMENTATION_REVIEW_REPORT.md) | v5.0 audit, consolidation plan, removals, validation, and open work | Team, Reviewers | All specs | PROPOSED |
| [SOURCE_INDEX.md](./docs/references/SOURCE_INDEX.md) | Provenance of `Attendance.zip` & `v1.0` | All | `Attendance.zip` | RESEARCHED |
| [Project_Charter.md](./docs/00_Project/Project_Charter.md) | Mandate, team governance, approval gates | All Stakeholders | `SRC-001` | PROPOSED |
| [Engineering_Evidence_Register.md](./docs/00_Project/Engineering_Evidence_Register.md) | Classifies all technical claims & evidence tiers | Team, Reviewers | All | RESEARCHED |
| [Project_Scope.md](./docs/00_Project/Project_Scope.md) | System boundaries & rollout stages | All Stakeholders | Charter | PROPOSED |
| [Risk_Register.md](./docs/00_Project/Risk_Register.md) | Technical, legal & operational risks | Team, Leadership | TFRD | RESEARCHED |
| [Decision_Register.md](./docs/00_Project/Decision_Register.md) | Confirmed vs unresolved dependencies (`DEP-001..011`) | Team, Authorities | All | PENDING VALIDATION |
| [Attendance_Project_Idea_v1.0.md](./docs/01_Product/Attendance_Project_Idea_v1.0.md) | Preserved v1.0 baseline (+ v2.0 JS errata) | All | `SRC-001` | DRAFT (Historical Baseline) |
| [Stakeholder_Requirements.md](./docs/01_Product/Stakeholder_Requirements.md) | All 7 stakeholder perspective mappings | Product, QA | `SRC-001`, `SRC-002` | PROPOSED |
| [Attendance_TFRD_v2.0.md](./docs/02_Research/Attendance_TFRD_v2.0.md) | Feasibility synthesis; supporting stack and capacity remain unvalidated | Team, Management | All `02_Research` | RESEARCHED |
| [Research_Methodology.md](./docs/02_Research/Research_Methodology.md) | Queries, screening & limitations | Reviewers | None | RESEARCHED |
| [GitHub_Repository_Research.md](./docs/02_Research/GitHub_Repository_Research.md) | Evaluation of 32 OSS repos | Architects, Devs | Methodology | RESEARCHED |
| [Technology_Comparison_Matrix.md](./docs/02_Research/Technology_Comparison_Matrix.md) | Technology comparison; exact versions are observations, not approved pins | Architects, Devs | GH Research | PROPOSED |
| [Technology_Compatibility_Report.md](./docs/02_Research/Technology_Compatibility_Report.md) | Dated upstream version observations, runtime risks, and unexecuted install validation | Architects, Ops | Tech Matrix | PENDING VALIDATION |
| [Open_Source_License_Assessment.md](./docs/02_Research/Open_Source_License_Assessment.md) | License risk & AGPL/GPL/LGPL rulings | Legal, Devs | GH Research | RESEARCHED |
| [Computer_Vision_Feasibility.md](./docs/02_Research/Computer_Vision_Feasibility.md) | NIST FRVT, occupancy CV & `EXP-001..011` | CV, Principal | `REF-023` | RESEARCHED |
| [CCTV_Infrastructure_Assessment.md](./docs/02_Research/CCTV_Infrastructure_Assessment.md) | Camera/NVR/RTSP site survey spec | CV, College IT | `DEP-001`, `DEP-002` | PENDING VALIDATION |
| [Student_Verification_Research.md](./docs/02_Research/Student_Verification_Research.md) | Individual verification options & accessibility | CV, Principal | `DEP-004`, DPDP | RESEARCHED |
| [Computer_Vision_Model_Design.md](./docs/02_Research/Computer_Vision_Model_Design.md) | Aggregate occupancy model boundary, pipeline and selection gate | ML, Edge, Security | Authorization, camera survey | PROPOSED |
| [Model_Training_and_Evaluation.md](./docs/02_Research/Model_Training_and_Evaluation.md) | Leakage-resistant training and held-out evaluation | ML, QA | Data authorization, ground truth | PROPOSED |
| [Ground_Truth_and_Validation_Protocol.md](./docs/02_Research/Ground_Truth_and_Validation_Protocol.md) | Independent aggregate labels and shadow validation | QA, ML, Faculty | `DEP-001..005` | PROPOSED |
| [ML_Model_Lifecycle_and_MLOps.md](./docs/02_Research/ML_Model_Lifecycle_and_MLOps.md) | Artifact provenance, promotion, monitoring and rollback | ML, Ops | Model evaluation | PROPOSED |
| [ECAP_Integration_Research.md](./docs/02_Research/ECAP_Integration_Research.md) | Webpros ECAP findings & fallback paths | Integration, ECAP Admin | `DEP-006` | RESEARCHED |
| [Cost_and_Scalability_Analysis.md](./docs/02_Research/Cost_and_Scalability_Analysis.md) | Capacity math (`70->11k`) & TCO | Management, Backend | None | PROPOSED |
| [Research_References.md](./docs/02_Research/Research_References.md) | 37 technical, legal, and domain references with evidence limits | All | None | PENDING VALIDATION |
| [Attendance_SRS_v2.0.md](./docs/03_Requirements/Attendance_SRS_v2.0.md) | Master SRS (`DATA`, `SEC`, `INT`, `CV`) | All Engineers | `01_Product`, `02_Research` | PROPOSED |
| [Functional_Requirements.md](./docs/03_Requirements/Functional_Requirements.md) | Detailed `FR-001`..`FR-025` specs | Devs, QA | Stakeholder Reqs | PROPOSED |
| [Non_Functional_Requirements.md](./docs/03_Requirements/Non_Functional_Requirements.md) | `NFR-001`..`NFR-018` & SLIs/SLOs/RTO/RPO | SRE, QA, Mgmt | SRS | PROPOSED |
| [Academic_Business_Rules.md](./docs/03_Requirements/Academic_Business_Rules.md) | Timetable, `BR-001..008`, `SCH-001..011`, 9 examples | Backend, HOD | `SRC-001`, `DEP-008..010` | PROPOSED |
| [Role_Permission_Matrix.md](./docs/03_Requirements/Role_Permission_Matrix.md) | Scoped RBAC & separation of duties | Security, Backend | Stakeholder Reqs | PROPOSED |
| [Requirements_Traceability_Matrix.md](./docs/03_Requirements/Requirements_Traceability_Matrix.md) | Bi-directional RTM (`BR`->`TC`) | QA, Architect | SRS, Design, Tests | PROPOSED |
| [Attendance_HLD_v2.0.md](./docs/04_Architecture/Attendance_HLD_v2.0.md) | Modular monolith HLD & component matrix | All Engineers | SRS, ADRs | PROPOSED |
| [Attendance_LLD_v2.0.md](./docs/04_Architecture/Attendance_LLD_v2.0.md) | Module boundaries, invariants, and human-readable workflows | Developers | HLD, DB, API | PROPOSED |
| [Database_Design.md](./docs/04_Architecture/Database_Design.md) | Proposed 47-entity design, 414-field dictionary, integrity rules, transactions | Backend, Data | [Data_Dictionary.md](./docs/04_Architecture/Data_Dictionary.md), ER diagram | PROPOSED |
| [Student_Enrollment_and_Readmission.md](./docs/04_Architecture/Student_Enrollment_and_Readmission.md) | Separate identity, admission history, readmission and section enrollment | Data, Backend, Registrar | `DEP-007`, `DEP-011` | PROPOSED |
| [Real_Data_Ingestion_Specification.md](./docs/04_Architecture/Real_Data_Ingestion_Specification.md) | Authorized, dry-run, idempotent roster intake | Data, Security, QA | `DEP-005`, `DEP-007`, `DEP-011` | PROPOSED |
| [Presence_Verification_Specification.md](./docs/04_Architecture/Presence_Verification_Specification.md) | Individual evidence, accessibility, review and correction boundary | Attendance, Security, Faculty | `DEP-004`, `DEP-009` | PROPOSED |
| [Video_Processing_Architecture.md](./docs/04_Architecture/Video_Processing_Architecture.md) | Authorized edge-only video processing and failure handling | Edge, CV, Security | `DEP-001..005` | PROPOSED |
| [Data_Dictionary.md](./docs/04_Architecture/Data_Dictionary.md) | Column/constraint/retention dictionary | Backend, Data, Sec | Database Design | PROPOSED |
| [API_Specification.md](./docs/04_Architecture/API_Specification.md) | Human-readable 41-operation route, field, authorization, and error contracts | Backend, FE, QA | Functional Requirements, role matrix | PROPOSED |
| [Frontend_Architecture.md](./docs/04_Architecture/Frontend_Architecture.md) | React+JS+JSX+Vite SPA & 36 screens | Frontend, QA | `ADR-001`, API | PROPOSED |
| [Backend_Architecture.md](./docs/04_Architecture/Backend_Architecture.md) | Backend domain boundaries, transaction and security architecture | Backend | `ADR-003`, `ADR-006` | PROPOSED |
| [Academic_Scheduler_Design.md](./docs/04_Architecture/Academic_Scheduler_Design.md) | Calendar precedence, time semantics, durable-job requirements | Backend | Business Rules | PROPOSED |
| [Attendance_Engine_Design.md](./docs/04_Architecture/Attendance_Engine_Design.md) | 6-axis states & non-penalization guards | Backend, QA | Business Rules | PROPOSED |
| [ECAP_Connector_Design.md](./docs/04_Architecture/ECAP_Connector_Design.md) | Integration boundary, durable delivery, and reconciliation | Integration, Backend | ECAP Research | PROPOSED |
| [Edge_Worker_Design.md](./docs/04_Architecture/Edge_Worker_Design.md) | RTSP burst, gates, ONNX & HMAC | CV/Edge | CV Feasibility | PROPOSED |
| [Analytics_Design.md](./docs/04_Architecture/Analytics_Design.md) | Role-scoped metric formulas and completeness rules | Data, FE | SRS, DB | PROPOSED |
| [Failure_Handling_Design.md](./docs/04_Architecture/Failure_Handling_Design.md) | 31 failure modes (`FM-001..031`) | All Engineers | HLD, Runbooks | PROPOSED |
| `docs/04_Architecture/decisions/ADR-001..016` | 16 Architecture Decision Records (`ADR-001` CONFIRMED) | All Engineers | Research | PROPOSED / CONFIRMED |
| `docs/04_Architecture/diagrams/01..21.mmd` | 21 Mermaid system/ER/sequence/state diagrams | All | HLD, DB, Engine | PROPOSED |
| [Security_Architecture.md](./docs/05_Security/Security_Architecture.md) | OWASP ASVS controls & device HMAC | Security, Devs | `Role_Permission_Matrix` | PROPOSED |
| [Threat_Model.md](./docs/05_Security/Threat_Model.md) | STRIDE 10-threat analysis (incl. insider) | Security, Devs | HLD, Sec Arch | PROPOSED |
| [Privacy_and_Data_Governance.md](./docs/05_Security/Privacy_and_Data_Governance.md) | DPDP Rules 2025 & retention policy | Legal, Principal | `DEP-005`, `REF-028` | PROPOSED |
| [Incident_Response_Plan.md](./docs/05_Security/Incident_Response_Plan.md) | 6-phase security IR & 72h DPBI readiness | Security, Ops | Privacy Policy | PROPOSED |
| [Attendance_SDE_v2.0.md](./docs/06_Implementation/Attendance_SDE_v2.0.md) | Documentation-only implementation sequence and engineering gates | 5-Dev Team | All `03_*`, `04_*`, `05_*` | PROPOSED |
| [Coding_Standards.md](./docs/06_Implementation/Coding_Standards.md) | Python & pure JS/JSX standards | 5-Dev Team | `ADR-001` | PROPOSED |
| [Git_Workflow.md](./docs/06_Implementation/Git_Workflow.md) | PR & cross-review rules | 5-Dev Team | Team Plan | PROPOSED |
| [Test_Strategy.md](./docs/07_Testing/Test_Strategy.md) | Proposed validation strategy; no application tests executed | QA, Devs | SRS, `ADR-016` | PROPOSED |
| [Test_Case_Catalog.md](./docs/07_Testing/Test_Case_Catalog.md) | 45+ test specs (`NOT EXECUTED`) | QA, Devs | RTM, SRS | DRAFT |
| [Shadow_Mode_Test_Plan.md](./docs/07_Testing/Shadow_Mode_Test_Plan.md) | 30-day parallel ground-truth plan | QA, CV, Faculty | `DEP-001..011` | PROPOSED |
| [Performance_Test_Plan.md](./docs/07_Testing/Performance_Test_Plan.md) | Load & edge benchmarks (`BENCH-01..04`) | SRE, QA | Scalability Analysis | PROPOSED |
| [Acceptance_Criteria.md](./docs/07_Testing/Acceptance_Criteria.md) | 10 proposed pilot exit targets | Team, Principal | SRS, Shadow Plan | PROPOSED |
| [Deployment_Architecture.md](./docs/08_Operations/Deployment_Architecture.md) | Proposed deployment environments and operational boundaries | DevOps, SysAdmin | `ADR-015` | PROPOSED |
| [Monitoring_and_Observability.md](./docs/08_Operations/Monitoring_and_Observability.md) | Logs, 9 Prometheus metrics & 7 alerts | SRE, SysAdmin | Deployment | PROPOSED |
| [Backup_and_Disaster_Recovery.md](./docs/08_Operations/Backup_and_Disaster_Recovery.md) | Encrypted dumps, WAL & monthly drill | SysAdmin | NFR-014 | PROPOSED |
| [Operational_Runbook.md](./docs/08_Operations/Operational_Runbook.md) | `RB-001..010` triage playbooks | Ops, On-Call | Failure Design | PROPOSED |
| [Maintenance_and_Handover.md](./docs/08_Operations/Maintenance_and_Handover.md) | Routine ops & graduation handover | College IT, Team | Ops Docs | PROPOSED |
| [Pilot_Evaluation_Template.md](./docs/09_Production_Readiness/Pilot_Evaluation_Template.md) | Blank empirical pilot scorecard | QA, Principal | Shadow Plan | DRAFT |
| [Production_Readiness_Checklist.md](./docs/09_Production_Readiness/Production_Readiness_Checklist.md) | 6 Readiness Gates & 11 GO/NO-GO verdicts | Team, Authorities | `DEP-001..011` | PROPOSED |
| [Campus_Scaling_Plan.md](./docs/09_Production_Readiness/Campus_Scaling_Plan.md) | Evidence-gated `70 -> 11,000` plan | Management, Arch | Cost Analysis | PROPOSED |
| [Version_2_Engagement_Research.md](./docs/10_Future_Research/Version_2_Engagement_Research.md) | Future classroom engagement research (V2 only) | Researchers, Faculty | `REF-032..034` | RESEARCHED |
| [Experimental_Research_Report.md](./research/Experimental_Research_Report.md) | `EXP-A..EXP-G`; classroom/application work unexecuted and DB results historical | Team, Reviewers | Historical evidence only | RESEARCHED |
| [Development_Roadmap.md](./planning/Development_Roadmap.md), [Team_Responsibilities.md](./planning/Team_Responsibilities.md), [Open_Questions.md](./planning/Open_Questions.md) | Proposed phases, role planning, and unresolved questions | Team, Authorities | All | PROPOSED |
