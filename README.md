# YoPay

YoPay is a digital wallet Backend API supporting sandbox top-ups, wallet-to-wallet transfers, and payments/withdrawals. It is built to maintain balance consistency, prevent duplicate charges, and keep transaction statuses clear under network timeouts, retries, and concurrent requests.

> **Status:** Design complete (`SRS-YOPAY-001` v1.1 & `RFC-TDD-YOPAY-001` Draft v0.4) — pending mentor review before starting Phase 0 implementation.

## Problem Statement

When a network timeout, client retry, or concurrent request hits a payment system, users can experience deducted balances with unclear transaction statuses, duplicate charges, or balance mismatches against recorded history. Review of official GoPay and DANA documentation alongside Bank Indonesia educational materials indicates that interrupted transactions, ambiguous statuses, and delayed refunds are relevant concerns in digital wallets—though those sources do not establish how frequently they occur.

Because no single mechanism eliminates every failure mode, YoPay combines idempotency, ACID database transactions, ordered row-level locking, an explicit state machine with verified reconciliation, and an append-only double-entry ledger inside a single-node modular monolith.

## Core Scope & Planned API Surface

YoPay supports three core balance-mutating operations alongside authentication, wallet management, transaction history, and webhook settlement (documented via OpenAPI):

| Method & Endpoint | Auth | `Idempotency-Key` | Purpose |
| :--- | :--- | :--- | :--- |
| `POST /auth/register` | Public | No | Register user and atomically provision a zero-balance wallet |
| `POST /auth/login` | Public | No | Authenticate credentials and issue an access token |
| `GET /wallets/me` | Bearer | No | Retrieve the authenticated user's wallet balance (anti-BOLA) |
| `GET /wallets/:id/transactions` | Bearer | No | Paginated chronological ledger history with reversal links |
| `POST /transactions/top-ups` | Bearer | Required | Initiate a top-up via the simulated payment partner |
| `POST /transactions/transfers` | Bearer | Required | Atomic wallet-to-wallet transfer |
| `POST /transactions/payments` | Bearer | Required | Payment or withdrawal from a user's wallet |
| `GET /transactions/:id` | Bearer | No | Query explicit transaction state (`PENDING`, `COMPLETED`, `FAILED`, `REVERSED`) |
| `POST /webhooks/payment-partner` | Signature | Event ID | Verify partner signature and settle top-ups idempotently |

## Architecture & Engineering Safeguards

```text
+-----------------------+        HTTPS / JSON         +-----------------------------------+
|  Client / API Tester  | --------------------------> |   YoPay Backend API (NestJS 12)   |
|  (or Minimal UI)      |   Bearer Token +            |  Modular Monolith:                |
+-----------------------+   Idempotency-Key           |  - Auth & Ownership Guard         |
                                                      |  - Wallet Module                  |
+-----------------------+   Signed Webhook (POST)     |  - Transaction & Idempotency Mod. |
|  Sandbox Payment      | --------------------------> |  - Ledger & Audit Module          |
|  Partner (Simulated)  | <-------------------------- |  - Reconciliation Flow            |
+-----------------------+   Top-Up / Status Inquiry   +-----------------------------------+
                            (OUTSIDE DB TX / LOCK)                     |
                                                                       | SQL / ACID TX
                                                                       | (SELECT ... FOR UPDATE)
                                                                       v
                                                      +-----------------------------------+
                                                      |     PostgreSQL 18 (18.7)          |
                                                      |  Users, Wallets, Transactions,    |
                                                      |  Ledger Entries, Audit/Webhooks   |
                                                      +-----------------------------------+
```

External HTTP calls to the sandbox payment partner stay outside database transaction blocks and row-level locks to avoid holding locks across slow or timed-out network requests.

- **Idempotency (≥ 24-hour window):** Database-enforced `UNIQUE` keys paired with canonical payload hashing distinguish safe retries (replay original result) from altered payloads (`409`/`422`) and in-flight requests (`409`/`425` with `Retry-After`).
- **ACID Concurrency & Deadlock Prevention:** Balance checks, wallet updates, ledger writes, and status updates run inside a single `Read Committed` ACID transaction. Reciprocal transfers lock target wallet IDs in ascending order using `SELECT ... FOR UPDATE` to mitigate circular-wait deadlocks.
- **Explicit State Machine & Verified Recovery:** Allowed transitions are strictly constrained (`PENDING -> COMPLETED`, `PENDING -> FAILED`, `COMPLETED -> REVERSED`). Timed-out `PENDING` transactions trigger a partner status inquiry before any reversal or refund—never an unverified auto-refund.
- **Immutable Double-Entry Ledger:** Monetary amounts use integer minor units (`BIGINT`, no floating-point types), recorded as balanced `DEBIT`/`CREDIT` pairs (`SUM(DEBIT) - SUM(CREDIT) = 0`) with UTC timestamps. Corrections use new reversal entries instead of `UPDATE`/`DELETE`.
- **Security Controls:** Ownership checks derived strictly from verified tokens (anti-BOLA), strict DTO allowlisting (anti-Mass Assignment), adaptive password hashing (Argon2id or bcrypt), and constant-time HMAC webhook verification with event-ID deduplication.

## Planned Tech Stack

| Layer | Technology / Version | Role in YoPay |
| :--- | :--- | :--- |
| **Database** | PostgreSQL `18.7` | Primary ACID store; enables built-in `uuidv7()` and `RETURNING old/new` |
| **ORM** | Prisma ORM 7 (`@prisma/client` `7.10.1`, `prisma@7` CLI) | Typed CRUD with raw SQL escape hatch for locking, `CHECK`, and ledger rules |
| **Framework** | NestJS 12 (`12.7.4`) | Modular monolith REST API (ESM-only core packages) |
| **Language** | TypeScript `^6` | Matches `@nestjs/schematics` 12 peer dependency |
| **Runtime** | Node.js `26.15.1` LTS ('Lithium') | Production, Docker container, and load-testing runtime |
| **Package Manager** | Bun `v1.4.5` | Dependency installation (`bun install`, `bun.lock`); no Bun-only runtime APIs |
| **Tooling & Docs** | Docker Compose, OpenAPI | Reproducible local/test stack (PG 18 volume mounted at `/var/lib/postgresql`) and API spec |

**Why Redis is deferred in v1.0:** Putting Redis on the critical money path early can introduce dual-write drift, in-memory eviction risk for 24-hour idempotency keys, and fragile distributed lock TTLs on a single-database architecture. Redis is planned for **v1.1** strictly outside the money path (for example, distributed rate limiting or reconciliation job queues).

## Documentation

- **SRS (`SRS-YOPAY-001` v1.1):** [`docs/SRS-YOPAY-001.md`](docs/SRS-YOPAY-001.md) — IEEE Std 830-1998 Annex A.5 baseline (also tracked in [Linear](https://linear.app/yopay/document/software-requirements-specification-srs-938e120e9092)).
- **RFC / TDD (`RFC-TDD-YOPAY-001` Draft v0.4):** Combined architecture decision record & technical design doc (link to be added once finalized / committed to `docs/`).

> **Open Design Decisions (Pending Mentor Review):** `PR-02` pending reconciliation timeout (`30s` vs `5m`), `PR-03` concurrent load target (`20` vs `50` parallel requests/wallet), held-funds modeling, `idempotency_key` uniqueness scope, per-table PK mapping (`uuidv7()` vs `BIGINT`), JSON monetary wire format (`string` vs `number`), ledger immutability enforcement layer, and v1.1 Redis fail-open/fail-closed policy.

## Implementation Roadmap

- [x] **Requirements & Initial Design:** Complete `SRS-YOPAY-001` v1.1 and draft `RFC-TDD-YOPAY-001` v0.4.
- [ ] **Phase 0 — Design Lock & Environment Setup:** Resolve open questions, lock versions (`.nvmrc`, `Dockerfile`, `bun.lock`, `prisma@7`, `typescript@^6`), configure PostgreSQL `18.7` Docker Compose, and scaffold NestJS global validation.
- [ ] **Phase 1 — Data Foundation & Minimal Auth:** Initial schema and SQL migrations (`users`, `wallets`, `transactions`, `ledger_entries`, audit/webhook tables), registration/login, and anti-BOLA guards.
- [ ] **Phase 2 — Internal Flows (Transfers & Payments):** Double-entry accounting, 24-hour idempotency, ordered `SELECT ... FOR UPDATE` ACID transactions, plus real-PostgreSQL integration and concurrency tests.
- [ ] **Phase 3 — External Flows (Top-Up, Webhooks & Reconciliation):** Simulated payment partner, HMAC webhook verification and deduplication, verified `PENDING` reconciliation, status query, and paginated history.
- [ ] **Phase 4 — v1.0 Verification & Finalization:** OpenAPI spec, clean Docker smoke test, and documented test results (targets: 0% balance anomalies, 0 unhandled deadlocks, balanced ledger, 0 duplicate mutations).
- [ ] **v1.1 (Planned Extension):** Redis outside the money path for distributed rate limiting (`429` + `Retry-After`) or reconciliation job queues.

## Local Setup

Setup instructions (`docker compose up`, environment variables, migrations, and integration tests against PostgreSQL `18.7`) will be added in **Phase 0** once the application skeleton is committed.

## Out of Scope (v1.0)

- Full e-money issuer regulatory compliance (e-KYC, statutory balance caps, AML/CFT reporting, disaster recovery center).
- Microservices decomposition, cross-node distributed locking, and multi-region deployment.
- Bi-temporal ledger adjustments (optional post-portfolio) and a full-scale graphical UI.
