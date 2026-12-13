# Pilot Acceptance Criteria Specification

| Document Metadata | Details |
| :--- | :--- |
| **Document ID** | `QA-ACC-001` |
| **Version** | 2.0 |
| **Status** | PROPOSED (Targets Pending Pilot Measurement) |
| **Document Owner** | Member 5 (QA Lead) & Member 1 (Tech Lead) |
| **Intended Audience** | Project Team, HOD, Principal, Management |
| **Last Updated** | 2026-12-12 |

---

## 1. Proposed Pilot Exit Acceptance Targets (Stage 1 -> Stage 2)

| ID | Criterion | Proposed Target | Verification Source |
| :--- | :--- | :---: | :--- |
| `ACC-01` | Finalized attendance agreement with independent ground truth | `>= 99.9%` | [Pilot_Evaluation_Template.md](../09_Production_Readiness/Pilot_Evaluation_Template.md) |
| `ACC-02` | Automated false-absent rate from missing camera/device evidence | `0` (`PENDING_REVIEW` only) | `TC-ATT-006`, Shadow logs |
| `ACC-03` | Duplicate official records observed | `0` | `TC-ATT-008`, SQL uniqueness audit |
| `ACC-04` | Wrong period / room mappings observed | `0` | `TC-SCH-005..010` |
| `ACC-05` | Attendance generation during scheduled breaks or holidays | `0` | `TC-SCH-007`, `TC-SCH-008` |
| `ACC-06` | Unauthorized modifications or erased audit history | `0` | `TC-SEC-001..005` |
| `ACC-07` | Unresolved (`PENDING_REVIEW`) records submitted as confirmed attendance | `0` | `TC-ATT-006` |
| `ACC-08` | Approved ECAP submissions reconciled or visibly escalated | `100%` | `TC-INT-001..007` |
| `ACC-09` | Manual fallback availability across every eligible session | `100%` | `TC-ATT-004` |
| `ACC-10` | Median professor session review duration | `< 30 seconds` (initial target) | `TC-UAT-001` & Prometheus metric |

> **Important Note:** Zero observed errors during a 70-student pilot provides positive empirical evidence for Stage 2, **not** mathematical proof of zero errors at 11,000-student campus scale. Continuous monitoring and staged scaling gates remain mandatory.

## 2. Revision History
| Version | Date | Author | Summary |
| :--- | :--- | :--- | :--- |
| 2.0 | 2026-12-12 | Member 5 & Member 1 | Formalized 10 proposed pilot acceptance criteria |
