# Shelfed — Technical Architecture

Dec 5, 2026, updated Dec 7, 2026 · @Simon Grønborg Olsen

This document describes how Shelfed v1 is built: its components, the technology behind them, the services it depends on, and the mechanisms that make the rules in [PRODUCT.md](../product/PRODUCT.md) and its context cards hold. PRODUCT.md and its context cards are the source of truth for behaviour: where this document and a card disagree, the card wins and this document is corrected. Behaviour and vocabulary live in PRODUCT.md, its [context cards](../product/contexts/) (C01–C25) and [GLOSSARY.md](../product/GLOSSARY.md); E-ids refer to the frozen [SPEC.md](../product/SPEC.md); the schema lives in [data-model.dbml](data-model.dbml). The schema changes this architecture needed are listed under [Data-model changes made for this architecture](#data-model-changes-made-for-this-architecture).

## Summary

One TypeScript codebase produces three things: a React PWA, a JSON API, and a platform operator CLI. The PWA and API are served from a single Render web service in Frankfurt on one origin. Data lives in Neon Postgres (Frankfurt), with account isolation enforced twice: in application code and by Postgres row-level security (RLS). Sign-in is magic-link only, built on Better Auth running inside the API, with mail sent through Resend. Background work (email sending; scheduled sweeps that cancel deactivated users' claims, check and expire reservations and send due and overdue reminders; the 30-day purge) runs on pg-boss, a job queue stored in the same Postgres database.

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
  WEB -- "pooled: app_user (RLS), app_auth<br/>direct: app_worker (jobs),<br/>app_maintenance (purge, sweeps)" --> PG
  WEB -- "send magic links, invitations,<br/>notifications, reminders" --> RS
  RS -- email --> U
  OP -- "render shell" --> SH
  SH -- "direct connection<br/>role app_maintenance" --> PG
```

## Components

| Component | What it is | Responsibilities |
| --- | --- | --- |
| **Web app (PWA)** | Vite + React single-page app, installable PWA | Every screen in the v1 screen table: admin screens (desktop and tablet) and borrow, reserve, pass-on and return screens (phone, ≥ 360 px). Includes the camera QR scanner with manual code entry (C11, E-52), the availability and timeline calendars, and sticker sheets as print or PDF (C09). No offline borrowing: every request, reservation and return goes to the server. |
| **API** | Hono on Node.js, under `/api` | Auth, authorisation, validation, all business rules (loan requests and pass-on requests and their approval, reservations, loans, returns, archive, invite, ownership), audit events, enqueueing email. The only thing that talks to the database for users. |
| **Worker** | pg-boss consumer in the same Node process | Sends queued emails through Resend with retries. Runs the [scheduled jobs](#scheduled-jobs-c04-c23-c24): cancelling deactivated users' claims (C04), reservation start checks and expiry (C23), due and overdue reminders (C24), and the daily purge of accounts deleted more than 30 days ago (E-36) and of unconfirmed accounts whose sign-up invitation has expired (E-31). |
| **Platform operator CLI** | Thin Node entry point in the same repo, run from Render Shell; its logic is the API's `operator` module | Exactly two commands (E-38): `create-account <email>` and `restore-account <account-id>`. No web page or endpoint offers these. |
| **Database** | Neon Postgres 17, Frankfurt | All state: accounts, invitations, users, items, loans, auth sessions and tokens, audit events, job queue. |
| **Email** | Resend, `eu-west-1` sending region | Magic links, invitations, sign-up invitations, and every email in PRODUCT.md's [Who hears about what](../product/PRODUCT.md#who-hears-about-what): new loan requests, decisions and receipts for loan and pass-on requests, a pass-on request that became a loan request, returns handed back, items not back when a reservation starts, due and overdue reminders, and the explanation sent when a deactivated user or a deleted account's user asks to sign in. A new pass-on request sends no email: its keeper sees it in the app. Later: reservation confirmation and other X6 notifications. |

### Code layout

A pnpm workspace monorepo:

```
apps/web        React PWA (Vite, TanStack Router, TanStack Query)
apps/api        Hono API, Better Auth, pg-boss worker
apps/cli        Platform operator CLI: argument parsing only; calls the operator module in apps/api
packages/db     Drizzle schema, migrations, RLS policies, DB roles
packages/shared Zod schemas and types shared by web and API (E-24)
```

Backend modules inside `apps/api` follow PRODUCT.md's card groups: `auth`, `accounts`, `users` (with invitations), `items` (with QR codes), `requests` (loan requests and pass-on requests and their approval), `reservations`, `loans` (returns), `audit`, `email`, `schedule` (the scheduled jobs), plus `operator` for the two CLI commands. Modules call each other through plain functions, not HTTP; it is one deployable.

## Technology choices

| Area | Choice | Why | Rejected |
| --- | --- | --- | --- |
| Language | TypeScript everywhere | One language for PWA, API and CLI; validation schemas shared between client and server (E-24). | C#, Python, Go backends: a second language for a small team. |
| Frontend | Vite + React, TanStack Router + Query, `vite-plugin-pwa` | Static build served from the API origin; full control of the PWA manifest and service worker (E-25) and of the in-app camera scanner (E-52). | Next.js / Remix / SvelteKit: they blur the API boundary that RLS and the 403/404 rules depend on. |
| API | Hono on Node.js | Small, typed, fast; middleware model fits the per-request pipeline (session → user → account → transaction). | Express (dated typing), Fastify (fine, heavier). |
| Data access | Drizzle ORM + drizzle-kit migrations | SQL-shaped and typed; partial unique indexes and RLS policies are plain SQL in migrations; easy to wrap each request in one transaction. | Prisma: RLS and partial indexes need workarounds. Kysely: more hand-written migrations. |
| QR stickers and scanner | QR codes and sticker PDFs made in the browser (`qrcode`, `pdf-lib`); scanning with the browser's `BarcodeDetector` where available and a ZXing WebAssembly fallback (for example the `barcode-detector` polyfill), plus manual code entry | Stickers are built from item data the admin already has, so the server renders no PDFs; the scanner works on iOS and Android browsers without an app. Library versions are confirmed during the build. | Server-side PDF rendering (headless Chrome): heavy for one screen. |
| Validation | Zod, in `packages/shared` | Same rules and plain-language messages on client and server (E-24). | — |
| Auth | Better Auth, self-run in the API, magic-link plugin | Passwordless sign-in (E-20, C02) with a short-lived JWT (1 hour) in a cookie, renewed from a session in our own Postgres; our own email sender and full control over who may sign in. Requests are authenticated from the JWT alone, so sign-in stays simple and needs no database read per request. | Neon Auth (managed Better Auth): standalone frontend + backend setups are not yet supported and our rules (invitation-only, one account per email) would sit outside our schema. Hosted IdPs: another vendor holding user emails. Reading the session from Postgres on every request: cuts access at once, but more moving parts for a guarantee the product doesn't need; access ends at the next renewal instead (C04, C07). |
| Database | Neon Postgres, Frankfurt | Managed, EU-hosted; throwaway branches for CI tests, in a separate test project; point-in-time restore covers daily backups (E-28). | Render Postgres: one vendor fewer but no branching. |
| Jobs | pg-boss | Durable queue and cron schedules in the same database; a job for one of our own changes (an invitation, a new account, a loan request, a decision, a return, a reminder) is enqueued in the same transaction as the change, through pg-boss's `db` option, so no such email is lost or sent for a rolled-back change. Magic-link emails are enqueued from Better Auth's callback on a separate connection, best effort. Delivery is at-least-once. Scheduled jobs are short sweeps started by pg-boss cron. No Redis. | Inline sends + host cron: lost emails, no retries. Inngest / Trigger.dev: another vendor. |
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

1. **JWT.** Better Auth verifies the signed JWT cookie, with no database read. It carries the user id, account id and role, and lives 1 hour.
2. **Renewal.** When the JWT has expired, Better Auth loads the session from Postgres (30-day sliding expiry) as `app_auth`, loads the user, asks `user_account_deleted(user_id)` about their account, and issues a new JWT only if the user is active and the account not deleted; otherwise 401, and the app shows the plain sign-in page. Between sign-in and renewal nothing checks deactivation (C04) or account deletion (C07), so they take effect within an hour (C02).
3. **Transaction.** Open one transaction for the request as `app_user` and run `select set_config('app.account_id', <id>, true)` and `set_config('app.user_id', <id>, true)` from the JWT. All queries in the request run in it.
4. **Role check.** Route-level guards (`requireRole('admin')`, `requireOwner()`) check the role in the JWT and return 403 (E-21). A role change therefore also takes effect at the next renewal, up to an hour later; accepted for v1, to be revisited with auth after launch.
5. **Handler.** Validates input with the shared Zod schema, applies the business rule, writes audit events and enqueues jobs, all in the same transaction.

### Account isolation (R18, E-32)

Two layers, so one forgotten `WHERE` cannot leak another account's data:

- **Application.** Repository functions always filter by the request's `account_id`.
- **Postgres RLS.** Every account-scoped table has `ENABLE ROW LEVEL SECURITY` and `FORCE ROW LEVEL SECURITY` with a policy for `app_user`: `account_id = current_setting('app.account_id')::uuid` (on `accounts` itself, `id = ...`). If the setting is missing or empty, the expression fails and the query errors rather than returning everything. Policies are per role, because under forced RLS a grant alone shows no rows: `app_auth` has its own policy on `users` for its lookups before the account is known, and `app_maintenance` has explicit policies on the tables the CLI and the purge need, and may read account ids and time zones for the scheduled jobs.
- **Database roles.**
  - `app_owner` owns the schema; used only by migrations.
  - `app_user` is what the API uses for account data.
  - `app_auth` is used only by the auth module, for the steps that happen before an account is known (look up a user by email, read a session, find an invitation's account). It can reach only the users, sessions, verification-token and auth-identity tables, plus two `SECURITY DEFINER` functions with a fixed search path: `invitation_account(token_hash)` (see Sign-in and invitations) and `user_account_deleted(user_id)`, which returns only whether that user's account is deleted, for sign-in and renewal. It cannot read `accounts`.
  - `app_worker` is used only by the email worker to consume jobs. It has rights on the `pgboss` schema only: no application tables.
  - `app_maintenance` works across accounts through its own explicit RLS policies, written in the migrations; used only by the CLI, the purge job and the scheduled jobs' account list.
  - No role has `BYPASSRLS` or membership of Neon's `neon_superuser`. Neon documents `BYPASSRLS` only as part of that broad role.
- **404, not 403.** Another account's row is invisible under RLS, so fetching it by id returns 404, as E-32 requires.
- **Tests.** An integration test suite creates two accounts and asserts that every endpoint returns 404 or an empty list for the other account's ids.

Neon's pooler runs PgBouncer in transaction mode; `set_config(..., true)` is transaction-local, so it is safe with pooling.

### Sign-in and invitations (E-02, E-20, E-31, E-37)

- **Magic link.** A user enters their email; Better Auth stores a one-time token in `verification_tokens` and the worker emails the link. Hashed storage and the 15-minute expiry are set explicitly (`storeToken: 'hashed'`, `expiresIn`); Better Auth's defaults are plain text and 5 minutes. The email job is enqueued from Better Auth's callback, outside the token write's transaction: if the enqueue fails, sign-in returns an error and the user asks again. Opening it creates a row in `sessions` (30-day sliding expiry) and sets two `HttpOnly`, `Secure`, `SameSite=Lax` cookies: the opaque session token and the signed JWT, valid 1 hour. The JWT is Better Auth's session cookie cache in its JWT form, with a 1-hour max age; confirm the option names against the pinned Better Auth version (initialization milestone 4). Rate-limited by Better Auth's built-in limiter (by default 5 requests a minute on these endpoints) plus our own per-email check: at most 3 magic-link requests for one address in 15 minutes.
- **No open sign-up.** The magic-link plugin runs with `disableSignUp` set (it is off by default): an email with no user gets the same "check your inbox" response and no email is sent, so the form does not reveal who has an account.
- **Deactivated users and deleted accounts (C02).** Asking for a link gets the same "check your inbox" response, but the email explains that access is switched off (ask an admin) or that the account has been deleted (ask its owner), and carries no link. A link sent earlier signs nobody in: the user's status and the account are checked again when it is opened, before the session is created, and the visitor lands on the plain sign-in page with no reason given.
- **Invitations.** Our own `invitations` table, not a Better Auth plugin. Every invitation belongs to an account, but the person opening the link has no session, so the account is not yet known. The API calls `invitation_account(token_hash)` as `app_auth`: a `SECURITY DEFINER` function with a fixed search path that returns only the account id of a valid invitation (not expired, not revoked, not used, not replaced by a resend). The rest runs as `app_user` in one account-scoped transaction under RLS: re-check the invitation, create the user, set `accepted_at`, and start a session.
- **Account sign-up (E-31).** `create-account <email>` inserts an account with `confirmed_at` null and no name, an invitation with role `owner` and no `invited_by`, an audit event and the email job, in one transaction. Accepting that invitation also sets the account's name and `confirmed_at`. Running the command again for an email with an unconfirmed account replaces the token and expiry on the same invitation.
- **One account per email (E-33).** The global unique index on `users.email`, checked again when an admin invites.
- **Better Auth's user model** maps onto our `users` table (with `account_id`, `role`, `status`, `phone` as extra fields), so there is one user record, not two.

### Borrowing, reservations and concurrency (R1, R2, R5, R13, R16)

No user starts a loan alone (R2). The flows map onto the tables like this:

- **Borrow now (C11) and collect a reservation (C13)** insert `pending` requests and their items: one `kind = loan` request for free items and one `kind = pass_on` request per keeper, recording each keeper's loan in `passes_on_loan_id`. A pending request holds nothing, so it takes no locks. The due-date cap (R5) is checked when it is sent: the shortest max loan period among its items and, when the account's `reservations_block` is set, before anyone else's next reservation. Items someone else has reserved are flagged in the response, not stored (R23). Collecting first checks the reservation's pick-up audience: the reserver, a user whose email is in `reservation_audience_emails`, or anyone in the account for an open reservation, whose consent is stored as `open_consent_at`. The collecting request's due date is the reservation's end.
- **Approve (C16)** creates one `active` loan per item, sets the request `approved` and, for a collecting request, marks its items `collected` in `reservation_items`, in one transaction: all or nothing. The reservation becomes `collected` once every item is collected or dropped, with at least one collected. **Reject** creates nothing.
- **Approve a pass-on request (C25)**, by its keeper, sets each `passes_on_loan_id` loan `passed_on` (with `returned_at`), creates one `active` loan per item for the requester and sets the request `approved`, in one transaction: all or nothing. When a keeper's loan is returned instead, approving or marking that return (C21, C22) turns its pending pass-on requests into `kind = loan` requests in the same transaction, clears `keeper_user_id` and emails the requester.
- **Return (C20)** sets `awaiting_check`. **Approve a return (C21)** or **mark returned (C22)** sets `returned`. Until then the loan is current and the item occupied (R13).

**Item locks.** Every transaction that claims items for a period (reserve C12, early collection C13, approve C16, approve a pass-on C25) first locks the item rows: `SELECT id FROM items WHERE id = ANY($1) ORDER BY id FOR UPDATE`. Then, in the same transaction, it checks in SQL that each item:

- is not archived, and the due date is still in the future;
- has no current loan (R1), or, for a pass-on, still has the keeper's `active` loan named in the request;
- for a reservation, has no reserved reservation overlapping the period;
- when the account's `reservations_block` is set: for a loan, has no one else's started reservation and no one else's reservation before the due date; for a reservation, has no current loan whose period (`borrowed_at` to `due_at`) overlaps it.

It also checks that the borrower is active (R16), reading the user row `FOR SHARE`. Locking in id order keeps two multi-item transactions from deadlocking. Archiving an item (C10) updates the same item row and deactivating a user (C04) updates the user row, so each waits for, or blocks, these transactions.

So "exactly one succeeds" (C12, C16) holds: the second transaction waits for the first, then sees its loan or reservation and is refused with a 409 naming the item.

**Backstop.** The partial unique index `one_current_loan_per_item` still enforces R1 on its own; a unique violation (`23505`) that gets past the check is also returned as a 409.

**Why not an exclusion constraint.** The overlap rule spans two tables, reservations and loans, and a loan's period depends on its status. A constraint would need period columns copied into both and kept in step with every status change. Item locks cover both cases with one rule, and contention is per item and brief.

**Tests.** Integration tests run two transactions at once for: two overlapping reservations, two approvals for the same item, a loan approval against a pass-on approval, a reservation against an approval, and an archive against an approval.

### Scheduled jobs (C04, C23, C24)

pg-boss cron schedules start short sweeps on queues with the `singleton` policy, so a sweep never runs twice at once. Each sweep lists the confirmed, non-deleted accounts as `app_maintenance` (id and time zone only), then works on each account in its own transaction as `app_user` with `app.account_id` set, so its changes run under RLS like any request. Every change writes an audit event with no actor (R21) and enqueues its emails in the same transaction.

| Job | Runs | What it does |
| --- | --- | --- |
| Reservation start (C23) | Every minute | For reserved reservations that have started and have no `start_checked_at`: if an item still has a current loan, clears `expires_at`, so the window waits, and emails the reserving user and every admin; the free items can be collected meanwhile. Then sets `start_checked_at`. |
| Expire reservations (C23) | Every minute | For reserved reservations whose `expires_at` or `ends_at` has passed with no pending collecting request: drops the uncollected items (`reservation_items.status = dropped`) and frees them. The reservation becomes `expired` if no item was collected, otherwise `collected`. |
| Reminders (C24) | Every 15 minutes | Emails the borrower of an active loan due within 24 hours, once (`due_reminder_sent_at`); and of an overdue loan, first when it becomes overdue and then once a day in the account's time zone (`overdue_reminder_sent_at`). |
| Deactivated users' claims (C04) | Every 5 minutes | Cancels pending loan requests and reserved reservations of deactivated users and frees their items. Deactivation cancels them at once; this catches any made in the hour the user's JWT still worked. |
| Purge (E-31, E-36) | Daily | See [Account deletion, purge and restore](#account-deletion-purge-and-restore-e-36-e-38). |

Two events set a reservation's 2-hour window in their own transaction rather than in a sweep: approving or marking a return (C21, C22), or approving a pass-on to the collector (C25), sets `expires_at` on a started reservation whose `expires_at` is empty, once none of its uncollected items has a current loan; rejecting a collecting request (C16) after the window has passed starts a new one from the rejection (C13). Each is now + 2 hours, never later than `ends_at`, and sends no email. Cancelling a collecting request (C15) never starts a new window: if it has passed, the uncollected items are dropped in that same transaction.

The sweeps are idempotent: each reads the state, changes it and records what it sent in one transaction, so a crash or a repeated run sends nothing twice.

### Audit trail (R21, E-23)

An append-only `audit_events` table, written by the handler in the same transaction as the change: `account_id`, `actor_user_id`, `action` (the list in data-model.dbml, e.g. `item.archived`, `loan_request.created`, `loan_request.approved`, `loan_request.converted`, `reservation.created`, `reservation.expired`, `loan.created`, `loan.passed_on`, `loan.return_started`, `loan.returned`, `user.deactivated`, `ownership.transferred`), `entity_type`, `entity_id`, `changes` (jsonb with before / after for updates), `at`. `app_user` may only `INSERT` and `SELECT` it. Scheduled jobs and the operator CLI write events with no actor. Item detail and loan history read from it. Events are removed only by the account purge.

### Account deletion, purge and restore (E-36, E-38)

- **Delete.** Sets `accounts.deleted_at`. Sessions are not deleted: each user's JWT keeps working until it expires, at most an hour, and renewal is then refused (see Request pipeline). Deactivating a user (C04) works the same way.
- **Purge.** A daily pg-boss cron job (as `app_maintenance`) hard-deletes accounts with `deleted_at` older than 30 days, and unconfirmed accounts whose sign-up invitation has expired (E-31), with all their rows, in one transaction per account. Photos (Extra) will be deleted from object storage by the same job.
- **Queued email.** Email jobs hold the raw link. Completed and failed jobs are deleted from the queue within 7 days of creation, the longest life of any link, so the purge needs no queue step.
- **Restore.** `restore-account` clears `deleted_at` if it is within 30 days and deletes the account's old sessions, as `app_maintenance`, so users sign in again with a fresh magic link (C07).
- **Backups.** Neon's point-in-time restore keeps purged data for the length of its history window. The privacy notice should state that purged data leaves backups within that window.

### Platform operator CLI (E-38)

`apps/cli` is a thin entry point: it parses arguments and calls the `operator` module in `apps/api`, which holds both commands' logic next to the account, audit and email code it uses. It is built into the same Docker image as the API. The platform operator runs it through Render Shell, so "access to the server" means a Render account with access to the service, protected by Render's own sign-in and two-factor authentication. It connects as `app_maintenance`, logs each command as a structured log line, and writes an audit event with no actor. There is no HTTP route for any operator function.

### Time zones (E-28)

All timestamps are `timestamptz`, written in UTC. The API returns ISO-8601 UTC strings plus the account's time zone; the PWA formats them with `Intl.DateTimeFormat` in that zone. Due dates and reservation periods are picked as dates and times in the account's time zone and converted to UTC by the API. The scheduled jobs use the account's `time_zone` for "once a day" (C24).

### Performance (E-27)

Lists are paginated on the server (keyset pagination, 50 rows a page), with indexes on `(account_id, name)`, `(account_id, asset_tag)`, `loans (account_id, user_id)`, `loans (account_id, status, due_at)` for the Overdue filter and reminders, and `reservations (account_id, status, expires_at)` for the expiry sweep. Calendars read loans and reservations for one item or one date range. At up to 1,000 items and 500 users in one account this comfortably meets the 2-second target on a single instance.

### Security baseline

- TLS everywhere (Render-managed certificates); HSTS.
- Content Security Policy restricted to our origin, plus `wasm-unsafe-eval` for the scanner's WebAssembly fallback; no third-party scripts in v1. Camera access only on the scan screen, after the user taps to start it.
- CSRF: same-origin `SameSite=Lax` cookie, plus an origin check on every state-changing request: Better Auth's own on `/api/auth`, and a Hono middleware on all other `/api` routes that rejects requests whose `Origin` is not the app's.
- Secrets (database URLs, Resend key, Better Auth secret) in Render environment variables, never in the repo.
- Dependencies checked by Dependabot.

## Environments and delivery

| Environment | Where | Data | How it gets code |
| --- | --- | --- | --- |
| Local | Docker Compose Postgres or a personal Neon branch | Seed fixtures | — |
| CI | GitHub Actions + a throwaway branch per run in a separate fixture-only Neon project; pull requests from forks use a Postgres 17 service container and no secrets | Fixtures | Every push and pull request: format check, lint, typecheck, unit tests, integration tests (incl. isolation and concurrent-claim tests), production build, browser tests. |
| Production | Render web service + the production Neon project's default branch | Real | Render auto-deploys `main` after CI passes. Migrations run as Render's pre-deploy command, as `app_owner`. |

Migrations must be backward compatible with the running version (expand, then contract), because the old instance serves traffic until the new one passes its health check.

## Readiness for the Extras

Due dates, reservations, QR stickers and scanning, part of notifications and return approval moved into v1 on 6 Dec 2026 and are covered above. What is left:

| Extra | What the architecture already provides | What it will add |
| --- | --- | --- |
| X1 Extending loans | Due dates and the item-lock overlap check | An extend action that re-checks the item up to the new due date under the item lock |
| X2 More reservation features | Reservations and the same check | An admin reserving for a user; changing dates; suggesting a free identical item or shorter dates on a clash |
| X3 Sticker management | QR codes and sticker PDFs in the browser; `/q/:id` routing | Label-printer layouts, pre-printed blank stickers, damaged-sticker reports, scan to return |
| X4 Borrower phone app | The PWA and its scanner | Phone app tabs |
| X5 Admin dashboard | Indexed loan and reservation queries | Dashboard queries and screen |
| X6 Notifications | The email queue and scheduled sweeps | Reservation confirmation, pick-up day reminder, manual reminders |
| X7 / X8 Photos and checklists | — | Object storage in the EU, uploaded through signed URLs; purge job deletes photos |
| X9 Billing | — | A payment provider and webhooks |

## Data-model changes made for this architecture

Applied to `data-model.dbml` and SPEC.md on 5 Dec 2026, and to `data-model.dbml` on 6 Dec 2026 (items 6 and 7):

1. **`audit_events` table** (E-23), as described above.
2. **Sign-in tables** for Better Auth: `sessions`, `verification_tokens` (magic-link tokens, stored hashed by configuration) and `auth_identities`. The last is Better Auth's required provider-account model, renamed so that "account" keeps meaning an organisation; with magic-link-only sign-in it is expected to stay empty. Better Auth's user model is mapped onto `users`, which gains `email_verified` (always true) and `updated_at`; Better Auth's optional `image` field is left unmapped.
3. **`account_id` on `loans`**, copied from the item, so the RLS policy is a simple column check rather than a subquery on items. Composite foreign keys to `items (id, account_id)` and `users (id, account_id)` keep it consistent. The checklist tables can follow the same pattern when X8 is built.
4. **pg-boss's own schema** (`pgboss`) is installed and upgraded by the migration step as `app_owner`, never by the running service, and noted, not modelled, in DBML.
5. **Accounts are created before sign-up** (E-31): `accounts` gains `confirmed_at` and `name` is null until confirmation; `account_id` is now required on `invitations` and `audit_events`.
6. **`account_id` on `loan_requests`, `loan_request_items`, `reservations` and `reservation_items`**, with composite foreign keys as on `loans`, so each has a plain RLS policy.
7. **Bookkeeping for the scheduled jobs**: `reservations.start_checked_at`, `loans.due_reminder_sent_at` and `loans.overdue_reminder_sent_at`, and an index on `reservations (account_id, status, expires_at)`.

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
| Auth | Better Auth run inside the API, magic link only; 1-hour JWT renewed from a session in Postgres (changed 7 Dec 2026) |
| Email | Resend; US data storage accepted under SCCs and the Data Privacy Framework |
| Hosting | Render, Frankfurt, one origin |
| Background jobs | pg-boss in Postgres |
| Audit trail | Append-only `audit_events` table |
| Observability and CI | Render logs and health check; GitHub Actions for tests; auto-deploy `main` to production |
| Platform operator | CLI only, via Render Shell, as `app_maintenance` |
| Account sign-up | The CLI creates an unconfirmed account; accepting its sign-up invitation confirms it; purged if the invitation expires |
| Invitation lookup before sign-in | One `SECURITY DEFINER` function returning the account id; the rest as `app_user` under RLS |
| Deleted-account check in sign-in and renewal (7 Dec 2026) | A second `SECURITY DEFINER` function, `user_account_deleted(user_id)`, returning only yes or no; `app_auth` gets no access to `accounts` |
| Job queue schema and worker | `pgboss` schema installed by migrations; email worker connects as `app_worker` |
| CSRF | Origin-check middleware on all `/api` routes, alongside Better Auth's |
| CI database | Separate fixture-only Neon project; Postgres container for forks |
| Email guarantee | Same-transaction enqueue for invitations, account creation and every borrowing notification and reminder; magic links best effort; at-least-once delivery |
| Cross-account access | Explicit RLS policies for `app_maintenance`; no `BYPASSRLS` |
| Better Auth provider-account table | Added as `auth_identities` |
| Queued email retention | Completed and failed jobs deleted within 7 days |
| Ending access (changed 7 Dec 2026) | No session deletion on deactivation or account deletion: access ends at the next JWT renewal, within an hour; restore deletes old sessions |
| Role changes (7 Dec 2026) | Carried in the JWT, so they take effect at the next renewal, like deactivation; revisit auth once the system is running |
| Operator logic | `operator` module in `apps/api`; `apps/cli` is a thin entry point |
| Per-email sign-in limit | 3 magic-link requests per address per 15 minutes |
| Double-booking and reservation overlaps (6 Dec 2026) | Lock the item rows in id order in every transaction that claims items, then check in SQL; the partial unique index on loans stays as a backstop; no exclusion constraint |
| Reservation window (7 Dec 2026) | One window per reservation in `reservations.expires_at`, empty while an item is still on loan at the start; no per-item window |
| Scheduled jobs (6 Dec 2026) | pg-boss cron sweeps on singleton queues; account list as `app_maintenance`, work per account as `app_user` under RLS; idempotent through bookkeeping columns |
| QR stickers and scanner (6 Dec 2026) | Sticker PDFs and scanning in the browser; no server-side PDF rendering |
