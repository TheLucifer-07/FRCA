# Performance & Scalability Test Plan

| Document Metadata | Details |
| :--- | :--- |
| **Document ID** | `QA-PERF-001` |
| **Version** | 2.0 |
| **Status** | PROPOSED |
| **Document Owner** | Member 5 (SRE/QA) & Member 3 (Backend/DB) |
| **Intended Audience** | Backend, DevOps, QA Engineers |
| **Last Updated** | 2026-12-12 |

---

## 1. Purpose

Defines proposed benchmark procedures for validating a pilot planning target of approximately `70` students and possible campus growth to `10,000–11,000`. These values describe workload scale, not stored or generated student data. Benchmark records must use ephemeral non-personal identifiers in an isolated environment if a later reviewed plan authorizes execution.

## 2. Benchmark Scenarios (Proposed)

| Bench ID | Simulated Scale | Workload Profile | Acceptance Pass Criteria (Proposed) |
| :--- | :--- | :--- | :--- |
| `BENCH-01` | Pilot planning load (up to ~70 enrolled students) | Seven-period schedule, five concurrent staff sessions, and two scheduled edge bursts; use generated opaque keys in memory only | Proposed API latency, resource and failure targets must be approved and measured on selected hardware |
| `BENCH-02` | 2,000 active enrollment scale | Concurrent room trigger and staff query profile derived from an approved workload model | Proposed dispatch lag, database, and API targets; no performance result exists |
| `BENCH-03` | 10,000–11,000 campus-scale planning load | Parametric workload based on session/attendance counts and concurrency; no committed roster or persistent fixture | Partitioning and query strategy selected from measured behavior; target values require review |
| `BENCH-04` | Target edge hardware | Evaluate only after camera authorization, model choice, and hardware inventory; compare approved candidate runtimes | Measure CPU, memory, latency, thermal behavior, dropped frames and abstention; acceptance thresholds remain open |

All benchmarks are **NOT EXECUTED**. The earlier fixed latency, resource and row-count targets were not based on measurements and are removed pending workload and service-level review. See [Cost_and_Scalability_Analysis.md](../02_Research/Cost_and_Scalability_Analysis.md) for planning assumptions and their limits.

## 3. Revision History
| Version | Date | Author | Summary |
| :--- | :--- | :--- | :--- |
| 2.0 | 2026-12-12 | Member 5 & Member 3 | Staged load and edge resource benchmark specifications |
