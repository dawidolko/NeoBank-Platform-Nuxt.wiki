# NeoBank Platform

![NeoBank Platform: a picture of the project above a band with its logo, its name and neobank.dawidolko.pl](https://raw.githubusercontent.com/wiki/dawidolko/NeoBank-Platform-Nuxt/images/banner.jpg)

NeoBank is a full-stack retail banking app built with Nuxt 4, TypeScript, Prisma and PostgreSQL. Balances are derived from an immutable double-entry ledger: money moves only through transfers whose entries balance, amounts are `BigInt` minor units end to end, and each transfer runs in a `SERIALIZABLE` transaction with deterministic lock ordering.

Customers hold multi-currency accounts with checksum-valid IBANs, send internal and external transfers, set up standing orders and export statements. Administrators manage users and read an append-only audit log. The project is a portfolio app, not certified for real financial use (no KYC/AML, no PSD2 strong authentication, no 2FA, no payment rails), as the README states.

**Live site:** https://neobank.dawidolko.pl

## Features

- Accounts in PLN, EUR, USD and GBP, each with an ISO 13616 mod-97 valid IBAN.
- Double-entry ledger; overdrafts up to a per-account limit; per-transaction ceilings.
- Internal and external transfers sent in steps, saved recipients, payment requests and bill splits.
- Cards in six designs with freeze, limits, virtual cards and a demo shop.
- Savings goals with round-ups, monthly budgets, currency exchange at invented demonstration rates.
- "Show the ledger": the entries, their sum and the running balance behind an amount.
- Standing orders (weekly or monthly) executed by an hourly Nitro scheduled task.
- Statements as PDF made on the server and as CSV with formula injection neutralised.
- Insights: spending by category, 30-day balance trend, money in/out per currency, labelled and readable without colour, with a table view, drawn without a chart library.
- In-app notifications and low-balance alerts.
- Argon2id passwords, hashed session tokens, rate limits, role-based access (`CUSTOMER` / `ADMIN`).
- One-click entry as the shared demo customer or the read-only demo administrator.
- Polish and English in the whole app and on every public page.
- Public tools: IBAN checker, Polish account number checker, household budget planner, Elixir transfer times.
- Admin panel: bank-wide stats, user management, all transfers, filterable audit log.
- `npm run db:verify` re-derives nine ledger invariants straight from SQL.

![Overview with the balance, accounts and spending](https://raw.githubusercontent.com/dawidolko/NeoBank-Platform-Nuxt/main/docs/screenshots/overview.webp)

![Spending by category as labelled bars and by month](https://raw.githubusercontent.com/dawidolko/NeoBank-Platform-Nuxt/main/docs/screenshots/spending.webp)

![Cards with limits, freeze and a demo shop](https://raw.githubusercontent.com/dawidolko/NeoBank-Platform-Nuxt/main/docs/screenshots/cards.webp)

## Tech stack

From [package.json](https://github.com/dawidolko/NeoBank-Platform-Nuxt/blob/main/package.json):

- Nuxt ^4.0.0 (Vue ^3.5.13, Nitro `node-server` preset), TypeScript ^5.7.3 (strict)
- Prisma ^6.3.1 with PostgreSQL 17 (`postgres:17-alpine` in the compose files)
- Zod ^3.24.1, argon2 ^0.41.1
- Vitest ^3.0.5 with `@vitest/coverage-v8` and `@nuxt/test-utils`, ESLint 9 via `@nuxt/eslint`, vue-tsc, tsx
- Docker and Docker Compose (`.tools/docker/`), Node 22 (`engines` `>=22`, `node:22-bookworm-slim` images)

Fonts and other third-party material: [CREDITS.md](https://github.com/dawidolko/NeoBank-Platform-Nuxt/blob/main/CREDITS.md).

## Pages

- [[Getting Started|Getting-Started]]
- [[Architecture]]
- [[Deployment]]
- [[FAQ]]
- [[Support]]

License: MIT.
