# Monitoring, Logging & Observability Specification

| Document Metadata | Details |
| :--- | :--- |
| **Document ID** | `OPS-MON-001` |
| **Version** | 2.0 |
| **Status** | PROPOSED |
| **Document Owner** | Member 5 (SRE Lead) |
| **Intended Audience** | SRE, DevOps, Backend, Edge Engineers |
| **Last Updated** | 2026-12-12 |

---

## 1. Purpose

Specifies structured logging, Prometheus telemetry metrics, Grafana internal operations dashboards, and actionable alerting thresholds so silent failures cannot go unnoticed.

## 2. Structured JSON Logging (`structlog`)

Every API, worker, and edge log emits single-line JSON to `stdout` (rotated via Docker `json-file` driver `max-size: 50m, max-file: 5`):
- **Mandatory Fields:** `timestamp_utc`, `level`, `service`, `request_id`, `staff_id` (UUID only), `session_id`, `event`, `duration_ms`.
- **Forbidden in Logs (PII/Secrets):** Passwords, JWTs, cookies, student names, raw CSV rows, RTSP credentials, or raw video bytes.

## 3. Prometheus Metrics Catalog

| Metric Name | Type | Labels | Purpose |
| :--- | :--- | :--- | :--- |
| `http_requests_total` | Counter | `method, route, status` | API traffic & 5xx error rate SLI |
| `http_request_duration_seconds` | Histogram | `route` | API P95/P99 latency SLO |
| `scheduler_trigger_lag_seconds` | Histogram | `section` | Measures `actual_dispatch - trigger_at` |
| `attendance_jobs_state_total` | Gauge | `job_type, status` | Detects stuck/failed scheduler jobs |
| `sync_outbox_state_total` | Gauge | `status` | Tracks `PENDING`, `UNKNOWN_OUTCOME`, `CONFLICT_DETECTED`, `FAILED_ESCALATED` |
| `ecap_adapter_duration_seconds` | Histogram | `operation, outcome` | ECAP latency & error tracking |
| `edge_node_last_heartbeat_age_seconds` | Gauge | `node_code` | Detects offline edge nodes |
| `edge_observation_quality_total` | Counter | `classroom_code, quality_status` | Tracks frozen/dark/disconnected camera frequency |
| `professor_review_duration_seconds` | Histogram | `department` | Tracks `< 30s` UX target & time saved |

## 4. Alerting Rules (Actionable Only — Zero Alert Fatigue)

| Alert Name | Condition | Severity | Target Runbook |
| :--- | :--- | :---: | :--- |
| `BackendOrDBDown` | `up{job="api"} == 0` OR `/readyz` fails for `1m` | **P1** | `RB-003` / `RB-008` |
| `SchedulerTriggerLagHigh` | `attendance_jobs` `PENDING` past `run_at + 60s` | **P1** | `RB-006` |
| `OutboxUnknownOrEscalated` | `sync_outbox{status=~"UNKNOWN_OUTCOME\|FAILED_ESCALATED\|CONFLICT_DETECTED"} > 0` for `5m` | **P2** | `RB-005` |
| `EdgeNodeOffline` | `edge_node_last_heartbeat_age_seconds > 180` during teaching hours | **P2** | `RB-002` |
| `CameraStreamUnhealthy` | `2` consecutive non-`OK` observations in same room | **P2** | `RB-001` |
| `HostDiskSpaceLow` | Free disk `< 15%` | **P1** | `RB-007` |
| `SecurityAuthzBurst` | `> 20` `403` denials from single `staff_id` in `5m` | **P1** | `RB-009` |

## 5. Revision History
| Version | Date | Author | Summary |
| :--- | :--- | :--- | :--- |
| 2.0 | 2026-12-12 | Member 5 | Structured logging, 9 Prometheus metrics, and 7 actionable alerts |
