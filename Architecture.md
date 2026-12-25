# Architecture

One Nuxt 4 app with SSR pages in `app/` and a Nitro REST API in `server/`, backed by PostgreSQL through Prisma.

## Folder structure

```text
NeoBank-Platform-Nuxt/
├── app/
│   ├── assets/            design system: tokens, components, light and dark themes
│   ├── components/        BankCard, EntryPanel, LedgerLines, chart/, ui/ (the control set), ...
│   ├── composables/       useApi, useAuth, useI18n, useFormat, useDemoEntry, usePublicSeo, ...
│   ├── content/           texts of the public pages in both languages
│   ├── locales/           Polish and English interface texts
│   ├── layouts/           default (app shell), auth
│   ├── middleware/        global route guard (auth + admin)
│   └── pages/             dashboard, accounts, transfer, transactions, cards, goals, budgets,
│                          requests, exchange, insights, statement, standing-orders, admin/*,
│                          and the public tools and guides
├── server/
│   ├── api/               auth, accounts, transfers, transactions, analytics, beneficiaries,
│   │                      standing-orders, cards, goals, budgets, requests, exchange,
│   │                      statement, notifications, profile, admin, dashboard, health
│   ├── middleware/        session of every /api request; stops writes of the demo administrator
│   ├── services/          transfers (transfer engine), cards, goals, budgets, paymentRequests,
│   │                      statement, statementPdf, ledgerView, standingOrders, audit, ...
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
  V[npm run db:verify] -->|9 SQL invariants| DB
```

![Side panel with the two ledger entries of a transfer and their sum of zero](https://raw.githubusercontent.com/dawidolko/NeoBank-Platform-Nuxt/main/docs/screenshots/entry.webp)

## Key design points

- **Services own the business logic.** Endpoints parse input, call a service and map the result. `executeTransfer` is the only path money can move through.
- **BigInt over JSON.** Every response goes through `serializeBigInt`, which turns money columns into strings.
- **Ownership by scoping.** Queries filter by `userId`, so another customer's ID reads as not found.
- **SSR cookies per request.** Protected pages pass `useApiHeaders()` rather than patching the shared global `$fetch`.
- **No IBAN disclosure.** A transfer to a NeoBank IBAN that cannot receive money is treated as external rather than refused with a reason.
- **Shared demo accounts** are marked in the database (`users.demo`). The demo administrator is refused every write in the session middleware and sees only seeded people. A visitor sees only their own session there.
- **Security headers** (CSP, `X-Frame-Options: DENY`, `Permissions-Policy`, `no-store` on `/api/**`) are set in `routeRules` in [nuxt.config.ts](https://github.com/dawidolko/NeoBank-Platform-Nuxt/blob/main/nuxt.config.ts).

The README covers the ledger rules and the nine invariants in detail: [How the money works](https://github.com/dawidolko/NeoBank-Platform-Nuxt/blob/main/README.md#-how-the-money-works).
