# Restore Live Monitoring Signals

ServiceWatch API responds, but its metrics do not reach Prometheus and its supplied query selects a nonexistent metric. Restore live visibility, then interpret a small supplied incident dataset and propose a useful alert.

**Starter repository:** https://github.com/kalviumcommunity/servicewatch-metrics-repair  
**Allowed edits:** prometheus.yml: target port only; query.txt: metric name only; alert-review.md: two answer lines. Preserve app, traffic generator, monitor helper, ports and supplied signals.

## Prerequisites and startup

Use Python 3.10+ on host, Git, Docker Engine/Desktop and Compose v2 (supports --no-log-prefix). Linux/macOS or prepared WSL. No pip packages, jq, paid tools, registry credentials or cloud account required. Docker Desktop subject to its license; free Linux Docker Engine sufficient.

Clone supplied repo (fork optional), enter directory and reserve host port 18093 plus 19093. Build and start:

```sh
docker pull python:3.12-slim
docker pull prom/prometheus:v3.5.0
docker compose config --quiet
docker compose build
mkdir -p evidence
docker compose up -d
```

Wait up to 15 seconds for listeners/probes/scrapes before diagnosing. Initial task faults are intentional, not setup failures. Commands run from repo root. Host evidence/ is ignored. Use a fresh exercise stack with no unrelated traffic. Do not edit helpers to force checks to pass.

## Task 1: Repair metrics collection

Show API /metrics response while Prometheus reports servicewatch target down. Diagnose mismatch from scrape URL/error and provided internal API port 8080. Correct scrape target port only. Recreate Prometheus and show target up after at least one scrape. Do not change app ports or metrics path.

```sh
python3 http_get.py http://localhost:18093/metrics
python3 monitor.py target
# After target repair:
docker compose up -d --force-recreate prometheus
# Wait up to 15 seconds for discovery/scraping, then:
python3 monitor.py target
```


## Task 2: Repair and verify metric query

Execute supplied query to show empty result despite target up. Compare exposed metric names; correct query.txt. Wait for a scrape and record counter value, run traffic.py ONCE (five requests), wait for next scrape and query again. Show same uninterrupted API counter increases by exactly five; do not rebuild/recreate API between samples. Empty/stale result means wait and retry, not fabricate values.

```sh
python3 monitor.py query
# After query.txt repair; wait at least 3 seconds before each sample:
python3 monitor.py query
python3 traffic.py
# Wait at least 3 seconds for scrape:
python3 monitor.py query
```


## Task 3: Interpret signals and propose alert

signals.csv contains SUPPLIED SIMULATED equal one-minute windows, not live data. Complete alert-review.md: (1) calculate baseline and all three incident error percentages (failed/requests*100), identify sustained anomaly using values; (2) propose error-percentage threshold, duration, severity and one owning on-call role, explaining why a one-off failure should not page. A justified policy is accepted; no exact threshold answer required. No alert implementation or wait-to-fire required.

```sh
python3 -c "from pathlib import Path; print(Path('signals.csv').read_text())"
# Fill two short answer lines in alert-review.md.
```


## Cleanup

```sh
docker compose down
```

Remove only resources created for this exercise. Preserve supplied fixtures and helpers; do not bypass checks or fabricate results.
