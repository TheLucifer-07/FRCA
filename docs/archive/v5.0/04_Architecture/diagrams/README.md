# Architecture Diagrams Index

The system, database, workflow, sequence, state-machine, security, and deployment diagrams are maintained as editable **Mermaid (`.mmd`)** source files in this directory so they remain version-controlled alongside code and specs.

## Export Tooling Limitation Notice (`2026-12-12`)
Local inspection verified that `mmdc` (`@mermaid-js/mermaid-cli`) and `dot` (Graphviz) are not installed in this environment. Consequently, static `.svg`/`.png` image exports were not generated locally. SVG/PNG rendering was not verified in this review. The editable Mermaid sources remain the maintained diagrams; rendering can be performed later with an approved diagram tool.

## Diagram Catalog
1. `01_system_context.mmd` — C4 System Context
2. `02_high_level_architecture.mmd` — High-Level Modular Architecture
3. `03_container_architecture.mmd` — Docker Compose Container Topology
4. `04_backend_components.mmd` — FastAPI Backend Component Layers
5. `05_frontend_components.mmd` — React + JS + Vite Feature Workspace Architecture
6. `06_database_er_diagram.mmd` — PostgreSQL Entity-Relationship Diagram
7. `07_academic_scheduling_workflow.mmd` — Session & Trigger Generation Workflow
8. `08_academic_calendar_hierarchy.mmd` — 4-Tier Calendar Precedence Hierarchy
9. `09_student_enrollment_lifecycle.mmd` — Temporal Enrollment & Verification State Machine
10. `10_attendance_processing_sequence.mmd` — End-to-End Attendance Capture & Approval Sequence
11. `11_attendance_state_machine.mmd` — Session & Record Decision/Approval State Machine
12. `12_correction_approval_workflow.mmd` — Optimistic Correction & Escalation Workflow
13. `13_ecap_integration_sequence.mmd` — Outbox Submission & Error Handling Sequence
14. `14_ecap_reconciliation_workflow.mmd` — `UNKNOWN_OUTCOME` & Conflict Reconciliation Flow
15. `15_durable_job_lifecycle.mmd` — `SKIP LOCKED` Job Claim & Lease Recovery Lifecycle
16. `16_edge_processing_architecture.mmd` — Classroom VLAN Edge CV & Integrity Pipeline
17. `17_security_trust_boundaries.mmd` — 4-Zone Network & Security Trust Boundaries
18. `18_data_flow_diagram.mmd` — Institutional Data Flow Diagram
19. `19_mvp_deployment.mmd` — 70-Student Pilot Local Deployment
20. `20_campus_deployment.mmd` — 11,000-Student Campus-Wide Deployment
21. `21_failure_recovery_sequence.mmd` — Camera Outage + Lost ECAP Response Recovery Sequence
