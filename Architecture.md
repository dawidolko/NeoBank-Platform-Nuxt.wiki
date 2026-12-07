# Architecture

One Nuxt 4 app with SSR pages in `app/` and a Nitro REST API in `server/`, backed by PostgreSQL through Prisma.

## Folder structure

```text
NeoBank-Platform-Nuxt/
├── app/
│   ├── assets/css/        design system: tokens, components, light/dark themes
│   ├── components/        AccountCard, AppModal, DonutChart, SparkLine, NotificationBell, ...
│   ├── composables/       useApi, useApiError, useAuth, useCounterparty, useFormat, useTheme, useToast
│   ├── layouts/           default (app shell), auth
│   ├── middleware/        global route guard (auth + admin)
│   └── pages/             dashboard, accounts, transfer, transactions, insights,
│                          standing-orders, beneficiaries, profile, admin/*
├── server/
│   ├── api/               auth, accounts, transfers, transactions, analytics, beneficiaries,
│   │                      standing-orders, notifications, profile, admin, dashboard, health
│   ├── middleware/        session resolution on every /api request
│   ├── services/          transfers (transfer engine), audit, notifications, standingOrders
│   ├── tasks/             standing-orders scheduled task
│   └── utils/             money, iban, auth, prisma, validation, rateLimit, serialize, categorize, pagination
├── prisma/                schema.prisma, migrations/, seed.ts
├── scripts/verify-ledger.ts
├── tests/                 Vitest unit + integration suites
├── docs/diagrams/         architecture SVGs
└── .tools/docker/         Dockerfile, Dockerfile.dev, compose files, entrypoint.sh
```

## Request and money flow

```mermaid
flowchart LR
  B[Browser] -->|SSR pages + useFetch| N[Nuxt / Nitro]
  N --> MW[server/middleware: session lookup by SHA-256 token hash]
  MW --> API[server/api handler: Zod validation]
  API --> S[services/transfers.executeTransfer]
  S -->|SERIALIZABLE tx, locks by account id, retry on 40001| DB[(PostgreSQL)]
  T[Nitro task standing-orders:run, cron 0 * * * *] --> S
  V[npm run db:verify] -->|8 SQL invariants| DB
```

## Key design points

- **Services own the business logic.** Endpoints parse input, call a service and map the result. `executeTransfer` is the only path money can move through.
- **BigInt over JSON.** Every response goes through `serializeBigInt`, which turns money columns into strings.
- **Ownership by scoping.** Queries filter by `userId`, so another customer's ID reads as not found.
- **SSR cookies per request.** Protected pages pass `useApiHeaders()` rather than patching the shared global `$fetch`.
- **No IBAN disclosure.** A transfer to a NeoBank IBAN that cannot receive money is treated as external rather than refused with a reason.
- **Security headers** (CSP, `X-Frame-Options: DENY`, `Permissions-Policy`, `no-store` on `/api/**`) are set in `routeRules` in [nuxt.config.ts](https://github.com/dawidolko/NeoBank-Platform-Nuxt/blob/main/nuxt.config.ts).

The README covers the ledger rules and the eight invariants in detail: [How the money works](https://github.com/dawidolko/NeoBank-Platform-Nuxt/blob/main/README.md#-how-the-money-works).
