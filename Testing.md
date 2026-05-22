# Testing

## Overview

```
                       ▲ broader
                       │
   ┌───────────────────┴───────────────────┐
   │     Load / benchmark (Docker)         │   e2e/load-test.mjs, e2e/benchmark.mjs
   ├──────────────────────────────────────┤
   │     Full E2E (Docker + Playwright)    │   e2e/workflow-e2e.mjs
   ├──────────────────────────────────────┤
   │     Postgres integration              │   scheduler/app/internal/storage/postgres
   ├──────────────────────────────────────┤
   │     HTTP handler smoke                │   scheduler/app/internal/server
   ├──────────────────────────────────────┤
   │     Scheduler unit tests              │   scheduler/app/internal/scheduler
   │     Frontend unit tests               │   frontend/src/lib/__tests__
   └───────────────────────────────────────┘
                       │
                       ▼ narrower
```

The CI pipeline
([.github/workflows/ci.yml](https://github.com/oktaahmet/CMPE492/blob/main/.github/workflows/ci.yml))
runs the first four layers on every PR and every push to `main` /
`master`.

---

## 1. Scheduler unit & workflow integration tests

From `scheduler/app`:

```bash
go test ./internal/scheduler
```

Covers scheduler behaviour:

- assignment fanout and TTL expiry (`engine_assignment_test.go`)
- result validation and consensus tie-breaking (`engine_submit_test.go`)
- `collect_all` aggregation
- payment state transitions (`engine_payment_test.go`)
- workflow validation and DAG ordering (`workflow_test.go`)
- `shard_count` expansion: child id naming, inherited `depends_on`,
  injected `shard_index`

The same `go test` invocation also runs the in-process workflow ↔ engine
integration test in `workflow_engine_integration_test.go`
(`TestWorkflowManagerAndEngineProgressBrowserWorkflow`). It loads a
3-node DAG and walks `produce → sample → reduce` through `consensus`
replication, `collect_all` aggregation, dependency hand-off, and payment
event creation.

## 2. Backend HTTP handler smoke

From `scheduler/app`:

```bash
go test ./internal/server
```

Uses `httptest`, in-memory scheduler state, and fake store interfaces
to exercise HTTP handlers without Docker or Postgres. Coverage:

- worker registration
- job pull
- result submission validation
- stats and health endpoints
- auth challenge verification (signed wallet message → JWT)

## 3. Frontend unit tests

From `frontend`:

```bash
npm test
```

Vitest covers worker-side dependency context building and the chunked
loader:

- no-dependency jobs
- artifact descriptor mapping
- missing upstream outputs
- small inline dependency fetches
- chunked string, array, and JSON dependency reassembly
- corrupt chunk streams and invalid chunked JSON failures
- worker-loop state transitions (start/stop/auth expiry)

## 4. Postgres integration

Bring up a disposable Postgres, run the integration tests, then tear it
down:

```bash
docker run -d --rm --name x402-test-pg -p 5432:5432 \
  -e POSTGRES_PASSWORD=postgres postgres:15-alpine

cd scheduler/app
TEST_DATABASE_URL=postgres://postgres:postgres@127.0.0.1:5432/postgres?sslmode=disable \
  go test ./internal/storage/postgres ./internal/server \
    -run 'Integration|AdminWorkflowUploadActivateDelete' -count=1 -v

docker rm -f x402-test-pg
```

Coverage:

- store CRUD round-trips against a real Postgres
- migrations applied on a fresh DB
- admin workflow upload → activate → delete lifecycle, including:
  - file write to `workflows/uploaded/<workflow-id>/`
  - WASM / native compile via `em++` and `g++`
  - workflow state persistence in Postgres
  - rollback on compile failure

## 5. End-to-end (Docker + Playwright)

E2E runs against the Docker stack because it needs the API server,
frontend, Postgres, compiled workflow artifacts, and browser workers.

```bash
docker compose -f docker-compose.yml -f docker-compose.e2e.yml up --build -d

cd e2e
npm install
npm run playwright:install
npm run workflow
```

`npm run workflow` resolves to:

```
node ./workflow-e2e.mjs
  --workflow-id wf-mini-text-consensus
  --reset-workflow
  --worker-count 4
  --require-worker-progress
  --expect-new-finalized 2
  --expect-workflow-complete
  --min-finalized-jobs 2
  --expect-payments
  --timeout-ms 120000
  --worker-timeout-ms 120000
```

The script:

1. Reads `ADMIN_API_TOKEN` from `.env` if not exported.
2. Polls `/healthz` until ready.
3. `POST /api/admin/workflows/activate` with `reset_state: true`.
4. Opens 4 Chromium pages at `?auto_worker=1`.
5. Polls `/api/runtime` until every node is `completed`.
6. Asserts `/api/payments` lists at least one event per opened worker.

Smaller smoke variants:

```bash
npm run smoke -- --headed
npm run smoke -- --skip-auto-worker
npm run smoke -- --require-worker-progress
```

The `docker-compose.e2e.yml` override boots
[`workflows/mini-text-consensus`](https://github.com/oktaahmet/CMPE492/tree/main/scheduler/app/workflows/mini-text-consensus)
automatically and sets `WORKER_AUTH_DISABLED=1` so auto-worker tabs can
connect without signing.

Keep this layer small — most regressions should be caught by the fast
Go tests before reaching browser / Postgres E2E.

## 6. Benchmark

```bash
docker compose -f docker-compose.yml -f docker-compose.benchmark.yml up --build -d

cd e2e
node ./benchmark.mjs              # full run
node ./benchmark.mjs --headed     # show the browsers
node ./benchmark.mjs --skip-fault # skip the fault-tolerance scenario
```

The benchmark override boots
[`workflows/monte-carlo-pi`](https://github.com/oktaahmet/CMPE492/tree/main/scheduler/app/workflows/monte-carlo-pi)
and sets `ASSIGNMENT_TTL_SECONDS=15` so the fault scenario finishes in
seconds.

Three scenarios against `wf-monte-carlo-pi`:

1. **Sequential** — 1 worker handles all 3 simulation shards
   back-to-back. Establishes the per-shard baseline cost.
2. **Parallel** — 3 workers run all 3 shards simultaneously. Measures
   the parallel speedup.
3. **Fault-tolerant** — 3 workers start; one is killed mid-job; the
   scheduler reassigns its assignment after the 15 s TTL; the workflow
   still completes.


## 7. Load test

```bash
docker compose -f docker-compose.yml -f docker-compose.e2e.yml up --build -d

cd e2e
node ./load-test.mjs --worker-counts 1,2,4,8 --workflow-id wf-monte-carlo-pi
```

Convenience preset:

```bash
npm run load-synthetic-500
# expands to:
# node ./load-test.mjs --workflow-id wf-synthetic-load-500 --worker-counts 500
#   --api-workers --synthetic-delay-ms 5000 --synthetic-payload-bytes 8192
#   --poll-ms 250 --sla-ms 10000 --timeout-ms 120000
```

Flag reference:

| Flag                              | Default               | Purpose                                                              |
| --------------------------------- | --------------------- | -------------------------------------------------------------------- |
| `--workflow-id <id>`              | `wf-monte-carlo-pi`   | Target workflow                                                      |
| `--worker-counts <csv>`           | `1,2,3,4`             | Worker counts to sweep                                               |
| `--max-workers <N>`               | —                     | Shorthand: sweep `1..N`                                              |
| `--api-workers`                   | off                   | Replace browser workers with raw HTTP clients (much faster startup)  |
| `--synthetic-delay-ms <ms>`       | `5000`                | Simulated per-job compute delay (for `wf-synthetic-load-500`)        |
| `--synthetic-payload-bytes <n>`   | `8192`                | Simulated result payload size                                        |
| `--poll-ms <ms>`                  | `500`                 | `/api/runtime` poll cadence                                          |
| `--sla-ms <ms>`                   | `0`                   | Fail the run if any latency exceeds this                             |
| `--timeout-ms <ms>`               | `480000`              | Per-trial wall-clock cap                                             |
| `--trial-gap-ms <ms>`             | `2000`                | Cool-down between trials                                             |
| `--stagger-ms <ms>`               | `150`                 | Delay between worker startups                                        |
| `--headed` / `--headless`         | headless              | Browser visibility                                                   |
| `--admin-token <token>`           | from `.env`           | Admin token override                                                 |

Outputs a per-trial table: workers, wall-clock, register p50/p95, pull
p50/p95, result p50/p95, jobs/sec, and SLA pass/fail.

`--api-workers` mode bypasses the browser entirely and goes straight to
`/api/pull` + `/api/result` — useful when isolating scheduler behaviour
from browser / WASM overhead.

## 9. Continuous integration

CI runs on every PR and every push to `main` / `master`. Four jobs:

| Job                          | Command                                                                  |
| ---------------------------- | ------------------------------------------------------------------------ |
| Backend Go Tests             | `go test ./internal/...` in `scheduler/app`                              |
| Frontend Unit Tests          | `npm ci && npm test` in `frontend`                                       |
| Postgres Integration Tests   | Same as §4, against a `postgres:15-alpine` service container             |
| Docker Playwright E2E        | Brings up dev+e2e compose, runs `cd e2e && npm run workflow`             |

The CI environment uses
[`.env.e2e.example`](https://github.com/oktaahmet/CMPE492/blob/main/.env.e2e.example)
— dummy x402 / CDP values so the server can boot without real secrets.
The E2E job asserts that **pending payment events** are created; it does
**not** assert real facilitator settlement. Real x402 settlement should
still be smoke-tested in a staging environment with funded credentials.

## 10. Local multi-worker helper

For concurrency testing without running the E2E or load-test
harnesses:

```bash
docker compose up           # with WORKER_AUTH_DISABLED=1 in .env
cd automated-worker
npm install
npm run playwright:install
npm run workers:browser -- --count 30 --headless
```

This launches N real Chromium pages against
`http://127.0.0.1:5173/?auto_worker=1`, each generating a random `0x…`
worker id and starting to pull jobs.

This is **not** a test, it is a manual driver. Use the E2E or load-test
scripts when you need pass/fail assertions. See
[automated-worker/README.md](https://github.com/oktaahmet/CMPE492/blob/main/automated-worker/README.md)
for flags.
