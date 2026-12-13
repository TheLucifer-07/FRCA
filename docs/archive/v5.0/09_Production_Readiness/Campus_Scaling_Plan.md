# Campus Scaling Plan

| Metadata | Details |
|---|---|
| **Document ID** | `OPS-SCALE-001` |
| **Version** | 3.0 |
| **Status** | PROPOSED; no capacity benchmark or pilot evidence exists |
| **Audience** | Engineering, institutional IT, management |
| **Updated** | 2026-12-12 |

## 1. Purpose

Describe evidence gates for moving from the intended 70-student section to possible department and campus deployments of approximately 10,000–11,000 students. Student count is a planning horizon, not a capacity claim. The stages, room counts, hardware, scaling thresholds, and service-level targets must be based on verified institutional structure and measured workload.

## 2. Scale gates

| Gate | Scope | Evidence required before expansion |
|---|---|---|
| Baseline | Authorized AI & DS section, expected 70 students | Verified roster and timetable, privacy/security approvals, staff workflow, manual fallback, successful shadow evaluation |
| Department | Additional approved sections | Measured concurrency and data growth, section-level permissions, support ownership, ECAP throughput and recovery evidence |
| Institution | Institution-defined growth toward 10,000–11,000 students | Verified enrollment and room model, availability and recovery plan, tested capacity, integration limits, privacy and governance review, resourcing approval |

Do not assume fixed intermediate enrollment counts or percentages. An institution may choose different stages based on its actual organization and risk tolerance.

## 3. Required evidence

Before each gate, measure API and database workload, concurrent sessions, integration batch behavior, job backlog/recovery, aggregate analytics demand, edge processing on authorized hardware, storage and backup growth, and operational support effort. Report environment, versions, workload, percentiles, failures, cost method, and limitations. Set thresholds in advance with the service owner and institution.

Scaling decisions must account for organizational boundaries and privacy, not only throughput. Partitioning, pooling, caching, replicas, additional workers, or more edge hosts are options to evaluate against measured bottlenecks, not mandatory architecture stages.

## 4. Stop conditions

Pause expansion if attendance decisions cannot be reconciled, evidence quality is outside the approved range, manual review capacity is inadequate, integrations exceed approved limits, data governance is unresolved, recovery objectives are not met, or security/privacy incidents remain open. No automated attendance output may bypass the approved staff review policy during expansion.

## Related documents

[Cost and Scalability Analysis](../02_Research/Cost_and_Scalability_Analysis.md), [Performance Test Plan](../07_Testing/Performance_Test_Plan.md), [Production Readiness Checklist](./Production_Readiness_Checklist.md), and [Decision Register](../00_Project/Decision_Register.md).

## Revision history

| Version | Date | Summary |
|---|---|---|
| 3.0 | 2026-12-12 | Replaced invented room counts and fixed capacity stages with evidence-gated expansion. |
