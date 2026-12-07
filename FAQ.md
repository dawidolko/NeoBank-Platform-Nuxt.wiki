# FAQ

### How do I sign in to the demo?

Run `npm run db:seed` (or the Docker stack, which seeds on start). The seed creates one admin and one customer; the credentials come from the `SEED_*` variables in `.env.example` and are listed in the README.

### Which Node version?

Node 22 or newer (`engines`), and the Docker images use `node:22-bookworm-slim`. Note that `deploy.yml` builds with Node 20 while `ci.yml` uses Node 22.

### `npm install` fails during postinstall.

`postinstall` runs `nuxt prepare && prisma generate`, which needs a parseable `DATABASE_URL`. Copy `.env.example` to `.env` first.

### The integration tests were skipped.

`tests/transfers.integration.test.ts` skips itself when `DATABASE_URL` is unset. Point it at a PostgreSQL database with migrations applied (`npm run db:migrate`).

### What port does the production stack use?

The prod compose file publishes the app on `127.0.0.1` and `172.17.0.1` at `${APP_PORT:-8120}`, not 3000. The README's environment table says the default is 3000, which is only true for the dev compose file. CI sets `APP_PORT=3000` explicitly for its smoke test.

### Is `NUXT_SESSION_SECRET` actually used?

The compose files require it, but sessions are random 256-bit tokens stored as SHA-256 digests, and no code under `server/` reads that variable today. Set it anyway, or the prod compose file refuses to start.

### When do standing orders run?

A Nitro scheduled task `standing-orders:run` runs hourly (`'0 * * * *'` in `nuxt.config.ts`), so an order due at 09:00 is paid within the hour and missed windows are caught up on the next tick.

### A transfer returned HTTP 409.

PostgreSQL aborted the `SERIALIZABLE` transaction under contention and the service's retries with backoff were used up. Try again.

### How do I check the ledger is consistent?

`npm run db:verify` runs eight SQL invariants and exits non-zero if any fails. CI runs it after the test suite.
