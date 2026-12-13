# DevSecOps and CI/CD design

Documentation only: no workflow, runner, deployment credential, artifact, or production environment is configured here.

## Proposed pipeline stages

1. **Pull request, trusted repository context:** formatting/lint and changed-path documentation checks; language-specific checks only for workspaces that exist; dependency/license and secret scanning; unit tests; API/schema compatibility review; build checks; artifact/SBOM/provenance generation for release candidates.
2. **Protected main:** repeat required checks from a clean locked dependency state; produce immutable commit-associated artifacts; require independent review and protected environment rules.
3. **Release candidate:** integration/contract/E2E/security checks in an isolated test environment with non-production credentials; sign or attest artifacts using institution-approved key custody; record SBOM, provenance and approvals.
4. **Campus deployment:** manual authorized environment approval, verify artifact digest, backup/migration readiness, health checks and rollback route; no direct deployment from an untrusted pull request.

## Workflow behavior matrix

| Workflow | Trigger, inputs and environment | Checks and blocking failures | Artifacts and dependencies | Owner |
|---|---|---|---|---|
| Documentation review | PR or main update; changed paths; docs-only runner with no secrets | Local links and required Markdown structure; block on missing active local targets | Check summary only; no application dependencies | Docs owner, cross-reviewed by FS-3 |
| Pull request validation | PR to protected branch; commit/ref and changed workspace; isolated ephemeral environment | Formatting, lint, secret/dependency/license scan, unit/contract checks for changed and shared dependencies; block on failed required check or exposed secret | Sanitized reports and non-production build metadata; locked deps when workspaces exist | FS-1/FS-2/FS-3 by touched area |
| Protected main build | Merge to protected main; commit digest; clean isolated build environment | Repeat required checks, reproducible build and SBOM/dependency review; block release eligibility on any failure | Immutable commit-associated build and SBOM; no production secrets | FS-3 with independent FS-1/FS-2 review |
| Release candidate | Manual authorized request; exact commit/artifact digest; isolated test environment | Contract/E2E/security acceptance, provenance/signature verification and change approval; block on failed acceptance or unresolved critical/high issue | Candidate, SBOM, provenance and test evidence | Release owner + independent approver |
| Campus deployment | Manual protected environment dispatch; artifact digest, migration/backup plan and change record | Verify digest/signature, backup readiness, environment approval and health; halt/rollback on health regression or migration failure | Deployment record, health evidence and rollback reference; campus route approved by IT | Campus IT deploy owner; app owner confirms |

Inputs must be validated; secrets are unavailable to untrusted PR workflows. Build, signing and deployment permissions are separate. Any failed required check blocks promotion. Failure reports include step, commit, sanitized diagnostic, artifact state, retryability and owner, without secrets or student data. Docs-only paths skip builds for absent workspaces but still run documentation validation.

## Pipeline specification per workflow

Before writing a workflow, record trigger, branch/event trust, path filters, inputs, permissions, runner type/owner, secret access, environment, dependency cache policy, checks, artifacts, retention, failure behavior, approval gate, owner, rollback and expected duration. Docs-only changes should not build absent workspaces. When workspaces exist, path filters must still run shared-contract and security checks for shared changes.

## Trust and supply chain

- Never expose production credentials or privileged self-hosted runners to fork/untrusted pull-request code.
- Use least-privilege token permissions, pinned third-party actions by immutable commit after review, protected secrets, short-lived credentials where possible, dependency lockfiles and vulnerability/license review.
- Keep artifacts immutable and associated with commit, builder identity, dependency inventory/SBOM and verification result. Restrict artifact access and retention under institutional policy.
- Separate build, test and production deployment identities; require independent approval for production release and secret rotation.
- Review mobile signing credentials, web deployment secrets, Rust release artifacts and any ML model artifacts separately. The ML team owns its model supply chain and provides only approved handoff metadata.

## Campus network deployment

Git-hosted runners must not initiate public inbound exposure of campus services or receive broad campus credentials. Select a safe outbound artifact-pull or approved deployment agent model with campus IT, restricted network paths and audited approvals. Actual repository platform, runner availability, price, policy and deployment route remain unconfirmed; no cost or capability is assumed.
