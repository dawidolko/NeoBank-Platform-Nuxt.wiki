# Getting Started

## Option A: Docker (recommended)

Prerequisites: Docker with Docker Compose.

```bash
git clone https://github.com/dawidolko/NeoBank-Platform-Nuxt.git
cd NeoBank-Platform-Nuxt
docker compose -f .tools/docker/docker-compose.yml up --build
```

This starts PostgreSQL 17, applies migrations, seeds demo data and runs the dev server on http://localhost:3000 (Vite HMR on port 24678). Enter with one of the demo buttons, or with an account listed in the [README](https://github.com/dawidolko/NeoBank-Platform-Nuxt/blob/main/README.md#-getting-started).

```bash
docker compose -f .tools/docker/docker-compose.yml logs -f app
docker compose -f .tools/docker/docker-compose.yml exec app sh
docker compose -f .tools/docker/docker-compose.yml down      # add -v to drop the database volume
```

![Landing page with a transfer that runs on the page](https://raw.githubusercontent.com/dawidolko/NeoBank-Platform-Nuxt/main/docs/screenshots/landing.webp)

## Option B: local Node

Prerequisites: Node.js 22 or newer (`engines`), a running PostgreSQL 17.

```bash
cp .env.example .env     # set DATABASE_URL
npm install              # postinstall runs nuxt prepare + prisma generate
npm run db:migrate       # prisma migrate dev
npm run db:seed          # demo data (idempotent)
npm run dev              # http://localhost:3000
```

## Scripts

From [package.json](https://github.com/dawidolko/NeoBank-Platform-Nuxt/blob/main/package.json):

```bash
npm run dev             # nuxt dev
npm run build           # nuxt build
npm run preview         # nuxt preview
npm start               # node .output/server/index.mjs
npm run typecheck       # nuxt typecheck + tsc -p tsconfig.tools.json
npm run lint            # eslint .
npm run lint:fix
npm test                # vitest run
npm run test:watch
npm run test:coverage
npm run db:generate     # prisma generate
npm run db:migrate      # prisma migrate dev
npm run db:deploy       # prisma migrate deploy
npm run db:seed         # tsx prisma/seed.ts
npm run db:reset        # prisma migrate reset --force
npm run db:studio       # prisma studio
npm run db:verify       # tsx scripts/verify-ledger.ts (nine ledger invariants)
```

## Tests

`npm test` runs the unit suites in `tests/`. The integration suites (`tests/*.integration.test.ts`) need a real PostgreSQL and skip themselves when `DATABASE_URL` is unset, so the unit suite runs anywhere.
