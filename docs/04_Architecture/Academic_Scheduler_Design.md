# Academic Scheduler Design

| Metadata | Details |
|---|---|
| **Document ID** | `ARCH-SCH-001` |
| **Version** | 3.0 |
| **Status** | PROPOSED; academic calendar and timetable pending institutional confirmation |
| **Owner** | Scheduling and architecture leads |
| **Audience** | Backend, QA, and academic administrators |
| **Updated** | 2026-12-12 |

## 1. Purpose and scope

Define how the future platform resolves an academic day, materializes eligible class sessions, snapshots the applicable roster, and schedules attendance review work. This is a human-readable design, not executable SQL or an implementation claim.

The working pilot assumptions are Monday through Saturday, seven periods a day, 50 minutes per period, and collection initiation 15 minutes after an eligible period begins. The date-specific timetable, break times, official section label, holidays, examination rules, and laboratory counting policy must be confirmed against authorized institutional records before the schedule is treated as operational.

## 2. Resolution order

For a section and academic date, resolve rules in the following order, applying the most specific valid scope and preserving the reason for every exclusion or override:

1. **Date-specific override:** A valid cancellation, room change, substitute assignment, or delayed start for the target section and period.
2. **Academic calendar:** Institution, department, and academic-year holidays, examination blocks, or other non-teaching days. A blocked date produces no regular teaching session.
3. **Effective timetable version:** The single timetable version whose effective interval contains the target date. Missing or overlapping active versions are configuration exceptions.
4. **Schedule template and period grid:** Resolve teaching periods and breaks using the approved section or year schedule. Breaks never create sessions or jobs.
5. **Subject and enrollment rules:** Resolve subject, faculty, classroom, any approved multi-period attendance unit, and the effective section/subject roster.

Overrides cannot bypass a higher-level holiday or examination block unless the institution explicitly defines such an exception. The approved precedence and exception authority must be recorded by the academic owner.

## 3. Session materialization

1. Resolve the date in `Asia/Kolkata` using the institution's authoritative academic calendar.
2. Exclude Sundays and dates or periods marked as non-teaching under approved policy.
3. Select the effective timetable and applicable overrides. Missing or ambiguous configuration stops session creation and creates a staff-visible operational issue.
4. Create one logical session per eligible section, subject, period, and date. Repeated materialization must not create duplicates.
5. Snapshot the students whose verified enrollments are effective for the session date. Preserve the source enrollment reference so later transfers do not rewrite past attendance eligibility.
6. Group consecutive laboratory periods into one attendance unit only if a confirmed subject rule requires it. The institution must specify whether the unit is per block or per period.
7. Associate collection work with the session only after eligibility has been established. A canceled or otherwise ineligible session has no active collection work.

## 4. Time and trigger semantics

Store instants in a timezone-aware representation, conventionally UTC, and retain the relevant academic timezone for interpretation. Convert the confirmed local scheduled start to an instant. When an authorized delayed-start override exists, use its verified actual start; otherwise use the scheduled start. Add the approved 15-minute offset to determine the collection trigger.

The trigger is a proposed default. An administrator must be able to inspect the source schedule, override, calculation, and resulting eligible interval. Clock synchronization, server time authority, late-period handling, and policy for an instructor who begins substantially late remain to be confirmed.

## 5. Durable job lifecycle

| State or event | Required behavior |
|---|---|
| Scheduled | Persist work with its target session and due instant after session eligibility is confirmed |
| Claimed | One worker owns the item for a bounded lease; concurrent workers cannot process it simultaneously |
| Worker interruption | Expired claims become eligible for safe recovery, with attempt and audit history retained |
| Session canceled or changed | Recheck session eligibility immediately before dispatch and cancel or revise work as authorized |
| Eligibility window elapsed | Mark the work stale/expired; do not collect evidence from a later class in the same room; route attendance to staff review |
| Temporary internal failure | Retry under a bounded policy with visible attempt history and eventual escalation |
| Completed | Record result and prevent duplicate processing for the same logical session/action |

The job-claiming mechanism, lease duration, poll interval, batch size, and database isolation are open implementation decisions. PostgreSQL documents `SKIP LOCKED` as producing an inconsistent view suited to queue-like access, not as a universal concurrency strategy; if evaluated, document that constraint and test contention and recovery against supported PostgreSQL versions.

## 6. Invariants and failure handling

- Breaks, holidays, canceled periods, unresolved timetable versions, and sessions outside the eligible window cannot trigger collection.
- Duplicate scheduler runs must be idempotent.
- A stale job must never collect from a subsequent period.
- Roster membership is based on verified effective-dated enrollment at the session date.
- Scheduler outages or unresolved schedule rules create an explicit exception for staff; they do not result in fabricated attendance decisions.
- Every manual override identifies the authorized actor, effective date, reason, and affected sessions.
- Timezone conversion and clock drift must be tested using non-personal test inputs before a pilot.

## 7. Acceptance and related documents

Before implementation planning is baselined, confirm the official timetable and breaks, holiday/exam precedence, section naming, subject/faculty assignments, lab rules, time authority, and manual resolution owner. Validate idempotency, cancellation, stale-job expiry, concurrent claiming, and recovery using non-personal test procedures.

Related documents: [Academic Business Rules](../03_Requirements/Academic_Business_Rules.md), [Student Enrollment and Readmission](./Student_Enrollment_and_Readmission.md), [Database Design](./Database_Design.md), [Attendance LLD](./Attendance_LLD_v2.0.md), [Performance Test Plan](../07_Testing/Performance_Test_Plan.md), and diagrams [07](./diagrams/07_academic_scheduling_workflow.mmd), [08](./diagrams/08_academic_calendar_hierarchy.mmd), and [15](./diagrams/15_durable_job_lifecycle.mmd).

## Revision history

| Version | Date | Summary |
|---|---|---|
| 3.0 | 2026-12-12 | Replaced executable SQL and unconfirmed room/timing assumptions with documented workflows and pending decisions. |
