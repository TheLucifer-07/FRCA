# Computer Vision Model Design

| Document Metadata | Details |
| :--- | :--- |
| **Document ID** | `RES-CV-DESIGN-001` |
| **Version** | 1.0 |
| **Status** | PROPOSED — no classroom model selected or measured |
| **Owner** | Applied ML and Edge Engineering |
| **Purpose** | Specify a narrowly scoped, testable anonymous classroom occupancy observation system. |
| **Scope** | Person detection/counting, video quality and integrity checks, edge inference, safe telemetry. |
| **Dependencies** | Written camera access authorization, site survey, approved privacy controls, target hardware, independently labeled evaluation data. |
| **Last Updated** | 2026-12-12 |

## 1. Problem formulation and boundary

The model estimates an **aggregate number of visible people** in a fixed classroom observation window. It does not identify a student, link observations over time, infer attendance eligibility, decide presence, or create an official attendance mark. Detection is a candidate method for estimating an occupancy count; selection requires controlled evaluation on authorized classroom conditions.

**Input:** A short, authorized, fixed-camera frame burst with source timestamp, camera configuration, and integrity metadata. **Output:** one room-level count estimate, quality status, model/configuration identifiers, timestamp interval, and aggregate confidence/coverage statistics. No bounding boxes, face crops, embeddings, per-person identifiers, or retained frame pixels leave the edge process.

The output can help staff compare an anonymous estimate to independently collected aggregate context. It cannot be joined to a student roster. Individual attendance requires a separately approved individual verification event or professor confirmation as defined in [Presence Verification Specification](../04_Architecture/Presence_Verification_Specification.md).

## 2. Design constraints

- Purpose limitation: anonymous occupancy measurement only; no face recognition, biometric enrollment, re-identification, persistent track IDs, emotion/attention inference, or behavioral ranking.
- Authorization: edge capture remains disabled until room, camera, account, network route, purpose, notice, retention, and access are approved in writing.
- Privacy: sample only the minimum number of frames needed for one observation; keep frames in volatile memory and clear buffers immediately after inference. No raw video/image persistence by this system.
- Reliability: dark, occluded, stale, frozen, malformed, or uncertain input yields `UNAVAILABLE`/`LOW_QUALITY`, never a fabricated zero count.
- Separation: person detection → count aggregation → operational evidence → attendance decision are independent boundaries.
- Model choice: compare at least one compact detector and one alternative under a common ONNX-compatible interface. Do not hard-code a named family or threshold as approved before license and accuracy review.

## 3. Inference pipeline

1. Scheduler provides a session window and target classroom without student identities.
2. Camera adapter checks authorization, stream identity, timestamp drift, decode status, frame age, and camera health.
3. Frame sampler selects a small fixed set across the observation window; maximum interval, frame count, and resolution are configuration-controlled and measured against count error.
4. Quality gates assess frozen/duplicate frames, exposure, blur, occlusion proxy, and decode completeness. Fail-closed behavior emits an unavailable status with reason code.
5. Preprocessing applies the model's pinned resize, color order, normalization, and padding. The transform and inverse coordinate mapping are versioned with the artifact.
6. Person detector emits boxes and class scores in memory. Filter to person class; apply calibrated confidence and NMS settings selected on validation data. No face-specific processing is allowed.
7. Aggregate per-frame counts into a window estimate using a pre-registered robust statistic (initial candidate: median) and report inter-frame spread. Do not add cross-window tracking or student-level associations.
8. Validate output schema, attach model and pipeline version, sign telemetry, and send aggregate data. Clear decoded frames, tensors, boxes, and transient buffers.

The edge implementation must cap memory, CPU, frame rate, resolution, and inference duration. Backpressure drops stale windows rather than building an unbounded queue. Edge failure is reported as unavailable and exposes the manual staff workflow.

## 4. Model candidates and selection gate

Candidate detector families and exported artifact formats may change. The current engineering shortlist in [Computer Vision Feasibility](./Computer_Vision_Feasibility.md) is research input only. ONNX Runtime documents execution-provider-specific hardware support; the selected package/provider must be verified on the actual target hardware before the team claims compatibility ([ONNX Runtime execution providers](https://onnxruntime.ai/docs/execution-providers/), [compatibility matrix](https://onnxruntime.ai/docs/reference/compatibility.html)).

Selection must consider: count MAE and signed bias by room/seat zone/occupancy, missed-person recall, false-positive burden, uncertainty calibration, end-to-end latency, peak RSS, sustained CPU, thermal throttling, model/artifact size, dependency footprint, license and notice obligations, export parity, and operational recovery. A candidate failing a critical subgroup or quality gate is rejected even if its overall average looks acceptable. Thresholds are set before held-out evaluation with the institution's risk owner; current numeric targets are not approved classroom performance claims.

## 5. Output contract

| Field | Meaning | Constraint |
|---|---|---|
| Observation identifier | Opaque idempotency reference | No student identifier |
| Session identifier | Approved academic session reference | Scoped to an authorized classroom observation |
| Device identifier | Provisioned edge device reference | No network credential or secret |
| Window start/end | Observation time interval | RFC 3339 timestamps; timezone-aware |
| Status | `OK`, `UNAVAILABLE`, or `LOW_QUALITY` | A numeric count is allowed only for `OK` |
| Observed person count | Aggregate room estimate | Never interpreted as an individual attendance decision |
| Frame count and count summary | Sampling and dispersion summary | No frames, boxes, embeddings, or persistent track identifiers |
| Quality reason codes | Safe operational reason categories | No sensitive source payload |
| Model digest and pipeline version | Reproducibility metadata | Identifies reviewed model and processing configuration |

`observed_person_count` is present only for `OK`; zero is a measured empty-room estimate and must not be used for camera failure or unusable frames. The JSON contains no student identifier and no image/box/embedding payload.

## 6. Operational failure behavior

| Failure | Output | Attendance consequence |
| :--- | :--- | :--- |
| Camera unavailable, stale timestamp, frozen stream | `UNAVAILABLE` + reason | None; show staff manual fallback. |
| Blur, glare, darkness, severe occlusion | `LOW_QUALITY` + reason | None; do not show a misleading numeric count. |
| Detector timeout/resource pressure | `UNAVAILABLE` + reason; drop stale work | None. Alert edge operations. |
| Invalid model signature/digest/runtime | Refuse model load, mark node degraded | None. Roll back to last approved model or disable CV. |
| Backend disconnected | Bounded queue of aggregate JSON only; expire after configured short TTL | None; no images stored. |

## 7. Acceptance criteria

- Every output is aggregate-only and schema-valid; no retained image, face template, person-level track, or roster identifier exists in normal or failure paths.
- Quality/integrity failure never maps to zero occupancy or an attendance absence.
- The model artifact, preprocessing, threshold configuration, runtime and hardware are traceable by digest/version.
- Held-out evaluation reports count error, bias and failure rates by declared condition and includes confidence intervals.
- Target-hardware resource/thermal and interruption behavior is measured before any pilot claim.
- Written authorization and an approved accessible individual verification method exist before attendance decisions use any system evidence.

## 8. Limitations and evidence

No model weights, training data, classroom footage, inference benchmark, or site measurements were supplied. No model is selected and no accuracy, throughput, privacy approval, or attendance benefit is claimed. NIST's Face in Video Evaluation concerns biometric identification and is not evidence that this aggregate counting design is accurate; it reinforces that surveillance performance depends on scenario and evaluation protocol ([NIST FIVE](https://www.nist.gov/programs-projects/face-video-evaluation-five)).

## 9. Revision history

| Version | Date | Summary |
| :--- | :--- | :--- |
| 1.0 | 2026-12-12 | Specified aggregate occupancy purpose, pipeline, failure behavior, and model selection gate. |
