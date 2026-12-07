# Service setup and operations

Status: implementation runbook for the [initialization plan](INITIALIZATION_PLAN.md). Referenced scripts, environment validation, Dockerfile, and Blueprint are planned deliverables and do not exist yet. No service has been provisioned by this document.

Prepared 5 December 2026; updated 7 December 2026 for the v1 scope in [PRODUCT.md](../product/PRODUCT.md) and its context cards (loan requests, pass-on requests, reservations, scheduled jobs, reminders, QR scanner). Use [ARCHITECTURE.md](../architecture/ARCHITECTURE.md) for approved vendor choices and data-location decisions. All domains below are placeholders.

## 1. Prerequisites and decisions

Required access: this GitHub repository, a Render workspace, a Neon organization, Resend, and DNS administration for the chosen domain. Enable two-factor authentication for operator accounts, especially Render accounts with Shell access.

Before production, record:

| Item | Proposed choice / value to supply |
| --- | --- |
| Public application origin | `https://app.example.com`; supply the actual domain |
| Sending domain | `mail.example.com` |
| Sender | `Shelfed <noreply@mail.example.com>` |
| Reply address | A monitored support mailbox supplied by the operator |
| Render | Frankfurt, one paid instance supporting Shell and pre-deploy commands |
| Database | Neon Postgres 17, Frankfurt (`aws-eu-central-1`) |
| Restore history | Proposed seven days; confirm plan availability and explicitly configure it |
| Test database | Separate fixture-only Neon project; never a production-data branch |
| Email | Resend, Ireland (`eu-west-1`) sending region |

The architecture records acceptance of Resend's US account/log storage. EU sending does not change that decision. Keep vendor/privacy records consistent with the chosen retention and services; this guide does not change them.

## 2. Local development

Install the pinned Node version, pnpm version from `packageManager`, and a Docker-compatible runtime with Compose. Node was present during planning, but pnpm and Docker were not on PATH. A personal fixture-only Neon branch can replace local Docker Postgres.

Once milestones 1–4 are implemented:

```sh
pnpm install --frozen-lockfile
cp .env.example .env
# Fill local role passwords, database URLs, and a random auth secret.
pnpm db:up
pnpm db:bootstrap
pnpm db:migrate
pnpm db:seed
pnpm dev
```

Open `http://localhost:5173`. Vite forwards `/api` to `http://localhost:3000`; auth links point back to port 5173. Local HTTP may use development cookies; production must use Secure cookies. The capture email adapter writes only to an ignored local directory or test sink, never normal production logs. It must expose captured messages to the developer without adding a production HTTP endpoint.

Load the root `.env` in development scripts explicitly; pnpm does not itself guarantee that server processes read it. Never seed production. Stopping local Postgres should retain data; destructive resets require a separate, explicit local-only operation.

## 3. Environment variable contract

These names are application conventions to implement, not provider-generated defaults. Validate them with Zod at process startup and report missing names without printing values. Read only the configuration a process needs: the CLI should not require an email API key when it only enqueues work.

| Variable | Consumer | Local value / production source |
| --- | --- | --- |
| `NODE_ENV` | API/CLI | `development` locally; `production` on Render |
| `PORT` | API | `3000` locally; honor Render's injected value and bind `0.0.0.0` |
| `APP_ORIGIN` | API/auth/email | `http://localhost:5173`; final HTTPS origin in production |
| `BETTER_AUTH_URL` | Auth | Same origin; mount with explicit `/api/auth` base path in code |
| `BETTER_AUTH_SECRET` | Auth | Independent cryptographically random secret per environment |
| `DATABASE_URL` | Tenant repositories | `app_user`; pooled Neon URL in production |
| `AUTH_DATABASE_URL` | Auth module | `app_auth`; pooled Neon URL |
| `MIGRATION_DATABASE_URL` | Migration runner only | `app_owner`; direct Neon URL |
| `MAINTENANCE_DATABASE_URL` | Purge job, scheduled jobs' account list, operator CLI | `app_maintenance`; direct Neon URL |
| `JOB_DATABASE_URL` | Queue consumer | `app_worker`; direct Neon URL; rights on the `pgboss` schema only |
| `BOOTSTRAP_DATABASE_URL` | Explicit role provisioning only | Administrative connection; not needed by normal runtime |
| `EMAIL_TRANSPORT` | Worker | `capture` locally/tests; `resend` in production |
| `MAIL_CAPTURE_DIR` | Capture transport | Ignored directory such as `.local/mail`; not used in production |
| `RESEND_API_KEY` | Email worker | Restricted production sending key; omit for capture mode |
| `EMAIL_FROM` | Email rendering/sender | Verified domain sender |
| `EMAIL_REPLY_TO` | Email rendering/sender | Monitored mailbox |
| `LOG_LEVEL` | API/CLI | `debug` locally if useful; `info` initially in production |

`JOB_DATABASE_URL` is for consuming jobs, not enqueuing within request transactions. The producer uses the existing transaction through the reviewed queue adapter/function. Keep migration/bootstrap credentials out of ordinary connection factories. The single-service design means privileged worker credentials exist in the same process environment; separate modules reduce accidental use but are not an OS security boundary.

Only public build-time values may have a `VITE_` prefix. With relative `/api` requests, no browser API origin variable is required. Never expose database URLs, auth secrets, or mail keys to Vite.

Generate a secret locally, then copy it into the relevant secret store:

```sh
openssl rand -base64 32
```

Do not paste secrets into issues, documentation, build arguments, screenshots, or log output. `.env.example` must contain placeholders only. Coordinate auth-secret rotation because it can affect existing sessions.

## 4. Neon

1. Create a production project in Frankfurt using Postgres 17. Use its production branch for live data.
2. Select a plan that meets the agreed restore-history requirement, configure the window, and record the actual value. Do not assume the plan default is seven days or that a nominal daily-backup requirement has been verified without a restore drill.
3. Use an administrative connection for one-time role provisioning. Create `app_user`, `app_auth` and `app_worker` using SQL with explicit grants and no privileged memberships. Neon roles created through its Console/API can receive elevated membership; inspect actual grants rather than assuming a role name implies least privilege. See [Neon role management](https://neon.com/docs/manage/roles).
4. Provision `app_owner` for migrations and the reviewed maintenance capability for the CLI, the purge and the scheduled jobs' account list. `app_maintenance` gets no `BYPASSRLS` and no `neon_superuser` membership: its cross-account access comes from explicit RLS policies in the migrations. Verify actual RLS behavior, role membership, and table grants for each credential.
5. Copy pooled connection URLs for tenant/auth traffic and direct URLs for migrations/maintenance/queue consumption. Require TLS with provider-supplied certificate validation settings. Store them as separate secrets; never substitute an owner URL for `DATABASE_URL` to fix a permissions failure.
6. Run reviewed role/bootstrap SQL, application migrations, queue setup, and grants in the documented order. Do not run development seed scripts.
7. Create a separate test project in the same region with fixtures only. Create the trusted test parent there and give CI credentials scoped as narrowly as the provider supports. Do not provide CI production database URLs.

Connection inventory:

| Role | Intended capability | Explicit exclusions |
| --- | --- | --- |
| `app_owner` | Schema/migration ownership and queue installation | Never used for tenant requests |
| `app_user` | Account-scoped application data and restricted job enqueue | No bypass, schema changes, audit mutation, or global queue reads |
| `app_auth` | Required user/session/verification operations and two functions: the invitation lookup and the deleted-account check | No direct access to invitations, items, loans or accounts |
| `app_worker` | Consuming jobs from the `pgboss` schema | No application tables, no bypass |
| `app_maintenance` | Reviewed cross-account CLI/purge, job enqueue from the CLI, and reading account ids and time zones for the scheduled jobs (their per-account work runs as `app_user`) | Never selected as a fallback for request code; not used by the email worker |

**Verify:** migrate a clean test database; exercise a query with missing tenant context, cross-account reads/writes, auth lookup, and audit immutability. Repeat a two-account test through pooled connections. Check the combined pool sizes fit the selected database and deployment-overlap limits.

## 5. Resend and sender DNS

1. Add the sending subdomain, for example `mail.example.com`, and select Ireland (`eu-west-1`). Resend supports selecting a [sending region](https://resend.com/docs/dashboard/domains/regions).
2. Add the exact SPF/DKIM and any return-path DNS records shown in the Resend dashboard. Do not invent record values or replace unrelated existing mail records. Wait for verification; see [verified domains](https://resend.com/docs/dashboard/domains/introduction).
3. Configure DMARC for the sending domain with a monitored reporting destination. Begin with an intentional policy and review alignment before tightening it.
4. Create a sending key restricted to the verified domain where available; save it as `RESEND_API_KEY`. Set `EMAIL_FROM`, `EMAIL_REPLY_TO`, and `EMAIL_TRANSPORT=resend` on Render.
5. Disable link/open tracking for authentication mail so links are not rewritten or instrumented unnecessarily. Use the final `APP_ORIGIN` to build links.
6. Send a test invitation and magic link to an operator-controlled mailbox. Verify delivery, sender, expiry, link host, one-time consumption, and SPF/DKIM/DMARC results in message headers.

Worker retries must use a stable idempotency key and classify permanent versus transient failures. Queue payloads may contain sensitive links even when verification records store hashes: restrict queue access, avoid payload logging, and delete completed and failed jobs within 7 days of creation.

**Volume.** Size the Resend plan for v1's notifications, not just sign-in: every new loan request and every handed-back return emails every admin of the account, borrowers get a receipt or a rejection for every decided request, and a due reminder, an overdue email and then one a day until the item is back ([Who hears about what](../product/PRODUCT.md#who-hears-about-what)). Estimate from the expected accounts, admins per account and loans a day, and check the plan's daily and monthly limits.

Local development and CI use captured mail; they need no production Resend key and must never send fixture mail to real recipients.

## 6. GitHub and CI

Configure the workflows delivered in milestone 5 before enabling automatic production deployment.

| Setting | Location | Purpose |
| --- | --- | --- |
| `NEON_API_KEY` | Trusted CI secret store | Create/delete branches in the fixture-only test project |
| `NEON_PROJECT_ID` | Repository variable | Test project identifier |
| `NEON_TEST_PARENT_BRANCH_ID` | Repository variable | Clean test parent, never production |
| `NEON_TEST_DATABASE_NAME` | Repository variable | Fixture database name |
| Main branch rules | Repository ruleset | Require pull requests and the CI checks implemented by this repo |
| Dependabot | `.github/dependabot.yml` | Dependency and action update PRs |

Branch URLs/passwords produced during CI must be masked. Use a unique branch name per run/attempt and delete it in unconditional cleanup; also set expiry or scheduled stale-branch cleanup to handle canceled runners. Neon describes [branch lifecycle automation with GitHub Actions](https://neon.com/docs/guides/branching-github-actions).

Fork PRs use Postgres 17 service containers without secrets. Do not use a privileged `pull_request_target` workflow to run untrusted PR code. Lint, typecheck, unit tests, integration tests, build, and browser smoke tests should produce stable check names for branch rules and Render gating.

## 7. Render and application DNS

1. Connect the GitHub repository and create a **web service** built from the root Dockerfile. Choose Frankfurt, one paid instance, and the `main` branch. Confirm the selected plan supports Shell and pre-deploy migrations before purchasing it.
2. Implement the checked-in `render.yaml` with the following intent. Build from Git so CI-based auto-deploy applies; do not silently substitute a prebuilt-image service.

| Setting | Target value |
| --- | --- |
| Runtime | Docker |
| Region | Frankfurt |
| Root/build context | Repository root |
| Dockerfile | `./Dockerfile` |
| Start command | Image CMD: `node apps/api/dist/server.js` |
| Pre-deploy command | `node packages/db/dist/scripts/migrate.js` |
| Health check | `/api/health` |
| Auto-deploy | After CI Checks Pass (`autoDeployTrigger: checksPass`) |
| Secret variables | Enter in Render; Blueprint placeholders only |

Render documents the [CI gate and Blueprint fields](https://render.com/docs/blueprint-spec). The proposed compiled paths above are part of the build contract and must be tested in the final image.

3. Enter production environment values from section 3. Do not configure bootstrap credentials for normal runtime. Pre-deploy must have the owner URL; keep application code from loading it as a request connection.
4. Add the custom app domain in Render, then add exactly the DNS records Render requests. Wait for the certificate and HTTPS to become healthy. Use this same final origin for auth trusted origins, callback URLs, and email links.
5. Deploy only after CI passes. Pre-deploy migrations must finish successfully before the new application becomes ready. Do not run automatic schema changes during ordinary web startup.
6. Confirm static files and `/api` share the final origin, SPA fallback excludes API/auth paths, secure cookies work, HSTS and Content Security Policy headers are present, and worker errors/readiness are visible in structured logs. Redact cookies, authorization headers, secrets, email bodies, and token-bearing query strings.

Migrations must remain compatible with the old process during rollout. Queue jobs and scheduled work must tolerate old/new worker overlap even when the steady-state service uses one instance. Prefer rolling forward after an additive migration; reverting an image does not revert the database.

## 8. First deployment checks

Run against the final HTTPS domain using operator-controlled test accounts:

- [ ] `/api/health` succeeds; database/worker initialization failures produce a failed readiness state.
- [ ] Responses carry HSTS and a Content Security Policy restricted to the app's origin, plus `wasm-unsafe-eval` for the scanner's WebAssembly fallback; the PWA loads with no policy violations.
- [ ] On a phone over HTTPS, the scan screen asks for the camera only after the user starts it, reads a printed sticker, and manual code entry works.
- [ ] Deep links load the PWA; unknown API routes return JSON 404 responses rather than HTML.
- [ ] Render Shell can run `node apps/cli/dist/index.js create-account operator-controlled@example.com`.
- [ ] The email arrives from the verified sender; acceptance confirms the account, creates its owner and opens a signed-in screen.
- [ ] An existing user can request a magic link; an unknown email receives the same response and no email; a deactivated user receives the same response and an email explaining why, with no link.
- [ ] Expired/reused/revoked links fail; authentication links and API responses never enter service-worker caches.
- [ ] Deactivation/deletion ends access at the next JWT renewal (within an hour); a restored account requires fresh sign-in.
- [ ] A second fixture account cannot access the first account's rows. Run destructive isolation/purge tests in the test environment.
- [ ] A failed email send retries; a deliberately rolled-back transaction produces no job.
- [ ] The scheduled jobs are registered and run (deactivated users' claims, reservation start, expire reservations, reminders, purge), each visible in the logs with its run time and counts. A reservation left uncollected expires 2 hours after its start, with an audit event with no actor; one with an item still on loan at its start does not expire until 2 hours after that item's return is approved, or at its end; a pending loan request sent by a just-deactivated user is cancelled within minutes; with a test account in a time zone other than the server's, an overdue loan gets one reminder a day by that account's calendar.
- [ ] The manifest and icons support installation; offline actions clearly fail without claiming a borrow/return succeeded.
- [ ] CI failure blocks auto-deployment, and migration failure leaves the prior healthy service running.
- [ ] Restore history is configured, and the restore drill below has been performed.

As feature endpoints are added, extend these checks to cover concurrent approvals and reservations of the same item, pass-on requests, API role guards, reminders, and purge behavior through the actual endpoints. Do not claim the initial skeleton provides unimplemented product flows.

## 9. Operating notes

**Create an account:** from Render Shell, run `node apps/cli/dist/index.js create-account <email>`. This creates an unconfirmed account and queues its sign-up invitation; running it again for the same email sends a new link. Capture the command result/job ID, not the raw secret link, in operational notes. The worker sends the message.

**Restore a soft-deleted account:** use `node apps/cli/dist/index.js restore-account <account-id>` within 30 days. This clears deletion, records an audit event, and requires users to sign in again. It is not a database backup restore.

**Purge:** verify the daily schedule, cutoff calculation, retries, and per-account transaction. Queued mail needs no purge step: email jobs are deleted within 7 days of creation. Unconfirmed accounts whose sign-up invitation has expired are purged by the same job, with their invitation and audit events.

**Scheduled jobs:** besides the purge, the worker runs short sweeps: cancel deactivated users' claims (every 5 minutes), reservation start and expiry (every minute) and due and overdue reminders (every 15 minutes); see [ARCHITECTURE.md](../architecture/ARCHITECTURE.md#scheduled-jobs-c04-c23-c24). Each logs a line per run with the number of accounts and rows it changed. If a sweep stops logging, check worker readiness and the pg-boss schedule. A missed run catches up on the next one; the sweeps are safe to run again and never send an email twice. During deploys the old and new instance may overlap; the singleton queues keep each sweep to one run at a time.

**Database recovery drill:** restore a chosen point into an isolated branch/database; verify migrations, key record counts, and sample relationships without sending email. Keep workers disabled during inspection. Record recovery time and the operator procedure. Before any real cutover, reconcile deletions since the restore point so recovered data cannot reactivate accounts that should remain deleted or purged. Remove drill resources when done.

**Configuration handover:** record service/project IDs, regions, final domain/sender, restore window, responsible operator, and date/result of the smoke tests in an access-controlled operational record. Record only nonsecret identifiers in this repository. Outstanding launch inputs are the domain, sender/support address, paid-plan choices, and operator ownership.
