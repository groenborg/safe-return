# Project initialization plan

Status: proposed implementation plan; no application scaffold, dependencies, or services have been installed by this document.

Prepared 5 December 2026; updated 7 December 2026 for the v1 scope in [PRODUCT.md](../product/PRODUCT.md) and its [context cards](../product/contexts/) (loan requests, pass-on requests, reservations, scheduled jobs, reminders, QR scanner). Technology comes from [ARCHITECTURE.md](../architecture/ARCHITECTURE.md), the schema from [data-model.dbml](../architecture/data-model.dbml); E-ids refer to the frozen [SPEC.md](../product/SPEC.md). Follow [SERVICE_SETUP.md](SERVICE_SETUP.md) for external accounts, secrets, and deployment. The architecture remains the source of technology decisions; proposed clarifications below need to be recorded there when resolved.

## Outcome and scope

Produce a reproducible TypeScript pnpm workspace containing the React PWA, Hono API with its worker, operator CLI, database package, and shared validation package. A fresh checkout should run locally with fixture data, pass CI, and build one deployable Docker image for Render.

Initialization includes the schema, isolation and authentication foundations, a minimal signed-in screen, email queue integration, and operational wiring. Every API module in ARCHITECTURE.md gets its folder and the whole v1 schema is migrated, but the product flows themselves (item and user management, loan and pass-on requests, reservations, returns, the scheduled sweeps for C04, C23 and C24, stickers and the scanner) follow as feature work, card by card ([API modules and the cards they own](#api-modules-and-the-cards-they-own)). Extras, billing, object storage, staging, and additional observability vendors remain outside this phase.

## Proposed implementation choices

| Area | Initial choice |
| --- | --- |
| Runtime | Node 26 LTS, initially 26.14.0; pin the same patch locally, in CI, and in Docker |
| Package manager | pnpm, initially 12.26.0, pinned in `packageManager`. Node 26 ships no corepack, so install pnpm itself (`npm install -g pnpm@12.26.0` or Homebrew) |
| TypeScript | 6.0.x, initially 6.0.3: `typescript-eslint` 8 supports TypeScript below 6.1, so 7.x waits until it does |
| Workspace | Native pnpm workspaces and scripts; no additional task runner needed initially |
| Modules | ESM throughout; strict TypeScript; NodeNext for server packages and Bundler resolution for Vite |
| Database driver | `pg` with Drizzle's node-postgres adapter; explicit pools and transaction-bound clients |
| Builds | Vite for web; TypeScript compilation for server/shared packages; explicit package exports to built JS and declarations |
| Quality | ESLint flat configuration, Prettier, Vitest; Playwright for browser integration |
| Local mail | Development-only capture transport; no paid account needed for local work |
| Production | One Git-backed Docker web service in Render Frankfurt; Neon Postgres 17; Resend |

Node 26 is listed as LTS in the [Node release table](https://nodejs.org/en/about/previous-releases). Resolve and test package versions together at implementation time, then commit the lockfile; deployment must never resolve floating `latest` versions.

Local inspection on 7 December 2026 found Node `v26.14.0` (Homebrew); `pnpm`, `corepack` and `docker` were not on PATH. This does not establish whether Docker Desktop or another runtime is installed elsewhere. Milestone 1 needs no Docker; milestone 2 needs it or a personal Neon branch.

Registry versions checked the same day, with compatible peer ranges: Vite 8.4, `@vitejs/plugin-react` 6.3, `vite-plugin-pwa` 2.0, Vitest 5.1, ESLint 10, React 19.3, Zod 4.6, Hono 4.13, Drizzle ORM 0.45 with drizzle-kit 0.31, Better Auth 1.7, pg-boss 12.41. pnpm 12's settings (exact saving, build-script approval) may belong in `pnpm-workspace.yaml` rather than `.npmrc`; confirm against the pnpm documentation in milestone 1.

## Target repository structure

```text
apps/
  web/
    src/{routes,components,lib}/
    public/                       # PWA icons and static assets
    package.json
    vite.config.ts
  api/
    src/
      app.ts                      # Hono factory, no listening side effects
      server.ts                   # HTTP/worker startup and shutdown
      config/                     # server-only validated environment
      middleware/                 # JWT and renewal, account transaction, role guards, origin check
      modules/
        auth/                     # magic-link sign-in, JWT renewal
        accounts/                 # confirmation, settings, ownership, deletion
        users/                    # users and invitations
        items/                    # items and QR codes
        requests/                 # loan requests and pass-on requests, and their approval
        reservations/
        loans/                    # returns
        audit/
        email/                    # templates, enqueueing, transports (Resend, capture)
        schedule/                 # the scheduled jobs: C04, C23, C24 sweeps and the purge
        operator/                 # create-account / restore-account use cases
      worker/                     # pg-boss startup, email consumer, cron registration
    package.json
  cli/
    src/index.ts
    package.json
packages/
  db/
    src/{schema,clients,repositories}/
    migrations/                   # reviewed Drizzle and hand-written SQL
    scripts/                      # role bootstrap, migrate, fixtures
    package.json
  shared/
    src/{schemas,types}/
    package.json
tests/{integration,e2e}/
docs/
  product/
    PRODUCT.md                    # living product outline; SPEC.md is frozen
    contexts/                     # context cards C01-C25
    {SPEC,GLOSSARY}.md
  design/wireframes/              # future identity and high-fidelity mockups also live under design/
  architecture/
    ARCHITECTURE.md
    data-model.dbml               # conceptual model; executable schema lives in packages/db
  development/{INITIALIZATION_PLAN,SERVICE_SETUP}.md
.github/workflows/ci.yml
.github/dependabot.yml
.env.example
.dockerignore
.npmrc
.node-version
compose.yaml
Dockerfile
render.yaml
package.json
pnpm-workspace.yaml
pnpm-lock.yaml
tsconfig.base.json
eslint.config.js
.prettierrc.json
```

Name packages `@shelfed/web`, `@shelfed/api`, `@shelfed/cli`, `@shelfed/db`, and `@shelfed/shared`. Mark them private. Use `workspace:*` for internal dependencies.

Dependency direction: web → shared; db → shared where needed; API → db/shared; CLI → API's explicit `operator` export. The operator export must be side-effect free: importing it cannot start HTTP, workers, or load unrelated API configuration. Web must never import db/API modules or server environment variables. Build shared → db → API → CLI, and web after shared. Package exports must work in the production image without TypeScript loaders or source aliases.

### API modules and the cards they own

Module names follow ARCHITECTURE.md's [code layout](../architecture/ARCHITECTURE.md#code-layout); words follow [GLOSSARY.md](../product/GLOSSARY.md). Modules call each other through plain functions. Initialization creates every folder; a module is filled in when its cards are built.

| Module | Owns | Cards and rules | Built during initialization |
| --- | --- | --- | --- |
| `auth` | Magic-link sign-in, JWT and renewal | C02 | Yes (milestone 4) |
| `accounts` | Confirming an account, settings (time zone, blocking reservations), ownership, deletion | C01, C05, C06, C07 | Confirmation only |
| `users` | Users, invitations, roles, deactivation | C03, C04, C05 | Accepting a sign-up invitation only |
| `items` | Items, QR code ids, archive and unarchive | C08, C09, C10 | No |
| `requests` | Loan requests and pass-on requests: send, cancel, approve, reject | C11, C13, C15, C16, C25; R2, R5, R22, R23 | No |
| `reservations` | Reserve, collect, cancel, pick-up audience | C12, C13, C14; R23 | No |
| `loans` | Return, approve a return, mark returned | C20, C21, C22; R1, R13 | No |
| `audit` | Append-only audit events | R21 | Yes |
| `email` | Templates, same-transaction enqueue, sending | [Who hears about what](../product/PRODUCT.md#who-hears-about-what) | Sign-up invitation and magic link only |
| `schedule` | Sweeps for deactivated users' claims, reservation start and expiry, reminders; the daily purge | C04, C23, C24, C07 | The sweep runner and the purge |
| `operator` | `create-account`, `restore-account` | C01, C07 | Yes (milestone 4) |

The item-lock check that keeps R1 and reservation overlaps (ARCHITECTURE.md, [Borrowing, reservations and concurrency](../architecture/ARCHITECTURE.md#borrowing-reservations-and-concurrency-r1-r2-r5-r13-r16)) is shared by `requests` and `reservations`; put it in one place, not in each module. C17, C18 and C19 are retired: there is no "create a loan for a user", no verification step and no unverified-loan sweep.

## Milestone 1 — Workspace and development tooling

1. Install/pin pnpm and establish the runtime version files and root `engines` declaration.
2. Create all five package manifests and `pnpm-workspace.yaml` (`apps/*`, `packages/*`). Enable exact dependency saving in `.npmrc` and commit `pnpm-lock.yaml`.
3. Configure shared strict TypeScript defaults, package-level build configurations, ESLint, and Prettier. Generate declarations for packages consumed by other packages.
4. Add root scripts listed below. Development startup must build shared dependencies first, then watch packages in a way that avoids missing-output races.
5. Add `.env.example` with placeholders. Ignore `.env.*` except explicit example files, build output, coverage, captured mail, and browser reports. Retain the existing useful ignore rules.
6. Document dependency updates and workspace boundaries in README.

Install the following dependencies in their owning package; generated scaffold dependencies must be reconciled with this list rather than duplicated at the root.

| Package | Runtime dependencies | Development dependencies |
| --- | --- | --- |
| Root | — | `typescript`, `eslint`, `@eslint/js`, `typescript-eslint`, `eslint-config-prettier`, `prettier`, `vitest`, `@vitest/coverage-v8`, `@playwright/test`, `concurrently`, `@types/node`, `dotenv-cli` |
| web | `react`, `react-dom`, `@tanstack/react-router`, `@tanstack/react-query`, `better-auth`, shared | `vite`, `@vitejs/plugin-react`, `@tanstack/router-plugin`, `vite-plugin-pwa`, `@types/react`, `@types/react-dom`, `eslint-plugin-react-hooks`, `eslint-plugin-react-refresh`, `@testing-library/react`, `@testing-library/jest-dom`, `jsdom` |
| API | `hono`, `@hono/node-server`, `@hono/zod-validator`, `better-auth`, `pg-boss`, `resend`, `pino`, `zod`, `react`, `react-dom`, `@react-email/components`, `@react-email/render`, db, shared | `tsx`, `pino-pretty`, `@types/react`, `@types/react-dom` |
| CLI | API | `tsx` |
| db | `drizzle-orm`, `pg`, shared if used | `drizzle-kit`, `tsx`, `@types/pg` |
| shared | `zod` | — |

The sticker and scanner libraries (`qrcode`, `pdf-lib`, and `barcode-detector` as the ZXing WebAssembly fallback) are web dependencies added with their cards (C09, C11), when their versions are confirmed; they are not part of milestone 1.

Use Node's argument parser for the two CLI commands. Do not add a CLI framework merely for scaffolding. Keep React versions compatible across web and email rendering.

Example installation pattern, **after manifests exist** (repeat for the complete inventory above):

```sh
pnpm add -DwE typescript eslint @eslint/js typescript-eslint eslint-config-prettier prettier vitest @vitest/coverage-v8 @playwright/test concurrently @types/node dotenv-cli
pnpm --filter @shelfed/web add -E react react-dom @tanstack/react-router @tanstack/react-query better-auth
pnpm --filter @shelfed/api add -E hono @hono/node-server @hono/zod-validator better-auth pg-boss resend pino zod react react-dom @react-email/components @react-email/render
pnpm --filter @shelfed/db add -E drizzle-orm pg
pnpm --filter @shelfed/shared add -E zod
pnpm --filter @shelfed/web add '@shelfed/shared@workspace:*'
pnpm --filter @shelfed/api add '@shelfed/shared@workspace:*' '@shelfed/db@workspace:*'
pnpm --filter @shelfed/cli add '@shelfed/api@workspace:*'
```

**Acceptance:** a fresh frozen install, lint, typecheck, and dependency-ordered build succeed. Internal imports resolve from built artifacts, and the browser build contains no server modules.

## Milestone 2 — Local database and shared contracts

1. Add Compose Postgres 17 with a persistent local volume, health check, and localhost-only port. Provide personal Neon branches as an alternative.
2. Create distinct owner, tenant, auth, worker, and maintenance connections. Bootstrap roles separately from application migrations; obtain passwords from environment variables, never checked-in SQL.
3. Translate the 14 tables of the DBML `v1` group into Drizzle: `accounts`, `invitations`, `users`, `sessions`, `verification_tokens`, `auth_identities`, `items`, `loans`, `loan_requests`, `loan_request_items`, `reservations`, `reservation_items`, `reservation_audience_emails` and `audit_events`, with their enums (loan status `active`, `awaiting_check`, `returned`, `passed_on`; loan request kind `loan`, `pass_on`; reservation audience `private`, `targeted`, `open`). Keep Extra-only tables/columns (the checklist group) out of the initial schema unless a documented constraint requires them. Preserve the partial unique index `one_current_loan_per_item` on `active` and `awaiting_check` (R1).
4. Review SQL migrations for foreign keys, composite account foreign keys, global email uniqueness, per-account asset tags, the owner partial unique index, the E-27 list indexes (`(account_id, name)`, `(account_id, asset_tag)`, `loans (account_id, user_id)`, `loans (account_id, status, due_at)`, `reservations (account_id, status, expires_at)`), the scheduled jobs' bookkeeping columns (`reservations.start_checked_at`, `loans.due_reminder_sent_at`, `loans.overdue_reminder_sent_at`), and audit permissions. Specify purge deletion order/cascades deliberately; DBML does not supply a complete purge strategy.
5. Add forced RLS to account-scoped data, including an `accounts.id` policy for the accounts table itself. Every invitation, audit event, loan request, reservation and their item rows carry `account_id`, so the same plain policy covers them. Fail closed if context is missing.
6. Implement a transaction helper setting both account and user context locally. Repositories require the transaction and account ID; no accidental global-pool fallback.
7. Define shared validation, response/error contracts, UTC timestamp serialization, and keyset pagination types (50 rows a page). Normalize emails consistently before lookups and writes.
8. Add deterministic fixture accounts with owner/admin/member users, sample equipment, and at least one pending loan request, reserved reservation, active loan and overdue loan. Refuse fixture/reset operations against production configuration.

**Acceptance:** migrations work on an empty Postgres 17 database and are a no-op on repeat. Two-account tests prove tenant reads and writes are isolated, pooled connection reuse does not retain context, audit rows cannot be updated/deleted by `app_user`, and duplicate active loans fail at the database boundary.

## Milestone 3 — API and React/PWA skeleton

1. Create a testable Hono app factory, error mapping, request IDs, redacted structured logs, validated configuration, bounded connection pools, and security headers (HSTS, and a Content Security Policy restricted to our own origin with no third-party scripts, plus `wasm-unsafe-eval` for the scanner's WebAssembly fallback).
2. Add `/api/health`: return 200 only after initialization and a bounded database check; return 503 when unavailable. Never disclose configuration or credentials.
3. Create the Vite React app with TanStack Router, Query provider, accessible layout, sign-in/invitation route shells, and a health integration screen. Use shared response types.
4. Use browser requests to relative `/api` URLs. Vite proxies `/api` to the local API; production Hono serves the built web bundle. Keep API and missing-asset 404 responses out of the SPA fallback.
5. Add manifest and actual install icons, including maskable assets. Cache only the public application shell/static assets; exclude `/api`, authentication callbacks, invitation URLs, and personalized responses. No queued offline mutations.
6. Implement an offline state, error/loading states, and a clear PWA update prompt. Reset user-specific Query state on sign-out/session loss.
7. Add graceful SIGTERM handling: stop accepting work, drain HTTP/jobs, and close pools. Surface worker startup failure to readiness/logs.

**Acceptance:** `pnpm dev` opens a working app at `http://localhost:5173`, with API on port 3000. The production build serves `/`, deep links, and JSON API responses from one origin. Verify keyboard navigation and a 360 px viewport; inspect the built service worker's exclusions.

## Milestone 4 — Resolve auth and job integration before feature work

These are implementation gates, not assumptions that the architecture is already executable as written:

| Gap | Required implementation decision and evidence |
| --- | --- |
| Auth access under forced RLS | Decided: `app_auth` gets an explicit role-specific policy on `users` for its pre-account lookup. Table grants alone do not bypass RLS. Keep access limited to required user/session/verification operations. Test tenant and auth roles separately. |
| Deleted-account and deactivation check | Decided (7 Dec 2026): checked at sign-in and when the JWT is renewed, never in between. `app_auth` loads the session and the user, and asks a second `SECURITY DEFINER` function, `user_account_deleted(user_id)`, whether the account is deleted (it has no access to `accounts`); the same check runs when a magic link is asked for and when it is opened (C02); a deactivated user or deleted account gets no new JWT. Requests in between trust the JWT. Test that access ends within one JWT lifetime, and that a restored account's old sessions do not work. |
| Pre-account invitations | Decided: every invitation belongs to an account (the operator creates the account first), but the visitor has no session. Implement one `SECURITY DEFINER` function, `invitation_account(token_hash)`, with a fixed search path, executable only by `app_auth`, returning only the account id of a valid invitation. Acceptance then runs as `app_user` in an account-scoped transaction and re-checks the invitation. Test that the function leaks nothing else and that the HTTP request path never uses maintenance access. |
| Better Auth schema | Verify the pinned Drizzle adapter's generated schema in a temporary location. Map user/session/verification fields, UUID generation, and required user fields. Decided: Better Auth's required provider-account model is mapped to `auth_identities`, not our organization `accounts` table. Check which of its columns the adapter requires and whether the image field can stay unmapped. Record any further schema change before migrations are finalized. |
| Token storage | Configure hashed magic-link tokens explicitly (`storeToken: 'hashed'`; the default is plain). Verify the actual stored identifier/value shape; the DBML description of `verification_tokens.value` may not match the adapter. Never hand-build a different token format. |
| Session creation | Prove invitation acceptance uses a supported Better Auth session/cookie mechanism with correct transaction boundaries. A failure must not consume an invitation without a recoverable sign-in path. |
| JWT | Decided (7 Dec 2026): 1-hour signed JWT from Better Auth's session cookie cache (JWT form), renewed from the 30-day session. Verify the option names and renewal behaviour on the pinned version, and that renewal re-checks user status and account deletion. No session deletion on deactivation or deletion; restore deletes the account's sessions as `app_maintenance`. |
| Atomic job enqueue | Pass the same transaction-bound client to pg-boss when writing invitations/audit data. A separate `boss.send()` connection is not atomic. Prove commit and rollback behavior. Decided for magic links: the Better Auth callback enqueues on its own connection, best effort, and no atomic guarantee is claimed. Test that a failed enqueue returns an error to the sign-in request. |
| Queue privileges | Decided: install/upgrade the `pgboss` schema in the migration step as `app_owner`; the email worker consumes as `app_worker`, which has rights on that schema only. Grant narrowly scoped producer rights to `app_user` and `app_maintenance` (the CLI enqueues the sign-up email). Do not give ordinary request code global queue reads containing other tenants' email links. A restricted enqueue function/adapter may be necessary. |
| Maintenance role on Neon | Decided: no `BYPASSRLS` and no `neon_superuser` membership for any application role. `app_maintenance` gets explicit RLS policies, in the migrations, on the tables the CLI and purge need, and may read account ids and time zones for the scheduled jobs. Test that it can purge and restore across accounts and cannot reach tables without a policy. |

Better Auth documents [magic-link options](https://better-auth.com/docs/plugins/magic-link) and its [database model](https://better-auth.com/docs/concepts/database). In particular, token hashing and disabled signup need explicit configuration. pg-boss supports [transaction adapters](https://pgboss.io/api/adapters); test the adapter against the pinned Drizzle/driver versions.

After those decisions:

1. Wire Better Auth under `/api/auth`, magic-link-only sign-in, disabled open signup, 15-minute links, 30-day sliding sessions, and a 1-hour JWT (cookie cache) renewed from them. Verify identical public responses and no email for unknown users; a deactivated user, or a user of a deleted account, gets the same response and an email explaining why, with no link (C02). Plus rate limiting: Better Auth's built-in limiter and our own limit of 3 magic-link requests per email per 15 minutes.
2. Apply JWT (renewed from the session, with the active-user and account check) → account transaction → role guard → handler. Add same-origin/CSRF checks for custom state-changing Hono routes as well as auth endpoints; Better Auth's checks do not automatically protect unrelated routes.
3. Register email queues and the scheduled-job runner in the `schedule` module: pg-boss cron on `singleton` queues, the account list (id and time zone) read as `app_maintenance`, each account's work done as `app_user` under RLS, an audit event with no actor per change, and a log line per run with its counts. Milestone 4 ships the daily purge on it; the C04, C23 and C24 sweeps are added with their cards. Provide retry/backoff, failure logs, and stable provider idempotency keys. Do not describe external email delivery as exactly once. Skip obsolete/expired invitation and magic-link jobs, and delete completed and failed email jobs within 7 days of creation, so account purge needs no queue step.
4. Build the two operator commands, audited with no actor. Include them in the image; no operator HTTP endpoints. Make restore fail after the 30-day deadline even if purge has not run yet.
5. Implement enough invitation acceptance and sign-in UI to exercise account creation through the real integration. Verify deactivation/deletion ends access at the next JWT renewal, within an hour.

**Acceptance:** the operator's `create-account` creates an unconfirmed account and queues its sign-up invitation; accepting it creates the owner and confirms the account; running it again for the same email resends; an unconfirmed account with an expired invitation is purged; magic-link sign-in reaches a protected identity screen; expired/reused/revoked links fail; a committed email job is delivered through the local capture transport and a rolled-back job never appears. Unit/integration tests cover the privilege boundaries above and restore/purge timing.

## Milestone 5 — CI and production artifact

1. Add GitHub Actions on pushes and pull requests: frozen install, formatting/lint, typecheck, unit tests, Postgres integration tests, production build, and focused browser tests.
2. Trusted runs create a throwaway Neon branch in a **separate fixture-only test project**, bootstrap roles, migrate, seed, test, and delete the branch with unconditional cleanup plus expiry/stale-branch cleanup. Never branch production data into CI.
3. Fork PRs run equivalent database tests against a local Postgres 17 service without secrets. Do not execute untrusted PR code with Neon or production credentials.
4. Integration coverage includes RLS under actual restricted roles, invalid context, transaction rollback, parallel duplicate-loan inserts, auth/session revocation, invitations, queue retries, and account purge. Add endpoint-level cross-account tests and the concurrent-claim tests (two overlapping reservations, two approvals for the same item, a loan approval against a pass-on approval, a reservation against an approval, an archive against an approval) as the feature endpoints land.
5. Build a multi-stage, non-root Docker image containing web assets, API/worker, CLI, runtime dependencies, and compiled migration runner plus SQL files. Use `node` to run compiled artifacts; the image must not depend on host workspace paths or dev-only `tsx`.
6. Add a Render Blueprint: Docker runtime, Frankfurt, one paid instance, `/api/health`, migrations as pre-deploy, and Git CI-gated auto-deploy. Keep secrets out of the Blueprint and build layers.
7. Configure Dependabot for pnpm, GitHub Actions, and Docker. Use compatible, pinned action versions and least-privilege workflow permissions.

**Acceptance:** CI works from a fresh checkout, reports real tests (not empty passing suites), and cleans up its test branches. Run the built Docker image locally and exercise health, deep links, static/API 404s, migrations, and the CLI. A failed migration/check prevents a production rollout.

## Milestone 6 — Connect services and hand over

Follow the [service setup runbook](SERVICE_SETUP.md) in order: domains → Neon → Resend → GitHub CI → Render → first-deployment verification. Record the chosen region, plan/restore window, and domain without committing secrets. Exercise a restore into an isolated database before onboarding real accounts.

**Acceptance:** CI-gated deployment succeeds; real email authentication works on the final HTTPS origin; the owner invite/CLI works from Render Shell; access ending at JWT renewal and worker readiness are verified; the backup restore drill and operating instructions are recorded.

## Root command contract to implement

These are target scripts, not commands available in the repository today. All local scripts load the root `.env` explicitly; production uses injected environment variables.

| Command | Behavior |
| --- | --- |
| `pnpm dev` | Initial shared/server builds, then coordinated watchers, Vite, API and in-process worker |
| `pnpm build` | Build all packages in dependency order |
| `pnpm start` | Run compiled API and worker, serving compiled web assets |
| `pnpm lint` / `pnpm format:check` | Lint / verify formatting |
| `pnpm typecheck` | Check all packages and tests |
| `pnpm test` | Unit tests, no external services |
| `pnpm test:integration` | Real Postgres tests with isolated fixture data and restricted roles |
| `pnpm test:e2e` | Playwright against the production-shaped app |
| `pnpm db:up` / `pnpm db:down` | Start/stop local Postgres without deleting its volume |
| `pnpm db:bootstrap` | Provision local/test roles using bootstrap credentials |
| `pnpm db:generate` | Generate a migration for review; never apply it implicitly |
| `pnpm db:migrate` | Apply committed migrations and reviewed queue-schema setup |
| `pnpm db:seed` | Load deterministic nonproduction fixtures |
| `pnpm operator -- create-account <email>` | Create an unconfirmed account and send its sign-up invitation |
| `pnpm operator -- restore-account <account-id>` | Restore an account within the retention window |

## Delivery order

Use six reviewable changes matching the milestones above. Milestones 2 and 3 depend on 1; milestone 4 depends on both. CI basics can arrive with milestone 1, but milestone 5 is complete only after real database/auth/job tests exist. Milestone 6 requires the tested image and externally supplied account/domain configuration.

Feature work starts after milestone 4 and can run alongside milestones 5 and 6, in dependency order: items (C08 to C10), users and settings (C03 to C06), then borrowing (C11, C16, C20 to C22), reservations (C12 to C14, C23), pass-on requests (C25), reminders (C24) and account deletion (C07). Screens wait for the high-fidelity designs; see [TODO.md](../../TODO.md).

The initialization is complete when a second developer can follow README from a fresh checkout, run the app with local mail and fixtures, run all checks, and deploy using the service guide. This is the foundation for v1, not a claim that every context card in PRODUCT.md has shipped.
