# Computer Vision Feasibility Report

| Document Metadata | Details |
| :--- | :--- |
| **Document ID** | `RES-CV-001` |
| **Version** | 2.0 |
| **Status** | RESEARCHED; classroom authorization and all performance measurements pending |
| **Document Owner** | Member 2 (Computer Vision & Edge Engineer) |
| **Intended Audience** | Engineering Team, HOD, Principal, Management |
| **Last Updated** | 2026-12-12 |

---

## 1. Purpose & Scope

Evaluates the technical feasibility, scientific limitations, hardware constraints, and privacy boundaries of using computer vision over existing classroom CCTV infrastructure for academic attendance.

**Critical Distinction:**
- **Original Concept (`SRC-001` §3):** One-time student facial enrollment + passive CCTV facial identification.
- **Researched Feasibility Conclusion:** Passive 1-to-N facial identification over existing classroom CCTV is **NOT technically reliable, NOT accessible, and NOT legally/ethically safe as the sole MVP attendance mechanism**.
- **Recommended Operational MVP:** Edge CV performs **anonymous classroom occupancy counting** (person detection only, zero facial embeddings) to assist session telemetry and discrepancy flags, paired with **independently authorized individual presence verification** and **explicit professor confirmation**.

---

## 2. Scientific & Standards Evidence Against Passive CCTV Facial ID

1. **NIST FRVT / FRTE & NISTIR 8173 Face in Video Evaluation (FIVE) (`REF-023`, `REF-030`):**
   - **NIST FRVT/FRTE** evaluates static imagery (mugshots, visas, kiosks), *not* live compressed surveillance video streams; **NISTIR 7674** documents sensitivity to illumination shifts and focus.
   - **NISTIR 8173 — Face in Video Evaluation (FIVE)** *(Grother, Quinn, & Ngan, March 2017)* specifically evaluated open-set identification of **non-cooperative subjects in video** across 16 developers. Its crucial empirical distinction directly governs our classroom assessment:
     - *Constrained single-file chokepoints* (e.g., airport boarding gates where subjects walk close and forward-facing) reached **94%–99%+** accuracy under optimal thresholds.
     - *Unconstrained wide-area / elevated-angle environments* (e.g., sports arenas/concourses with distance, out-of-plane yaw/pitch, and motion blur) dropped sharply to **36%–87%** accuracy bounds while producing elevated open-set false alarms.
   - **Applicability to Our College Classrooms:** A 70-student lecture hall with ceiling-mounted wide-angle CCTV cameras is an **unconstrained elevated-angle environment**, *not* a single-file airport chokepoint. Even FIVE's higher scores depended on cooperative gallery quality and top commercial SDKs — confirming that passive CCTV facial ID is unsuitable as an unvalidated MVP attendance authority.
2. **Pixel Density Requirement (`IEC 62676-4`, `REF-023`):**
   - Reliable facial identification requires roughly **>= 250 pixels per meter** across a subject's face (often >= 60–80 px inter-ocular distance). In a typical 70-student lecture hall (10m–14m depth), a wide-angle 1080p ceiling camera yields tiny, compressed back-row faces well below identification thresholds.
3. **Accessibility & Fairness Failure:**
   - Students wearing medical masks, glasses, religious headwear, or seated in rear rows experience disproportionately higher false non-detections.
   - **Rule:** Missing CV detection MUST NEVER automatically mark a student absent (`CONF-004`).
4. **Why Anonymous Occupancy Cannot Establish Individual Attendance:**
   - An anonymous person detector may estimate aggregate room occupancy. It cannot determine whether any identified student is present. Occupancy is an optional room-level context signal only and cannot create, confirm, or override an individual attendance decision.

---

## 3. Recommended Edge CV Architecture (Anonymous Occupancy Observation)

### 3.1 Model & Runtime Selection (Zero AGPL Risk)
| Model Candidate | License | Post-Processing | ONNX Export | Role |
| :--- | :--- | :--- | :--- | :--- |
| **`lyuwenyu/RT-DETR` (`RT-DETRv2-S` / `R18`)** | **Apache-2.0** | NMS-free transformer queries (stable latency in dense 70-person frames) | Clean PyTorch -> ONNX | **Primary candidate** for crowded 70-student classrooms |
| **`Megvii-BaseDetection/YOLOX` (`YOLOX-S` / `M`)** | **Apache-2.0** | Lightweight CNN + NMS | Standard ONNX | **Fallback CPU baseline** if edge node lacks iGPU/VNNI |
| Ultralytics YOLOv8/11 | **AGPL-3.0** | NMS | ONNX | **REJECTED** (License copyleft risk) |

- **Inference Engine:** `ONNX Runtime` (`MIT`) + `OpenCV 5.1` (`Apache-2.0`) + `FFmpeg 9.1` (`LGPL-2.1+` build).
- **Important Honesty Statement:** **No classroom accuracy or FPS claims are made here.** Actual detection recall under 70-student occlusion, backlighting, and authorized laboratory room lab layouts must be measured via controlled experiments (`EXP-001`–`EXP-011`) before Stage 1 Pilot sign-off.

### 3.2 Stream Integrity & Quality Checks (Before Inference)
Every observation cycle (`default: session_start + 15 min`, sampling with sampling rate and duration to be set by the authorized protocol) must validate:
1. **Timestamp Drift:** Compare camera/NVR NTP or RTSP RTCP timestamp against edge worker UTC clock; reject if `|drift| > 15 seconds`.
2. **Frozen Frame Detection:** Compute structural/pixel-hash or mean absolute difference (`MAD`) across consecutive frames 2 seconds apart; if `MAD < threshold`, classify `STREAM_FROZEN` and trigger health alert + manual fallback.
3. **Exposure / Darkness / Blur Check:** Compute frame luminance histogram & Laplacian variance; if severely underexposed or corrupted (`DECODE_ERROR`), emit `LOW_QUALITY` status rather than `0` occupancy.

### 3.3 Data Minimization & Video Privacy
- **What stays on local classroom edge node:** Raw RTSP frames exist **strictly in volatile RAM** for the <=10-second sampling window and are immediately discarded. Zero raw video clips or still frames are transmitted to the backend or stored on disk in normal operation.
- **What leaves edge node to Backend API:** Only signed JSON telemetry:
  `{ session_id, device_id, captured_at_utc, quality_status, observed_person_count, confidence_summary, stream_fps, ntp_drift_ms }`.

---

## 4. Controlled Experiment Plan (`EXP-001` to `EXP-011`)

The proposed experiment plan is not an executed experiment log. Evaluate only after institutional authorization (`DEP-001`, `DEP-002`):

| Exp ID | Scenario | Target Environment | Metrics Recorded | Pass Gate for Auxiliary Telemetry |
| :--- | :--- | :--- | :--- | :--- |
| `EXP-001` | Empty classroom baseline | Lecture room | False positive person count (target: 0) | Measure false-positive rate on a pre-registered sample; threshold pending stakeholder risk review |
| `EXP-002` | Partial occupancy (15–35 students) | Lecture room | MAE vs manual headcount | Report MAE and uncertainty; acceptance threshold pending preregistration |
| `EXP-003` | Full 70-student occupancy | Lecture room | Back-row recall, MAE vs manual count | Measure and report subgroup bias; acceptance threshold pending preregistration |
| `EXP-004` | Lighting variations (morning sun glare, afternoon, tube lights only) | Lecture room | Count delta across lux levels | Measure lighting sensitivity; any mitigation requires separate privacy and deployment review |
| `EXP-005` | Seated occlusion (students behind tall peers / pillars) | Lecture room | Occlusion miss rate | Quantify occlusion effect; user-facing uncertainty policy pending review |
| `EXP-006` | Laboratory environment (`authorized laboratory room` & `authorized laboratory room`) | Labs | Monitor/equipment occlusion effects | Report conditions and limits; room inclusion requires institutional approval |
| `EXP-007` | Camera disconnection / RTSP drop | Testbench | Time to detect & emit `OFFLINE` alert | Proposed target; confirm against operational needs before evaluation |
| `EXP-008` | Stale / frozen video loop | Testbench | Frozen-frame detector precision/recall | Threshold to be preregistered; not executed |
| `EXP-009` | Clock / NTP timestamp drift (>15s) | Testbench | Drift rejection & alert trigger | Threshold to be preregistered; not executed |
| `EXP-010` | Edge CPU, RAM & thermal load (1–4 concurrent streams) | Target edge hardware | Peak CPU %, RSS MB, inference ms/frame | Record CPU, memory, throttling, and failures; acceptance thresholds pending target hardware |
| `EXP-011` | End-to-end trigger-to-telemetry latency | Staging | P95 latency from trigger to backend receipt | Proposed target; preregister after end-to-end workload definition |

## 5. Revision History
| Version | Date | Author | Summary |
| :--- | :--- | :--- | :--- |
| 2.0 | 2026-12-12 | Member 2 | Evidence-based CV feasibility, privacy boundary, and 11-experiment protocol |
