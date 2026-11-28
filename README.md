# Elevate Test Platform

A modular **backend software-testing platform**, grown out of the Elevate Load Tester (project 3C51).
You give it an API URL and pick *what you care about* (reliability, security basics, abuse protection,
API correctness, performance). The platform **selects the matching test modules, runs them safely,
stores the results and reports a verdict**. It is deployed on AWS as a microservice behind an API key.

---

## 1. Features

- **Criteria-driven testing**: users pick goals, not tests. A selector maps goals to modules and explains anything it skips.
- **Four test modules**: Error Handling, API Contract, Rate Limiting, and the original Load Tester wrapped as a module.
- **Plugin architecture**: a new module is one file with `@register`; no core changes.
- **Safety by design**: SSRF guard, ownership proof for intrusive tests, host allowlist, request budgets, API key, secrets never stored.
- **Reports**: JSON results via the API and a printable HTML report.
- **Original Load Tester kept**: analyze a target, generate edge cases or crawl pages, run async Locust load tests, split big tests across SQS workers, compare runs.
- **Deployable**: Docker image, 2+ EC2 instances behind a load balancer, shared Postgres, HTTPS via API Gateway, React frontend on Vercel.

## 2. Architecture

```
Browser (React on Vercel) ──HTTPS──► API Gateway (HTTP API, proxy)
Other services (API key) ──HTTPS──►        │
                                           ▼
                              Application Load Balancer  (health: /api/health)
                                           │
                    Auto Scaling Group: 2–3 EC2 (Ubuntu) in 2 AZs
                    each runs the Docker image (gunicorn + Flask)
                                           │
                       ┌───────────────────┴──────────────┐
                       ▼                                  ▼
               RDS Postgres (private,              Target APIs under test
               shared by all instances)            (only allowlisted hosts)
```

Request flow for a test: `POST /api/v2/runs` → validate → **selector** builds a plan → **executor** runs each
module in its own thread with a timeout → findings saved per module → client polls `GET /api/v2/runs/{id}`.

## 3. Repository layout

```
code/
  app.py                 Flask app: legacy Load Tester endpoints, registers the platform blueprint
  load_test_runner.py    Starts Locust jobs (local thread or SQS), splits large tests
  job_store.py           Load Tester job + job-group storage
  db.py                  Database adapter: SQLite (default) or PostgreSQL (DATABASE_URL)
  stats_aggregator.py    Merges Locust CSV stats from split jobs
  sqs_client.py / worker.py   Queue mode: SQS producer / worker that runs queued jobs
  analysis/              Target analysis (reachability, classification, path extraction)
  locust_tests/          Locust files used by the load runner
  testkit/               THE PLATFORM
    models.py            Status (pass/skipped/warn/fail/error, worst wins), Finding, TestResult, Target
    base.py              TestModule base class (id, title, criteria, requires, intrusive, cost, timeout_s)
    registry.py          @register and discover() over testkit.modules.*
    criteria.py          The 5 criteria ids and labels
    selector.py          build_plan(): match, skip with reasons, order cheap → intrusive → slow
    safety.py            check_url, Budget, SafeClient, ownership token helpers, allowed-host list
    executor.py          Runs a plan in the background, isolates crashes and hangs
    store.py             test_runs / test_results tables, stale-run cleanup
    ownership.py         Issue and verify ownership tokens, trusted-host list
    report.py            Printable HTML report (all content escaped)
    api.py               /api/v2 blueprint and API-key check
    modules/
      error_handling/    T9.x   api_contract/   T10.x   rate_limiting/   T11.x   load/   T12.x
  demo_target/           Deliberately buggy API to demonstrate findings
  tests/                 282 tests (T2–T15)
  frontend/              React + Vite UI
  Dockerfile  Dockerfile.worker  docker-compose.yml  nginx.conf  k8s/
```

## 4. Criteria and modules

| Criterion | Meaning |
|---|---|
| `reliability` | Handles bad input and failures without crashing |
| `security-basics` | Does not leak internals or accept hostile input |
| `abuse-protection` | Limits excessive or abusive traffic |
| `api-correctness` | Behaves the way its API description says |
| `performance` | Stays fast and stable under load |

| Module | Criteria | Needs | Intrusive |
|---|---|---|---|
| `error_handling` | reliability, security-basics, api-correctness | URL | no |
| `api_contract` | api-correctness | URL + OpenAPI URL | no |
| `rate_limiting` | abuse-protection, security-basics | URL + verified ownership | **yes** |
| `load` | performance, reliability | URL + verified ownership | **yes** (slow) |

**Error Handling (T9.1–T9.12)**: malformed JSON, wrong Content-Type, missing fields, wrong types, boundary values,
oversized body (413), unknown route/method (404/405), injection-style input, leaked internals (stack traces, paths),
consistent error shape, missing/invalid credentials, error speed. Never sends DELETE or PATCH.
Endpoints to probe come from `options.error_handling.endpoints`; without them, body-based checks are skipped.

**API Contract (T10.1–T10.8)**: OpenAPI validity (`openapi-spec-validator`), response schema validation (`jsonschema`),
reachability, declared status codes, content type, required headers, rejection of invalid requests, and
breaking-change diff against a baseline. Calls GET only by default; POST/PUT/PATCH need `allow_write_calls`; DELETE is never called.

**Rate Limiting (T11.1–T11.9)**: capped burst (default 100, ceiling 300) and checks for 429 behaviour, `Retry-After`,
rate-limit headers, documented limit, recovery after the window, sensitive endpoints, per-client isolation.

**Load (T12.0–T12.4)**: wraps the existing Locust runner. T12.0 target gate, T12.1 job completed, T12.2 error rate
(warn ≥ 1 %, fail ≥ 5 %), T12.3 p95 latency (warn ≥ 1 s, fail ≥ 3 s), T12.4 throughput. Limits: ≤ 1000 users,
spawn ≤ 20/s, ≤ 300 s. Thresholds are overridable in options.

Statuses are `pass`, `warn`, `fail`, `error`, `skipped`; the run **verdict is the worst one** (computed when read).

## 5. Safety model

| Control | What it does |
|---|---|
| SSRF guard (`check_url`) | Refuses loopback, private, link-local and cloud-metadata addresses and odd schemes. `TESTKIT_ALLOW_PRIVATE=true` is for local demos only |
| Allowed hosts | `TESTKIT_ALLOWED_HOSTS` limits the only hosts that may be called (`host` or `*.domain`), enforced on every redirect hop |
| Ownership proof | Intrusive modules run only if the target serves a token at `/.well-known/testkit-verify`, or the operator lists it in `TESTKIT_AUTO_VERIFY_HOSTS` |
| API key | If `TESTKIT_API_KEY` is set, every `/api/*` call except `/api/health` needs header `X-API-Key` (constant-time compare) |
| Budgets | `SafeClient` caps requests and wall-clock per module and re-checks every redirect |
| Isolation | Each module runs in its own thread with a timeout; crashes and hangs become `error` results |
| Secrets | Target bearer tokens are used in-memory only; scrubbed from results, never stored or returned |
| Limits | Max 3 active runs (HTTP 429), options body ≤ 20 KB, XSS-safe report |

Known limits: DNS rebinding is not fully pinned; the platform has one shared API key, not per-user accounts.

## 6. API reference (`/api/v2`)

All calls except `/api/health` need `X-API-Key` when the server has a key set.

| Method and path | Purpose |
|---|---|
| `GET /api/health` | Liveness (open) |
| `GET /criteria`, `GET /modules` | What can be tested |
| `POST /plan` | Dry run: modules selected and skipped (with reasons). Sends no traffic |
| `POST /runs` | Start a run → `202 {run_id, selected, skipped}` |
| `GET /runs`, `GET /runs/{id}` | List runs / run status and findings |
| `GET /runs/{id}/report.html` | Printable report |
| `POST /ownership/token`, `POST /ownership/verify` | Issue and check an ownership token |

Start a run:
```json
{
  "url": "https://target.example.com",
  "criteria": ["reliability", "api-correctness"],
  "openapi_url": "https://target.example.com/openapi.json",
  "auth_token": "optional bearer token for the target",
  "options": { "error_handling": { "endpoints": [
    { "method": "POST", "path": "/items", "body": { "name": "widget" } } ] } }
}
```
Poll until `status` is `done` or `failed`; then read `verdict` and `results[].findings[]`
(`check_id`, `title`, `status`, `detail`, `evidence`, `fix_hint`).
Errors: `400` validation (message says why), `401` bad key, `404` unknown run, `429` too many active runs.

## 7. Storage

`db.py` picks the database: **PostgreSQL when `DATABASE_URL` is set** (pooled connections, UTC, advisory lock so
instances never create tables at the same time), otherwise the SQLite file in `DB_PATH`.
Tables: `test_runs`, `test_results`, `testkit_ownership` (platform); `jobs`, `job_groups` (Load Tester).
Runs left unfinished by a stopped instance are marked `failed` after 30 minutes so they never block new runs.

## 8. Original Load Tester

Analyze a URL (reachability, classification), generate edge cases or crawl its pages, then run an async Locust test.
Tests above 50 users are split into child jobs; with `USE_SQS=true` they go to an SQS queue and `worker.py`
instances run them in parallel, and `stats_aggregator` merges the results. Results can be compared across runs.

## 9. Frontend (`code/frontend`, React + Vite)

- **Test Platform tab** (`TestPlatform.jsx`): target, OpenAPI URL, optional bearer token, criteria, per-module JSON options,
  plan preview with skip reasons, ownership panel, live results, printable report.
- **Load Tester tab** (`App.jsx`): the original UI.
- **`Shell.jsx`**: tabs plus the API-key box. **`config.js`**: reads `VITE_API_BASE` and adds `X-API-Key` to every backend call.
- **`ErrorBoundary.jsx`**: shows a message instead of a blank page; status polling retries and reports the real error.

## 10. Configuration

| Variable | Used by | Purpose |
|---|---|---|
| `DATABASE_URL` | backend | `postgresql://user:pass@host:5432/db`; unset → SQLite |
| `DB_PATH` | backend | SQLite file (default `load_tests.db`) |
| `DB_POOL_MAX` | backend | Postgres pool size (default 10) |
| `TESTKIT_API_KEY` | backend | Require `X-API-Key` on `/api/*` |
| `TESTKIT_ALLOWED_HOSTS` | backend | Only these hosts may be tested |
| `TESTKIT_AUTO_VERIFY_HOSTS` | backend | Hosts treated as ownership-verified |
| `TESTKIT_ALLOW_PRIVATE` | backend | Allow private addresses. **Local demos only, never in production** |
| `USE_SQS`, `SQS_QUEUE_URL`, `AWS_DEFAULT_REGION` | backend, worker | Queue mode |
| `VITE_API_BASE` | frontend (build time) | Backend base URL (HTTPS) |

## 11. Run locally

```bash
cd code
pip install -r requirements.txt
python -m pytest -q                       # 282 tests

python demo_target/app.py                 # terminal 1: buggy demo API on :8100
export TESTKIT_ALLOW_PRIVATE=true TESTKIT_AUTO_VERIFY_HOSTS=127.0.0.1:8100
python -c "import app; app.app.run(port=5000)"     # terminal 2 (PowerShell: $env:NAME="value")

cd frontend && echo VITE_API_BASE=http://127.0.0.1:5000 > .env.local
npm install && npm run dev                # terminal 3
```
Demo run: target `http://127.0.0.1:8100`, OpenAPI `http://127.0.0.1:8100/openapi.json`, tick all criteria, options:
```json
{ "error_handling": {"endpoints": [{"method": "GET", "path": "/leaky"}]},
  "rate_limiting": {"endpoint": {"method": "GET", "path": "/limited"}, "max_wait_s": 0},
  "load": {"users": 5, "spawn_rate": 5, "duration_seconds": 10, "path": "/unlimited"} }
```
Expected verdict **FAIL** (intended): traceback leak on `/leaky`, schema violation on `/spec-lies`, missing rate-limit headers.

## 12. Docker

`Dockerfile` (python:3.12-slim, gunicorn, one worker with 8 threads, health check on `/api/health`).
`docker-compose.yml` runs Postgres, **2 API replicas** and an nginx round-robin proxy on port 5000:
```bash
docker compose up --build -d && docker compose ps
```

## 13. AWS deployment (region eu-north-1)

| Piece | Details |
|---|---|
| ECR | `elevate-test-platform` image repository |
| RDS | Postgres 16 `elevate-db`, private, only reachable from the app security group |
| SSM Parameter Store | `/elevate/DATABASE_URL`, `/elevate/API_KEY` (SecureString), `/elevate/ALLOWED_HOSTS` |
| IAM role | `elevate-ec2-role`: ECR read-only, SSM read-only, SSM core |
| Security groups | `alb-sg` (80 from anywhere) → `app-sg` (5000 from ALB) → `rds-sg` (5432 from app) |
| Launch Template | `elevate-lt`: Ubuntu 24.04, t3.medium, user-data installs Docker, reads the parameters, pulls and runs the image |
| Target group + ALB | `elevate-tg` (HTTP 5000, health `/api/health`) behind `elevate-alb` |
| Auto Scaling Group | `elevate-asg`: min 2, desired 2, max 3, two AZs, ELB health checks, auto-replaces dead instances |
| HTTPS | API Gateway HTTP API `elevate-api`, route `ANY /{proxy+}` proxied to the ALB (CloudFront was unavailable on the new account) |
| Frontend | Vercel, with `VITE_API_BASE` set to the API Gateway URL (redeploy after changing it) |

### Operations
- **Change allowed hosts or the API key**: edit the parameter, then replace instances **one at a time**
  (terminate one, wait for 2 healthy targets, terminate the next). Instances read parameters only at boot, and a
  refresh with "skip matching" will not replace them.
- **Deploy a new image**: build, tag, push to ECR, then replace instances the same way.
- **Check health**: `curl <API_GATEWAY_URL>/api/health`; target group `elevate-tg` should show 2 healthy.
- **Save cost when idle**: set the ASG desired capacity to 0 and stop RDS; reverse it ~10 minutes before a demo.
- **Security hygiene**: no root access keys, never set `TESTKIT_ALLOW_PRIVATE` in AWS, share the API key privately.

## 14. Tests

282 tests across T2 (analysis), T3 (dispatch/splitting), T4 (core), T5 (demo target), T6 (selector), T7 (safety),
T8 (executor/store), T9–T12 (modules), T13 (API), T14 (database, stale-run cleanup), T15 (API key, allowed hosts).
They verified on SQLite and on a real Postgres.

## 15. Design decisions (interview notes)

- **Plugin registry + selector** keeps the core closed and modules open; selection is explainable (every skip has a reason).
- **Worst-wins verdict computed on read** avoids stale stored verdicts.
- **Thread-per-module with timeout** isolates hangs and crashes; failures become findings, not outages.
- **Ownership proof for intrusive tests** prevents the platform being used as an attack tool.
- **Database adapter** let SQLite tests and Postgres production share one code path.
- **Stateless instances + shared Postgres** make horizontal scaling and failover straightforward.
