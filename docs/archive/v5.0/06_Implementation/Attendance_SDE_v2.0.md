# Software Development Engineering Specification

| Metadata | Details |
|---|---|
| **Document ID** | `IMPL-SDE-001` |
| **Version** | 3.0 |
| **Status** | PROPOSED implementation reference; no application implementation exists in this baseline |
| **Owner** | Five-member engineering team |
| **Audience** | Engineering team, QA, and institutional reviewers |
| **Updated** | 2026-12-12 |

## 1. Purpose and authority

This document turns the approved product and design specifications into an implementation sequence and engineering quality gates. It defines work to plan after the required decisions are resolved. It does not provide source code, database scripts, deployment configuration, synthetic records, or commands to execute.

Normative behavior comes from the current [Functional Requirements](../03_Requirements/Functional_Requirements.md), [Academic Business Rules](../03_Requirements/Academic_Business_Rules.md), [Role Permission Matrix](../03_Requirements/Role_Permission_Matrix.md), [API Specification](../04_Architecture/API_Specification.md), [Database Design](../04_Architecture/Database_Design.md), [Low-Level Design](../04_Architecture/Attendance_LLD_v2.0.md), and domain specifications linked below. Conflicts must be resolved in the decision register before implementation.

## 2. Confirmed product boundaries

- The product is staff-operated. Students do not receive an account, application, dashboard, or login; official attendance remains in ECAP.
- The initial pilot is the AI & DS III B.Tech Semester II section, expected to have 70 students. Its official section name, roster, regular/lateral/readmitted composition, identifiers, and timetable require verification from authorized institutional records.
- The proposed frontend baseline is React with JavaScript ES6+, JSX, and Vite. TypeScript/TSX is out of scope. Supporting UI libraries remain proposals.
- Python/FastAPI/PostgreSQL and the computer-vision/infrastructure stack are proposed choices pending compatibility, security, licensing, and operational review.
- Missing, ambiguous, or poor-quality automated evidence cannot mark a student absent. Authorized staff review and manual fallback are required.
- Real rosters and classroom footage belong in institution-approved private storage, outside version control and this documentation repository.

## 3. Engineering sequence and gates

| Phase | Planned objective and work | Dependencies | Deliverables and completion gate |
|---|---|---|---|
| 0. Research and feasibility | Confirm the academic calendar, actual timetable and breaks, section naming, enrollment rules, roster fields, ECAP interface, privacy authority, camera access, device/network constraints, and staff roles. Close research gaps and review supporting technologies. | Institutional owners, ECAP administrators/vendor, privacy/security reviewers | Written decisions and approvals; updated requirements and threat model; documented feasibility limits. No application implementation is implied. |
| 1. Application foundation | Plan staff identity and scoped authorization, registry import preview, persistence and migration approach, API error contract, audit model, and frontend shell in React/JS/JSX. | Approved identity approach, roster rules, database/API contracts | Reviewed architecture, dependency and license record, security baseline, non-personal validation plan, and traceable design-to-requirement mapping. |
| 2. Academic infrastructure | Plan academic-year/calendar management, effective timetable versions, break and override handling, session generation, roster snapshots, durable jobs, and stale-work recovery. | Verified timetable/calendar rules and enrollment semantics | Documented workflows and failure cases; reviewed concurrency and transaction strategy; non-personal validation criteria. |
| 3. Applied computer vision | Only after written camera approval, assess authorized site conditions and compare candidate models on independently labeled, approved footage. Define privacy controls, edge hardware, quality gates, and model lifecycle. | Camera/site authorization, privacy review, ground-truth protocol, target hardware | Reproducible research record, subgroup/error analysis, licensing review, retention controls, and go/no-go recommendation. No model is selected in advance. |
| 4. Attendance and verification | Select an approved individual verification method; plan evidence validation, exception states, staff review, approval, correction history, audit trail, and manual fallback. | Verification decision, role matrix, reviewed attendance state model | Interface contracts, transaction boundaries, accessibility/security review, and tests proving uncertainty never becomes absence. |
| 5. ECAP integration | Confirm supported exchange, field mapping, access controls, idempotency, lock/correction behavior, unknown-outcome recovery, reconciliation ownership, and test environment. | Written ECAP/vendor specification and authorization | Approved integration design, threat review, test plan, reconciliation procedure, and named operational owner. |
| 6. Real classroom shadow pilot | Operate alongside the existing manual process for an institution-approved period. Compare automated proposals and finalized staff outcomes separately, monitor privacy and failures, and do not write official attendance without authorization. | All previous gates, informed notices where required, approved pilot plan | Signed pilot protocol, defined stop conditions, ground-truth evidence, measured workload/error results, incident handling, and institutional go/no-go. |
| 7. Production readiness | Review security, accessibility, performance, backups/restores, monitoring, incident response, ownership, support, retention, and staged capacity. | Shadow results and institutional approval | Evidence-backed readiness review; accepted residual risks; operational ownership and recovery exercise. |

## 4. Team planning

The five-member allocation in [Team Responsibilities](../../planning/Team_Responsibilities.md) is a planning proposal, not an authorization or a fixed staffing commitment. Assign a primary owner and reviewer to every domain. The team shares responsibility for privacy, security, documentation, review, and cross-domain interfaces. No member should independently resolve institutional policy questions by inventing data or behavior.

## 5. Engineering quality requirements

- Keep one reviewed source of truth for each domain contract and link related documents rather than duplicating field definitions.
- Trace each requirement to its design, API/database contract, validation procedure, and acceptance evidence.
- Keep frontend implementation JavaScript/JSX only; assess libraries for JavaScript compatibility before selection.
- Enforce server-side role and organizational scope; use least privilege, secure session handling, input validation, protected secrets, and privacy-minimized logs.
- Treat identity, admission pathway, current enrollment, subject enrollment, and session roster as distinct concepts with source provenance.
- Use idempotency, explicit state transitions, optimistic concurrency where suitable, and auditable corrections. Unknown external outcomes require reconciliation.
- Keep raw video out of the application and repository unless a separately approved research protocol explicitly allows controlled temporary handling.
- Validate with controlled non-personal inputs until real data use is authorized. Such checks are software validation, not evidence of classroom accuracy.
- Record measured performance with workload, environment, version, date, and limitations. Do not present estimates or targets as observed results.
- Review dependencies for supported runtime, release provenance, license, vulnerabilities, hardware needs, and maintenance before adoption.

## 6. Definition of implementation readiness

A work package is ready to implement only when its requirements are unambiguous, authoritative contracts are reviewed, dependencies and ownership are known, privacy/security impacts are assessed, failure and recovery behavior is documented, and institution-dependent inputs are approved. Completion requires peer review, requirement-linked validation evidence, updated documentation, and operational ownership appropriate to the risk. None of these gates implies that work has already been implemented or tested.

## 7. Outstanding decisions

Track open issues in the [Decision Register](../00_Project/Decision_Register.md), particularly student identifier mapping and authorized roster source, official timetable and breaks, enrollment verification, camera access and lawful purpose, individual verification method, installed ECAP interface, authentication, retention, hosting/network topology, support ownership, and measurable pilot thresholds. Do not begin data import, video capture, external synchronization, or production deployment until the relevant approval is recorded.

## Revision history

| Version | Date | Summary |
|---|---|---|
| 3.0 | 2026-12-12 | Reframed the SDE as a documentation-only implementation roadmap; removed commands, mock/test fixtures, synthetic seed assumptions, and unsupported version pins. |
