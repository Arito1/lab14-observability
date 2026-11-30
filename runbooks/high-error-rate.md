# Runbook: HighErrorRate

**Alert:** `job:http_errors:ratio_rate1m > 0.02 and job:http_requests:rate1m > 0.5` for 1m
**Severity:** page

## What it means
More than 2 % of requests to `lab14-app` returned a 5xx status over the last minute, while the
service had real traffic (more than 0.5 req/s; with almost no traffic a single error would page).

## Impact
Users get errors (`503 database timeout` on `/api/orders`). Orders can't be listed.

## What to check, in this order
1. **Is it really the app, or is everything down?** If `AppDown` is firing, follow
   [app-down.md](app-down.md) instead — this alert is inhibited by it.
2. **Which route and which status?** Prometheus / Grafana "lab14 — RED":
   ```promql
   sum by (route, status) (rate(http_requests_total{job="lab14-app", status=~"5.."}[1m]))
   ```
3. **What do the failing requests say?** Grafana → Explore → Loki:
   ```logql
   {service="lab14-app"} | json | status >= 500
   sum by (status) (count_over_time({service="lab14-app"} | json [5m]))
   ```
   Take one `request_id` from an error line and follow it:
   `{service="lab14-app"} |= "<request_id>"` — you get the error message and the request summary.
4. **Was something changed?** Look for `chaos changed` in the logs, a new image or a new env:
   ```bash
   docker compose logs lab14-app | grep chaos
   docker compose ps lab14-app
   ```
5. **Downstream dependency?** `database timeout` = the database is slow or unreachable.

## How to fix
- A bad config / release → roll back (here: `curl -X POST "localhost:8000/chaos?error_rate=0"`,
  in Kubernetes: `kubectl rollout undo deploy/lab14-app`).
- A dependency is failing → fix or fail over the dependency; restart only if the app is stuck.
- Confirm: the 5xx panel goes back to 0 and the webhook prints `[RESOLVED] HighErrorRate`.

## Escalation
On-call backend engineer of the team → team lead if not resolved in 30 minutes →
the database owner if the logs point to `database timeout`.
