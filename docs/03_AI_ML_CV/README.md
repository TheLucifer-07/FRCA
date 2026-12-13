# AI/ML team onboarding and handoff

This is the only active AI/ML document in the full-stack baseline. Three AI/ML engineers form an independent team and own their research, methodology, experiments, model evaluation, data lineage, model cards and internal implementation documents. The full-stack team does not author detailed ML/CV specifications.

## Boundary and safety

- AI/ML is optional and is not required for attendance MVP correctness.
- No facial recognition, face embeddings, biometric identification, named-person detection, or model-generated individual attendance status.
- A permitted future interface may provide only anonymous aggregate room-level signals after written institutional privacy/security approval. Such signals are advisory evidence, never approval or absence authority.
- Missing, low-quality or out-of-distribution output must be represented as unavailable/uncertain and routed to authorized human review.
- No real classroom data, student roster, image/video, credentials or model artifact may be collected or placed in this repository until purpose, lawful basis, access, retention, security, consent/notice as applicable, and independent review are approved.

## Handoff contract

The AI/ML team owns internal detail and shares with full-stack only: approved use case and prohibited uses; versioned aggregate-only interface; confidence/quality/unavailable semantics; provenance/model version; latency/resource expectations; privacy/security controls; evaluation limitations; failure/rollback behavior; owner and support route. The backend team validates the contract and never grants model output direct access to PostgreSQL, attendance approval, or ECAP credentials.

## Working process

Use phase FS11 in `PLANS.md`. Assign a team lead and cross-reviewer among ML-1/2/3. Keep AI/ML documents in a separately managed team space until the team provides approved material for this repository. At that point the repository owner may update this README and documentation index only after checking the full-stack boundary and privacy approvals. Research progress does not change `PROJECT_STATE.md` without evidence.
