# Git Workflow & Code Review Standards

| Document Metadata | Details |
| :--- | :--- |
| **Document ID** | `IMPL-GIT-001` |
| **Version** | 2.0 |
| **Status** | PROPOSED |
| **Document Owner** | Member 1 & Member 5 |
| **Intended Audience** | All 5 Developers |
| **Last Updated** | 2026-12-12 |

---

## 1. Branching & Commit Convention

- **Protected Branches:** `main` (deployable/tagged releases only), `develop` (integration branch — or trunk-based `main` with PR gates). Use **short-lived feature branches** off `main`: `feat/<task-id>-<short-slug>`, `fix/<task-id>-<short-slug>`, `docs/<slug>`.
- **Commit Messages (Conventional Commits):** `feat(scheduler): add break-period SQL guard`, `fix(ecap): handle ReadTimeout via UNKNOWN_OUTCOME`, `test(auth): add cross-dept BOLA test`.

## 2. Pull Request & Cross-Review Rules

1. **No Direct Pushes to `main`:** Every change requires a PR passing CI (tests, linters, `.ts`/`.tsx` check, `gitleaks`).
2. **Mandatory Cross-Review Matrix:**
   - Backend/DB PRs (Member 3) -> reviewed by Member 1 or Member 5.
   - ECAP/Arch PRs (Member 1) -> reviewed by Member 3 or Member 5.
   - Edge/CV PRs (Member 2) -> reviewed by Member 1 or Member 5.
   - Frontend JS PRs (Member 4) -> reviewed by Member 3 (API contract) + Member 5 (XSS/a11y).
   - Security/CI/Ops PRs (Member 5) -> reviewed by Member 1.
3. **Zero Real Data Gate:** Reviewers reject any PR containing real student roll numbers, names, photos, videos, `.env`, or production credentials.

## 3. Revision History
| Version | Date | Author | Summary |
| :--- | :--- | :--- | :--- |
| 2.0 | 2026-12-12 | Member 1 & Member 5 | Branching, conventional commits, and peer cross-review rules |
