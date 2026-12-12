# Student Enrollment and Readmission Model

| Document Metadata | Details |
| :--- | :--- |
| **Document ID** | `ARCH-ENR-001` |
| **Version** | 1.0 |
| **Status** | PROPOSED — institutional confirmation required |
| **Owner** | Data and Backend Engineering |
| **Purpose** | Define identity, admission, enrollment, progression, and historical attendance relationships. |
| **Scope** | Student registry and academic lifecycle for the initial section pilot and later multi-section support. |
| **Dependencies** | Authorized institutional roster, ECAP identifier export, academic calendar, section and subject catalog. |
| **Last Updated** | 2026-12-12 |

## 1. Domain boundaries

The platform stores a local student identity, verified admission history, effective-dated section enrollment, subject enrollment, and attendance snapshots. ECAP remains authoritative for official academic records. The local UUID is immutable and is never derived from a roll number or ECAP identifier.

Keep these concepts separate:

| Concept | Canonical representation | Rule |
| :--- | :--- | :--- |
| Person identity | `students.id` | Immutable local UUID; never reuse after withdrawal or graduation. |
| Official institution identifier | Authorized identifier mapping | Preserve issuer and verification state; do not infer from a roll number. |
| ECAP identifier | `ecap_identifier_mappings` and nullable legacy lookup on `students` | NULL/unresolved until reconciled against an authorized export. Never fabricate. |
| Roll number | `students.roll_number` | Preserve institution-provided value; unique within the institution. |
| Admission cohort | `students.admission_batch` | Original cohort year, not current year of study. Confirm against an authoritative roster. |
| Admission pathway | `student_admission_events.admission_pathway` | Applies to `INITIAL_ADMISSION` only. A later readmission does not change it. |
| Enrollment | `enrollments` | Effective-dated membership in a section. Re-entry creates another row. |
| Current level and semester | Section → semester → academic year | Derived from current enrollment on the queried date, never copied onto identity. |
| Subject enrollment | `student_subject_enrollments` | Separate effective-dated relationship for electives or subject-specific rosters. |
| Attendance roster | `session_rosters` | Snapshot of the students eligible for a generated session. Historical rows are immutable after session start. |

`enrollments.enrollment_type` is removed from the canonical schema because it conflates a student's initial admission route with a later section transfer. `student_admission_events` records verified lifecycle facts; `enrollments` records section membership only.

## 2. Lifecycle and state transitions

Admission events are append-only corrections: if a source fact was wrong, mark the event rejected or record a superseding event and audit both actions. Do not overwrite an original admission event with a readmission.

```mermaid
stateDiagram-v2
    [*] --> ImportPending
    ImportPending --> IdentityVerified: authorized source reconciled
    ImportPending --> Rejected: row invalid / unauthorized
    IdentityVerified --> Enrolled: verified initial admission + active enrollment
    Enrolled --> SectionTransfer: effective-dated transfer
    SectionTransfer --> Enrolled
    Enrolled --> Withdrawn: verified withdrawal event
    Withdrawn --> Enrolled: verified readmission event + new enrollment
    Enrolled --> Graduated: verified graduation event
```

The current `students.verification_status` is an operational gate, not a substitute for event history. `PENDING_ID_CHECK` blocks attendance roster inclusion and ECAP synchronization. A student with a verified readmission can be active again while preserving earlier enrollment intervals and attendance.

## 3. Effective dates and history

- Enrollment intervals use half-open semantics in application logic: `[effective_from, effective_to + 1 day)`. Database exclusion must use a consistent range convention and reject overlap for active enrollment.
- Transfers close the previous interval on the day before the new interval starts, then insert the new section interval in one transaction.
- Readmission requires a verified `READMISSION` event and a new enrollment interval; it does not reopen or edit an old interval.
- Withdrawal closes active enrollment and stops future roster generation. It does not delete past sessions, rosters, decisions, corrections, or sync history.
- Graduation closes active enrollment and records a `GRADUATION` event. Retention/anonymization follows institution-approved policy.
- Every change records actor, source reference, timestamp, before/after state, and reason in the audit trail. Use optimistic `record_version` checks on identity edits.
- A roster import must not silently resolve an enrollment overlap by picking the latest row.

## 4. SQL ownership and constraints

The proposed entity and field definitions are in [Data_Dictionary.md](./Data_Dictionary.md), and relationships appear in the [ER diagram](./diagrams/06_database_er_diagram.mmd). Admission events are append-only by policy and keyed to the student entity. The initial event requires a pathway; readmission and later lifecycle events do not overwrite it. A verified event or external mapping must retain its source, verifier, and verification time.

`students.ecap_student_id` is nullable for compatibility with existing lookup paths; NULL means unresolved. The verified mapping table is the reconciliation record and must carry a verification status and source. Never use a generated-looking value to satisfy a NOT NULL constraint. Before production, remove the duplicated lookup column or keep it only as a transactionally maintained, verified cache.

Historical test results apply only to the former executable DDL and test files, which have been removed from this documentation baseline. The current conceptual data model has not been implemented or validated as a database schema; migration and concurrency validation remain future work.

## 5. Conceptual lifecycle cases

1. A verified regular entrant has one `INITIAL_ADMISSION` event with pathway `REGULAR`, original cohort year, one active enrollment, and an unresolved ECAP mapping until an authorized crosswalk is received.
2. A verified lateral entrant has the same entity relationships but pathway `LATERAL_ENTRY`; the pathway is not inferred from the roll-number prefix.
3. A readmitted student retains the original initial-admission event and adds a `READMISSION` event plus a new enrollment interval. Previous attendance remains attached to prior session roster snapshots.

No student identities or values from the supplied internship-submission document are reproduced in this specification. That document's report/certificate indicators are outside this domain.

## 6. Error handling and security

- Unknown ECAP ID: retain NULL/unresolved status, report as a row-level reconciliation issue, prohibit official synchronization for that student.
- Duplicate roll number or verified identifier: reject the conflicting row; no last-write-wins behavior.
- Overlapping active enrollment: reject the whole transaction and return conflicting interval references to authorized staff.
- Unverified admission or readmission: do not create an attendance-eligible enrollment.
- Unauthorized actor, out-of-scope section, or stale record version: fail closed and write a sanitized security audit event.
- Restrict raw roster files and identity fields to authorized staff; logs and research outputs contain counts and opaque row references only.

## 7. Acceptance criteria

- A student's initial admission pathway and admission cohort are independent of current section and semester.
- Readmission adds a lifecycle event and a new enrollment interval without rewriting previous records.
- Unknown ECAP mappings remain explicitly unresolved and cannot be synchronized.
- Transfers and withdrawals affect only future eligibility; prior attendance and roster snapshots remain queryable.
- Duplicate identifiers and overlapping active enrollment fail transactionally with row-level diagnostics.
- All transitions are auditable and concurrency-safe.

## 8. Open institutional decisions

The institution must validate the official student identifier, admission cohort, classification and current enrollment from an authorized roster. The PDF provided is an internship submission status document and is not evidence for attendance, admission pathway, academic standing, or ECAP identity. The provisional class counts in the project brief remain owner-supplied claims pending institutional verification.

## 9. Revision history

| Version | Date | Summary |
| :--- | :--- | :--- |
| 1.0 | 2026-12-12 | Established separate identity, admission-event, enrollment, and subject-enrollment concepts. |
