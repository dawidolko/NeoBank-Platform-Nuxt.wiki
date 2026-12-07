# Deployment

NeoBank is a server app (Nitro + PostgreSQL), not a static site. Production runs the Docker Compose stack in [.tools/docker/docker-compose.prod.yml](https://github.com/dawidolko/NeoBank-Platform-Nuxt/blob/main/.tools/docker/docker-compose.prod.yml) on a self-hosted server behind a reverse proxy, reachable at https://neobank.dawidolko.pl.

## Workflow: `ci.yml`

File: [.github/workflows/ci.yml](https://github.com/dawidolko/NeoBank-Platform-Nuxt/blob/main/.github/workflows/ci.yml)

**Triggers:** `push` to `main`, `pull_request` to `main`, `workflow_dispatch`.

- **verify** (Node 22, `postgres:17-alpine` service): `npm ci`, `prisma migrate deploy`, `lint`, `typecheck`, `npm test`, `db:seed` twice (idempotency check), `db:verify`, `npm run build`.
- **docker**: builds the `runtime` target of `.tools/docker/Dockerfile`, boots the prod compose stack with `SEED_ON_BOOT=true`, polls `/api/health` for `"status":"ok"`, smoke-tests the landing page and the sign-in endpoint, then tears down.

## Workflow: `deploy.yml`

File: [.github/workflows/deploy.yml](https://github.com/dawidolko/NeoBank-Platform-Nuxt/blob/main/.github/workflows/deploy.yml)

**Triggers:** `push` to `main`, `workflow_dispatch`. No schedule.

1. **verify**: Node 20, `npm ci`, `prisma generate`, `npm run build`, and `docker compose ... config` to validate the prod compose file.
2. **sekrety**: checks that `SERVER_IP`, `SERVER_USER` and `SSH_PRIVATE_KEY` are set. If any is missing, the run ends green with a notice and the deploy is skipped.
3. **deploy**: over SSH (`appleboy/ssh-action@v1`) it resets the server checkout to `origin/main`, requires `.tools/docker/.env` on the server, runs `docker compose -f .tools/docker/docker-compose.prod.yml --env-file .tools/docker/.env up -d --build`, and waits for `http://127.0.0.1:8120/` to answer 200/301/302.

### Secrets

| Name | Purpose |
| --- | --- |
| `SERVER_IP` | SSH host for the deploy |
| `SERVER_USER` | SSH user |
| `SSH_PRIVATE_KEY` | SSH private key |

## Production image

A four-stage Dockerfile (`deps`, `build`, `prod-deps`, `runtime`) on `node:22-bookworm-slim`. The runtime layer holds the Nitro bundle plus Prisma and tsx for the entrypoint, runs as the non-root `node` user and has a `HEALTHCHECK`. On start, `entrypoint.sh` waits for the database, runs `prisma migrate deploy`, seeds if `SEED_ON_BOOT` is true, then starts the server. PostgreSQL is not published to the host.

## Environment variables

| Name | Purpose |
| --- | --- |
| `DATABASE_URL` | PostgreSQL connection string (built by the compose file from the `POSTGRES_*` values) |
| `POSTGRES_USER` / `POSTGRES_PASSWORD` | Database credentials; required by the prod compose file |
| `POSTGRES_DB` | Database name (prod default `neobank_production`) |
| `POSTGRES_PORT` | Host port for PostgreSQL in the dev compose file (default 5432) |
| `NUXT_SESSION_SECRET` | Required by the compose files (see [[FAQ]]) |
| `NUXT_SESSION_TTL_HOURS` | Session lifetime in hours (default 720) |
| `SEED_ON_BOOT` | Seed demo data at container start (prod default `false`) |
| `SEED_ADMIN_EMAIL` / `SEED_ADMIN_PASSWORD` | Demo admin account created by the seed |
| `SEED_CUSTOMER_EMAIL` / `SEED_CUSTOMER_PASSWORD` | Demo customer account created by the seed |
| `APP_PORT` | Host port for the app (prod compose default 8120, dev compose default 3000) |
| `NODE_ENV` | `development` or `production` |

Generate real values for production (for example with `openssl rand -base64 32`), never reuse the example values.
