# Safe Return — Technical Architecture

Dec 5, 2026 · @Simon Grønborg Olsen

This document describes how Safe Return v1 is built: its components, the technology behind them, the services it depends on, and the mechanisms that make the rules in [SPEC.md](SPEC.md) hold. Behaviour and vocabulary live in SPEC.md and [GLOSSARY.md](GLOSSARY.md); the schema lives in [data-model.dbml](data-model.dbml). The schema changes this architecture needed are listed under [Data-model changes made for this architecture](#data-model-changes-made-for-this-architecture).

## Summary

One TypeScript codebase produces three things: a React PWA, a JSON API, and a platform operator CLI. The PWA and API are served from a single Render web service in Frankfurt on one origin. Data lives in Neon Postgres (Frankfurt), with account isolation enforced twice: in application code and by Postgres row-level security (RLS). Sign-in is magic-link only, built on Better Auth running inside the API, with mail sent through Resend. Background work (email sending, the 30-day purge) runs on pg-boss, a job queue stored in the same Postgres database.

## System context

```mermaid
flowchart LR
  subgraph Users
    U[Owner / Admin / Member<br/>browser or installed PWA]
  end
  OP[Platform operator]

  subgraph Render["Render · Frankfurt"]
    WEB["Web service<br/>Hono API + static PWA<br/>+ pg-boss worker"]
    SH["Render Shell<br/>CLI: sign-up invitation, restore"]
  end

  subgraph Neon["Neon · Frankfurt"]
    PG[(Postgres<br/>app data, sessions,<br/>audit events, job queue)]
  end

  RS[Resend<br/>transactional email]

  U -- "HTTPS, one origin<br/>/ (PWA) and /api" --> WEB
  WEB -- "pooled connection<br/>role app_user (RLS)" --> PG
  WEB -- "send magic links,<br/>invitations" --> RS
  RS -- email --> U
  OP -- "render shell" --> SH
  SH -- "direct connection<br/>role app_maintenance" --> PG
```

## Components

| Component | What it is | Responsibilities |
| --- | --- | --- |
| **Web app (PWA)** | Vite + React single-page app, installable PWA | Every screen in the v1 screen table: admin screens (desktop and tablet) and borrow / return screens (phone, ≥ 360 px). No offline borrowing: every borrow and return goes to the server. |
| **API** | Hono on Node.js, under `/api` | Auth, authorisation, validation, all business rules (borrow, return, archive, invite, ownership), audit events, enqueueing email. The only thing that talks to the database for users. |
| **Worker** | pg-boss consumer in the same Node process | Sends queued emails through Resend with retries; runs the daily purge of accounts deleted more than 30 days ago (E-36). |
| **Platform operator CLI** | Node script in the same repo, run from Render Shell | Exactly two commands (E-38): `signup-invite <email>` and `restore-account <account>`. No web page or endpoint offers these. |
| **Database** | Neon Postgres 17, Frankfurt | All state: accounts, invitations, users, items, loans, auth sessions and tokens, audit events, job queue. |
| **Email** | Resend, `eu-west-1` sending region | Magic links, invitations, sign-up invitations (later: confirmations and reminders, X6). |

### Code layout

A pnpm workspace monorepo:

```
apps/web        React PWA (Vite, TanStack Router, TanStack Query)
apps/api        Hono API, Better Auth, pg-boss worker
apps/cli        Platform operator CLI
packages/db     Drizzle schema, migrations, RLS policies, DB roles
packages/shared Zod schemas and types shared by web and API (E-24)
```

Backend modules inside `apps/api` follow the spec's areas: `auth`, `accounts`, `users` (with invitations), `items`, `loans`, `audit`, `email`. Modules call each other through plain functions, not HTTP; it is one deployable.

## Technology choices

| Area | Choice | Why | Rejected |
| --- | --- | --- | --- |
| Language | TypeScript everywhere | One language for PWA, API and CLI; validation schemas shared between client and server (E-24). | C#, Python, Go backends: a second language for a small team. |
| Frontend | Vite + React, TanStack Router + Query, `vite-plugin-pwa` | Static build served from the API origin; full control of the PWA manifest and service worker (E-25); a good base for in-app camera scanning later (X4). | Next.js / Remix / SvelteKit: they blur the API boundary that RLS and the 403/404 rules depend on. |
| API | Hono on Node.js | Small, typed, fast; middleware model fits the per-request pipeline (session → user → account → transaction). | Express (dated typing), Fastify (fine, heavier). |
| Data access | Drizzle ORM + drizzle-kit migrations | SQL-shaped and typed; partial unique indexes and RLS policies are plain SQL in migrations; easy to wrap each request in one transaction. | Prisma: RLS and partial indexes need workarounds. Kysely: more hand-written migrations. |
| Validation | Zod, in `packages/shared` | Same rules and plain-language messages on client and server (E-24). | — |
| Auth | Better Auth, self-run in the API, magic-link plugin | Passwordless sign-in (E-20) with sessions in our own Postgres, our own email sender, and full control over who may sign in. | Neon Auth (managed Better Auth): standalone frontend + backend setups are not yet supported and our rules (invitation-only, one account per email) would sit outside our schema. Hosted IdPs: another vendor holding user emails. Stateless JWTs: can't cut access at once (E-36). |
| Database | Neon Postgres, Frankfurt | Managed, EU-hosted; branch-per-pull-request for tests; point-in-time restore covers daily backups (E-28). | Render Postgres: one vendor fewer but no branching. |
| Jobs | pg-boss | Durable queue and cron schedules in the same database; a job is enqueued in the same transaction as the change that causes it, so no email is lost or sent for a rolled-back change. No Redis. | Inline sends + host cron: lost or duplicate emails. Inngest / Trigger.dev: another vendor. |
| Hosting | Render web service, Frankfurt | One service serves PWA and API from one origin, so the session cookie is first-party and there is no CORS. Shell access runs the CLI. | Fly.io (more ops), Vercel / Cloudflare (no long-running worker, CLI needs another home). |
| Email | Resend | Simple API, React Email templates, own domain with SPF, DKIM and DMARC. | Mailgun EU, Lettermint: EU data storage, less convenient. |
| Observability | Render logs (structured JSON via `pino`) + Render health check on `/api/health` | Enough for v1 at this size. | Sentry, OpenTelemetry: deferred (see open questions). |
| CI/CD | GitHub Actions + Render auto-deploy | CI: lint, typecheck, tests. Render deploys `main` to production. | Staging environment and manual promotion: deferred. |

## Services and sub-processors

These vendors process personal data (names, emails, phones of users) and go on the sub-processor list.

| Service | Use | Region / data location | Notes |
| --- | --- | --- | --- |
| Render | Runs the web service and CLI | Frankfurt (EU) | Starter or Standard instance; one instance in v1. |
| Neon | Postgres | Frankfurt (`aws-eu-central-1`) | Plan must include enough restore history for E-28 (see open questions). |
| Resend | Transactional email | Sends from `eu-west-1`; **account data and email logs stored in the US** | Covered by Resend's DPA (SCCs) and the EU-US Data Privacy Framework. Accepted on 5 Dec 2026. |
| GitHub | Source code, CI | — | No production data in CI; tests use throwaway Neon branches with fixture data. |

## Key mechanisms

### Request pipeline

Every `/api` request except sign-in, invitation acceptance and health goes through the same middleware chain:

1. **Session.** Better Auth reads the session cookie and loads the session from Postgres. No cookie cache: every request hits the sessions table, so deactivation and account deletion take effect on the next request.
2. **User.** Load the user and their account. Reject with 401 if the user is deactivated or the account has `deleted_at` set.
3. **Transaction.** Open one transaction for the request and run `select set_config('app.account_id', <id>, true)` and `set_config('app.user_id', <id>, true)`. All queries in the request run in it.
4. **Role check.** Route-level guards (`requireRole('admin')`, `requireOwner()`) return 403 (E-21).
5. **Handler.** Validates input with the shared Zod schema, applies the business rule, writes audit events and enqueues jobs, all in the same transaction.

### Account isolation (E-32)

Two layers, so one forgotten `WHERE` cannot leak another account's data:

- **Application.** Repository functions always filter by the request's `account_id`.
- **Postgres RLS.** Every account-scoped table has `ENABLE ROW LEVEL SECURITY` and `FORCE ROW LEVEL SECURITY` with a policy `account_id = current_setting('app.account_id')::uuid`. If the setting is missing, `current_setting` fails and the query errors rather than returning everything.
- **Database roles.**
  - `app_owner` owns the schema; used only by migrations.
  - `app_user` is what the API uses for account data; it has no `BYPASSRLS`.
  - `app_auth` is used only by the auth module, for the steps that happen before an account is known (look up a user by email, read a session). It can reach only the users, sessions and verification-token tables.
  - `app_maintenance` has `BYPASSRLS`; used only by the CLI and the purge job.
- **404, not 403.** Another account's row is invisible under RLS, so fetching it by id returns 404, as E-32 requires.
- **Tests.** An integration test suite creates two accounts and asserts that every endpoint returns 404 or an empty list for the other account's ids.

Neon's pooler runs PgBouncer in transaction mode; `set_config(..., true)` is transaction-local, so it is safe with pooling.

### Sign-in and invitations (E-02, E-20, E-31, E-37)

- **Magic link.** A user enters their email; Better Auth stores a hashed one-time token in `verification_tokens` (15-minute expiry) and the worker emails the link. Opening it creates a row in `sessions`: an opaque token in an `HttpOnly`, `Secure`, `SameSite=Lax` cookie, 30-day sliding expiry. Rate-limited per email and per IP.
- **No open sign-up.** The magic-link plugin runs with sign-up disabled: an email with no user gets the same "check your inbox" response and no email is sent, so the form does not reveal who has an account.
- **Invitations.** Our own `invitations` table, not a Better Auth plugin. Accepting validates the token (not expired, not revoked, not used, not replaced by a resend), creates the user (and, for a sign-up invitation, the account with that user as owner) in one transaction, sets `accepted_at`, and starts a session.
- **One account per email (E-33).** The global unique index on `users.email`, checked again when an admin invites.
- **Better Auth's user model** maps onto our `users` table (with `account_id`, `role`, `status`, `phone` as extra fields), so there is one user record, not two.

### Borrowing and concurrency (E-14, E-22)

Borrow inserts a loan with status `active`. The partial unique index `one_current_loan_per_item` makes a second insert for the same item fail; the API turns that unique-violation (`23505`) into a 409 with "Just borrowed by someone else". No locks, no read-then-write race. The same insert also checks, in SQL, that the item is not archived and the borrower is active (business rule 4).

### Audit trail (E-23)

An append-only `audit_events` table, written by the handler in the same transaction as the change: `account_id`, `actor_user_id`, `action` (e.g. `item.created`, `item.updated`, `item.archived`, `loan.borrowed`, `loan.returned`, `user.invited`, `user.deactivated`, `ownership.transferred`), `entity_type`, `entity_id`, `changes` (jsonb with before / after for updates), `at`. `app_user` may only `INSERT` and `SELECT` it. Item detail and loan history read from it. Events are removed only by the account purge.

### Account deletion, purge and restore (E-36, E-38)

- **Delete.** Sets `accounts.deleted_at` and deletes all the account's sessions in one transaction. The request pipeline rejects any further request from the account's users.
- **Purge.** A daily pg-boss cron job (as `app_maintenance`) hard-deletes accounts with `deleted_at` older than 30 days, with all their rows, in one transaction per account. Photos (Extra) will be deleted from object storage by the same job.
- **Restore.** `restore-account` clears `deleted_at` if it is within 30 days; users then sign in again with a fresh magic link.
- **Backups.** Neon's point-in-time restore keeps purged data for the length of its history window. The privacy notice should state that purged data leaves backups within that window.

### Platform operator CLI (E-38)

Built from `apps/cli` into the same Docker image as the API. The platform operator runs it through Render Shell, so "access to the server" means a Render account with access to the service, protected by Render's own sign-in and two-factor authentication. It connects as `app_maintenance`, logs each command as a structured log line, and writes an audit event with no actor. There is no HTTP route for any operator function.

### Time zones (E-28)

All timestamps are `timestamptz`, written in UTC. The API returns ISO-8601 UTC strings plus the account's time zone; the PWA formats them with `Intl.DateTimeFormat` in that zone.

### Performance (E-27)

Lists are paginated on the server (keyset pagination, 50 rows a page), with indexes on `(account_id, name)`, `(account_id, asset_tag)` and `loans(user_id) WHERE status = 'active'`. At up to 1,000 items and 500 users in one account this comfortably meets the 2-second target on a single instance.

### Security baseline

- TLS everywhere (Render-managed certificates); HSTS.
- Content Security Policy restricted to our origin; no third-party scripts in v1.
- CSRF: same-origin `SameSite=Lax` cookie plus Better Auth's origin check on state-changing requests.
- Secrets (database URLs, Resend key, Better Auth secret) in Render environment variables, never in the repo.
- Dependencies checked by Dependabot.

## Environments and delivery

| Environment | Where | Data | How it gets code |
| --- | --- | --- | --- |
| Local | Docker Compose Postgres or a personal Neon branch | Seed fixtures | — |
| CI | GitHub Actions + a throwaway Neon branch per run | Fixtures | Every push and pull request: lint, typecheck, unit tests, integration tests (incl. isolation and double-borrow tests). |
| Production | Render web service + Neon `main` branch | Real | Render auto-deploys `main` after CI passes. Migrations run as Render's pre-deploy command, as `app_owner`. |

Migrations must be backward compatible with the running version (expand, then contract), because the old instance serves traffic until the new one passes its health check.

## Readiness for the Extras

| Extra | What the architecture already provides | What it will add |
| --- | --- | --- |
| X1 Due dates, X6 Notifications | pg-boss cron schedules and the email module | Reminder jobs |
| X2 Reservations | Loan statuses and the partial unique index pattern | An exclusion constraint on date ranges for overlap checks (X-06) |
| X3 QR stickers, X4 Phone app | The PWA and SPA routing (`/q/:id`) | A camera scanner library in the PWA |
| X7 / X8 Photos and checklists | — | Object storage in the EU, uploaded through signed URLs; purge job deletes photos |
| X10 Return check | `awaiting_check` already in the unique index | Admin email via the existing queue |
| X9 Billing | — | A payment provider and webhooks |

## Data-model changes made for this architecture

Applied to `data-model.dbml` and SPEC.md on 5 Dec 2026:

1. **`audit_events` table** (E-23), as described above.
2. **Sign-in tables** for Better Auth: `sessions` and `verification_tokens` (magic-link tokens, stored hashed). Better Auth's user model is mapped onto `users`, which gains `email_verified` (always true) and `updated_at`; Better Auth's optional `image` field is left unmapped.
3. **`account_id` on `loans`**, copied from the item, so the RLS policy is a simple column check rather than a subquery on items. Composite foreign keys to `items (id, account_id)` and `users (id, account_id)` keep it consistent. The checklist tables can follow the same pattern when X8 is built.
4. **pg-boss's own schema** (`pgboss`) is created by pg-boss itself and noted, not modelled, in DBML.

## Open questions

| Question | Why it matters | Suggested answer |
| --- | --- | --- |
| Which Neon plan, and how much restore history? | E-28 asks for daily backups; restore history depends on the plan. It also sets how long purged data lingers. | A paid plan with 7 days of history; record it in the privacy notice. |
| Error tracking | With logs only, front-end errors in users' browsers are invisible. | Add Sentry (EU region) before the first real customer. |
| Staging | CI deploys straight to production; there is nowhere to try a migration on real-shaped data. | Accept for v1; add a Render preview environment on a Neon branch once there are paying accounts. |
| Object storage for photos (X7, X8) | Not needed in v1, but it decides the purge job and upload design. | An S3-compatible EU store (e.g. Cloudflare R2 with EU jurisdiction, or Scaleway). Decide with X7. |
| Domain and email sender | Magic links need a stable domain with SPF, DKIM and DMARC before launch. | One domain for the app and a subdomain for mail, e.g. `mail.<domain>`. |

## Decisions (5 Dec 2026)

| Question | Decision |
| --- | --- |
| Language | TypeScript for web, API and CLI |
| Backend shape | Modular monolith: one web service serving PWA and API, plus a CLI from the same codebase |
| Frontend | Vite + React SPA, installable PWA |
| API | Hono on Node.js |
| Data access | Drizzle ORM |
| Database | Neon Postgres, Frankfurt |
| Account isolation | Application filter plus Postgres RLS |
| Auth | Better Auth run inside the API, magic link only, sessions in Postgres |
| Email | Resend; US data storage accepted under SCCs and the Data Privacy Framework |
| Hosting | Render, Frankfurt, one origin |
| Background jobs | pg-boss in Postgres |
| Audit trail | Append-only `audit_events` table |
| Observability and CI | Render logs and health check; GitHub Actions for tests; auto-deploy `main` to production |
| Platform operator | CLI only, via Render Shell, as `app_maintenance` |
