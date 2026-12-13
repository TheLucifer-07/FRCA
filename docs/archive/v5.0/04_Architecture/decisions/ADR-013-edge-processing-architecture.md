# ADR-013: Local Edge-Processing Architecture (Anonymous Occupancy + Pluggable Verification)

- **ADR Identifier:** `ADR-013`
- **Title:** Process Video Locally on Classroom VLAN Edge Nodes Using Apache-2.0 ONNX Models (Zero Facial Recognition in MVP)
- **Status:** PROPOSED (Pending Physical Survey — `DEP-001`, `DEP-004`)
- **Date:** 2026-12-12

## Context
Streaming 70+ classroom RTSP feeds to cloud/central GPUs wastes campus bandwidth and violates privacy minimization; meanwhile passive CCTV facial ID fails NIST surveillance reliability and DPDP biometric constraints.

## Requirements
`CV-001..006`, `NFR-008`, `NFR-016`, `BR-001`, `BR-003`.

## Alternatives Considered
1. **Local VLAN mini-PC Edge Workers running Apache-2.0 `RT-DETR`/`YOLOX` on ONNX Runtime (anonymous count) + separate `VerificationProvider`**
2. Central server streaming all RTSP 24/7 + Ultralytics YOLO (`AGPL-3.0`) facial/person pipeline
3. Cloud video inference APIs

## Evaluation Criteria
Privacy compliance (DPDP), permissive licensing, LAN bandwidth, hardware cost, non-penalization fairness.

## Decision
Run burst inference (5 frames at `trigger_at`) locally on edge nodes inside the CCTV VLAN using **Apache-2.0** `RT-DETR`/`YOLOX` via **ONNX Runtime (MIT)** + **OpenCV 5.1 (Apache-2.0)** + **FFmpeg 9.1 (LGPL)**, emitting **only signed JSON counts**. Keep individual verification strictly behind `VerificationProvider`.

## Justification
Eliminates AGPL-3.0 copyleft risk, consumes zero WAN bandwidth, avoids GPU servers in pilot, and keeps video frames strictly in volatile RAM.

## Consequences
- **Positive:** High privacy, low hardware cost (~1 edge box per 4–8 rooms), resilient to internet outages.
- **Negative:** Requires physical RTSP VLAN access (`DEP-002`) and site experiments (`EXP-001..011`).

## Risks & Reconsideration
- **Reconsideration:** If physical survey proves existing classroom cameras unusable, disable CV observation per room and operate pure `VerificationProvider` + manual review.

## References
- `REF-018`..`REF-023`, `REF-028`, `Computer_Vision_Feasibility.md`.
