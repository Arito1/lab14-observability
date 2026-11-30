# Runbook: HighLatencyP95

**Alert:** `job:http_request_duration_seconds:p95_1m > 0.5` for 1m
**Severity:** ticket (slow, but working — handle in working hours)

## What it means
5 % of requests take longer than 500 ms. The service answers, but users wait.

## What to check
1. Which route is slow: Grafana "lab14 — RED" → panel "p95 by route".
2. Slow requests in the logs:
   `{service="lab14-app"} | json | duration_ms > 500 | line_format "{{.duration_ms}}ms {{.path}} {{.request_id}}"`
3. Was something changed (`chaos changed`, a release, a slow dependency)?

## How to fix
Roll back the change / fix the slow dependency (here: `curl -X POST "localhost:8000/chaos?slow_ms=0"`).

## Escalation
A ticket for the owning team; escalate as a page only if errors appear too (`HighErrorRate`).
