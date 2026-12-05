# Safe Return — Technical Architecture

Dec 5, 2026 · @Simon Grønborg Olsen

This document describes how Safe Return v1 is built: its components, the technology behind them, the services it depends on, and the mechanisms that make the rules in [SPEC.md](../product/SPEC.md) hold. Behaviour and vocabulary live in SPEC.md and [GLOSSARY.md](../product/GLOSSARY.md); the schema lives in [data-model.dbml](data-model.dbml). The schema changes this architecture needed are listed under [Data-model changes made for this architecture](#data-model-changes-made-for-this-architecture).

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
    SH["Render Shell<br/>CLI: create account, restore"]
  end

  subgraph Neon["Neon · Frankfurt"]
    PG[(Postgres<br/>app data, sessions,<br/>audit events, job queue)]
  end

  RS[Resend<br/>transactional email]

  U -- "HTTPS, one origin<br/>/ (PWA) and /api" --> WEB
  WEB -- "pooled: app_user (RLS), app_auth<br/>direct: app_worker (jobs),<br/>app_maintenance (purge)" --> PG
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
| **Worker** | pg-boss consumer in the same Node process | Sends queued emails through Resend with retries; runs the daily purge of accounts deleted more than 30 days ago (E-36) and of unconfirmed accounts whose sign-up invitation has expired (E-31). |
| **Platform operator CLI** | Thin Node entry point in the same repo, run from Render Shell; its logic is the API's `operator` module | Exactly two commands (E-38): `create-account <email>` and `restore-account <account-id>`. No web page or endpoint offers these. |
| **Database** | Neon Postgres 17, Frankfurt | All state: accounts, invitations, users, items, loans, auth sessions and tokens, audit events, job queue. |
| **Email** | Resend, `eu-west-1` sending region | Magic links, invitations, sign-up invitations (later: confirmations and reminders, X6). |

### Code layout

A pnpm workspace monorepo:

```
apps/web        React PWA (Vite, TanStack Router, TanStack Query)
apps/api        Hono API, Better Auth, pg-boss worker
apps/cli        Platform operator CLI: argument parsing only; calls the operator module in apps/api
packages/db     Drizzle schema, migrations, RLS policies, DB roles
packages/shared Zod schemas and types shared by web and API (E-24)
```

Backend modules inside `apps/api` follow the spec's areas: `auth`, `accounts`, `users` (with invitations), `items`, `loans`, `audit`, `email`, plus `operator` for the two CLI commands. Modules call each other through plain functions, not HTTP; it is one deployable.

## Technology choices

| Area | Choice | Why | Rejected |
| --- | --- | --- | --- |
| Language | TypeScript everywhere | One language for PWA, API and CLI; validation schemas shared between client and server (E-24). | C#, Python, Go backends: a second language for a small team. |
| Frontend | Vite + React, TanStack Router + Query, `vite-plugin-pwa` | Static build served from the API origin; full control of the PWA manifest and service worker (E-25); a good base for in-app camera scanning later (X4). | Next.js / Remix / SvelteKit: they blur the API boundary that RLS and the 403/404 rules depend on. |
| API | Hono on Node.js | Small, typed, fast; middleware model fits the per-request pipeline (session → user → account → transaction). | Express (dated typing), Fastify (fine, heavier). |
| Data access | Drizzle ORM + drizzle-kit migrations | SQL-shaped and typed; partial unique indexes and RLS policies are plain SQL in migrations; easy to wrap each request in one transaction. | Prisma: RLS and partial indexes need workarounds. Kysely: more hand-written migrations. |
| Validation | Zod, in `packages/shared` | Same rules and plain-language messages on client and server (E-24). | — |
| Auth | Better Auth, self-run in the API, magic-link plugin | Passwordless sign-in (E-20) with sessions in our own Postgres, our own email sender, and full control over who may sign in. | Neon Auth (managed Better Auth): standalone frontend + backend setups are not yet supported and our rules (invitation-only, one account per email) would sit outside our schema. Hosted IdPs: another vendor holding user emails. Stateless JWTs: can't cut access at once (E-36). |
| Database | Neon Postgres, Frankfurt | Managed, EU-hosted; throwaway branches for CI tests, in a separate test project; point-in-time restore covers daily backups (E-28). | Render Postgres: one vendor fewer but no branching. |
| Jobs | pg-boss | Durable queue and cron schedules in the same database; a job for one of our own changes (an invitation, a new account) is enqueued in the same transaction as the change, through pg-boss's `db` option, so no such email is lost or sent for a rolled-back change. Magic-link emails are enqueued from Better Auth's callback on a separate connection, best effort. Delivery is at-least-once. No Redis. | Inline sends + host cron: lost emails, no retries. Inngest / Trigger.dev: another vendor. |
| Hosting | Render web service, Frankfurt | One service serves PWA and API from one origin, so the session cookie is first-party and there is no CORS. Shell access runs the CLI. | Fly.io (more ops), Vercel / Cloudflare (no long-running worker, CLI needs another home). |
| Email | Resend | Simple API, React Email templates, own domain with SPF, DKIM and DMARC. | Mailgun EU, Lettermint: EU data storage, less convenient. |
| Runtime and tooling | Node 26 LTS; `pg` driver; ESLint, Prettier, Vitest, Playwright | Versions pinned in the repo, the same locally, in CI and in the Docker image. Details in [initialization plan](../development/INITIALIZATION_PLAN.md). | — |
| Observability | Render logs (structured JSON via `pino`) + Render health check on `/api/health` | Enough for v1 at this size. | Sentry, OpenTelemetry: deferred (see open questions). |
| CI/CD | GitHub Actions + Render auto-deploy | CI: format check, lint, typecheck, unit and integration tests, production build, browser tests. Render deploys `main` to production. | Staging environment and manual promotion: deferred. |

## Services and sub-processors

These vendors process personal data (names, emails, phones of users) and go on the sub-processor list.

| Service | Use | Region / data location | Notes |
| --- | --- | --- | --- |
| Render | Runs the web service and CLI | Frankfurt (EU) | Starter or Standard instance; one instance in v1. |
| Neon | Postgres | Frankfurt (`aws-eu-central-1`) | Plan must include enough restore history for E-28 (see open questions). |
| Resend | Transactional email | Sends from `eu-west-1`; **account data and email logs stored in the US** | Covered by Resend's DPA (SCCs) and the EU-US Data Privacy Framework. Accepted on 5 Dec 2026. |
| GitHub | Source code, CI | — | No production data in CI; tests use throwaway branches in a separate fixture-only Neon project. |

## Key mechanisms

### Request pipeline

Every `/api` request except sign-in, invitation acceptance and health goes through the same middleware chain:

1. **Session.** Better Auth reads the session cookie and loads the session from Postgres. No cookie cache: every request hits the sessions table, so deactivation and account deletion take effect on the next request.
2. **User.** Load the user, as `app_auth`. Reject with 401 if the user is deactivated.
3. **Transaction.** Open one transaction for the request as `app_user` and run `select set_config('app.account_id', <id>, true)` and `set_config('app.user_id', <id>, true)`. All queries in the request run in it. The first one reads the user's account; reject with 401 if it has `deleted_at` set.
4. **Role check.** Route-level guards (`requireRole('admin')`, `requireOwner()`) return 403 (E-21).
5. **Handler.** Validates input with the shared Zod schema, applies the business rule, writes audit events and enqueues jobs, all in the same transaction.

### Account isolation (E-32)

Two layers, so one forgotten `WHERE` cannot leak another account's data:

- **Application.** Repository functions always filter by the request's `account_id`.
- **Postgres RLS.** Every account-scoped table has `ENABLE ROW LEVEL SECURITY` and `FORCE ROW LEVEL SECURITY` with a policy for `app_user`: `account_id = current_setting('app.account_id')::uuid` (on `accounts` itself, `id = ...`). If the setting is missing or empty, the expression fails and the query errors rather than returning everything. Policies are per role, because under forced RLS a grant alone shows no rows: `app_auth` has its own policy on `users` for its lookups before the account is known, and `app_maintenance` has explicit policies on the tables the CLI and the purge need.
- **Database roles.**
  - `app_owner` owns the schema; used only by migrations.
  - `app_user` is what the API uses for account data.
  - `app_auth` is used only by the auth module, for the steps that happen before an account is known (look up a user by email, read a session, find an invitation's account). It can reach only the users, sessions, verification-token and auth-identity tables, plus one function, `invitation_account(token_hash)` (see Sign-in and invitations).
  - `app_worker` is used only by the email worker to consume jobs. It has rights on the `pgboss` schema only: no application tables.
  - `app_maintenance` works across accounts through its own explicit RLS policies, written in the migrations; used only by the CLI and the purge job.
  - No role has `BYPASSRLS` or membership of Neon's `neon_superuser`. Neon documents `BYPASSRLS` only as part of that broad role.
- **404, not 403.** Another account's row is invisible under RLS, so fetching it by id returns 404, as E-32 requires.
- **Tests.** An integration test suite creates two accounts and asserts that every endpoint returns 404 or an empty list for the other account's ids.

Neon's pooler runs PgBouncer in transaction mode; `set_config(..., true)` is transaction-local, so it is safe with pooling.

### Sign-in and invitations (E-02, E-20, E-31, E-37)

- **Magic link.** A user enters their email; Better Auth stores a one-time token in `verification_tokens` and the worker emails the link. Hashed storage and the 15-minute expiry are set explicitly (`storeToken: 'hashed'`, `expiresIn`); Better Auth's defaults are plain text and 5 minutes. The email job is enqueued from Better Auth's callback, outside the token write's transaction: if the enqueue fails, sign-in returns an error and the user asks again. Opening it creates a row in `sessions`: an opaque token in an `HttpOnly`, `Secure`, `SameSite=Lax` cookie, 30-day sliding expiry. Rate-limited by Better Auth's built-in limiter (by default 5 requests a minute on these endpoints) plus our own per-email check: at most 3 magic-link requests for one address in 15 minutes.
- **No open sign-up.** The magic-link plugin runs with `disableSignUp` set (it is off by default): an email with no user gets the same "check your inbox" response and no email is sent, so the form does not reveal who has an account.
- **Invitations.** Our own `invitations` table, not a Better Auth plugin. Every invitation belongs to an account, but the person opening the link has no session, so the account is not yet known. The API calls `invitation_account(token_hash)` as `app_auth`: a `SECURITY DEFINER` function with a fixed search path that returns only the account id of a valid invitation (not expired, not revoked, not used, not replaced by a resend). The rest runs as `app_user` in one account-scoped transaction under RLS: re-check the invitation, create the user, set `accepted_at`, and start a session.
- **Account sign-up (E-31).** `create-account <email>` inserts an account with `confirmed_at` null and no name, an invitation with role `owner` and no `invited_by`, an audit event and the email job, in one transaction. Accepting that invitation also sets the account's name and `confirmed_at`. Running the command again for an email with an unconfirmed account replaces the token and expiry on the same invitation.
- **One account per email (E-33).** The global unique index on `users.email`, checked again when an admin invites.
- **Better Auth's user model** maps onto our `users` table (with `account_id`, `role`, `status`, `phone` as extra fields), so there is one user record, not two.

### Borrowing and concurrency (E-14, E-22)

Borrow inserts a loan with status `active`. The partial unique index `one_current_loan_per_item` makes a second insert for the same item fail; the API turns that unique-violation (`23505`) into a 409 with "Just borrowed by someone else". No locks, no read-then-write race. The same insert also checks, in SQL, that the item is not archived and the borrower is active (business rule 4).

### Audit trail (E-23)

An append-only `audit_events` table, written by the handler in the same transaction as the change: `account_id`, `actor_user_id`, `action` (e.g. `item.created`, `item.updated`, `item.archived`, `loan.borrowed`, `loan.returned`, `user.invited`, `user.deactivated`, `ownership.transferred`), `entity_type`, `entity_id`, `changes` (jsonb with before / after for updates), `at`. `app_user` may only `INSERT` and `SELECT` it. Item detail and loan history read from it. Events are removed only by the account purge.

### Account deletion, purge and restore (E-36, E-38)

- **Delete.** Sets `accounts.deleted_at` and deletes all the account's sessions in one transaction. `sessions` is not account-scoped and `app_user` has no rights on it, so the handler calls a `SECURITY DEFINER` function that deletes the sessions of the transaction's account, or of one user in it. Deactivating a user (E-02) uses the same function. The request pipeline rejects any further request from the account's users.
- **Purge.** A daily pg-boss cron job (as `app_maintenance`) hard-deletes accounts with `deleted_at` older than 30 days, and unconfirmed accounts whose sign-up invitation has expired (E-31), with all their rows, in one transaction per account. Photos (Extra) will be deleted from object storage by the same job.
- **Queued email.** Email jobs hold the raw link. Completed and failed jobs are deleted from the queue within 7 days of creation, the longest life of any link, so the purge needs no queue step.
- **Restore.** `restore-account` clears `deleted_at` if it is within 30 days; users then sign in again with a fresh magic link.
- **Backups.** Neon's point-in-time restore keeps purged data for the length of its history window. The privacy notice should state that purged data leaves backups within that window.

### Platform operator CLI (E-38)

`apps/cli` is a thin entry point: it parses arguments and calls the `operator` module in `apps/api`, which holds both commands' logic next to the account, audit and email code it uses. It is built into the same Docker image as the API. The platform operator runs it through Render Shell, so "access to the server" means a Render account with access to the service, protected by Render's own sign-in and two-factor authentication. It connects as `app_maintenance`, logs each command as a structured log line, and writes an audit event with no actor. There is no HTTP route for any operator function.

### Time zones (E-28)

All timestamps are `timestamptz`, written in UTC. The API returns ISO-8601 UTC strings plus the account's time zone; the PWA formats them with `Intl.DateTimeFormat` in that zone.

### Performance (E-27)

Lists are paginated on the server (keyset pagination, 50 rows a page), with indexes on `(account_id, name)`, `(account_id, asset_tag)` and `loans(user_id) WHERE status = 'active'`. At up to 1,000 items and 500 users in one account this comfortably meets the 2-second target on a single instance.

### Security baseline

- TLS everywhere (Render-managed certificates); HSTS.
- Content Security Policy restricted to our origin; no third-party scripts in v1.
- CSRF: same-origin `SameSite=Lax` cookie, plus an origin check on every state-changing request: Better Auth's own on `/api/auth`, and a Hono middleware on all other `/api` routes that rejects requests whose `Origin` is not the app's.
- Secrets (database URLs, Resend key, Better Auth secret) in Render environment variables, never in the repo.
- Dependencies checked by Dependabot.

## Environments and delivery

| Environment | Where | Data | How it gets code |
| --- | --- | --- | --- |
| Local | Docker Compose Postgres or a personal Neon branch | Seed fixtures | — |
| CI | GitHub Actions + a throwaway branch per run in a separate fixture-only Neon project; pull requests from forks use a Postgres 17 service container and no secrets | Fixtures | Every push and pull request: format check, lint, typecheck, unit tests, integration tests (incl. isolation and double-borrow tests), production build, browser tests. |
| Production | Render web service + the production Neon project's default branch | Real | Render auto-deploys `main` after CI passes. Migrations run as Render's pre-deploy command, as `app_owner`. |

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
2. **Sign-in tables** for Better Auth: `sessions`, `verification_tokens` (magic-link tokens, stored hashed by configuration) and `auth_identities`. The last is Better Auth's required provider-account model, renamed so that "account" keeps meaning an organisation; with magic-link-only sign-in it is expected to stay empty. Better Auth's user model is mapped onto `users`, which gains `email_verified` (always true) and `updated_at`; Better Auth's optional `image` field is left unmapped.
3. **`account_id` on `loans`**, copied from the item, so the RLS policy is a simple column check rather than a subquery on items. Composite foreign keys to `items (id, account_id)` and `users (id, account_id)` keep it consistent. The checklist tables can follow the same pattern when X8 is built.
4. **pg-boss's own schema** (`pgboss`) is installed and upgraded by the migration step as `app_owner`, never by the running service, and noted, not modelled, in DBML.
5. **Accounts are created before sign-up** (E-31): `accounts` gains `confirmed_at` and `name` is null until confirmation; `account_id` is now required on `invitations` and `audit_events`.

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
| Account sign-up | The CLI creates an unconfirmed account; accepting its sign-up invitation confirms it; purged if the invitation expires |
| Invitation lookup before sign-in | One `SECURITY DEFINER` function returning the account id; the rest as `app_user` under RLS |
| Job queue schema and worker | `pgboss` schema installed by migrations; email worker connects as `app_worker` |
| CSRF | Origin-check middleware on all `/api` routes, alongside Better Auth's |
| CI database | Separate fixture-only Neon project; Postgres container for forks |
| Email guarantee | Same-transaction enqueue for invitations and account creation; magic links best effort; at-least-once delivery |
| Cross-account access | Explicit RLS policies for `app_maintenance`; no `BYPASSRLS` |
| Better Auth provider-account table | Added as `auth_identities` |
| Queued email retention | Completed and failed jobs deleted within 7 days |
| Session deletion | A `SECURITY DEFINER` function called in the delete / deactivate transaction |
| Operator logic | `operator` module in `apps/api`; `apps/cli` is a thin entry point |
| Per-email sign-in limit | 3 magic-link requests per address per 15 minutes |
