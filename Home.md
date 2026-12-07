# NeoBank Platform

NeoBank is a full-stack retail banking app built with Nuxt 4, TypeScript, Prisma and PostgreSQL. Balances are derived from an immutable double-entry ledger: money moves only through transfers whose entries balance, amounts are `BigInt` minor units end to end, and each transfer runs in a `SERIALIZABLE` transaction with deterministic lock ordering.

Customers hold multi-currency accounts with checksum-valid IBANs, send internal and external transfers, set up standing orders and export statements. Administrators manage users and read an append-only audit log. The project is a portfolio app, not certified for real financial use (no KYC/AML, no PSD2 strong authentication, no 2FA, no payment rails), as the README states.

**Live site:** https://neobank.dawidolko.pl

## Features

- Accounts in PLN, EUR, USD and GBP, each with an ISO 13616 mod-97 valid IBAN.
- Double-entry ledger; overdrafts up to a per-account limit; per-transaction ceilings.
- Internal and external transfers, saved recipients, cards.
- Standing orders (weekly or monthly) executed by an hourly Nitro scheduled task.
- Statement export to CSV with formula injection neutralised.
- Insights: spending by category, 30-day balance trend, money in/out per currency, drawn without a chart library.
- In-app notifications and low-balance alerts.
- Argon2id passwords, hashed session tokens, rate limits, role-based access (`CUSTOMER` / `ADMIN`).
- Admin panel: bank-wide stats, user management, all transfers, filterable audit log.
- `npm run db:verify` re-derives eight ledger invariants straight from SQL.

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
