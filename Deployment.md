## 1. Stack Shapes

Four compose configurations share the same code:

| Shape       | Compose files                                                          | Purpose                                                                |
| ----------- | ---------------------------------------------------------------------- | ---------------------------------------------------------------------- |
| Development | `docker-compose.yml`                                                   | Local Vite hot-reload, source mounts. See repo README.                 |
| E2E         | `docker-compose.yml` + `docker-compose.e2e.yml`                        | Auto-worker mode. Used by the E2E job — see [Testing](Testing).        |
| Benchmark   | `docker-compose.yml` + `docker-compose.benchmark.yml`                  | Auto-worker mode, short TTL. See [Testing](Testing).                   |
| **Production** | `docker-compose.prod.yml`                                          | This page.                                                             |

---

## 2. Production Deploy

Follow the steps:

1. **Create the production env file:**

   ```bash
   cp .env.production.example .env.production
   ```

2. **Fill in the production-only values:**

   | Variable                                  | Notes                                                                       |
   | ----------------------------------------- | --------------------------------------------------------------------------- |
   | `CDP_API_KEY_ID`, `CDP_PRIVATE_KEY`       | From [Coinbase Developer Platform](https://portal.cdp.coinbase.com/)        |
   | `X402_PAYER_PRIVATE_KEY`                  | Hex private key of the funded payer wallet                                  |
   | `POSTGRES_PASSWORD`                       | **Required.** Compose fails fast without it. Use a long random string.      |
   | `WORKER_JWT_SECRET`                       | Long random string. Rotation invalidates every existing worker session.     |
   | `ADMIN_API_TOKEN`                         | Long random string. Single bearer for `/api/admin/*` and `/admin/` UI.      |
   | `PUBLIC_HOST`                             | Hostname Caddy binds. Required for HTTPS auto-issuance.                     |
   | `WORKER_AUTH_DISABLED`                    | Must remain `0` in production.                                              |

   Full env reference for all other variables (defaults, scheduling, frontend,
   x402): [System Manual §5](System-Manual#5-configuration).

3. **Build and start:**

   ```bash
   docker compose -f docker-compose.prod.yml up --build -d
   ```

4. **Verify health** (through Caddy on the public host, HTTPS issued
   automatically by Let's Encrypt on first request):

   ```bash
   curl https://$PUBLIC_HOST/healthz
   curl https://$PUBLIC_HOST/readyz
   ```

5. **Stop:**

   ```bash
   docker compose -f docker-compose.prod.yml down
   ```

---

## 3. Public Hostname and Ports

Caddy is the only host-exposed service in the prod stack. It binds the
public hostname, terminates HTTPS, and reverse-proxies to the frontend
container.

| Variable             | Default | Purpose                                                                                       |
| -------------------- | ------- | --------------------------------------------------------------------------------------------- |
| `PUBLIC_HOST`        | —       | Hostname Caddy binds. **Required.** Use `<vps-ip>.sslip.io` for a bare-IP VPS with no domain. |
| `PUBLIC_HTTP_PORT`   | `80`    | Host port mapped to Caddy `:80`. Caddy redirects HTTP → HTTPS.                                |
| `PUBLIC_HTTPS_PORT`  | `443`   | Host port mapped to Caddy `:443`.                                                             |

The Caddy config lives at
[Caddyfile.prod](https://github.com/oktaahmet/CMPE492/blob/main/Caddyfile.prod)
and is essentially `{$PUBLIC_HOST} { reverse_proxy frontend:80 }`.

---

## 4. Topology

```mermaid
%%{init: {'theme':'neutral'}}%%
flowchart TD
    Internet([Internet])
    Caddy["caddy<br/>host :80 / :443<br/>HTTPS edge"]
    Frontend["frontend:80<br/>nginx — internal only<br/>SPA + /admin/, proxies /api, /*.wasm"]
    Scheduler["scheduler:8080<br/>internal only"]
    DB[("db:5432<br/>Postgres 15<br/>internal only")]

    Internet -->|HTTPS| Caddy
    Caddy --> Frontend
    Frontend --> Scheduler
    Scheduler --> DB
```

Only the Caddy ports (`PUBLIC_HTTP_PORT` / `PUBLIC_HTTPS_PORT`, default
`80` / `443`) are bound on the host. `db`, `scheduler`, and `frontend`
are reachable only inside the compose network.

The frontend image is multi-stage: build with Node 20, then
`nginx:1.27-alpine` serving the static bundle. The nginx config
([frontend/nginx.conf](https://github.com/oktaahmet/CMPE492/blob/main/frontend/nginx.conf))
proxies `/api`, `/healthz`, `/readyz`, and `*.wasm` to `scheduler:8080`
and falls back to `index.html` for SPA routes. It listens on `:80`
inside the network — Caddy is what publishes it to the host.

The scheduler image bundles `emscripten` and `g++` because workflow
compile still happens at runtime (admin upload triggers a compile).

---

## 5. Named Volumes

| Volume                              | Mounts to                              | Holds                                                  |
| ----------------------------------- | -------------------------------------- | ------------------------------------------------------ |
| `postgres_data`                     | `/var/lib/postgresql/data` (db)        | Postgres durable state                                 |
| `scheduler_uploaded_workflows`      | `/app/workflows/uploaded` (scheduler)  | Admin-uploaded workflow JSON + cpp + data files        |
| `scheduler_uploaded_static`         | `/app/static/uploaded` (scheduler)     | Compiled `.wasm` files for uploaded workflows          |
| `scheduler_workflow_data`           | `/app/workflow-data` (scheduler)       | Input/output artifact files on disk                    |
| `caddy_data`                        | `/data` (caddy)                        | ACME / TLS certificate state                           |
| `caddy_config`                      | `/config` (caddy)                      | Caddy's runtime config snapshot                        |

Healthchecks:

- Postgres: `pg_isready` every 10 s, 10 retries.
- Scheduler: `wget -qO- http://127.0.0.1:8080/healthz` every 10 s, 10 retries.
- Frontend depends on scheduler `condition: service_healthy`.


