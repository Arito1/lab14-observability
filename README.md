# lab14-observability

Practice 14 — Observability: metrics, dashboards, alerts and logs. **Track B (Docker Compose).**

A small Flask app (`app/`) exposes RED metrics on `/metrics` and writes one JSON log line per
request with a `request_id`. Around it:

| Service        | What it does                                                    | URL                      |
|----------------|-----------------------------------------------------------------|--------------------------|
| `lab14-app`    | the app; break it with `POST /chaos?error_rate=..&slow_ms=..`   | http://localhost:8000    |
| `prometheus`   | scrapes the app, evaluates `monitoring/rules.yml`               | http://localhost:9090    |
| `alertmanager` | groups, inhibits, routes alerts to the webhook                  | http://localhost:9093    |
| `webhook`      | `monitoring/receiver.py`, a stand-in for Slack/Telegram         | `docker compose logs -f webhook` |
| `loki`         | stores logs, 7 days retention                                   | http://localhost:3100    |
| `alloy`        | ships every container's logs to Loki (`monitoring/config.alloy`)| http://localhost:12345   |
| `grafana`      | provisioned data sources + `dashboards/lab14.json`              | http://localhost:3000    |

## Run

```bash
echo "GRAFANA_PASSWORD=$(openssl rand -hex 12)" > .env   # .env is in .gitignore
docker compose up -d --build
docker compose ps                                       # 7 services, all Up
```

Traffic: `while true; do curl -s -o /dev/null localhost:8000/api/orders; sleep 0.1; done`

Check the rules: `docker run --rm -v "$PWD/monitoring:/m" --entrypoint promtool prom/prometheus:v3.16.0 check rules /m/rules.yml`

## Alerts

| Alert            | Condition                                   | Severity | Runbook |
|------------------|---------------------------------------------|----------|---------|
| `AppDown`        | `up == 0` or no target at all, for 30s      | page     | [app-down.md](runbooks/app-down.md) |
| `HighErrorRate`  | 5xx ratio > 2 % with > 0.5 req/s, for 1m    | page     | [high-error-rate.md](runbooks/high-error-rate.md) |
| `HighLatencyP95` | p95 > 0.5 s, for 1m                          | ticket   | [high-latency-p95.md](runbooks/high-latency-p95.md) |

`AppDown` inhibits the other two. Windows are 1m so alerts fire during class; production uses
`[5m]` and `for: 5m`.

## Clean up

```bash
docker compose down -v
```
