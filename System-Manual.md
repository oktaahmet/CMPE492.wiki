# System Manual

## X402 Payment-Based WebAssembly Job Workflow Scheduler for Browsers.

This document covers how to install, configure, run, and maintain the
application.

Check other topics:

| Topic                                  | See                                                                    |
| -------------------------------------- | ---------------------------------------------------------------------- |
| Browser worker usage                   | [User Manual](User-Manual)                                             |
| Production deployment                  | [Deployment](Deployment)                                               |
| Testing / commands                     | [Testing](Testing)                                                     |
| Creating workflows                     | [Workflow Authoring Guide](https://github.com/oktaahmet/CMPE492/wiki/Workflow-Authoring-Guide) |

---

## 1. Repository Layout

```
application/
│
├── README.md                              # 3-step quick start
├── .env-example                           # Dev env template
├── .env.production.example                # Prod env template (with Caddy vars)
├── .env.e2e.example                       # CI dummy env
├── docker-compose.yml                     # Development
├── docker-compose.prod.yml                # Production
├── docker-compose.e2e.yml                 # E2E override (auth off, boots mini-text-consensus)
├── docker-compose.benchmark.yml           # Benchmark override (boots monte-carlo-pi, TTL=15)
├── Caddyfile.prod                         # Caddy reverse-proxy + HTTPS edge for prod
│
├── scheduler/                             # Go backend
│   ├── Dockerfile, Dockerfile.prod
│   └── app/
│       ├── go.mod, go.sum
│       ├── cmd/main.go                    # Entrypoint
│       ├── docs/                          # Swagger spec
│       ├── internal/scheduler/            # Engine + DAG + payment provider
│       ├── internal/server/               # HTTP handlers, auth, admin, rate limit
│       ├── internal/storage/postgres/     # Postgres store + migrations
│       ├── workflows/                     # Built-in example workflows + C++ SDK
│       ├── workflows/uploaded/            # Admin-uploaded workflows
│       ├── native/                        # Compiled native binaries for server nodes
│       ├── static/                        # Compiled .wasm served at GET /<workflow>/<program>.wasm
│       └── workflow-data/                 # Input/output artifact file storage
│
├── frontend/                              # React
│   ├── Dockerfile, Dockerfile.prod, nginx.conf
│   ├── public/admin/                      # Static admin panel UI (index.html, app.js)
│   └── src/                               # App.tsx, lib/, components/
│
├── automated-worker/                      # Manual Playwright launcher
├── e2e/                                   # Playwright system tests + load/benchmark
└── .github/workflows/ci.yml               # Backend Go, Frontend, Postgres, E2E jobs
```

---

## 2. System Requirements

### 2.1 Hardware

| Resource | Minimum | Recommended                                                  |
| -------- | ------- | ------------------------------------------------------------ |
| CPU      | 2 cores | 4+ cores (`emcc` / `g++` builds under load on upload)        |
| RAM      | 4 GB    | 8 GB                                                         |
| Disk     | 5 GB    | 20 GB (Postgres + uploaded workflows + compiled `.wasm`)     |

### 2.2 Software

| Component                  | Version                                                                  |
| -------------------------- | ------------------------------------------------------------------------ |
| Operating system           | Linux, macOS, or Windows 10+ (via Docker Desktop / WSL2)                 |
| Docker                     | 24+ with Compose v2                                                      |
| Browser (for workers)      | Chromium 120+ (Chrome / Edge / Brave). Firefox also works.    |
| Wallet extension           | Coinbase Wallet, MetaMask, or any EIP-1193 / EIP-6963 wallet on Base Sepolia |


### 2.3 External Services

| Service                            | Purpose                                                  |
| ---------------------------------- | -------------------------------------------------------- |
| Coinbase Developer Platform (CDP)  | x402 facilitator API key + ed25519 private key           |
| Base Sepolia testnet               | USDC network                                             |
| Funded payer wallet                | Pays workers their reward (private key in env)           |
| Circle faucet                      | Top up the payer wallet — https://faucet.circle.com/     |

---

## 3. Installation

This section covers a working development stack on a single host.
Production deployment (Caddy, HTTPS, named volumes) is in
[Deployment](Deployment).

### 3.1 Get the code

```bash
git clone <repo-url>
cd <repo-folder>
```

### 3.2 Configure environment

```bash
cp .env-example .env
```

Fill in the **required** values (see §4.1). Get test USDC from
https://faucet.circle.com/ for the payer wallet.

### 3.3 Start the stack

```bash
docker compose up --build
```

When healthy:

| URL                                   | What it is                            |
| ------------------------------------- | ------------------------------------- |
| http://localhost:5173/                | Worker UI                             |
| http://localhost:5173/admin/          | Admin UI (token gate)                 |
| http://localhost:5173/payments        | Worker's payment history              |
| http://localhost:5173/runtime         | Live workflow graph & job snapshots   |
| http://localhost:8080/api/docs/       | Swagger API reference                 |
| http://localhost:8080/healthz         | Process liveness                      |
| http://localhost:8080/readyz          | Liveness + Postgres reachable         |

### 3.4 Reset

```bash
docker compose down -v
```

`-v` drops the `x402_postgres_data` volume, wiping persisted workflow
state. Run `docker compose up --build` again for a clean start.

---

## 4. Configuration

Defaults apply when a value is missing or invalid.

### 4.1 Required (operator must provide)

| Variable                  | Purpose                                                                |
| ------------------------- | ---------------------------------------------------------------------- |
| `CDP_API_KEY_ID`          | Coinbase Developer Platform API key id                                 |
| `CDP_PRIVATE_KEY`         | Coinbase Developer Platform ed25519 private key (base64)               |
| `X402_PAYER_PRIVATE_KEY`  | Hex private key of the funded wallet that pays workers                 |
| `WORKER_JWT_SECRET`       | HMAC secret for worker JWTs. Random ephemeral if unset (dev only)      |
| `ADMIN_API_TOKEN`         | Bearer for `/api/admin/*` and the `/admin/` UI. Empty disables admin   |

For production, also set `PUBLIC_HOST` (see 4.7).

### 4.2 x402 / Payments

| Variable                            | Default                                          |
| ----------------------------------- | ------------------------------------------------ |
| `X402_FACILITATOR_URL`              | `https://api.cdp.coinbase.com/platform/v2/x402`  |
| `X402_NETWORK`                      | `eip155:84532` (Base Sepolia)                    |
| `X402_ASSET_ADDRESS`                | `0x036c…cf7e` (USDC on Base Sepolia)             |
| `X402_TOKEN_NAME`                   | `USDC`                                           |
| `X402_TOKEN_VERSION`                | `2`                                              |
| `X402_AMOUNT_DECIMALS`              | `6`                                              |
| `X402_AUTH_VALIDITY_SECONDS`        | `600`                                            |
| `PAYMENTS_PROCESS_INTERVAL_SECONDS` | `5` — set to `0` to disable the background processor |

### 4.3 Postgres

| Variable             | Default              | Notes                                              |
| -------------------- | -------------------- | -------------------------------------------------- |
| `DATABASE_URL`       | —                    | When set, overrides the per-field variables below  |
| `POSTGRES_HOST`      | `db`                 | Compose service name on the dev / prod network     |
| `POSTGRES_PORT`      | `5432`               |                                                    |
| `POSTGRES_USER`      | `postgres`           |                                                    |
| `POSTGRES_PASSWORD`  | `postgres`           | **Must** be a real secret in production            |
| `POSTGRES_DB`        | `x402_scheduler_db`  |                                                    |
| `POSTGRES_SSLMODE`   | `disable`            |                                                    |

### 4.4 Worker auth

| Variable                              | Default        | Purpose                                                      |
| ------------------------------------- | -------------- | ------------------------------------------------------------ |
| `WORKER_JWT_TTL_SECONDS`              | `43200` (12 h) | How long a verified session lasts                            |
| `WORKER_AUTH_CHALLENGE_TTL_SECONDS`   | `300` (5 min)  | Lifetime of an unsigned auth challenge                       |
| `WORKER_AUTH_DISABLED`                | `0`            | `1` skips wallet / JWT checks. Local load testing only       |

### 4.5 Scheduling

| Variable                     | Default        | Purpose                                                                                                    |
| ---------------------------- | -------------- | ---------------------------------------------------------------------------------------------------------- |
| `ASSIGNMENT_TTL_SECONDS`     | `30`           | How long a worker may hold a pulled job before the janitor reclaims it                                     |
| `MAX_RESULT_PAYLOAD_BYTES`   | `10485760`     | `/api/result` body limit. Floor of 1024                                                                    |
| `WORKFLOW_BOOT_FILE`         | `workflows/prime-range-analysis-dag/prime-range-analysis-dag.json` | Loaded on boot when no active workflow is persisted in DB |

### 4.6 Frontend (worker loop tuning)

| Variable                              | Default                  |
| ------------------------------------- | ------------------------ |
| `VITE_API_PROXY_TARGET`               | `http://localhost:8080`  |
| `VITE_WORKER_BUSY_LOOP_DELAY_MS`      | `0`                      |
| `VITE_WORKER_IDLE_DELAY_INITIAL_MS`   | `250`                    |
| `VITE_WORKER_IDLE_DELAY_MAX_MS`       | `5000`                   |
| `VITE_WORKER_IDLE_DELAY_MULTIPLIER`   | `2`                      |

### 4.7 Production config (Caddy, prod only)

| Variable             | Default | Purpose                                                              |
| -------------------- | ------- | -------------------------------------------------------------------- |
| `PUBLIC_HOST`        | —       | Hostname Caddy binds. Required for HTTPS auto-issuance.              |
| `PUBLIC_HTTP_PORT`   | `80`    | Host port mapped to Caddy `:80`                                      |
| `PUBLIC_HTTPS_PORT`  | `443`   | Host port mapped to Caddy `:443`                                     |

---

## 5. System Architecture

### 5.1 System Component Summary

```mermaid
%%{init: {'theme':'neutral'}}%%
flowchart TD
    User([User browser])
    Caddy["Caddy — HTTPS edge<br/>(prod only)<br/>host :80 / :443"]
    Frontend["Frontend<br/>Vite + React<br/>:5173 dev / nginx :80 prod"]
    Scheduler["Scheduler (Go) :8080<br/>Engine + WorkflowManager<br/>Rate limiter + WASM fileserver"]
    DB[("Postgres 15<br/>Durable state")]
    Native["Native server binaries<br/>g++ builds, child process"]
    CDP["Coinbase CDP x402 facilitator<br/>USDC on Base Sepolia"]

    User -->|prod| Caddy
    User -.->|dev| Frontend
    Caddy --> Frontend
    Frontend -->|/api/*, /healthz,<br/>/readyz, /*.wasm| Scheduler
    Scheduler --> DB
    Scheduler --> Native
    Scheduler -->|x402 transfers| CDP
```

In production a **Caddy** container terminates HTTPS at the host edge and
reverse-proxies to the frontend container; see [Deployment](Deployment).
The scheduler, frontend, and DB are reachable only inside the compose
network in that shape.

### 5.2 Boot Sequence

`server.Main()` ([scheduler/app/internal/server/main.go](https://github.com/oktaahmet/CMPE492/blob/main/scheduler/app/internal/server/main.go))
wires the process in this order:

1. Read env (`loadMaxResultPayloadBytes`, `loadWorkerAuthDisabled`, …).
2. Build worker auth (can be disabled), engine, workflow manager, payment provider.
3. Open Postgres pool, run `store.Migrate(ctx)`.
4. `engine.RestorePendingPayments(...)` — replay pending events; demote any
   `processing_x402_transfer` row to `needs_reconciliation`.
5. Start the background payments processor (interval =
   `PAYMENTS_PROCESS_INTERVAL_SECONDS`, 5 s default).
6. Start the assignment janitor (every 5 s; expires assignments older than
   `ASSIGNMENT_TTL_SECONDS`).
7. `bootstrapWorkflow`: load the workflow to resume — persisted active id
   (if its file still exists), else `WORKFLOW_BOOT_FILE`, else the default
   `workflows/prime-range-analysis-dag/...`.
8. `registerRoutes` mounts every HTTP handler.

### 5.3 Job Lifecycle

1. Wallet `personal_sign` over a server-issued challenge; server returns a
   JWT cached in `localStorage` under `x402.workerAuthSession`.
2. Heartbeat every 15 s (`POST /api/workers/register`).
3. Pull on an adaptive backoff (`VITE_WORKER_IDLE_DELAY_*`): 250 ms when
   idle, doubling up to 5 s; 0 ms between successive completed jobs. Server
   reserves `(job_id, worker_id)` with TTL = `ASSIGNMENT_TTL_SECONDS`.
4. For each dependency, fetch the upstream's accepted output — inline if
   small, otherwise paged through `/api/workflow/node-output/chunk` and
   reassembled (string / array / JSON).
5. Run WASM in a dedicated Web Worker with host imports for clock, random bytes, and bounded HTTP fetch. Hard timeout 45 s.
6. Submit `POST /api/result`. Server validates the schema, hashes the
   payload, stores the submission.
7. Result acceptance depends on the node policy:
   - `consensus` finalizes when quorum is reached on the server-computed canonical digest of the submitted payload;
   - `collect_all` waits for every required replica and keeps every payload for the next reducer node.
8. Engine persists the accepted output, emits one `PaymentEvent` per
   accepted worker, unlocks downstream nodes, and enqueues new jobs.

**Server-node path** — no worker pull. The scheduler invokes the native
binary
([server_execution.go](https://github.com/oktaahmet/CMPE492/blob/main/scheduler/app/internal/server/server_execution.go))
with the input context, reads the output JSON, records any output artifact
metadata, and feeds the result through the same finalize path.

**Background loops:**

- **Payments processor** — every `PAYMENTS_PROCESS_INTERVAL_SECONDS` picks
  the next `pending_x402_transfer`/`retry` event, sets it
  `processing_x402_transfer`, calls the facilitator, writes back `confirmed`
  (with tx hash) or `retry` (with last error).
- **Assignment janitor** — every 5 s removes expired
  `(job_id, worker_id)` pairs; the job returns to the queue.

---

## 6. Database Schema

### 6.1 `workflow_node_state`

Persists every finalized node output so the engine can resume a
partially-completed workflow after a restart.

| Column            | Type        | Notes                                              |
| ----------------- | ----------- | -------------------------------------------------- |
| `workflow_id`     | TEXT        | Part of primary key                                |
| `node_id`         | TEXT        | Part of primary key                                |
| `job_id`          | TEXT        | The finalized job's id                             |
| `accepted_result` | TEXT        | The accepted result signature                      |
| `output`          | JSONB       | Accepted payload (may include artifact metadata)   |
| `finalized_at`    | TIMESTAMPTZ | When the decision was reached                      |
| `updated_at`, `created_at` | TIMESTAMPTZ | Maintained automatically              |

Primary key: `(workflow_id, node_id)`.

### 6.2 `payment_events`

One row per accepted worker reward. The background processor reads and
updates it.

| Column          | Type        | Notes                                                        |
| --------------- | ----------- | ------------------------------------------------------------ |
| `id`            | TEXT        | Primary key                                                  |
| `job_id`        | TEXT        | Source job                                                   |
| `workflow_id`   | TEXT        | Source workflow                                              |
| `worker_id`     | TEXT        | Reward recipient (0x-prefixed lowercase wallet address)      |
| `amount_usdc`   | TEXT        | Decimal string, e.g. `"0.05"`                                |
| `accepted_hash` | TEXT        | SHA-256 of the accepted payload                              |
| `status`        | TEXT        | `pending_x402_transfer`, `processing_x402_transfer`, `retry`, `needs_reconciliation`, `confirmed` |
| `attempts`      | INTEGER     | Retry count                                                  |
| `last_error`    | TEXT        | Last facilitator error message                               |
| `tx_hash`       | TEXT        | On-chain settlement hash (after `confirmed`)                 |
| `network`, `payer` | TEXT     | Settled chain id and payer wallet                            |
| `updated_at`, `created_at` | TIMESTAMPTZ |                                                  |

Indexes:

- `idx_payment_events_worker_updated` — per-worker listing (`/api/payments`)
- `idx_payment_events_pending_order` — partial index over in-flight statuses (used by the background processor)

### 6.3 `scheduler_meta`

Singleton key/value store. Two keys are used:

| Key                  | Value                                          |
| -------------------- | ---------------------------------------------- |
| `active_workflow_id` | Currently active workflow id (resumed on boot) |
| `topology_mode`      | `plain` or `priority_aware`                    |

### 6.4 What's not in Postgres

| State                       | Lives where                                |
| --------------------------- | ------------------------------------------ |
| Worker heartbeats           | In-memory (`Engine.workers`)               |
| In-flight job assignments   | In-memory (`jobState.assignments`)         |
| `.wasm` binaries            | Disk (`scheduler/app/static/`)             |
| Native server binaries      | Disk (`scheduler/app/native/`)             |
| Artifact file bodies        | Disk (`scheduler/app/workflow-data/`)      |
| Uploaded workflow source    | Disk (`scheduler/app/workflows/uploaded/`) |

---

## 7. HTTP API

The live reference is the Swagger UI at `http://localhost:8080/api/docs/`.
Routes are registered in
[routes.go](https://github.com/oktaahmet/CMPE492/blob/main/scheduler/app/internal/server/routes.go).

### 7.1 Health, Stats, Runtime

| Method | Path           | Description                                              |
| ------ | -------------- | -------------------------------------------------------- |
| GET    | `/healthz`     | 200 when the process is alive                            |
| GET    | `/readyz`      | 200 only after Postgres is reachable                     |
| GET    | `/api/stats`   | `{ queued_jobs, finalized_jobs, pending_payments, workers_online, total_jobs }` |
| GET    | `/api/runtime` | Active+loaded workflow id, topology mode, full DAG + job snapshot |

### 7.2 Worker

| Method | Path                                       | Auth         | Description                                  |
| ------ | ------------------------------------------ | ------------ | -------------------------------------------- |
| POST   | `/api/auth/challenge`                      | none         | Returns `{ message, nonce }` to be signed    |
| POST   | `/api/auth/verify`                         | wallet sig   | Returns JWT `{ worker_id, token, expires_at }` |
| POST   | `/api/workers/register`                    | JWT or off   | Heartbeat                                    |
| GET    | `/api/pull?worker_id=0x…`                  | JWT or off   | Returns next assignment or 204               |
| POST   | `/api/result`                              | JWT or off   | Submits the job result                       |
| GET    | `/api/workflow/node-output`                | none         | Upstream node output (inline or first chunk) |
| GET    | `/api/workflow/node-output/chunk`          | none         | One chunk of a large output                  |
| GET    | `/api/workflow/artifact`                   | none         | Streams an artifact file                     |
| GET    | `/api/payments?worker_id=0x…`              | JWT          | Payment events; inferred from token when set |

`/api/auth/*` routes only mount when worker auth is enabled. Result body
is bounded by `MAX_RESULT_PAYLOAD_BYTES` (10 MiB default).

### 7.3 Admin

All admin routes require `Authorization: Bearer <ADMIN_API_TOKEN>`. With
an empty token, none of these routes are mounted at all. The static
`/admin/` UI (served by the frontend) uses the same bearer.

| Method | Path                                       | Description                                              |
| ------ | ------------------------------------------ | -------------------------------------------------------- |
| GET    | `/api/admin/workflows`                     | List uploaded ids, active id, loaded id, topology mode   |
| POST   | `/api/admin/workflows/upload`              | Multipart: `workflow_json`, `cpp_files[]`, `workflow_input_files[]` |
| POST   | `/api/admin/workflows/activate`            | Body `{ workflow_id, reset_state, topology_mode? }`      |
| POST   | `/api/admin/workflows/delete`              | Body `{ workflow_id }`. Built-in workflows are protected |
| POST   | `/api/admin/payments/requeue-interrupted`  | Move recoverable `needs_reconciliation` events to `retry` |

Upload constraints: id `[a-zA-Z0-9_-]+`, filename ≤ 128 chars, each input
file ≤ 10 MiB. `cpp_files[]` compile on upload — compile failures roll the
upload back (400 for source errors, 500 for toolchain/disk errors).
`reset_state: true` on activate clears that workflow's persisted
completed-node outputs.

### 7.4 Rate Limiting

The main application API routes are wrapped by a per-endpoint-group
token-bucket limiter ([rate_limiter.go](https://github.com/oktaahmet/CMPE492/blob/main/scheduler/app/internal/server/rate_limiter.go)).
Health checks, Swagger docs, and static file serving are outside these
application buckets. Buckets are in-process — multi-replica deployments
would need a shared backend.

| Group      | Endpoints                                                                | Limit       | Burst |
| ---------- | ------------------------------------------------------------------------ | ----------- | ----- |
| `auth`     | `/api/auth/challenge`, `/api/auth/verify`                                | 30 req/min  | 10    |
| `admin`    | every `/api/admin/...`                                                   | 60 req/min  | 20    |
| `read`     | `/api/payments`, `/api/stats`, `/api/runtime`                            | 300 req/min | 60    |
| `pull`     | `/api/pull` (keyed by `worker_id`)                                       | 240 req/min | 80    |
| `worker`   | `/api/workers/register`, `/api/result`                                   | 180 req/min | 60    |
| `artifact` | `/api/workflow/node-output[/chunk]`, `/api/workflow/artifact`            | 600 req/min | 120   |

Throttled requests return 429 with a `Retry-After` header (seconds,
min 1, capped at 60). Default key is client IP (`X-Forwarded-For` →
`X-Real-IP` → `RemoteAddr`); `pull` is keyed by `worker_id` so legitimate
workers sharing a NAT do not throttle each other.

### 7.5 Static / docs

| Path          | Served by  | What                                                      |
| ------------- | ---------- | --------------------------------------------------------- |
| `/api/docs/`  | scheduler  | Swagger UI                                                |
| `/`           | scheduler  | `./static` (compiled `.wasm`, uploaded assets)            |
| `/admin/`     | frontend   | Static admin UI (Vite in dev, nginx in prod behind Caddy) |

---

## 8. Running and Testing

See [Testing](Testing) for the full test pyramid (unit → integration
→ E2E → load / benchmark) and every flag. Quick reference:

| Layer                | Command                                                                       | Where               |
| -------------------- | ----------------------------------------------------------------------------- | ------------------- |
| Scheduler unit       | `go test ./internal/scheduler`                                                | `scheduler/app/`    |
| HTTP handler smoke   | `go test ./internal/server`                                                   | `scheduler/app/`    |
| Frontend unit        | `npm test`                                                                    | `frontend/`         |
| Postgres integration | `TEST_DATABASE_URL=... go test ./internal/storage/postgres ./internal/server -run 'Integration|AdminWorkflowUploadActivateDelete'` | `scheduler/app/` |
| Full E2E             | `npm run workflow`                                                            | `e2e/` (needs Docker stack) |
| Benchmark            | `node ./benchmark.mjs`                                                        | `e2e/` (needs benchmark compose) |
| Load test            | `node ./load-test.mjs --worker-counts 1,2,4,8`                                | `e2e/` (needs e2e compose) |

CI ([.github/workflows/ci.yml](https://github.com/oktaahmet/CMPE492/blob/main/.github/workflows/ci.yml)) runs the first
four layers on every PR and push to `main` / `master`.

---

## 9. Admin Panel UI

The admin panel is a single-page UI bundled with the frontend.
It provides a way to upload, delete and activate workflows.

URL:

| Environment | URL                              |
| ----------- | -------------------------------- |
| Development | http://localhost:5173/admin/     |
| Production  | https://$PUBLIC_HOST/admin/      |

Source: [frontend/public/admin/](https://github.com/oktaahmet/CMPE492/tree/main/frontend/public/admin) — `index.html`,
`app.js`, `styles.css`. The page talks to the same `/api/admin/*`
endpoints documented in 8.3.

### 9.1 Admin Authorization

The page opens locked. Paste your `ADMIN_API_TOKEN` into the token field
and click **Unlock**. The token is kept only in memory — there is no
persistent login.


### 9.2 Upload Workflow

Three file pickers in a single form:

| Picker                  | Accepts                                                                |
| ----------------------- | ---------------------------------------------------------------------- |
| Workflow JSON           | The workflow's `.json` DAG description                                 |
| C++ files               | One or more `.cpp` node programs                                       |
| Workflow input files    | Optional `data/` artifacts (max 10 MiB each)                           |

Click **Upload**. The server validates the JSON, runs `emcc` (browser
nodes) and `g++` (server nodes) on the uploaded `.cpp` files, and stores
everything under `workflows/uploaded/<workflow-id>/`. Request and response
detail stream into the Logs panel at the bottom.

Constraints:

- Workflow id from the JSON must match `[a-zA-Z0-9_-]+`.
- Filenames must be ≤ 128 characters.
- Each input file must be ≤ 10 MiB.
- A compile failure rolls the upload back (400 for source errors, 500
  for toolchain/disk errors).

After a successful upload the workflow is **available but not active** —
switch to Active Workflow to start running it.

### 9.3 Active Workflow

| Control                                       | What it does                                                              |
| --------------------------------------------- | ------------------------------------------------------------------------- |
| **Workflow** dropdown                         | Lists every built-in + uploaded id; current active is preselected         |
| **Topology** dropdown                         | `plain` (FIFO) or `priority_aware` (honor each node's `priority`)         |
| **Reset DB node state before activation**     | Clears persisted completed-node outputs for the selected workflow before starting. Leave unchecked to resume an interrupted run |
| **Activate** button                           | Loads the selected workflow and starts handing jobs out                   |
| **Refresh** button                            | Re-fetches `/api/admin/workflows` to refresh the list and status          |
| **Delete** button                             | Removes an uploaded workflow. Built-in workflows are protected — the server returns `only uploaded workflows can be deleted` |

The kicker line under the panel heading shows the live status (e.g.
`Active: wf-distributed-tsp · priority_aware`).

### 9.4 Requeue Interrupted Payments

Below the Active Workflow panel sits a single button:

- **Requeue Interrupted Payments** — hits
  `POST /api/admin/payments/requeue-interrupted`. Any payment event left
  in `needs_reconciliation` by a previous scheduler crash is moved back
  to `retry`. The background processor picks them up on its next sweep.

Before clicking, cross-check the affected events' `tx_hash` on a Base
Sepolia explorer to confirm the transfer did not already settle.

### 9.5 Logs

Every action prints its request and response (or error) into the **Logs**
panel at the bottom of the page. Use **Clear** to reset the log between
actions.
