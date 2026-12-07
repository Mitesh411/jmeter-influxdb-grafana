# Performance Testing Framework (JMeter + sitespeed.io → InfluxDB → Grafana + Jenkins)

A local, Docker Compose–based performance testing framework for **backend load testing** (Apache JMeter) and **frontend performance measurement** (sitespeed.io), with unified live dashboards in **Grafana**, request-level **failure traces**, **run-to-run comparison**, a static **HTML reports server**, and a **Jenkins** CI pipeline configured as code.

```
                         ┌─────────────────────┐
                         │  Jenkins CI (:8080) │  runs jmeter / sitespeed / both
                         └──────────┬──────────┘
                                    │ (or `docker compose run --rm ...`)
                 ┌──────────────────┴──────────────────┐
                 ▼                                     ▼
        ┌────────────────┐                    ┌────────────────┐
        │ JMeter 5.6.3   │                    │ sitespeed.io   │
        │ (backend load) │                    │ (frontend CWV) │
        └───────┬────────┘                    └───────┬────────┘
                │ metrics + failure traces            │ custom InfluxDB plugin
                │ (tagged with runId)                 │ (tagged with runId)
                └──────────────────┬──────────────────┘
                                   ▼
                         ┌───────────────────┐    InfluxQL    ┌──────────────────┐
                         │  InfluxDB 1.12.2  │ ◀───────────── │  Grafana 13.1.1  │ ◀── browser (:3000)
                         │      (:8086)      │                │  (5 dashboards)  │
                         └───────────────────┘                └──────────────────┘

        ./results/ ──▶ nginx reports server (:8081)  (JMeter HTML + sitespeed.io reports)
        demo-api   ──▶ local go-httpbin (:8090)      (target for api-demo.jmx)
```

## Components & Ports

All host ports are bound to `127.0.0.1` only.

| Service | Image / Version | Host URL | Credentials / Notes |
|---------|-----------------|----------|---------------------|
| **Grafana** | `grafana/grafana:13.1.1` | http://localhost:3000 | `admin` / `admin` · 5 provisioned dashboards |
| **Jenkins** | `jenkins/jenkins:2.580.2-lts-jdk21` | http://localhost:8080 | `admin` / `admin` · configured via JCasC (`jenkins/casc.yaml`) |
| **Reports** | `nginx:1.30.6-alpine` | http://localhost:8081 | Serves `./results/` read-only (JMeter & sitespeed.io HTML reports) |
| **InfluxDB** | `influxdb:1.12.2` | http://localhost:8086 | Database `jmeter` · auth disabled (local use) |
| **Demo API** | `mccutchen/go-httpbin:2.26.0` | http://localhost:8090 | Local REST API target for `api-demo.jmx` |
| **JMeter** | Apache JMeter `5.6.3` (Java 21) | *(on-demand container)* | Profile `test` · `docker compose run --rm jmeter` |
| **sitespeed.io** | `sitespeedio/sitespeed.io:42.10.0` | *(on-demand container)* | Profile `test` · `docker compose run --rm sitespeed` |

> **Why InfluxDB 1.12.2 (and not `influxdb:latest`)?**
> `influxdb:latest` points to InfluxDB 3. JMeter's built-in `InfluxdbBackendListenerClient`, the custom sitespeed.io plugin, and all Grafana InfluxQL queries target the InfluxDB 1.x `/write?db=jmeter` API and `INFLUXDB_DB=jmeter` auto-init variable. Keep InfluxDB pinned to 1.x.

## Repository Layout

```
.
├── docker-compose.yml                  # Full stack (5 always-on + 2 on-demand "test" profile services)
├── .env                                # Local defaults (credentials, DOCKER_GID, test parameters)
├── jmeter/
│   ├── Dockerfile                      # JMeter 5.6.3 (SHA-512 verified) + curl + run-test.sh
│   ├── run-test.sh                     # Wrapper: generates RUN_ID, records test_runs, runs JMeter, checks MAX_ERROR_PCT
│   └── test-plans/
│       ├── blazedemo.jmx               # Public website booking flow (https://blazedemo.com)
│       ├── api-demo.jmx                # Local REST API flow against demo-api (includes ~10% simulated errors)
│       └── lib/failure-trace.groovy    # JSR223 Listener writing failed request/response details to InfluxDB
├── sitespeed/
│   ├── run-sitespeed.sh                # Wrapper: resolves URLs/RUN_ID and invokes sitespeed.io with InfluxDB plugin
│   ├── plugins/influxdb/index.js       # Custom sitespeed.io plugin writing to `sitespeed` and `test_runs`
│   └── urls/blazedemo.txt              # Example URL list with page aliases
├── grafana/
│   ├── provisioning/
│   │   ├── datasources/influxdb.yml    # Auto-connects InfluxDB (`uid: influxdb-jmeter`)
│   │   └── dashboards/performance.yml  # Auto-loads dashboards into the "Performance" folder (30 s poll)
│   └── dashboards/
│       ├── performance-overview.json   # Home dashboard: all runs, status, links to dashboards & reports
│       ├── jmeter-dashboard.json       # Backend load test (JMeter)
│       ├── sitespeed-dashboard.json    # Frontend performance (sitespeed.io)
│       ├── run-comparison.json         # Side-by-side baseline vs. candidate comparison
│       └── request-trace.json          # Full request/response & trace id viewer for failed samples
├── jenkins/
│   ├── Dockerfile                      # Jenkins LTS + Docker CLI + pinned plugins
│   ├── plugins.txt                     # Pinned Jenkins plugin versions
│   ├── casc.yaml                       # Configuration as Code (admin user + `performance-test` job)
│   ├── Jenkinsfile                     # Parallel backend/frontend pipeline with error-rate gate & Grafana links
│   └── run-test-container.sh           # Launches sibling jmeter/sitespeed containers on `perf-net`
├── reports/
│   └── nginx.conf                      # Static directory-listing config for `./results`
└── results/                            # Gitignored runtime output: `jmeter/<RUN_ID>/` & `sitespeed/<RUN_ID>/`
```

---

## Quick Start (Under 15 Minutes)

### 0. Prerequisites

- Docker Desktop (Windows/macOS) or Docker Engine with Compose v2 (Linux):
  ```bash
  docker --version
  docker compose version
  ```
- Ports **3000**, **8080**, **8081**, **8086**, and **8090** available on `localhost`.
- **Linux only:** set `DOCKER_GID` in `.env` to the group ID owning `/var/run/docker.sock` so Jenkins can launch test containers:
  ```bash
  stat -c %g /var/run/docker.sock
  ```

### 1. Start the stack

```bash
docker compose up -d
```

This builds the Jenkins image on first start and launches `influxdb`, `grafana`, `reports`, `demo-api`, and `jenkins`. Verify all five containers are running (and `influxdb` is `healthy`):

```bash
docker compose ps
```

### 2. Run a backend load test (JMeter)

To run the local API demo plan (no internet needed, includes ~10% simulated 500/503 errors on checkout so you can test failure traces immediately):

```bash
# bash / zsh
TEST_PLAN=api-demo.jmx DURATION=30 docker compose run --rm jmeter
```
```powershell
# PowerShell
$env:TEST_PLAN="api-demo.jmx"; $env:DURATION=30; docker compose run --rm jmeter
```

Or run the default BlazeDemo website booking plan (`blazedemo.jmx`, 5 users, 120 s):

```bash
docker compose run --rm jmeter
```

> Keep `THREADS` low for `blazedemo.jmx` — `https://blazedemo.com` is a shared public demo site.

The first JMeter run builds the JMeter image (~1 minute). When it finishes, JMeter writes `results.jtl`, `jmeter.log`, and `html-report/index.html` to `results/jmeter/<RUN_ID>/`.

### 3. Run a frontend test (sitespeed.io)

```bash
docker compose run --rm sitespeed
```

By default this tests the URLs in `sitespeed/urls/blazedemo.txt` (3 iterations in Chrome, native connectivity) and writes the HTML report to `results/sitespeed/<RUN_ID>/index.html`.

Override with a custom URL list or inline URLs:

```bash
# bash / zsh
SITESPEED_URLS="https://blazedemo.com/" SITESPEED_ITERATIONS=2 docker compose run --rm sitespeed
```
```powershell
# PowerShell
$env:SITESPEED_URLS="https://blazedemo.com/"; $env:SITESPEED_ITERATIONS=2; docker compose run --rm sitespeed
```

### 4. View results in Grafana

1. Open **http://localhost:3000** and log in with **admin / admin**.
2. The home page is **Performance overview**, listing every backend and frontend run with status, metrics, and direct links to the detail dashboards and HTML reports.

---

## Core Concepts

### Run IDs & Unified Runs

Every test execution gets a `RUN_ID` (default: UTC timestamp `YYYYMMDD-HHMMSS`; Jenkins formats it as `YYYYMMDD-HHMMSS-b<BUILD_NUMBER>[-<RUN_LABEL>]`). Every metric in InfluxDB (`jmeter`, `failures`, `sitespeed`, `test_runs`) is tagged with `runId`, and HTML reports are stored under `results/<tool>/<RUN_ID>/`.

To link a local backend run and frontend run into a single combined run in Grafana, pass the same `RUN_ID` to both:

```bash
# bash / zsh
RUN_ID=release-1.4 TEST_PLAN=blazedemo.jmx DURATION=60 docker compose run --rm jmeter
RUN_ID=release-1.4 docker compose run --rm sitespeed
```
```powershell
# PowerShell
$env:RUN_ID="release-1.4"; $env:TEST_PLAN="blazedemo.jmx"; $env:DURATION=60; docker compose run --rm jmeter
$env:RUN_ID="release-1.4"; docker compose run --rm sitespeed
```

### Grafana Dashboards

All five dashboards are provisioned automatically in the **Performance** folder:

| Dashboard | UID | What it shows |
|-----------|-----|---------------|
| **Performance overview** *(Home)* | `perf-overview` | Registry of all JMeter and sitespeed.io runs (`test_runs`), pass/fail status, duration, and one-click links to detail dashboards, comparison, and HTML reports. |
| **Backend load test (JMeter)** | `jmeter-influxdb` | Live and historical throughput, active users, error rate, avg/p90/p95/p99 response times, per-transaction breakdown, network traffic, errors by status code, and drill-down links to failure traces. |
| **Frontend performance (sitespeed.io)** | `sitespeed-influxdb` | Core Web Vitals (TTFB, FCP, LCP, CLS, TBT), Visual Metrics (SpeedIndex, VisualComplete 85/95/99), transfer size & request counts by content type, long tasks, and Coach scores per page. |
| **Run comparison** | `run-comparison` | Overlays any **baseline** and **candidate** `runId` on a shared elapsed-time axis with Δ and Δ% per metric, per JMeter transaction, and per frontend page. |
| **Request trace** | `request-trace` | Full request/response inspection for any failed JMeter sample: URL, method, status, assertion failure message, timings, redirect chain, W3C `traceparent` trace id, headers, and bodies. |

### Failure Traces & W3C `traceparent`

Both example JMeter plans include:
- An **HTTP Header Manager** that attaches a fresh W3C `traceparent` header to every request (`00-<32-hex-trace-id>-<16-hex-span-id>-01`).
- A **JSR223 Listener** running `jmeter/test-plans/lib/failure-trace.groovy`.

Whenever a sample fails, the listener writes a point to the InfluxDB `failures` measurement containing the request/response headers and bodies, assertion messages, redirect chain, timings, and extracted `traceId`. Clicking a failure in the **Backend load test** dashboard opens the **Request trace** dashboard directly for that sample.

Optional JMeter properties (pass as extra args to `docker compose run --rm jmeter`):
- `-JfailureTrace.max=500` — cap traces per run to protect InfluxDB during error storms (default `500`).
- `-JfailureTrace.bodyChars=10000` — max characters kept per request/response body (default `10000`).

### Run Comparison

Open **Run comparison** (`http://localhost:3000/d/run-comparison`) or click **Compare in Grafana** from a Jenkins build description:
1. Select a **Baseline** and **Candidate** `runId` at the top.
2. Compare backend latency, throughput, error %, and frontend Core Web Vitals side-by-side — even if the two runs happened hours or days apart.

### Reports Server

The `reports` nginx container serves `./results/` read-only at **http://localhost:8081** with directory browsing enabled:
- JMeter HTML reports: `http://localhost:8081/jmeter/<RUN_ID>/html-report/index.html`
- sitespeed.io reports: `http://localhost:8081/sitespeed/<RUN_ID>/index.html`

---

## Running Tests via Jenkins

1. Open **http://localhost:8080** and log in with **admin / admin**.
2. Open the pre-configured **performance-test** job and click **Build with Parameters**.

| Parameter | Default | Description |
|-----------|---------|-------------|
| `TEST_TYPE` | `backend` | `backend` (JMeter), `frontend` (sitespeed.io), or `both` (runs in parallel under one `RUN_ID`; sitespeed waits `RAMPUP` seconds so frontend is measured under load) |
| `TEST_PLAN` | `blazedemo.jmx` | Plan file in `jmeter/test-plans/` (`blazedemo.jmx`, `api-demo.jmx`, ...) |
| `THREADS` | `5` | JMeter virtual users |
| `RAMPUP` | `10` | JMeter ramp-up time (seconds) |
| `DURATION` | `120` | JMeter test duration (seconds) |
| `TARGET_HOST` | *(empty)* | Override target host in the plan (empty = plan default) |
| `MAX_ERROR_PCT` | `5` | Mark the build **UNSTABLE** if JMeter error % exceeds this threshold |
| `SITESPEED_URLS` | `blazedemo.txt` | URL file in `sitespeed/urls/`, or space-separated URLs |
| `SITESPEED_ITERATIONS` | `3` | Page loads per URL |
| `RUN_LABEL` | *(empty)* | Optional suffix appended to `RUN_ID` (e.g., `release-1.4`) |

When a build finishes, its description includes direct links to **Compare in Grafana**, the **Backend / Frontend dashboards**, and the **HTML reports** on port `8081`. JMeter results are also archived as Jenkins build artifacts.

> **After editing `jenkins/casc.yaml` or `jenkins/Jenkinsfile`:** reload the configuration via **Manage Jenkins → Configuration as Code → Reload existing configuration**, or restart the container with `docker compose restart jenkins`.

---

## Configuration Reference

Settings default from `.env` and can be overridden per run via environment variables.

### Backend (JMeter)

| Variable | Default | Description |
|----------|---------|-------------|
| `TEST_PLAN` | `blazedemo.jmx` | File in `jmeter/test-plans/` |
| `THREADS` | `5` | Virtual users (`-Jthreads`) |
| `RAMPUP` | `10` | Ramp-up seconds (`-Jrampup`) |
| `DURATION` | `120` | Test duration seconds (`-Jduration`) |
| `TARGET_HOST` / `TARGET_PORT` / `TARGET_PROTOCOL` | *(plan default)* | Override target (`-Jhost`, `-Jport`, `-Jprotocol`) |
| `MAX_ERROR_PCT` | *(empty)* | Exit with code `2` (Jenkins `UNSTABLE`) if error % exceeds this |
| `RUN_ID` | UTC timestamp | Tag applied to all metrics and output folders |
| `APPLICATION` | plan basename | Application tag in InfluxDB / Grafana |
| `TEST_TITLE` | `<app> load test` | Annotation text |

### Frontend (sitespeed.io)

| Variable | Default | Description |
|----------|---------|-------------|
| `SITESPEED_URLS` | `blazedemo.txt` | File in `sitespeed/urls/` or space-separated `http(s)://` URLs |
| `SITESPEED_ITERATIONS` | `3` | Iterations per URL |
| `SITESPEED_BROWSER` | `chrome` | Browser (`chrome` or `firefox`) |
| `SITESPEED_CONNECTIVITY` | `native` | Network profile (`native`, `cable`, `4g`, `3g`, ...) |
| `RUN_ID` / `APPLICATION` / `TEST_TITLE` | auto | Same tagging behavior as JMeter |

### Adding Your Own Test Plan or URL List

- **JMeter:** place your `.jmx` file in `jmeter/test-plans/`. To integrate with all five dashboards, include:
  1. **Backend Listener** (`InfluxdbBackendListenerClient`) with `influxdbUrl=${__P(influxdb.url,http://localhost:8086/write?db=jmeter)}`, `application=${__P(application,my-app)}`, `measurement=jmeter`, `summaryOnly=false`, `percentiles=90;95;99`, `testTitle=${__P(testTitle,My load test)}`, and custom tag `TAG_runId=${__P(runId,adhoc)}`.
  2. **JSR223 Listener** (Groovy) with Script File set to `lib/failure-trace.groovy`.
  3. **HTTP Header Manager** setting `traceparent` if you want W3C trace IDs correlated in **Request trace**.
- **sitespeed.io:** add a `.txt` file in `sitespeed/urls/` with one `URL [optional_alias]` per line (see `sitespeed/urls/blazedemo.txt`), then run `SITESPEED_URLS=your-app.txt docker compose run --rm sitespeed`.

---

## Day-to-Day Commands

| Task | Command |
|------|---------|
| Start the stack | `docker compose up -d` |
| Run JMeter (default plan) | `docker compose run --rm jmeter` |
| Run JMeter against local demo API | `TEST_PLAN=api-demo.jmx docker compose run --rm jmeter` |
| Run sitespeed.io | `docker compose run --rm sitespeed` |
| Follow service logs | `docker compose logs -f influxdb grafana jenkins` |
| Reload Jenkins after `casc.yaml` / `Jenkinsfile` edit | `docker compose restart jenkins` |
| Rebuild JMeter or Jenkins image | `docker compose build jmeter` / `docker compose build jenkins` |
| Stop stack (keep data) | `docker compose down` |
| Stop stack and **delete all volumes** | `docker compose down -v` |
| Clear InfluxDB metrics only | `docker compose exec influxdb influx -execute "DROP DATABASE jmeter; CREATE DATABASE jmeter"` |
| Inspect InfluxDB measurements | `docker compose exec influxdb influx -database jmeter -execute "SHOW MEASUREMENTS"` |

---

## Troubleshooting

- **Jenkins fails with `permission denied` on `/var/run/docker.sock` (Linux):**
  Docker Desktop uses GID `0`, but Linux hosts typically use a `docker` group GID (e.g., `999`). Find it with `stat -c %g /var/run/docker.sock`, set `DOCKER_GID=<gid>` in `.env`, and recreate Jenkins with `docker compose up -d jenkins`.
- **Changes to `jenkins/casc.yaml` or `jenkins/Jenkinsfile` do not appear in Jenkins:**
  Jenkins loads `casc.yaml` (which embeds `Jenkinsfile`) at startup. Go to **Manage Jenkins → Configuration as Code → Reload existing configuration** or run `docker compose restart jenkins`.
- **Dashboards are empty or a run does not appear:**
  Check the time range (top right) and the **Application** / **Run** dropdowns. If a JMeter run has no data, inspect `results/jmeter/<RUN_ID>/jmeter.log` for `InfluxdbBackendListenerClient` or connection errors. For sitespeed.io, check the container output for `sitespeedio.plugin.influxdb` errors.
- **Edited dashboard JSON does not update immediately:**
  Grafana polls `grafana/dashboards/` every 30 seconds. Wait 30 s and refresh the browser.
- **`port is already allocated`:**
  Another service is using `3000`, `8080`, `8081`, `8086`, or `8090`. Stop it or remap the host-side port in `docker-compose.yml` (e.g., `"127.0.0.1:3001:3000"`).
- **`api-demo.jmx` shows ~10% errors:**
  Expected — step 04 (`Checkout`) calls `/status/200:0.9,500:0.05,503:0.05` on `demo-api` to generate sample failures for the **Request trace** dashboard.
- **High errors on `blazedemo.jmx`:**
  `https://blazedemo.com` is a shared public site and may throttle or be down. Lower `THREADS` or switch to `TEST_PLAN=api-demo.jmx`.
- **Resetting Grafana or Jenkins admin passwords:**
  `GRAFANA_ADMIN_PASSWORD` is only applied when `grafana-data` is created; run `docker compose down -v` and `docker compose up -d` to reinitialize volumes. For Jenkins, updating `JENKINS_ADMIN_PASSWORD` in `.env` and restarting applies via JCasC.

---

## Security Notes

This stack is designed for **local development and evaluation**:
- InfluxDB authentication is disabled.
- Grafana and Jenkins use default `admin` / `admin` credentials.
- Jenkins mounts `/var/run/docker.sock` to spawn sibling test containers (equivalent to root access on the host Docker engine).
- Failure traces store raw request/response headers and bodies in InfluxDB without redaction — do not run against environments using production credentials or personal data.

All ports are bound to `127.0.0.1`. Do not expose this stack to a shared network without enabling InfluxDB authentication, replacing default credentials, securing Docker access, and adding header/body redaction.
