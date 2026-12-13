# Model Training and Evaluation Protocol

| Document Metadata | Details |
| :--- | :--- |
| **Document ID** | `RES-ML-EVAL-001` |
| **Version** | 1.0 |
| **Status** | PROPOSED — no training run or classroom dataset exists |
| **Owner** | Applied ML Research |
| **Purpose** | Make candidate model comparison reproducible and prevent optimistic or privacy-invalid results. |
| **Scope** | Training/fine-tuning (only if justified), validation, held-out evaluation, export and parity checks for aggregate occupancy counting. |
| **Dependencies** | Institutional data authorization, ground-truth protocol, camera survey, approved candidate licenses and target hardware. |
| **Last Updated** | 2026-12-12 |

## 1. Research question and hypotheses

Primary question: under authorized classroom conditions, can a compact person detector produce an aggregate occupancy estimate with acceptable pre-agreed error, bias, coverage, latency and resource use compared with simpler non-ML alternatives?

Compare: (A) no CV/manual count baseline, (B) candidate pretrained detector without fine-tuning, and (C) fine-tuned candidate only if the authorized training set and licensing support it. The model is useful only if it improves the predeclared operational objective without exceeding privacy or resource constraints. A model result never identifies a student or determines attendance.

## 2. Data and leakage controls

- Use only authorized, purpose-limited classroom footage or consented/otherwise institutionally approved data. Record legal basis, notice, access scope, camera/room, collection window and deletion date before processing.
- Apply an approved privacy transformation and minimum sampling before annotation. Keep raw images in an encrypted, access-controlled research environment; do not place them in Git, tickets, ordinary notebooks or model registries.
- Split by **camera/room and collection day/session**, not by adjacent frames. Frames from a burst, recording, or near-duplicate image belong to one split. No student roster or identity label is collected.
- Training, validation and test manifests contain opaque sample IDs, source groups, label version, split, quality flags and hashes; remove identifiable metadata. The held-out test set remains inaccessible to model tuning.
- Synthetic images and public benchmark data may be used for pipeline smoke tests but cannot substantiate classroom performance.
- Track dataset lineage, annotation changes, exclusions, class distribution, occupancy range, room/seat coverage, lighting, occlusion, empty-room samples, and collection dates.

## 3. Candidate training procedure

1. Freeze candidate code/weights, dependency lock, preprocessing, augmentation, export toolchain and license snapshot.
2. Establish a pretrained inference baseline before fine-tuning.
3. If fine-tuning is justified, freeze the train/validation/test manifests; set seeds and deterministic options where available; document hardware/software, batch size, optimizer, learning rate, schedule, augmentation, checkpoints, early stopping and compute budget.
4. Tune thresholds and post-processing only on the validation split. Record every run configuration and artifact hash.
5. Export to ONNX (or selected edge format) and compare output against source framework on a fixed parity corpus. Quantify count changes and missed detections; do not accept export based only on successful file creation.
6. Evaluate once on held-out data, with predefined metrics and subgroup slices. If a material change is made after test review, create a new evaluation version and new independent test split.

PyTorch documents deterministic-algorithm controls but notes reproducibility depends on environment and operations; the run report must capture the actual environment and deterministic limitations ([PyTorch reproducibility notes](https://docs.pytorch.org/docs/stable/notes/randomness.html), [deterministic algorithms](https://docs.pytorch.org/docs/stable/generated/torch.use_deterministic_algorithms.html)). Training dependencies remain off production edge nodes.

## 4. Metrics and acceptance methodology

For observation window `i`, ground-truth count is `y_i`, estimate is `ŷ_i`, and error `e_i = ŷ_i - y_i`.

| Metric | Definition | Why it matters |
| :--- | :--- | :--- |
| Count MAE | `(1/N) Σ |e_i|` | Typical absolute count error. |
| Count RMSE | `sqrt((1/N) Σ e_i²)` | Penalizes large failures. |
| Signed bias | `(1/N) Σ e_i` | Shows systematic over- or under-count. |
| Exact/within-k rate | Share with `|e_i| ≤ k` | Communicates discrete operational tolerance; `k` must be approved in advance. |
| Person detection recall/precision | TP/(TP+FN); TP/(TP+FP) under matching IoU rule | Diagnoses count error, not identity. |
| Unavailable/quality failure rate | Failed windows / all eligible windows | Measures coverage and camera suitability. |
| Calibration | Empirical error vs predicted uncertainty bins | Determines whether confidence summaries are informative. |
| Runtime | P50/P95 end-to-end window time | Checks trigger and edge capacity. |
| Resource | Peak RSS, sustained CPU, energy/thermal throttling | Checks target device viability. |

Report sample size, count distribution, per-room and per-condition results, cluster-aware confidence intervals by session/day, excluded-window reasons, and missingness. Do not treat frames within a session as independent samples. Pre-register subgroup slices (room, seating zone, occupancy range, lighting, occlusion, mobility aid when ethically/appropriately observable without retaining identity, camera angle). No subgroup should be hidden by aggregate averages.

Acceptance thresholds, error tolerance, minimum coverage, and acceptable subgroup disparities require institutional sign-off before the test set is opened. There are no approved thresholds or measured classroom results today.

## 5. Baselines and ablations

Evaluate input resolution, frame sample count, confidence threshold, NMS, aggregation statistic, and quality gates one at a time. Compare median-of-frame counts with mean and trimmed mean on validation only. Include an empty-room false-positive check and baseline that abstains when image quality is insufficient. Do not choose an approach from a single headline metric.

## 6. Required run record

Each run records experiment ID, question, author, timestamps, approval reference, dataset manifest hash, split IDs/hash, code commit (if repository is later version-controlled), dependency lock digest, candidate/license, pretrained weight provenance, config, seed, hardware, training duration, metrics by slice, export digest, parity metrics, reviewer and decision. No personal data, frames, names, roll numbers, or raw video path appears in the report.

## 7. Acceptance and test cases

- Re-running an identical locked configuration on the same environment yields documented metric tolerances.
- No sample group crosses train/validation/test; split audit detects near-duplicates and session leakage.
- Export parity passes a defined count-difference tolerance on fixed test vectors.
- Held-out metrics include confidence intervals and all preregistered slices.
- Failed-quality inputs abstain and do not become zero occupancy.
- License, privacy approval, dataset lineage, artifact integrity, and target-runtime compatibility are reviewed before promotion.

Required tests include duplicate-frame leakage detection, subject/identity metadata absence, class mapping, empty room, crowded/occluded case, low-light abstention, adversarial corrupt frame, out-of-domain room, ONNX parity, deterministic configuration, and artifact checksum mismatch. These are specifications, not executed experiments.

## 8. Revision history

| Version | Date | Summary |
| :--- | :--- | :--- |
| 1.0 | 2026-12-12 | Defined controlled training and leakage-resistant evaluation protocol. |
