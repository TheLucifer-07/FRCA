# Cost, Capacity, and Scalability Analysis

| Metadata | Details |
|---|---|
| **Document ID** | `RES-SCALE-001` |
| **Version** | 3.0 |
| **Status** | PROPOSED; workload and infrastructure assumptions require measurement |
| **Audience** | Engineering team and institutional decision makers |
| **Updated** | 2026-12-12 |

## 1. Purpose and limits

This document defines a method for estimating operating cost and capacity as the service grows from its intended 70-student section to a possible 10,000–11,000-student deployment. It does not establish measured performance, storage growth, infrastructure size, room count, hosting cost, or a scaling threshold. Earlier fixed estimates relied on assumptions that were not benchmarked and are superseded here.

## 2. Workload model

For a first-order upper bound, let:

**Annual attendance decisions = enrolled students × eligible periods per student per day × teaching days per year.**

The pilot brief specifies seven periods per day and an expected population of 70 students, yielding at most 490 student-period decisions on a full teaching day if all students attend all periods. A 200-day academic year is only an illustrative assumption, not a confirmed calendar. At campus scale, repeat the formula with verified enrollment, timetable, cancellations, attendance-unit rules, and academic calendar data. This formula estimates logical decisions, not necessarily database rows, API requests, camera observations, or ECAP calls.

Peak request load must be modeled separately from daily totals. Inputs include concurrent sections, schedule start distribution, faculty review behavior, number of API calls per review, integration batching/rate limits, retries, analytics exports, and outage recovery. None has been measured for this platform.

## 3. Data growth measurement plan

Estimate storage only after the logical data model, retention rules, indexes, audit volume, retry behavior, and database version are settled. Measure representative row and index sizes in an isolated non-personal environment; include WAL, vacuum headroom, backup retention, encryption overhead, and recovery copies. Keep video out of the database and do not assume it may be retained by the application.

| Domain | Inputs to measure | Retention dependency |
|---|---|---|
| Attendance and version history | Actual unit of attendance, correction frequency, index and partition design | Institution-approved records schedule |
| Audit and security events | Event taxonomy, views vs. changes, log detail, storage/index overhead | Counsel and security policy |
| Integration intents and attempts | Batch strategy, retry rate, reconciliation duration, payload minimization | Interface agreement and operational policy |
| Aggregate camera telemetry | Observation frequency, status/quality fields, model metadata | Approved purpose and retention schedule |
| Backups and recovery copies | Full/incremental strategy, encryption, restore points, recovery objectives | Institutional continuity policy |

The repository must not contain student rows, generated replacement rosters, attendance fixtures, or classroom footage. Controlled tests may use ephemeral non-personal keys in isolated environments when approved by a future implementation plan.

## 4. Compute and network evaluation

Local edge processing may reduce the need to send video off-site, but it does not prove available camera bandwidth, hardware suitability, model latency, or cost savings. A site survey must establish stream format, permissions, network route, concurrent stream count, frame sampling policy, target host, thermal/power constraints, and support model. Measure decoding, inference, memory, network use, and failure recovery on approved equipment before recommending edge hardware.

Backend and database sizing depends on actual concurrency and query mix. Benchmark the pilot workload first. Increase scale only when measured saturation, availability, recovery, or organizational needs justify each change. Do not preselect worker counts, cache, connection pooler, replicas, partitioning, or hardware from row-volume arithmetic alone.

## 5. Staged evidence gates

1. **Pilot planning:** Confirm section roster count, schedule, device footprint, data retention, and ECAP workflow.
2. **Shadow evaluation:** Measure concurrent review behavior, error rates, response distributions, resource use, and operational effort without changing official attendance.
3. **Department expansion:** Rebuild the workload model from observed data and test the added sections and schedule overlap.
4. **Campus expansion:** Validate institutional tenancy, integrations, data governance, availability, recovery, and support before any capacity commitment.

For every stage, record environment, workload definition, software and hardware versions, measurement window, percentile methodology, failures, confidence/limitations, cost basis, and review owner. Thresholds and service-level objectives must be agreed before the benchmark and must not be inferred from the observed result after the fact.

## Related documents

[Performance Test Plan](../07_Testing/Performance_Test_Plan.md), [Campus Scaling Plan](../09_Production_Readiness/Campus_Scaling_Plan.md), [Data Governance](../05_Security/Privacy_and_Data_Governance.md), and [Decision Register](../00_Project/Decision_Register.md).

## Revision history

| Version | Date | Summary |
|---|---|---|
| 3.0 | 2026-12-12 | Replaced unmeasured storage, QPS, room, hardware, and cost claims with a workload and measurement method. |
