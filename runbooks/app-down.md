# Runbook: AppDown

**Alert:** `up{job="lab14-app"} == 0 or absent(up{job="lab14-app"})` for 30s
**Severity:** page

## What it means
Prometheus can't scrape `lab14-app` (`up == 0`) or there are no targets at all
(`absent(...)` — e.g. the container is stopped or the Deployment is scaled to 0).
While this fires, `HighErrorRate` and `HighLatencyP95` are inhibited — they are symptoms.

## Impact
The service is fully unavailable: every request fails. Highest priority.

## What to check, in this order
1. **Is the target there?** Prometheus → Status → Target health, job `lab14-app`; the error
   column shows why the scrape fails (connection refused, timeout, DNS).
   ```promql
   up{job="lab14-app"}
   ```
2. **Is the container running?**
   ```bash
   docker compose ps lab14-app          # Up / Exited / Restarting
   docker compose logs --tail=50 lab14-app
   ```
   Kubernetes: `kubectl -n lab14 get deploy,pods` and `kubectl -n lab14 describe pod <pod>`
   (replicas 0? CrashLoopBackOff? OOMKilled? readiness failing?).
3. **Does it answer by hand?**
   ```bash
   curl -s localhost:8000/healthz
   curl -s localhost:8000/metrics | head
   ```
4. **The last logs before it died:** Loki `{service="lab14-app"}` — look for a traceback
   (`| __error__!=""` shows lines that are not JSON).

## How to fix
- Stopped / scaled to 0 → `docker compose start lab14-app`
  (Kubernetes: `kubectl -n lab14 scale deploy/lab14-app --replicas=2`).
- Crashing after a release → roll back to the previous image.
- Out of memory → raise the limit, then find the leak.
- Confirm: target UP, `[RESOLVED] AppDown` in the webhook output.

## Escalation
On-call backend engineer immediately → team lead after 15 minutes →
platform / infrastructure team if the host, Docker or the cluster is the problem.
