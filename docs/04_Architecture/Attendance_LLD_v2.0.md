# Low-Level Design (LLD)

| Document Metadata | Details |
| :--- | :--- |
| **Document ID** | `ARCH-LLD-001` |
| **Version** | 3.0 |
| **Status** | PROPOSED; pending institutional and technical validation |
| **Owner** | Five-member engineering team |
| **Audience** | Backend, frontend, edge, integration, and QA engineers |
| **Updated** | 2026-12-12 |

## 1. Purpose and authority

This document defines module responsibilities, business workflows, transaction boundaries, validation rules, and failure behavior at design level. It contains no application source or executable examples. The Data Dictionary, ER diagram, API Specification, Academic Business Rules, and domain design documents hold the detailed contracts. All supporting libraries and operational choices remain proposed until the relevant decisions are approved.

The system is staff-operated. Students have no account or product interface and continue to view official attendance in ECAP. The initial scope is the authorized AI & DS III B.Tech Semester II section, expected to contain 70 students; the section name and roster composition require institutional verification. The current timetable assumptions are Monday–Saturday, seven periods per day, 50-minute periods, and an attendance trigger 15 minutes after the eligible period begins, subject to the timetable and break schedule being confirmed.

## 2. Module boundaries

| Module | Responsibility | Main design dependencies | Status |
|---|---|---|---|
| Identity and access | Staff authentication, role and organizational scope checks, session lifecycle | Staff identity source, permission matrix, audit trail | Proposed |
| Student registry | Authorized roster preview/import, identity validation, admission history, effective-dated enrollment and deactivation | Data Dictionary, Enrollment and Readmission, ingestion specification | Proposed |
| Academic scheduling | Calendar and timetable precedence, session generation, roster snapshots, trigger and job lifecycle | Academic Business Rules, Scheduler Design | Proposed |
| Edge and device | Authorized video stream health, anonymous occupancy quality signals, device telemetry | Site approval, Edge Worker Design, privacy protocol | Pending site validation |
| Attendance review | Evidence quality, exception classification, staff review, approval, manual fallback | Attendance Engine Design, verification decision | Proposed |
| Corrections | Scoped correction requests, approvals, version history, resynchronization | Permission matrix, audit and API contracts | Proposed |
| ECAP boundary | Approved import/export or vendor integration, idempotency, reconciliation and escalation | ECAP interface confirmation, integration approval | Blocked on institution/vendor |
| Analytics | Role-scoped attendance and operational summaries with completeness indicators | Metric definitions, privacy review | Proposed |
| Operations | Device incidents, health, audit access, backup and recovery procedures | Deployment and operations specifications | Proposed |

## 3. Cross-module invariants

1. An uncertain, missing, or conflicting camera or verification signal is an exception for staff review; it never creates an automatic absence.
2. A student’s institution identifier, roll number, original admission pathway, and current academic enrollment are distinct attributes. External identifiers may remain unresolved until an authorized source verifies them.
3. Enrollment and section membership are effective-dated. A transfer closes the prior membership and creates a new one; it does not rewrite historical session rosters or finalized attendance.
4. Each session uses a roster snapshot derived from the enrollment effective for that session. Corrections to current enrollment do not silently alter historical snapshots.
5. A session must be eligible under the authoritative calendar, timetable version, period, and override before a collection job can run. Breaks, holidays, canceled periods, and stale jobs are excluded.
6. Every attendance approval and correction is attributable to an authorized staff actor and has a versioned audit history.
7. Attendance changes and the corresponding pending integration intent must share one durable transaction boundary. External delivery is asynchronous and idempotent; a timeout with unknown remote outcome enters reconciliation rather than blind resubmission.
8. Raw classroom frames are not retained by the proposed attendance workflow. Any exception to volatile processing requires a separate institutional privacy and security approval.
9. No identifiable student record, roster, image, or video belongs in this documentation repository.

## 4. Roster import workflow

1. An authorized staff user selects an institution-approved spreadsheet and the target academic context.
2. The service verifies file type and size, required columns, encoding, row limits, and actor scope before parsing.
3. Each row is checked for required identity fields, duplicates within the upload, duplicates against institution-scoped records, and valid enrollment dates. Roll numbers are preserved according to the approved source rule; they are not assumed to equal ECAP identifiers.
4. The preview reports valid, invalid, duplicate, unresolved-identifier, and potentially conflicting rows without committing changes. Errors identify row and field, not unnecessary personal data.
5. The authorized user reviews and confirms the import. A failed validation or persistence step leaves the roster unchanged.
6. The committed operation records source provenance, actor, time, target context, and outcome in the audit history. The original spreadsheet remains in institution-approved storage outside version control.
7. Initial admission, lateral entry, readmission, progression, transfer, subject enrollment, and deactivation are represented as distinct lifecycle events or effective-dated relationships. Internship-report and certificate indicators are not attendance evidence.

Unresolved policy details include approved source columns, identifier normalization, import batch limits, correction authority, and how the institution confirms unresolved ECAP identifiers.

## 5. Academic session and trigger workflow

1. Resolve date-specific cancellation or change, applicable academic calendar, effective timetable version, period definition, and schedule entry in documented precedence order.
2. Skip Sundays and any holiday, exam block, break, canceled period, or entry lacking required academic context.
3. Resolve the local academic time in `Asia/Kolkata`; persist timestamps using the selected database's timezone-aware representation. Daylight-saving and clock-source assumptions should be validated for deployment even though the initial region does not observe seasonal clock changes.
4. Generate at most one logical session for each active section, subject, period, date, and applicable schedule version. Repeated scheduler execution must be idempotent.
5. Snapshot the eligible roster and attendance-unit mapping for the session. Consecutive laboratory periods may count as one attendance unit only when an approved subject rule says so.
6. Calculate collection eligibility from the actual start when a verified delay override exists, otherwise from the scheduled start, using the approved 15-minute offset. A job that becomes stale after its eligible period ends must expire rather than collect later.
7. Persist the session and its scheduled work atomically. A durable worker may claim work safely across concurrent workers; the specific queue mechanism and contention behavior require benchmark and failure testing before selection.

## 6. Evidence, review, and approval workflow

1. Accept evidence only from a provisioned device or approved verification method and only for a session, classroom, and time window that are eligible.
2. Validate device identity, message integrity, timestamp freshness, replay protection, roster membership, and idempotency before recording a verification event.
3. Treat anonymous occupancy as a room-level quality/context signal. It cannot identify a student or independently mark one present or absent.
4. Combine approved individual presence evidence and staff observations into review states. Missing identity, conflicting signals, poor camera quality, and roster mismatch remain `PENDING_REVIEW` or an equivalent explicit exception.
5. Present the roster and evidence state to the authorized professor. The professor can resolve exceptions, use the manual fallback, and approve the complete eligible set within their organizational scope.
6. Reject approval if the roster is incomplete, unresolved records remain, the session version changed, or the actor lacks scope. The reviewer sees a clear conflict and refreshes before retrying.
7. In one transaction, persist finalized decisions, version history, audit attribution, and an idempotent integration intent. If any part fails, none of those approval effects are committed.

The individual verification method is not yet selected. RFID, a supervised kiosk, or another institution-approved method must be assessed for accessibility, security, operational burden, and consent before implementation planning is baselined.

## 7. Correction workflow

1. An authorized staff member submits a correction request with the affected record, requested decision, reason, and supporting institutional reference where policy requires it.
2. Route the request according to the approved correction window and role matrix. Expired or escalated cases require the designated higher-level approver.
3. The approver reviews the current record version and scope. A stale version is rejected as a conflict; it is not silently overwritten.
4. An approved correction appends a new version with prior and new decisions, actor, time, reason, and approval reference. Historical versions remain available to authorized auditors.
5. Persist a new idempotent reconciliation intent in the same transaction as the correction. Report the prior ECAP state and any unresolved conflict until the external result is confirmed.

## 8. ECAP synchronization workflow

The integration mechanism is an institutional dependency. The boundary must support the approved interface without asserting that a public API exists or does not exist. Candidate mechanisms include a documented vendor interface or institution-approved controlled batch exchange. Browser scraping is not an acceptable integration design.

1. The integration worker claims a pending intent and records an attempt with operation and correlation identifiers.
2. It submits only the minimum authorized fields using the approved transport and access controls.
3. A confirmed result marks the intent reconciled. Partial results create per-item reconciliation work. A locked or conflicting remote record is escalated for staff resolution.
4. A definite transient failure may be retried under a bounded, observable policy. A timeout or lost response becomes `UNKNOWN_OUTCOME`; the system checks remote state before retrying a write.
5. Every attempt, result, conflict, and manual resolution is auditable, while credentials and unnecessary student data are excluded from logs.

## 9. Failure and concurrency behavior

| Condition | Required behavior |
|---|---|
| Invalid or ambiguous roster row | Show field-level preview error; do not partially commit an unconfirmed batch |
| Duplicate identity or concurrent import | Enforce institution-scoped uniqueness and return a reviewable conflict |
| Missing timetable or unresolved calendar precedence | Do not schedule attendance work; surface a configuration exception |
| Delayed or duplicate worker execution | Enforce idempotency; expire work outside its eligible interval |
| Camera, network, or verification outage | Preserve staff review and manual fallback; never infer absence from missing evidence |
| Concurrent session approval | Detect version conflict and require refresh/review |
| ECAP timeout after submission | Reconcile remote state before any repeat write |
| Database outage during approval | Leave the approval and integration intent uncommitted; recover through documented service procedures |
| Audit or authorization failure | Deny the operation and raise an operational alert without exposing sensitive details |

Exact retry limits, worker leases, transaction isolation, API error representation, and service-level thresholds remain implementation decisions pending measured workload and threat review.

## 10. Related specifications and acceptance

Use [Data Dictionary](./Data_Dictionary.md), [Database Design](./Database_Design.md), [API Specification](./API_Specification.md), [Academic Scheduler Design](./Academic_Scheduler_Design.md), [Attendance Engine Design](./Attendance_Engine_Design.md), [Student Enrollment and Readmission](./Student_Enrollment_and_Readmission.md), [ECAP Connector Design](./ECAP_Connector_Design.md), [Role Permission Matrix](../03_Requirements/Role_Permission_Matrix.md), and [Failure Handling Design](./Failure_Handling_Design.md) as the detailed references.

This design is ready for implementation planning when institutional roster and timetable rules are confirmed, the individual verification method and ECAP interface are authorized, schema and API contracts have completed cross-document review, and the team has agreed to the unresolved transaction, job, security, and operational decisions. No implementation or production-readiness claim is made by this document.

## Revision history

| Version | Date | Summary |
|---|---|---|
| 3.0 | 2026-12-12 | Replaced worked source-code examples with module contracts, invariants, workflows, and explicit pending decisions. |
