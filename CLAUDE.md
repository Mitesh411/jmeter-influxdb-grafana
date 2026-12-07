# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## What this is

A Docker Compose performance testing stack combining backend load testing (**JMeter 5.6.3**) and frontend performance measurement (**sitespeed.io 42.10.0**), storing all metrics and failure traces in **InfluxDB 1.x** (`jmeter` database) and visualizing them across 5 provisioned **Grafana 13** dashboards. **Jenkins LTS** (configured via JCasC) orchestrates backend, frontend, or parallel runs under a shared `runId`, **nginx** (`reports`) serves `./results/` HTML reports, and **demo-api** (`go-httpbin`) provides a local REST target for `api-demo.jmx`.

There is no application build pipeline; the source of truth is `docker-compose.yml`, `.env`, wrapper scripts, JMeter `.jmx` plans + Groovy listener, the custom sitespeed.io InfluxDB plugin, Grafana provisioning + dashboard JSON, and Jenkins JCasC / `Jenkinsfile`. `README.md` is the user-facing guide — keep it in sync when behavior changes.

## Commands

```bash
docker compose up -d                                      # influxdb, grafana, reports, demo-api, jenkins
docker compose run --rm jmeter                            # build (first time) and run default plan (blazedemo.jmx)
TEST_PLAN=api-demo.jmx DURATION=20 docker compose run --rm jmeter   # fast local API smoke run (hits demo-api)
docker compose run --rm sitespeed                         # run frontend test (sitespeed/urls/blazedemo.txt)
RUN_ID=smoke-1 DURATION=20 docker compose run --rm jmeter # tag a run with an explicit runId
docker compose build jmeter                               # rebuild JMeter image after Dockerfile/run-test.sh changes
docker compose build jenkins                              # rebuild Jenkins image after Dockerfile/plugins.txt changes
docker compose restart jenkins                            # reload casc.yaml / Jenkinsfile changes
docker compose config -q                                  # validate compose file
docker compose down -v                                    # stop and wipe influxdb/grafana/jenkins volumes
```

On PowerShell, set overrides with `$env:DURATION=20; docker compose run --rm jmeter`.

There are no automated unit tests yet. Verify changes by running a short test and querying InfluxDB / Grafana:

```bash
# Raw data in InfluxDB (auth disabled; bound to 127.0.0.1:8086)
curl -s -G http://localhost:8086/query --data-urlencode db=jmeter --data-urlencode 'q=SHOW MEASUREMENTS'
curl -s -G http://localhost:8086/query --data-urlencode db=jmeter --data-urlencode 'q=SELECT * FROM test_runs ORDER BY time DESC LIMIT 5'
curl -s -G http://localhost:8086/query --data-urlencode db=jmeter --data-urlencode 'q=SELECT * FROM failures ORDER BY time DESC LIMIT 5'
curl -s -G http://localhost:8086/query --data-urlencode db=jmeter --data-urlencode 'q=SELECT * FROM sitespeed ORDER BY time DESC LIMIT 5'

# Grafana datasource health and ad-hoc InfluxQL query (admin/admin)
curl -s http://admin:admin@localhost:3000/api/datasources/uid/influxdb-jmeter/health
curl -s -X POST http://admin:admin@localhost:3000/api/ds/query -H 'Content-Type: application/json' -d '{"from":"now-1h","to":"now","queries":[{"refId":"A","datasource":{"uid":"influxdb-jmeter"},"rawQuery":true,"resultFormat":"table","intervalMs":5000,"query":"<InfluxQL>"}]}'
```

When testing InfluxQL by hand from PowerShell, use `curl` as above rather than `influx -execute` — PowerShell quoting breaks double-quoted field names like `"pct95.0"`.

## How the pieces connect

- **Parameter flow (JMeter):** `.env` → `docker-compose.yml` (`jmeter` service `environment:`) → `jmeter/run-test.sh` wrapper → JMeter `-J` properties → `${__P(name,default)}` in `.jmx`.
  - Always passed by `run-test.sh`: `influxdb.url`, `runId`, `application`, `testTitle`.
  - Passed when non-empty: `threads`, `rampup`, `duration`, `host` (from `TARGET_HOST`), `port` (from `TARGET_PORT`), `protocol` (from `TARGET_PROTOCOL`).
  - Extra CLI arguments after `docker compose run --rm jmeter` are forwarded to `jmeter` unchanged (e.g., `-JfailureTrace.max=100`).
  - The `.jmx` defaults point at `http://localhost:8086/write?db=jmeter`, so plans opened in a local JMeter GUI still reach Dockerized InfluxDB. To add a new tunable, update `.env`, `docker-compose.yml`, `jmeter/run-test.sh`, `jenkins/casc.yaml` / `jenkins/run-test-container.sh` (if CI-exposed), and the `.jmx`.
- **Parameter flow (sitespeed.io):** `.env` → `docker-compose.yml` (`sitespeed` service `environment:`) → `sitespeed/run-sitespeed.sh` → CLI flags (`-n`, `-b`, `--browsertime.connectivity.profile`) + exported env vars (`RUN_ID`, `APPLICATION`, `TEST_TITLE`, `INFLUXDB_URL`, `INFLUXDB_DB`) read by `sitespeed/plugins/influxdb/index.js`.
- **Jenkins sibling containers:** `jenkins/casc.yaml` defines the `performance-test` pipeline job (loading `jenkins/Jenkinsfile` at boot/reload). The pipeline invokes `jenkins/run-test-container.sh jmeter|sitespeed`, which inspects Jenkins' own `/project` and `/results` host bind mounts via `docker inspect` and launches sibling containers on the fixed `perf-net` network. Test containers never receive `/var/run/docker.sock`. On Linux, `DOCKER_GID` in `.env` must match the host's `/var/run/docker.sock` GID.
- **Exit code contract:** `jmeter/run-test.sh` exits `0` (passed), `2` (`errorPct > MAX_ERROR_PCT`, Jenkins marks build `UNSTABLE`), or `1` (tool error / missing `statistics.json`, Jenkins marks build `FAILURE`).
- **InfluxDB must stay 1.x.** JMeter's core listener, `failure-trace.groovy`, `run-test.sh`, and the sitespeed.io plugin all write to `/write?db=jmeter`. `influxdb:latest` is InfluxDB 3 and will break the stack. `INFLUXDB_DB` only initializes the database when `influxdb-data` is empty.
- **Grafana provisioning:**
  - Datasource has fixed uid `influxdb-jmeter`, InfluxQL, `dbName: jmeter`, `timeInterval: 5s`.
  - Dashboards load from `grafana/dashboards/` (mounted at `/var/lib/grafana/dashboards`) into the `Performance` folder, polled every 30 s. `performance-overview.json` is set as the default home dashboard via `GF_DASHBOARDS_DEFAULT_HOME_DASHBOARD_PATH`.
  - Dashboard JSONs never hard-code the datasource uid — every panel/target uses `{"type":"influxdb","uid":"${DS}"}` backed by the `DS` datasource template variable. Keep this pattern.
- **Read-only mounts & results layout:** `jmeter/test-plans` (`/tests`), `sitespeed` (`/sitespeed`), and `.` in Jenkins (`/project`) are mounted read-only. All outputs go under `/results` (`./results`, gitignored): `results/jmeter/<RUN_ID>/` and `results/sitespeed/<RUN_ID>/`, served read-only by `reports` (nginx on `:8081`). `run-test.sh` sets `-Jjmeter.reportgenerator.temp_dir=/tmp/jmeter-report` so JMeter never tries to write temp files into `/tests`.

## InfluxDB schema (database `jmeter`)

All measurements share `application` and `runId` tags so Grafana can filter and compare unified runs.

### `jmeter` (written by JMeter `InfluxdbBackendListenerClient`, every 5 s)
- **Tags:** `application`, `runId` (via `TAG_runId`), `transaction`, `statut` (`ok`/`ko`/`all`). Error rows add `responseCode` and `responseMessage`.
- **Totals (`transaction='all'`, `statut='all'`):** `count`, `countError`, `hit`, `avg`, `min`, `max`, `pct90.0`, `pct95.0`, `pct99.0`, `rb`, `sb`.
- **Per-sampler (`transaction=<sampler>`):** has **no `countError`** — compute per-transaction errors from `sum("count")` with `statut='ko'` (rows only exist once a failure occurs).
- **Threads (`transaction='internal'`):** `minAT`, `maxAT`, `meanAT`, `startedT`, `endedT`.
- **Windowing caveat:** `count` is per 5 s interval; `avg`/`min`/`max`/`pctX` come from JMeter's sliding window, so dashboard percentiles are `mean()` approximations. Rates use `sum("count") / ($__interval_ms / 1000)` with `GROUP BY time($__interval)` and panel `"interval": "5s"`.

### `events` (written by JMeter `InfluxdbBackendListenerClient`)
- **Tag:** `title=ApacheJMeter`; **Field:** `text` (`"<testTitle> started/ended"`). Used for Grafana annotations.

### `test_runs` (run registry, written by `jmeter/run-test.sh` and `sitespeed/plugins/influxdb/index.js`)
- **Tags:** `tool` (`jmeter` | `sitespeed`), `application`, `runId`.
- **Common fields:** `status` (`running` | `passed` | `failed` | `error`), `title`, `report` (relative path under `:8081`), `endTime` (ms epoch; initially estimated, updated at completion to `endMs + 30000`), `durationSec`.
- **JMeter-specific fields:** `testPlan`, `threads`, `samples`, `errorPct`.
- **sitespeed-specific fields:** `iterations`, `pages`, `errors`.
- **Write convention:** Both writers write a start point at `startMs` and update it at completion using the **same `startMs` timestamp** so InfluxDB merges the point. All numeric fields are written as floats (no `i` suffix) to avoid InfluxDB field-type conflicts between shell and JS writers.

### `failures` (written by `jmeter/test-plans/lib/failure-trace.groovy`)
- **Tags:** `application`, `runId`, `transaction`, `responseCode`.
- **String fields:** `sampleId` (`<runId>-<n>`), `method`, `url`, `responseMessage`, `failureMessage`, `requestHeaders`, `requestData`, `responseHeaders`, `responseBody`, `redirects`, `threadName`, `traceId` (extracted from W3C `traceparent` header).
- **Integer fields (`i` suffix):** `elapsed`, `latency`, `connect`, `receivedBytes`, `sentBytes`.
- **Timestamp & limits:** Nanosecond timestamp `r.getTimeStamp() * 1_000_000L + n` keeps same-millisecond failures distinct. Capped by `failureTrace.max` (default `500`) and `failureTrace.bodyChars` (default `10000`).

### `sitespeed` (written by `sitespeed/plugins/influxdb/index.js`)
- **Tags:** `application`, `runId`, `page` (alias from URL file or `host + pathname`), `browser`, `connectivity`.
- **Fields:**
  - From `browsertime.run`: `ttfb`, `firstContentfulPaint`, `largestContentfulPaint`, `cumulativeLayoutShift`, `totalBlockingTime`, `firstPaint`, `domContentLoaded`, `pageLoadTime`, `backEndTime`, `frontEndTime`, `fullyLoaded`, `speedIndex`, `firstVisualChange`, `lastVisualChange`, `visualComplete85`, `visualComplete95`, `visualComplete99`, `longTasks`, `longTasksDuration`, `domElements`, `cpuBenchmark`, `mainDocumentStatus`, `errors`, `errorMessages`.
  - From `pagexray.run`: `transferSize`, `contentSize`, `requests`, `domains`, `thirdPartyRequests`, `thirdPartyTransferSize`, `htmlTransferSize`, `cssTransferSize`, `javascriptTransferSize`, `imageTransferSize`, `fontTransferSize`.
  - From `coach.run`: `coachScore`, `coachPerformance`, `coachPrivacy`, `coachBestPractice`.
  - Metadata on every write: `iteration`, `url`, `report`.
- **Timestamp:** All three message types for a `(url, iteration)` share `navigationStartTime` (ms), so InfluxDB merges them into one point per page load.

## Conventions

- **Pin all image and plugin versions:** `influxdb:1.12.2`, `grafana/grafana:13.1.1`, `nginx:1.30.6-alpine`, `mccutchen/go-httpbin:2.26.0`, `jenkins/jenkins:2.580.2-lts-jdk21`, `docker:29.9.2-cli`, `sitespeedio/sitespeed.io:42.10.0`, JMeter `5.6.3` (with SHA-512 verification in `jmeter/Dockerfile`), and `jenkins/plugins.txt`. When bumping JMeter, update `JMETER_VERSION`, `JMETER_SHA512`, and the `JMETER_IMAGE` tag in `docker-compose.yml`.
- **Local-only security posture:** All ports are bound to `127.0.0.1`, InfluxDB auth is off, Grafana/Jenkins use `admin/admin`, and Jenkins mounts `/var/run/docker.sock`.
- **Example plans:** `blazedemo.jmx` targets public `https://blazedemo.com` — keep default load low (5 users, 1–3 s think time). `api-demo.jmx` targets local `demo-api:8080` and intentionally hits `/status/200:0.9,500:0.05,503:0.05` so failure traces are exercised on every run.
