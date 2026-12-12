# Role & Scope Permission Matrix

| Document Metadata | Details |
| :--- | :--- |
| **Document ID** | `REQ-RBAC-001` |
| **Version** | 2.0 |
| **Status** | PROPOSED (Pending Institutional Policy Sign-Off — `DEP-009`) |
| **Document Owner** | Member 1 (Architect) & Member 5 (Security Lead) |
| **Intended Audience** | Backend, Frontend, Security, QA Engineers, Institutional Reviewers |
| **Last Updated** | 2026-12-12 |

---

## 1. Purpose

Defines strict Role-Based Access Control (RBAC) combined with **organizational scope enforcement** (Assigned Section/Subject, Department, Institution). Every permission is enforced server-side inside FastAPI authorization dependencies — UI hiding is strictly secondary.

---

## 2. Role Definitions & Critical Separation of Duties

| Role Code | Role Name | Organizational Scope | Separation-of-Duties Rule |
| :--- | :--- | :--- | :--- |
| `PROFESSOR` | Faculty / Professor | Assigned `(subject_id, section_id)` + substitute sessions | Cannot view/edit unassigned classes or override HOD-locked corrections. |
| `HOD` | Head of Department | Assigned `department_id` across all years & sections | Cannot access other departments or modify system-wide security config. |
| `PRINCIPAL` | Principal / Vice Principal | Entire `institution_id` | Cannot erase audit trails; approves policy & escalated corrections. |
| `MANAGEMENT` | College Management | Entire `institution_id` (Aggregate Only) | **No access to individual student attendance/PII** by default; aggregate ROI/cost/dept metrics only. |
| `SYS_ADMIN` | System / Maintenance Admin | Technical Infrastructure & Users | **Cannot approve, mark, or alter academic attendance records** and **cannot edit/delete `audit_logs`**. |
| `ECAP_ADMIN` | ECAP Integration Admin | ECAP Mappings, Outbox & Reconciliation | Controls ECAP adapter config & conflict resolution; cannot fabricate classroom sessions. |
| `STUDENT` | Student | **NO PLATFORM LOGIN / NO ACCOUNT** | Views official attendance exclusively inside ECAP. |

*(Optional configurable sub-roles such as `CLASS_INCHARGE` or `ACADEMIC_COORDINATOR` can be composed from atomic permissions below.)*

---

## 3. Granular Permission Matrix

Legend: `YES (Scope)` = Allowed within assigned scope | `REQ` = Can submit request only | `NO` = Forbidden (`403 Forbidden`).

| Capability / Permission Code | `PROFESSOR` | `HOD` | `PRINCIPAL` | `MANAGEMENT` | `SYS_ADMIN` | `ECAP_ADMIN` |
| :--- | :---: | :---: | :---: | :---: | :---: | :---: |
| `student:read` | YES (Assigned) | YES (Dept) | YES (Inst) | **NO** | **NO** (IDs only in logs) | YES (Mapping IDs) |
| `student:create_import` | YES (Assigned) | YES (Dept) | YES (Inst) | NO | NO | YES (Sync import) |
| `student:update_identity` | YES (Assigned, Audited) | YES (Dept, Audited) | YES (Inst, Audited) | NO | NO | YES (ECAP ID fix) |
| `enrollment:manage` | REQ | YES (Dept) | YES (Inst) | NO | NO | NO |
| `timetable:read` | YES (Assigned/Dept) | YES (Dept) | YES (Inst) | NO | YES (Tech debug) | YES (Mapping) |
| `timetable:manage_version` | NO | YES (Dept) | YES (Inst) | NO | NO | NO |
| `session:override_own` (late start, room, sub req) | YES (Assigned) | YES (Dept) | YES (Inst) | NO | NO | NO |
| `session:create_extra_cancel` | REQ / YES (Policy) | YES (Dept) | YES (Inst) | NO | NO | NO |
| `attendance:review_approve` | YES (Assigned, Open Window) | YES (Dept Fallback) | NO | NO | **NO** | **NO** |
| `correction:request` | YES (Assigned) | YES (Dept) | NO | NO | **NO** | **NO** |
| `correction:approve_within_window` (e.g. <=7d) | YES (Assigned, `DEP-009`) | YES (Dept) | YES (Inst) | NO | **NO** | **NO** |
| `correction:approve_escalated` (>window / locked) | NO | YES (Dept) | YES (Inst) | NO | **NO** | **NO** |
| `analytics:class_subject` | YES (Assigned) | YES (Dept) | YES (Inst) | NO | NO | NO |
| `analytics:department` | NO | YES (Dept) | YES (Inst) | YES (Aggregate) | NO | NO |
| `analytics:institution_compliance` | NO | NO | YES (Inst) | YES (Aggregate) | NO | NO |
| `analytics:cost_roi_infra` | NO | NO | YES (Inst) | YES (Inst) | YES (Infra metrics) | NO |
| `device:manage_health` | READ (Assigned Room) | READ (Dept) | READ (Inst) | NO | YES (Full) | NO |
| `ecap:config_reconcile` | READ (Own Sync Status) | READ (Dept Sync) | READ (Inst Sync) | NO | NO | YES (Full) |
| `user_role:manage` | NO | NO | READ | NO | YES (Full, Audited) | NO |
| `policy:manage_version` | NO | REQ | YES (Inst) | NO | NO | NO |
| `audit:read` | OWN ACTIONS | YES (Dept) | YES (Inst) | NO | YES (Security/Sys) | YES (Sync logs) |
| `audit:modify_or_delete` | **NEVER** | **NEVER** | **NEVER** | **NEVER** | **NEVER** | **NEVER** |
| `backup_incident:manage` | NO | READ (Dept Device) | READ | NO | YES (Full) | NO |

---

## 4. Object-Level Enforcement Rules (BOLA / IDOR Prevention)

1. Every `GET /api/v1/sessions/{session_id}` or `POST /api/v1/sessions/{session_id}/approve` verifies `session.faculty_id == current_user.staff_id OR session.substitute_faculty_id == current_user.staff_id` (or `HOD` within `session.department_id`).
2. `SYS_ADMIN` attempting to invoke `/attendance/*` approval or correction endpoints receives HTTP `403 Forbidden` logged as a security audit event (`SEC_PRIV_BOUNDARY_DENIED`).
3. Exports (`/reports/export`) filter out raw student PII when caller lacks `student:read` scope (e.g., `MANAGEMENT` exports aggregate counts only).

## 5. Revision History
| Version | Date | Author | Summary |
| :--- | :--- | :--- | :--- |
| 2.0 | 2026-12-12 | Member 1 & Member 5 | Full RBAC + scope matrix enforcing separation of duties |
