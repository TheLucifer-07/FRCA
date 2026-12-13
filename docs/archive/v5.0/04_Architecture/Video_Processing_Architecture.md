# Authorized Video Processing Architecture

| Document Metadata | Details |
| :--- | :--- |
| **Document ID** | `ARCH-VIDEO-001` |
| **Version** | 1.0 |
| **Status** | PROPOSED — room access and target hardware unverified |
| **Owner** | Edge and Computer Vision Engineering |
| **Purpose** | Define the bounded, privacy-preserving processing path from an authorized video stream to aggregate telemetry. |
| **Scope** | Edge capture, integrity checks, inference, transport, buffering, security, operations and recovery. |
| **Dependencies** | `DEP-001..005`, approved video authorization, edge network and target hardware. |
| **Last Updated** | 2026-12-12 |

## 1. Processing flow and trust boundaries

```mermaid
sequenceDiagram
    participant S as Session scheduler
    participant E as Edge worker
    participant C as Authorized camera/NVR
    participant M as Occupancy model
    participant B as Backend edge API
    S->>E: Opaque session window and room config
    E->>C: Read-only bounded stream request
    C-->>E: Timestamped frames
    E->>E: Validate source, time, freshness, decode and quality
    alt valid window
        E->>M: In-memory sampled frames
        M-->>E: Per-frame person detections in memory
        E->>E: Aggregate count; clear frames and detections
        E->>B: Signed aggregate observation with idempotency key
    else invalid or low quality
        E->>B: Signed unavailable status and reason code
    end
    B-->>E: Acknowledge receipt
```

Trust zones: (1) camera/NVR network, accessible only through institution-approved read-only credentials and route; (2) isolated edge host, receives bounded frames and performs all model processing; (3) backend API, accepts signed aggregate messages; (4) staff review interface, displays aggregate context separately from individual presence evidence. No student-facing client and no external cloud video service are in scope.

## 2. Capture and processing contract

- Use the lowest resolution and frame rate that meet a pre-agreed evaluation objective; collect only a short trigger window. Exact values are unverified until camera survey and experiments.
- Authenticate the camera endpoint; validate TLS/network allowlist where available, source identity, expected codec/resolution, timestamps, monotonic window bounds and maximum frame age.
- Decode in a bounded queue. Apply duplicate/frozen-frame, timestamp drift, darkness/exposure, blur and decode-error gates. Calibrate thresholds on authorized test data; current numbers in older notes are provisional and must not be treated as validated.
- Run model inference only after integrity gates. Model outputs and frame buffers remain in volatile memory; clear them on success, error, timeout and shutdown.
- Send aggregate observations over authenticated TLS with device identity, timestamp, digest/signature, schema version, replay protection and idempotency key. Do not include frame bytes, crop coordinates, embeddings or student credentials.
- If the backend is offline, optionally spool bounded aggregate JSON only with a strict TTL, encryption at rest, integrity protection and deletion on expiry/acknowledgment. If this cannot be demonstrated, drop the observation and emit an operational alert rather than persist it.

## 3. Scheduling, backpressure and idempotency

One scheduled job is keyed by `(session_id, device_id, observation_window_id)`. Duplicate delivery returns the prior result. Each worker has a configurable concurrency limit, bounded memory, processing deadline, queue cap and per-camera circuit breaker. If a window is late or expired, drop it; never process a stale recording as current presence. Recovery resumes pending aggregate delivery only within its TTL; source video is never spooled by this system.

## 4. Security and privacy

- Obtain explicit institutional authorization for camera, channel, time window, purpose, user/service identity and network path. No ad hoc CCTV access.
- Store credentials in an approved secret store or protected OS secret facility; rotate and revoke credentials. Never put RTSP credentials in URLs printed to logs.
- Isolate the edge host, harden OS/container, apply signed updates, least privilege, read-only filesystem where feasible, egress allowlist and secure boot/device identity when supported.
- Sign telemetry with per-device credentials; include monotonic sequence/replay protection and rotate keys. Backend enforces device/session scope.
- Operational logs include opaque device/session keys, error codes, model digest and resource measurements; no names, roll numbers, raw URLs with credentials, images or detections.
- Retention for aggregate observations, telemetry spool and incident data requires written institutional approval. Default to minimal short-lived data.

## 5. Failures and recovery

| Failure | Detection | Recovery |
| :--- | :--- | :--- |
| Camera absent/unauthorized | Connection denied, identity mismatch | Disable capture, raise incident, use manual fallback. |
| Frozen/stale/out-of-order stream | Integrity gate | Mark unavailable; restart stream once; circuit-break repeated failures. |
| Poor lighting/occlusion/decode failure | Quality gate | Mark low quality; no count and no absence inference. |
| Model/runtime crash | Process health/deadline | Clear buffers, restart worker; rollback/disable model if repeated. |
| Backend/network outage | Delivery timeout | Retry aggregate within bounded TTL; alert after limit, then drop. |
| Disk full or spool integrity failure | Disk monitor/checksum | Stop spool and capture; preserve manual operation; do not overwrite silently. |
| Clock drift | NTP/monotonic clock check | Mark unavailable and alert; never relabel stale frame time as current. |

## 6. SLOs and measured capacity

Candidate operational objectives are to be set after hardware inventory and representative tests. Do not claim support for a fixed number of classrooms per edge node based on nominal CPU cores. Measure concurrent streams, decode time, inference time, peak and sustained memory, CPU, thermal behavior, network load, disk growth, queue age, recovery time and data loss under outages on the actual approved device. See [Performance Test Plan](../07_Testing/Performance_Test_Plan.md). No capacity result is currently available.

## 7. Acceptance criteria

- Unauthorized camera endpoints cannot be accessed; allowed routes and channels are documented and approved.
- Privacy tests show no raw frame or person-level output reaches backend, disk spool, logs, metrics or crash dump.
- Integrity failure produces unavailable/low-quality status and does not produce count zero or attendance absence.
- Restart, clock drift, disconnect, backend outage, disk full and credential rotation are handled as specified.
- End-to-end and capacity objectives are measured on the target device before pilot.
- Aggregate observations remain separate from individual attendance verification and approval.

## 8. Revision history

| Version | Date | Summary |
| :--- | :--- | :--- |
| 1.0 | 2026-12-12 | Specified authorized edge-only video pipeline and privacy/operational controls. |
