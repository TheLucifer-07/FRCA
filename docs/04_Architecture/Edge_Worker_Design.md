# Edge Worker & Classroom Infrastructure Design

| Document Metadata | Details |
| :--- | :--- |
| **Document ID** | `ARCH-EDGE-001` |
| **Version** | 2.0 |
| **Status** | PROPOSED (Pending Physical Hardware Survey — `DEP-001`, `DEP-002`, `DEP-003`) |
| **Document Owner** | Member 2 (CV & Edge Engineer) |
| **Intended Audience** | CV/Edge, Backend, Security, SysAdmin |
| **Last Updated** | 2026-12-12 |

---

## 1. Purpose

Specifies the runtime architecture of local classroom Edge Workers: authorized RTSP consumption, stream integrity verification, anonymous person counting via Apache-2.0 ONNX models, local RAM-only privacy controls, heartbeat monitoring, and signed telemetry contracts.

---

## 2. Edge Node Architecture & Hardware Boundaries

- **Placement:** Deployed inside the isolated **Campus CCTV / Classroom Edge VLAN**.
- **Scaling Ratio:** 1 edge node (e.g., compact mini-PC or existing lab desktop with 8–16 GB RAM, 4+ CPU cores) serves **1–8 classrooms** (`AB-05`, `AB-04`, Lecture Room) because inference runs **only in short burst windows at session trigger times** (`08:45`, `09:35`, `10:50`, ...), not 24/7.
- **No Facial Embeddings / No Disk Frame Storage:** Frames are decoded into NumPy arrays in RAM, validated, passed through ONNX Runtime, and immediately garbage-collected. Zero `.jpg`/`.png`/`.mp4` files are written to disk or sent over the network.

---

## 3. Trigger Execution Pipeline (`ObserveRoomTask`)

1. **Schedule Sync / Trigger Polling:** Edge node polls `GET /api/v1/edge/nodes/{node_id}/assignments` every 30s (or receives local scheduled window list for next 2 hours so brief backend blips still run locally and buffer signed telemetry in bounded local SQLite queue up to 10 MB / 24h!).
2. **At `trigger_at` (`start + 15 min`):**
   - Open RTSP sub-stream via `FFmpeg 9.1 (LGPL)` / `OpenCV 5.1` (`CAP_FFMPEG` TCP transport, `5s` open timeout).
   - Capture 5 frames spaced `2 seconds` apart (10-second burst).
3. **Integrity Gates (Fail-Safe, Non-Penalizing):**
   - **Connection Fail:** If RTSP fails to connect -> emit `quality_status = DISCONNECTED`.
   - **Clock Drift Gate:** Compare stream/NVR NTP timestamp (or HTTP/ONVIF device time) against synced edge host UTC clock; if `|drift| > 15,000 ms` -> emit `quality_status = DRIFT_REJECTED`.
   - **Frozen Frame Gate:** Compute Mean Absolute Difference (`MAD`) between frame `t` and frame `t+2s` (`gray_diff`). If `max(MAD) < 0.8` across all pairs -> emit `quality_status = FROZEN`.
   - **Illumination / Decode Gate:** If mean luminance `< 18` or `> 245` or Laplacian blur variance `< 15` -> emit `quality_status = LOW_QUALITY`.
4. **Anonymous Person Detection (Only when `quality_status == OK`):**
   - Run **ONNX Runtime** session (`RT-DETRv2-S` or `YOLOX-S`, **Apache-2.0**, COCO class `0: person` only, confidence `>= 0.45`).
   - Compute median `observed_person_count` across the 5 valid frames (smoothing transient walk-by noise) plus `min_conf`, `avg_conf`.
5. **Signed Telemetry Dispatch:**
   - Sign JSON body with `X-Device-Signature: HMAC-SHA256(device_secret, timestamp + "." + raw_body)` + `X-Timestamp-UTC`.
   - `POST /api/v1/edge/occupancy-observations` with `idempotency_key = sha256(session_id + device_id + window_id)`.
   - If backend unreachable, persist telemetry JSON (no images!) in local bounded SQLite spool and flush on reconnect.

---

## 4. Device Heartbeat & Verification Terminal Relay

- **Heartbeat:** Every `60s`, edge node sends `POST /api/v1/edge/heartbeat` with `{ node_id, cpu_pct, mem_mb, disk_pct, ntp_offset_ms, camera_statuses[] }`. Backend raises an `operational_incidents` alert if 3 consecutive heartbeats (`>180s`) are missed.
- **Individual Verification Relay (Abstract Interface):** If classroom uses an approved local USB/PoE RFID/ID-QR reader connected to the edge node (`DEP-004`), the same authenticated edge daemon forwards signed `verification-events` (`student_credential_ref` hashed/mapped, zero biometrics) to `API-EDGE-01`.

## 5. Diagram & Revision History
- Edge Processing Architecture: [16_edge_processing_architecture.mmd](./diagrams/16_edge_processing_architecture.mmd)

| Version | Date | Author | Summary |
| :--- | :--- | :--- | :--- |
| 2.0 | 2026-12-12 | Member 2 | RTSP burst pipeline, integrity gates, Apache-2.0 ONNX inference, RAM-only privacy |
