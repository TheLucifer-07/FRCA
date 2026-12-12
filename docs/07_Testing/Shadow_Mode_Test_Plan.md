# Shadow-Mode Classroom Validation & Ground-Truth Methodology

| Document Metadata | Details |
| :--- | :--- |
| **Document ID** | `QA-SHAD-001` |
| **Version** | 3.0 |
| **Status** | PROPOSED (Requires Gate 3 & Gate 4 Sign-Off) |
| **Document Owner** | Member 5 (QA Lead) & Member 2 (CV Lead) |
| **Intended Audience** | Engineering Team, Pilot Faculty, HOD, Principal |
| **Last Updated** | 2026-12-12 |

---

## 1. Purpose

Defines the independent **ground-truth confirmation methodology** and mandatory **30-teaching-day parallel shadow-mode validation protocol** for AI & DS III B.Tech Sem II Sec 1 (70 real students) prior to any live ECAP synchronization.

## 2. Ground-Truth Establishment & Discrepancy Resolution

1. **Zero Official ECAP Impact:** `ECAP_ADAPTER_MODE=SHADOW_DRY_RUN`. Approved platform snapshots are logged to a shadow ledger and **never** transmitted to live ECAP.
2. **Independent Reference Attendance (Ground Truth):** Professors record attendance through the college's existing manual roll-call procedure and submit official ECAP records as usual.
3. **Separating System Errors from Reference Errors:**
   - When automated/shadow records disagree with the professor's official ECAP entry, an authorized reviewer (`Professor` + `HOD`) investigates the discrepancy cause using a structured taxonomy:
     - `SYS_FALSE_PRESENT` (system marked present for an absent student — e.g., proxy tap)
     - `SYS_FALSE_ABSENT` (MUST remain `0` before review because missing evidence stays `PENDING_REVIEW`)
     - `SYS_UNRESOLVED` (left `PENDING_REVIEW` due to missing/poor telemetry)
     - `SYS_MAPPING_ERROR` (wrong session/period/room/roster)
     - `REF_CLERICAL_ERROR` (manual roll-call/ECAP entry mistake caught by verification evidence, corrected in ground-truth log with HOD confirmation)
   - Disputed records are resolved strictly through authorized HOD/faculty review — never discarded silently.

## 3. Research Validity Rules & Exact Metric Formulas

**Non-Negotiable Reporting Rules:**
- **Never hide automation failures behind professor edits:** Report **Pre-Review Automated Metrics** separately from **Post-Review Finalized Metrics**.
- **Never exclude difficult cases:** Occluded back-row seats, lab rooms (`AB-05`), late arrivals, and camera outages stay inside denominators unless explicitly reported in a separate subgroup breakdown alongside full-cohort totals.
- **No Universal Extrapolation:** Passing in 1 classroom (`LH-301`) over 30 days does not prove accuracy across 157 heterogeneous classrooms (`11,000` students).

| Metric | Formula (Exact Numerator / Denominator) | Limitations |
| :--- | :--- | :--- |
| **Pre-Review False-Present Rate** | `(Pre-Review Proposed PRESENT/LATE where Ground Truth = ABSENT) / Total Eligible Roster Slots` | Measures proxy/false-match risk before human review |
| **Pre-Review False-Absent Rate** | `(Pre-Review Proposed ABSENT where Ground Truth = PRESENT) / Total Eligible Roster Slots` | Target `0%` (`PENDING_REVIEW` must never auto-mark absent) |
| **Automated Unresolved Rate** | `(Slots in PENDING_REVIEW at Review Open) / Total Eligible Roster Slots` | Directly drives professor review workload |
| **Automated Verification Completion** | `(Slots with Valid Pre-Review Proposal) / Total Eligible Roster Slots` | Drops during device/camera outages |
| **Finalized Attendance Agreement** | `(Post-Professor Approved Decisions Matching Ground Truth) / Total Confirmed Eligible Slots` | Target `>= 99.9%`; reflects human+system combined accuracy |
| **Session Mapping Accuracy** | `(Sessions with Exact Subject, Room, Period & Roster Match) / Total Scheduled + Override Sessions` | Target `100%` |
| **Correction Rate** | `(Approved Post-Submission Corrections) / Total Approved Student-Period Records` | Operational burden indicator, never punitive |
| **Shadow Sync Readiness Rate** | `(Shadow Payloads Validated Ready w/o Mapping Errors) / Total Approved Sessions` | Proves local formatting, NOT live ECAP vendor compatibility |
| **Professor Review Time** | Median & P95 `review_duration_seconds` from opening session review to `Approve` click | Target `< 30s` |
| **Actual Teaching Time Saved** | `(Baseline Manual Roll-Call Seconds - Measured Review Seconds) * Sessions` | Baseline manual timing must be measured first in Week 0 |

## 4. Revision History
| Version | Date | Author | Summary |
| :--- | :--- | :--- | :--- |
| 2.0 | 2026-12-12 | Member 5 & Member 2 | Initial shadow-mode plan |
| 3.0 | 2026-12-12 | Member 5 & Member 2 | Added formal ground-truth discrepancy taxonomy, 10 exact metric formulas, and validity rules |
