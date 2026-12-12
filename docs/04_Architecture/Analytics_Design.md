# Data Engineering & Analytics Design

| Document Metadata | Details |
| :--- | :--- |
| **Document ID** | `ARCH-ANA-001` |
| **Version** | 2.0 |
| **Status** | PROPOSED |
| **Document Owner** | Member 4 (Analytics/FE) & Member 3 (Data/Backend) |
| **Intended Audience** | Data, Backend, Frontend, HOD, Principal, Management |
| **Last Updated** | 2026-12-12 |

---

## 1. Purpose

Defines exact mathematical formulas, inclusion/exclusion rules, data-completeness indicators, aggregation scopes, worked formula calculations, and PostgreSQL query/materialized-view strategy for all 24 role-based analytics metrics (`Professor analytics.heic`).

---

## 2. Core Mathematical & Fairness Rules

1. **Official vs Pending Separation:** Official attendance percentages include **ONLY** finalized `attendance_records` where `approval_status IN ('APPROVED', 'REVISED')` and `academic_sessions.session_status != 'CANCELLED'`. Unresolved `PENDING_REVIEW` or `DRAFT` sessions are counted separately in `pending_review_sessions` / `unresolved_records_count` — **never** silently treated as `ABSENT`.
2. **Excused / Leave & Late Weighting (Policy-Driven):**
   - Default formula (configurable via `attendance_policies`):
     $$\text{Weighted Attended Units} = \sum_{u \in \text{Approved}} w_u \cdot \mathbb{I}(\text{decision}_u \in \{\text{PRESENT}, \text{LATE}, \text{EXCUSED\_COUNTED}\})$$
     $$\text{Eligible Conducted Units} = \sum_{u \in \text{Approved, Not Cancelled}} w_u$$
     $$\text{Attendance \%} = \begin{cases} \frac{\text{Weighted Attended Units}}{\text{Eligible Conducted Units}} \times 100 & \text{if Eligible} > 0 \\ \text{NULL (N/A)} & \text{if Eligible} = 0 \end{cases}$$
3. **No Lab Double-Counting:** When a multi-period laboratory block runs in `MERGED_BLOCK_SINGLE_UNIT` mode, it produces 1 `attendance_unit` (`weight = 1.0` or configured `3.0` per ECAP rule `DEP-008`), preventing accidental double-counting across overlapping period joins.
4. **No Multi-Enrollment Double-Counting:** Institutional/college totals aggregate distinct `(student_id, attendance_unit_id)` pairs, never joining raw `enrollments` without date filtering.
5. **Neutral Correction Analytics:** Correction counts show operational volume/trends (`corrections_per_100_sessions`) for academic review — UI labels explicitly prohibit automated misconduct accusations.

---

## 3. Metric Catalog (All 4 Institutional Roles)

| Role | Metric | Formula / Source | Refresh & Scope |
| :--- | :--- | :--- | :--- |
| **Professor** | Daily Class Attendance | Session `PRESENT+LATE` / Roster size + `pending_count` | Live query; assigned classes |
| **Professor** | Individual Student Attendance | Per-student subject & cumulative `%` + shortage badge (`<75%`) | Indexed query / MV; assigned section |
| **Professor** | Subject-wise Attendance | Grouped by `subject_id`, excluding `CANCELLED` | Indexed query; assigned subjects |
| **Professor** | Attendance Shortage Reports | Students `< policy.shortage_threshold_pct` (default `75.0%`) | Live query; assigned scope |
| **Professor** | Pending Reviews & Corrections | Count `session.approval_status = DRAFT` & open `correction_requests` | Real-time query |
| **HOD** | Dept / Year / Section Summaries | Aggregated `attendance_records` by `(dept_id, academic_year_id, section_id)` | MV (5-min refresh) / live; dept-scoped |
| **HOD** | Pending Faculty Submissions | Sessions past `scheduled_end + 15m` still in `DRAFT` or `SYNC_FAILED` | Live query; dept-scoped |
| **HOD** | Dept Shortages & Unresolved | Students `<75%` + flagged `unresolved_count > 0` before exam cutoff | Live query; dept-scoped |
| **HOD** | Dept Correction History | Total `correction_requests` grouped by reason/status | Live query; dept-scoped |
| **Principal** | College-wide & Dept Comparison | Cross-dept `Weighted Attended / Eligible Conducted` + completeness `%` | MV (15-min refresh); institution |
| **Principal** | Exam Eligibility & Compliance | Count below `75%` / `65%` condonation band + % sessions synced to ECAP | MV + live sync status |
| **Principal** | Unresolved & Trends | Institution daily/weekly trend + unresolved count | MV; institution |
| **Management** | Institutional Performance | Aggregate college attendance `%` (zero PII) | MV; aggregate only |
| **Management** | Faculty Time Saved | $\sum (\text{baseline\_manual\_sec} - \text{measured\_review\_sec}) / 3600$ hrs | Computed from `review_duration_seconds` |
| **Management** | Automation Effectiveness | `%` sessions using non-fallback evidence without post-approval correction | MV; aggregate only |
| **Management** | Device Uptime & Infra/Maint Cost | `uptime_minutes / scheduled_minutes` + configured capex/opex ledger | Heartbeat logs + cost config |

---

## 4. Calculation and completeness example

For any student and subject, let the eligible denominator contain only finalized, conducted attendance units. Let the numerator contain units counted as attended by the institution-approved policy. The displayed percentage is the numerator divided by the denominator, multiplied by 100; when the denominator is zero, show not applicable. Pending, draft, canceled, and unresolved sessions are displayed separately and are never converted to absence. A non-personal arithmetic check can verify this formula; it is not evidence about classroom accuracy or institutional attendance policy.

---

## 5. PostgreSQL Views vs Materialized Views Strategy (No Warehouse in MVP)

- **Pilot and early expansion:** Standard indexed PostgreSQL views (`v_session_completion`, `v_student_subject_attendance`) execute in target latency to be set after a representative benchmark — zero materialized view staleness needed.
- **Larger deployments:** Add `mv_student_subject_summary` and `mv_department_daily_stats` refreshed incrementally/concurrently (`REFRESH MATERIALIZED VIEW CONCURRENTLY`) every 15 minutes + routed to a PostgreSQL Read Replica above `5,000` students. A separate analytics warehouse should be considered only if measured query needs and governance justify it.

## 6. Revision History
| Version | Date | Author | Summary |
| :--- | :--- | :--- | :--- |
| 2.0 | 2026-12-12 | Member 4 & Member 3 | Formal metric definitions, completeness rules, worked example, and PG view strategy |
