# Pilot Evaluation Report Template

| Document Metadata | Details |
| :--- | :--- |
| **Document ID** | `PROD-EVAL-001` |
| **Version** | 2.0 |
| **Status** | DRAFT (Template — To Be Populated After 30-Day Shadow Pilot) |
| **Document Owner** | Member 5 (QA Lead) & Member 1 (Tech Lead) |
| **Intended Audience** | HOD, Principal, Management, Engineering Team |
| **Last Updated** | 2026-12-12 |

---

## 1. Purpose

Standardized reporting template for recording **empirical, unfabricated** results from the 30-teaching-day Shadow-Mode Pilot (70 students, AI & DS III B.Tech Sem II Sec 1). **Zero values are filled until real shadow execution occurs.**

## 2. Pilot Metadata
- Evaluation Window: `[YYYY-MM-DD]` to `[YYYY-MM-DD]` (`__` teaching days, `__` eligible sessions, `__` holidays/cancelled)
- Verification Mode Active: `[TBD per DEP-004]` | Edge CV Active Rooms: `[TBD per DEP-001]`

## 3. Independent Accuracy Scorecard (Automated vs Finalized)

*(Never blend automated performance with post-professor-edit finalized accuracy!)*

| Metric | Automated Pre-Review Result | Finalized Post-Professor Result | Acceptance Target | Pass/Fail |
| :--- | :---: | :---: | :---: | :---: |
| Agreement with Independent Manual Ground Truth | `[NOT MEASURED]` | `[NOT MEASURED]` | `>= 99.9%` (Finalized) | `[PENDING]` |
| Automated False-Present Rate | `[NOT MEASURED]` | N/A | Tracked & minimized | `[PENDING]` |
| Automated False-Absent Rate | `[NOT MEASURED]` | N/A | **`0%`** (Non-detection must be `PENDING_REVIEW`) | `[PENDING]` |
| Unresolved (`PENDING_REVIEW`) Rate | `[NOT MEASURED]` | **`0%`** synced | `0%` unreviewed synced | `[PENDING]` |
| Automation Completion Rate (% sessions w/ telemetry) | `[NOT MEASURED]` | N/A | Tracked | `[PENDING]` |

## 4. Operational Reliability & UX Metrics
- Duplicate official records observed: `[NOT MEASURED]` (Target: `0`)
- Break-time / holiday triggers observed: `[NOT MEASURED]` (Target: `0`)
- Wrong-period / wrong-room mappings observed: `[NOT MEASURED]` (Target: `0`)
- Median / P95 Professor Review Duration: `[NOT MEASURED]` (Target: `< 30 seconds`)
- Measured Faculty Time Saved vs Manual Baseline: `[NOT MEASURED]`
- Mean Edge Node CPU % / Peak RAM MB: `[NOT MEASURED]`

## 5. Sign-Off Recommendation
- `[ ] PROCEED TO STAGE 2 AUTHORIZED PILOT` | `[ ] HOLD — REMEDIATION REQUIRED`

## 6. Revision History
| Version | Date | Author | Summary |
| :--- | :--- | :--- | :--- |
| 2.0 | 2026-12-12 | Member 5 | Blank empirical evaluation scorecard template |
