# Ground Truth and Validation Protocol

| Document Metadata | Details |
| :--- | :--- |
| **Document ID** | `RES-GT-001` |
| **Version** | 1.0 |
| **Status** | PROPOSED — authorization and site protocol required |
| **Owner** | QA and Applied ML Research |
| **Purpose** | Define independent labels and validation that measure aggregate occupancy without creating identity tracking. |
| **Scope** | Room-level headcount observations and system shadow-mode comparisons. |
| **Dependencies** | Written institutional authorization, approved notice/privacy plan, room access and independent counters. |
| **Last Updated** | 2026-12-12 |

## 1. Ground-truth definition

For one scheduled observation window, ground truth `y_i` is the aggregate number of people physically present within a predeclared room boundary at the reference instant. It is not a list of names and is not official attendance. Exclude staff/visitors only if the protocol can do so consistently without identity data; otherwise count all visible people and record the rule. The observation timestamp and room boundary are fixed before collection.

## 2. Collection and adjudication

- Obtain institutional authorization and provide required notice before collecting or viewing any CCTV footage.
- Prefer two independent human room counts or a non-imaging manual count at the same reference time. Do not build a student identity roster from CCTV.
- If video is necessary to adjudicate a count, limit access to trained reviewers in an approved secure environment, prohibit copying/export, apply the authorized retention deadline, and capture only the aggregate label in the research record.
- Counters label independently using opaque window IDs. A third authorized reviewer adjudicates discrepancies above a predeclared tolerance. Record counts, uncertainty, rule version and adjudication reason; do not record names or per-person trajectories.
- Keep model predictions hidden from labelers until labels are locked. Preserve an immutable, versioned annotation ledger with reviewer roles and timestamps.

## 3. Sampling plan

Stratify by room, camera view, occupancy range, day/time, lighting, seat zone visibility, occlusion, class format and room changes. Include empty rooms, partial occupancy and near-capacity conditions. Sample distinct days and sessions; do not treat adjacent frames as independent samples. Randomize selection within strata and reserve complete room/day groups for held-out evaluation. Log exclusions and missing windows so performance is not reported only on easy footage.

Sample size must be determined from desired precision for count error and room/day variability after a pilot estimate. The current workspace has no authorized classroom variance estimate, so no defensible numeric sample size is claimed. Publish the calculation and preregister protocol changes before collecting the test set.

## 4. Agreement and metrics

Report exact count agreement and absolute disagreement between human counters, adjudication rate, model coverage, count MAE/RMSE/signed bias, within-tolerance rate, error distribution, and cluster-aware confidence intervals by session/day. If human counters disagree materially, label the sample uncertain and report sensitivity analyses with/without it. Report unavailable/low-quality model windows in the denominator; do not remove them from headline coverage.

For individual attendance system evaluation, use a separate authorized source such as a supervised professor-confirmed roster or approved credential verification with an independent audit. Link only the minimum necessary records in a restricted evaluation environment, with pseudonymous evaluation keys and deletion dates. Aggregate CV output is never the individual ground truth for attendance.

## 5. Shadow-mode safeguards

Before a shadow pilot, verify written authorization, staff workflow, manual fallback, incident contact, privacy notice, retention/deletion, accessible alternative verification, no ECAP writes, no student-facing consequences, and an independent attendance reference. Keep model output hidden from official decisions. Predefine stopping conditions for privacy concerns, camera changes, repeated quality failure, subgroup disparity, or operational disruption. Review errors with staff and preserve only the minimum approved evidence.

## 6. Acceptance criteria

- Label definition, room boundary, reference time, counting rules and adjudication thresholds are preregistered.
- Labelers are blinded to model output and record only aggregate counts plus opaque sample metadata.
- Splits are grouped by entire session/day/room and checked for near-duplicate leakage.
- Human disagreement and model abstention are quantified.
- Attendance validation uses an independent approved individual source and remains separate from occupancy metrics.
- No real-data labels or media enter source control or general documentation.

## 7. Current evidence status

No footage, labels, independent room counts, authorized roster, privacy approval, or shadow pilot evidence was provided. All classroom experiment items remain blocked/not executed as recorded in [Experimental Research Report](../../research/Experimental_Research_Report.md). This protocol does not claim the proposed study has been approved or carried out.

## 8. Revision history

| Version | Date | Summary |
| :--- | :--- | :--- |
| 1.0 | 2026-12-12 | Defined independent aggregate ground truth and controlled shadow validation. |
