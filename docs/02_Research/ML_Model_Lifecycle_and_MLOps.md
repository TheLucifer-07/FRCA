# ML Model Lifecycle and MLOps

| Document Metadata | Details |
| :--- | :--- |
| **Document ID** | `OPS-MLOPS-001` |
| **Version** | 1.0 |
| **Status** | PROPOSED — no trained or production model |
| **Owner** | ML Platform and Edge Operations |
| **Purpose** | Control model provenance, approval, deployment, rollback and retirement. |
| **Scope** | Anonymous occupancy model artifacts and inference pipeline configuration. |
| **Dependencies** | Model evaluation, institutional privacy approval, software supply-chain controls, target hardware. |
| **Last Updated** | 2026-12-12 |

## 1. Lifecycle states

`RESEARCH → EVALUATED → REVIEW_PENDING → APPROVED_FOR_SHADOW → SHADOW → APPROVED_FOR_OPERATIONAL_USE → DEPRECATED → RETIRED`.

Every transition is an explicit signed review action with actor, timestamp, evidence links, artifact digest and reason. A model cannot skip evaluation or approval. `APPROVED_FOR_OPERATIONAL_USE` refers only to aggregate occupancy support; a separate institutional approval is still required for the surrounding attendance process.

## 2. Artifact package

Promote an immutable package containing: model file and SHA-256 digest, model card, license and attribution, source/checkpoint provenance, training/evaluation report, dataset manifest hashes (not images), preprocessing and output schema, ONNX opset/runtime/provider constraints, confidence/aggregation/quality configuration, SBOM, build provenance, signature, approval record and rollback predecessor. Any change to weights, preprocessing, thresholds, runtime or quantization creates a new version and requires regression evaluation.

Training occurs in a controlled research environment. Inference image, Python environment and packages are separately minimized and locked for the edge target; no training framework is installed on edge nodes unless separately justified and approved. Build images are reproducible and scanned; secrets are injected at runtime, never embedded in model packages.

## 3. Promotion and deployment

1. Validate manifest schema, signature, digest, license, security scan, runtime compatibility and declared input/output contract.
2. Run offline unit, export parity, golden-vector and failure-injection evaluations on the exact candidate package.
3. Deploy in shadow mode to a canary edge node with CV outputs hidden from attendance decisions. Compare against independent aggregate ground truth and manual fallback.
4. Review metrics, subgroup behavior, quality abstentions, resource headroom and incidents. Obtain written approval before any operational use.
5. Roll out gradually by room/node with a stop switch. Keep the prior approved artifact and configuration locally for signed rollback.
6. Confirm rollback, disable and model-retirement behavior before expansion.

## 4. Monitoring

Collect only aggregate, non-identifying operational telemetry: model digest, runtime/provider, count distribution, quality/unavailable rates, inference latency, queue age, CPU/RSS/thermal, camera health, drift indicators, error codes and deployment state. Do not collect frame images, face crops, embeddings, per-person detections, student identifiers or individual tracking histories.

Monitor changes in room/camera configuration, occupancy distribution, quality failure rates, output distributions, delayed/missing windows and resource pressure. Distribution shift is a review trigger, not proof of accuracy degradation; suspend automated observations if the camera or room changes until reassessed. Avoid automatic retraining from operational telemetry.

## 5. Incident and rollback triggers

Immediately disable the model on digest/signature mismatch, unauthorized input route, privacy incident, unexplained output schema change, material regression against shadow baseline, repeated timeouts/resource exhaustion, or suspected model/data corruption. Mark observations unavailable, retain only approved aggregate incident evidence, notify the designated operator, and use the manual workflow. Roll back to the last approved digest or disable inference; never fall back to an unapproved model.

## 6. Model card minimum fields

Model purpose and prohibited uses; architecture/source; artifact digest; training data lineage summary; intended classroom/environment; evaluation split and metrics by condition; confidence/abstention behavior; known failure modes; hardware/runtime; license; privacy controls; intended aggregate output; no identity capability assertion; approval status; maintenance owner; version history. No classroom result is claimed until the evaluation protocol is executed.

## 7. Acceptance criteria

- Every deployed artifact is signed, immutable, traceable and covered by an approval record.
- Exact deployed weights, preprocessing, thresholds, runtime and edge configuration can be identified from an observation record.
- Canary, stop switch and rollback are exercised before expanding deployment.
- Monitoring and logs contain only approved aggregate telemetry and no prohibited personal data.
- Any material change triggers a new version and regression review.
- Model failure never blocks professor review or creates an attendance decision.

## 8. Revision history

| Version | Date | Summary |
| :--- | :--- | :--- |
| 1.0 | 2026-12-12 | Defined controlled artifact lifecycle, approval, monitoring and rollback. |
