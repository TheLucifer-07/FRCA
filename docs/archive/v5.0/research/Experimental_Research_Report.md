# Experimental Research Report (`EXP-A` through `EXP-G`)

| Document Metadata | Details |
| :--- | :--- |
| **Document ID** | `RES-EXP-RPT-001` |
| **Version** | 3.0 |
| **Status** | RESEARCHED — database runs are historical; classroom and application experiments remain `BLOCKED` / `NOT EXECUTED` |
| **Document Owner** | Entire 5-Member Engineering Team |
| **Intended Audience** | Engineering Team, Faculty Mentor, HOD, Principal, Reviewers |
| **Last Updated** | 2026-12-12 |

---

## 1. Purpose & Evidence Integrity Policy

Records actual controlled experiments and real-world classroom validation workstreams across seven groups (`EXP-A` through `EXP-G`).
- **Strict Honesty Rule:** Experiments requiring physical CCTV hardware, authorized student rosters, or application code not yet implemented remain **`BLOCKED`** or **`NOT EXECUTED`**. Historical isolated database checks are not classroom evidence. No operational or fictional student dataset is maintained in the repository.

## 2. Master Execution Summary

| Group | Scope | Execution Status (`2026-12-12`) | Summary |
| :--- | :--- | :---: | :--- |
| `EXP-A` | Classroom CCTV Infrastructure & Streams | **BLOCKED** | Requires physical site access, NVR/camera specs, and IT authorization (`DEP-001`, `DEP-002`) |
| `EXP-B` | Anonymous Classroom Occupancy CV | **BLOCKED** | Requires authorized classroom footage (`DEP-001`, `DEP-002`, `DEP-005`) and edge hardware (`DEP-003`) |
| `EXP-C` | Academic Scheduling Engine (Application) | **NOT EXECUTED** | Backend scheduler service code not yet implemented (Phase 1) |
| **`EXP-D`** | **Database Engineering & PostgreSQL Constraints (v3 baseline)** | **EXECUTED / PASSED (HISTORICAL)** | **Prior `schema.sql` (`46` tables) + `8` SQL invariant tests + `pg_dump`/`pg_restore` on PostgreSQL `17.11`; predates current v4 DDL** |
| **`EXP-D2`** | **Enrollment and Identifier Schema Smoke Check (v4 draft)** | **EXECUTED / PASSED (HISTORICAL, SCOPED)** | **A former 47-entity DDL draft was executed on isolated PostgreSQL `17.11`; five focused checks and backup/restore passed; source and test artifacts were removed for the v5 documentation-only baseline** |
| `EXP-E` | ECAP Integration (Live vs Mock) | **NOT EXECUTED / BLOCKED** | Mock adapter tests pending Phase 1 code; real ECAP blocked by `DEP-006` |
| `EXP-F` | Operational Performance & Recovery | **NOT EXECUTED** | Requires implemented FastAPI + worker stack (Phase 4) |
| `EXP-G` | Real Classroom Shadow-Mode Pilot | **BLOCKED** | Requires Gates 1–4 sign-off (`DEP-001..011`) |

---

## 3. Detailed Experiment Records

### `EXP-A`: Real Classroom CCTV Infrastructure Assessment
- **Research Question:** Do existing cameras and NVR/DVR in AI & DS Lecture Room, `AB-05` (DL Lab), and `AB-04` expose stable, authorized RTSP sub-streams with accurate timestamps and sufficient classroom visibility?
- **Hypothesis:** Existing IP cameras (if present) expose H.264/H.265 RTSP sub-streams usable without degrading security NVR recording; laboratory/back-row blind spots will require disabling CV in affected rooms.
- **Environment & Hardware:** Actual AI & DS Lecture Room, `AB-05`, `AB-04`; actual NVR/DVR (`TBD` — `DEP-001`).
- **Software Versions:** `ffprobe` / `FFmpeg 9.1` (LGPL) / `ONVIF` inspect.
- **Data Source & Authorization Status:** Physical campus infrastructure — **UNAUTHORIZED / UNINSPECTED (`DEP-001`, `DEP-002`)**.
- **Test Procedure:** Complete the blank human-readable worksheet in [CCTV_Infrastructure_Assessment.md](../docs/02_Research/CCTV_Infrastructure_Assessment.md) for each confirmed room; measure placement, stream metadata, continuity, and clock drift only after written authorization.
- **Ground-Truth & Measurement Method:** Physical laser tape/floor measurement, `ffprobe` stream metadata, NTP `chronyc` delta.
- **Sample Size:** 3 rooms (`Lecture Room`, `AB-05`, `AB-04`).
- **Actual Observations & Measured Results:** **None (not accessed).**
- **Limitations & Conclusion:** **Status: `BLOCKED`.** Blocks Gate 3 & Gate 4.
- **Reproducibility:** Follow the approved site-assessment procedure after written access authorization. Do not store stream URIs, credentials, or footage in this repository.
- **Engineering Decision Affected:** `ADR-013` (per-room `cv_observation_enabled` flag).

---

### `EXP-B`: Anonymous Classroom Occupancy Computer Vision Evaluation
- **Research Question:** Under real classroom lighting, morning/afternoon glare, seated back-row occlusion, and `AB-05` lab obstructions, what is the Mean Absolute Error (MAE) and CPU/RAM footprint of Apache-2.0 `RT-DETRv2-S` vs `YOLOX-S` on ONNX Runtime?
- **Hypothesis:** Anonymous headcount accuracy will degrade under back-row occlusion and window glare, reinforcing that occupancy can only serve as an auxiliary hint (`BR-001`), never individual attendance.
- **Environment / Hardware / Software:** Local edge node (`DEP-003`), `Python 3.12`, `OpenCV 5.1`, `ONNX Runtime 1.26–1.32`, `RT-DETRv2-S` / `YOLOX-S` (Apache-2.0).
- **Data Source & Authorization Status:** Authorized local classroom frames (volatile RAM / approved isolated research env) — **BLOCKED (`DEP-001`, `DEP-002`, `DEP-005`)**.
- **Test Procedure:** Use the sub-protocols defined in [Computer_Vision_Feasibility.md](../docs/02_Research/Computer_Vision_Feasibility.md), covering authorized room conditions, lighting, occlusion, stream loss, frozen frames, clock drift, and target-device load. The protocol is not an execution record; do not create or retain artificial student or footage datasets.
- **Ground-Truth Method:** Simultaneous manual headcount by authorized researcher + confirmed session attendance count.
- **Measurement Method:** MAE vs manual count, P95 inference ms/frame, peak RSS MB, CPU %, false-alarm count on empty room.
- **Sample Size:** Planned >= 10 sessions across varied conditions.
- **Actual Observations & Measured Results:** **None (`BLOCKED`).**
- **Conclusion & Decision Affected:** `ADR-013`, `CV-002`.

---

### `EXP-C`: Academic Scheduling & Timetable Execution Validation
- **Research Question:** Does the implemented scheduler accurately generate all 7 daily triggers (`08:45`, `09:35`, `10:50`, `11:40`, `12:30`, `14:20`, `15:10` IST), suppress Morning/Lunch breaks, apply multi-year independent lunch schedules, expire stale delayed jobs (`EXPIRED_STALE`), and recover crashed worker leases?
- **Hypothesis:** UTC `TIMESTAMPTZ` conversion from `Asia/Kolkata` + `eligible_until` stale check prevents cross-period triggers and break-time generation.
- **Environment / Software:** Isolated Docker Compose (`Python 3.12`, `FastAPI`, `PostgreSQL 17`).
- **Data Source & Authorization:** An institution-approved timetable version and authorized test environment; neither is currently available for execution.
- **Test Procedure:** Run `TC-SCH-001`..`TC-SCH-016` via Pytest.
- **Ground-Truth & Measurement:** Exact UTC timestamp assertions vs IST wall clock; DB row counts on `attendance_jobs`.
- **Sample Size:** 16 automated test scenarios.
- **Actual Observations & Measured Results:** **None (`NOT EXECUTED` — application code not yet implemented).**
- **Decision Affected:** `ADR-007`, `ADR-008`.

---

### `EXP-D`: Database Engineering, Constraints & Backup Restore Verification (**Historical v3 Baseline**)
- **Research Question:** Did the former database-design draft enforce temporal non-overlap, break protection, room double-booking prevention, roster-bound attendance references, approval guards, uniqueness, job deduplication, audit immutability, and backup/restore integrity?
- **Hypothesis:** PostgreSQL DDL constraints, GiST exclusions, composite FKs, and PL/pgSQL triggers enforce all 8 core data invariants independently of application code bugs.
- **Environment & Hardware:** Local macOS ARM64 workstation (`/tmp/pg_audit` ephemeral cluster, Unix socket `/tmp/pg_audit_sock`, destroyed cleanly post-test).
- **Software Versions:** **PostgreSQL `17.11`** (`/opt/homebrew/opt/postgresql@17/bin/postgres`, `initdb`, `psql`, `pg_dump`, `pg_restore`).
- **Data Source & Authorization:** Non-personal records created temporarily inside an isolated database transaction; no real student data was used.
- **Test Procedure:** Historical run created an isolated PostgreSQL 17.11 instance, applied the then-current database draft, checked eight expected integrity outcomes, and restored a database backup into a separate instance. Executable DDL and test scripts are no longer maintained in this documentation repository.
- **Ground-Truth & Measurement Method:** PostgreSQL exit codes (`0`), `RAISE NOTICE` pass assertions for expected SQLSTATE violations (`exclusion_violation`, `foreign_key_violation`, `check_violation`, `unique_violation`, `raise_exception`), and restored table count.
- **Sample Size:** `46` DDL tables, `2` extensions (`pgcrypto`, `btree_gist`), `2` triggers, `8` invariant test blocks, `1` dump/restore cycle.
- **Actual Observations & Measured Results (`2026-12-12`, previous DDL revision):**
  - `schema.sql` exited `0`, creating all **`46` tables** cleanly.
  - `PASS_TEST_1`: Overlapping active enrollment rejected by GiST exclusion (`exclusion_violation`).
  - `PASS_TEST_2`: Break-period session blocked by `trg_no_break_sessions` (`raise_exception`).
  - `PASS_TEST_3`: Classroom double-booking rejected by GiST exclusion (`exclusion_violation`).
  - `PASS_TEST_4`: Unrostered student attendance rejected by composite FK to `session_rosters` (`foreign_key_violation`).
  - `PASS_TEST_5`: Approving `PENDING_REVIEW` blocked by `CHECK` constraint (`check_violation`).
  - `PASS_TEST_6`: Duplicate attendance record blocked by `UNIQUE(attendance_unit_id, student_id)` (`unique_violation`).
  - `PASS_TEST_7`: Duplicate active job blocked by partial unique index (`unique_violation`).
  - `PASS_TEST_8`: `audit_logs` `DELETE` blocked by `trg_audit_logs_immutable` (`raise_exception`).
  - `pg_dump` + `pg_restore` into `restore_verify` succeeded with `table_count = 46`.
- **Limitations:** Tested DDL & SQL constraints on single-connection local macOS Postgres 17.11; multi-worker concurrency and representative workload performance remain **`NOT EXECUTED`** (`EXP-F`).
- **Reproducibility:** This historical run is not replayable from the repository because the DDL and test scripts were removed under the v5 documentation-only requirement. The measurements below apply only to the draft revision tested at that time.
- **Conclusion:** **Status: `EXECUTED / PASSED` for the prior 46-table DDL only.** Do not apply this result to the current revision.

### `EXP-D2`: Revised Enrollment and Identifier Draft Smoke Check (**EXECUTED / PASSED, HISTORICAL AND SCOPED**)

- **Environment:** Fresh isolated PostgreSQL `17.11` cluster on macOS ARM64, started for this audit.
- **Procedure:** A previous audit executed a 47-entity database draft, ran five non-personal admission/mapping checks in a temporary transaction, and restored a backup into a separate database.
- **Actual observations:** The draft created 47 tables; checks covered unresolved institution/ECAP identifiers, required initial-admission pathway, a single initial-admission event, pathway immutability on readmission, and provenance for verified ECAP mappings. The temporary transaction was rolled back; backup/restore reported 47 tables.
- **Limitations:** The tested draft, check script, and machine-readable API contract have been removed. The historical run is not replayable from this repository. Full regression, concurrency, migration, API, and application behavior were not measured.
- **Conclusion:** These results document a former draft experiment only. They do not validate this documentation-only baseline or a future implementation.
- **Engineering Decision Affected:** `ADR-004`, `ADR-010`, Gate 2 DB readiness.

---

### `EXP-E`: ECAP Integration & Reconciliation Validation
- **Research Question:** Does our outbox + reconciler handle `TIMEOUT` (`UNKNOWN_OUTCOME`), `503`, `PARTIAL_SUCCESS`, `CONFLICT`, and `PERIOD_LOCKED` safely against Mock ECAP, and what interface does the college's real Webpros ECAP installation expose?
- **Hypothesis:** `UNKNOWN_OUTCOME` reconciliation prevents duplicate writes on lost HTTP responses; however, Mock ECAP success proves **zero compatibility** with live Webpros ECAP.
- **Environment / Data / Authorization:** Mock ECAP container (Phase 1 `NOT EXECUTED`); Real Webpros ECAP (**`BLOCKED` by `DEP-006`, `DEP-007`**).
- **Decision Affected:** `ADR-009`, `ADR-011`, Gate 5.

---

### `EXP-F`: Operational Performance, Concurrency & Crash Recovery
- **Research Question:** Under a future approved parametric workload based on verified schedules and concurrent sections, what API latency, worker lag, and crash-recovery behavior does the implemented system achieve?
- **Status:** **`NOT EXECUTED`** (requires Phase 4 code + Linux staging host).

---

### `EXP-G`: Real Classroom 30-Day Shadow-Mode Pilot
- **Research Question:** Across 30 real teaching days in AI & DS III B.Tech Sem II Sec 1 (70 real students, actual faculty), what are automated false-present/false-absent/unresolved rates, finalized agreement (`>=99.9%` target), and professor review time (`<30s` target)?
- **Status:** **`BLOCKED`** (requires Gates 1–4 approvals `DEP-001..011`).

## 4. Revision History
| Version | Date | Author | Summary |
| :--- | :--- | :--- | :--- |
| 3.0 | 2026-12-12 | Engineering Team | Added formal EXP-A..EXP-G report with verified PG 17.11 EXP-D logs |
| 4.0 | 2026-12-12 | Engineering audit | Recorded the scoped 47-entity database-draft smoke check as historical evidence |
| 5.0 | 2026-12-12 | Engineering documentation review | Removed executable experiment artifacts; preserved measured outcomes with explicit replay limitations |
