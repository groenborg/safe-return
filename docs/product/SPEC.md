# Equipment Lending — Requirements & Specification

Dec 3, 2026 · @Simon Grønborg Olsen

## Overview

Version 1 is a small web app where an admin manages equipment and sees who has what, and users borrow and return items themselves. Everything else in the wireframes (calendar, reservations, QR stickers, return check, pick-up and return checklists, dashboard, reminders, phone app) is an Extra, built on top of the v1 data model.

**Accounts.** Each organisation that uses Safe Return has its own **Account**; every user, item and loan belongs to exactly one account and is never visible to another. The platform operator creates each account for an email address and the system sends a sign-up invitation to it; the person who accepts confirms the account, becomes its owner and invites their team. Expected size: 50–200 items and 20–100 users per account.

**Problem.** Equipment is borrowed by many people, and there is no single place showing what exists, who has each item, and when it comes back.

**How to read this spec**

- **Essential (E)** = must ship in v1. Requirement ids `E-xx`. Scope: admin sees a user list and each user's current loans, invites and manages users, and can create, read, update and archive items; users can borrow and return an item; accounts are created by the platform operator and confirmed by sign-up invitation, kept apart from each other and run by their owner; plus the cross-cutting requirements E-20–E-28.
- **Extra (X)** = later releases. Requirement ids `X-xx`, grouped into epics.
- Each requirement has acceptance criteria written so a developer or tester can check it.
- Names, dates and counts in the wireframes are sample data, not requirements.

## Roles and permissions

An account has three roles: **Owner**, **Admin** and **Member**. Everyone in an account is a **user**, whatever their role; owners and admins can also borrow, using the same screens as members.

**Owner** is a role above Admin, one per account, with every admin right plus transferring ownership and deleting the account. **Platform operator** runs the platform, creates accounts from a command-line tool (E-31, E-38), and does not belong to any account, so it has no column below.

| Capability | Owner | Admin | Member | Release |
| --- | --- | --- | --- | --- |
| Sign in | Yes | Yes | Yes | Essential |
| View list of users | Yes | Yes | No | Essential |
| View any user's loans | Yes | Yes | Own only | Essential |
| Create, edit, archive items | Yes | Yes | No | Essential |
| Browse available equipment | Yes | Yes | Yes | Essential |
| Borrow an item | Yes | Yes | Yes | Essential |
| Return an item | Yes, for anyone | Yes, for anyone | Own loans only | Essential |
| Invite users | Yes | Yes | No | Essential |
| Promote / demote admins, edit account settings | Yes | Yes | No | Essential |
| Transfer ownership, delete account | Yes | No | No | Essential |
| Reserve future dates | Yes | Yes | Yes | Extra |
| Create and print QR stickers | Yes | Yes | No | Extra |
| Scan QR sticker | Admin actions | Admin actions | Borrow / return | Extra |
| Approve reservation requests | Yes | Yes | No | Extra |
| Approve returns (items with return check) | Yes | Yes | No | Extra |
| Build and assign pick-up / return checklists | Yes | Yes | No | Extra |
| Answer a checklist at pick-up and return | Yes | Yes | Yes | Extra |

## Core data model

The schema lives in [`data-model.dbml`](../architecture/data-model.dbml): tables, columns, types, enums, relations, indexes, and which parts are Essential or Extra. This section keeps only the rules the schema relies on.

v1 needs nine tables: accounts, invitations, users, items and loans, plus sessions, verification tokens and auth identities for sign-in and audit events for the audit trail. Pick-up and return checklists (X8) add five more. A loan links one user to one item for a period; the item's status is worked out from whether it has a current loan.

**Account scoping.** Every table carries `account_id`, directly or through its parent (checklist tables via checklists), and every query is filtered to the signed-in user's account on the server, in code and by Postgres row-level security. Loans carry their item's `account_id`, enforced to match. The sign-in tables are the exception: they are read before the account is known. Platform operators are not stored: they work through the CLI (E-38), so the app has no operator records.

**Item status**

- **Available** = no current loan and not archived.
- **On loan** = has a loan with status active.
- **Awaiting check** (Extra, X10, items with return check on) = has a loan with status awaiting\_check: the user has handed it back but no admin has approved it. The loan stays current and the item stays occupied, so nobody else can borrow it.
- A loan is **current** while its status is active or awaiting\_check (`returned_at` is null); in v1 every current loan is active.
- **Overdue** (Extra) = on loan and `due_at` is in the past.
- **Reserved** (Extra) = has a reservation starting soon.
- Rule: an item has at most one current loan (active or awaiting\_check) at any time.

## Essential — Admin

Three admin capabilities ship in v1: a user list, each user's equipment, and full equipment management. Based on the Users, Equipment list, Item detail and Add item screens, without their Extra parts.

### A1 · User list

- **E-01** Admin can open a Users page listing every user.
  - Columns: name, email, phone, role, status (Active, Deactivated), number of current loans.
  - Sorted by name; search by name or email.
  - Pending invitations (email, role, invited by, expires) are listed in their own section above the users, with Resend and Revoke (E-37).
  - Accept: an invited person appears under Pending invitations and moves to the user list once they accept; a user with 2 current loans shows "2".
- **E-02** Admin invites a user by entering their email and role. The user gets a link, enters their name and phone number, and sets up sign-in. The User is created only when they finish, so they cannot sign in or borrow before that. Admin can edit, deactivate and reactivate users.
  - Accept: a deactivated user cannot sign in or borrow; their loan history is kept.
  - Accept: a reactivated user can sign in and borrow again, with their history intact.
  - Accept: a user with any current loan (active, or awaiting check once X10 ships) cannot be deactivated until it has ended (warning shown).
  - Accept: the owner cannot be deactivated or demoted; they must first transfer ownership (E-35), after which they can be treated like any other admin.

### A2 · Items per user

- **E-03** From the user list, admin opens a user and sees that user's current loans.
  - Per loan: item name, asset tag, borrowed date.
  - Accept: an item borrowed by the user appears immediately; it disappears when returned.
- **E-04** The user page also shows the user's loan history (item, borrowed, returned), newest first.
- **E-05** On the equipment list and item detail, admin sees the borrower of an item that is on loan, linking to that user.
- **E-06** Admin can mark any active loan as returned on the user's behalf (e.g. item handed back at the desk).
  - Accept: the loan gets `returned_at` = now and the item becomes Available.

### A3 · Equipment CRUD

- **E-07 Create.** Admin adds an item with name, asset tag, category, description and storage location.
  - Name, asset tag and category are required; asset tag must be unique.
  - Accept: a duplicate asset tag is rejected with a clear message.
- **E-08 Read (list).** Admin sees all equipment in a table: name, asset tag, category, status, borrower.
  - Search by name or asset tag; filter by category and by status (All, Available, On loan).
  - Paginated or virtualised beyond 50 rows.
- **E-09 Read (detail).** Admin opens an item to see all its fields, current loan (who, since when) and loan history.
- **E-10 Update.** Admin edits any field of an item.
  - Accept: changing the asset tag to one in use is rejected.
- **E-11 Archive.** Admin archives an item; the action is called Archive in the app, never Delete.
  - Archiving is a soft delete, so loan history stays intact.
  - An item on loan cannot be archived; admin is told who has it.
  - Accept: an archived item no longer appears in lists or for borrowing, but its loans still show in the user's loan history.

## Essential — Borrowing

In v1 a user borrows an available item now and returns it later; there are no reservations. Based on the phone screens Scanned item and My loans, reached by browsing instead of scanning.

### U1 · Borrow

- **E-12** User can browse and search available equipment (name, category, photo placeholder, status).
  - Items on loan are shown as unavailable, without the borrower's name.
- **E-13** User opens an item and taps **Borrow**.
  - No due date in v1; due dates arrive with X1.
  - Accept: a Loan is created with `borrowed_at` = now, status active; the item shows On loan everywhere at once.
- **E-14** Borrowing is blocked if the item already has an active loan.
  - Accept: two users tapping Borrow at the same moment → exactly one succeeds; the other sees "Just borrowed by someone else".
- **E-15** Borrow confirmation shows the item, borrowed date and where to return it (storage location).

### U2 · Return

- **E-16** User has a **My loans** page listing their current loans: item and borrowed date.
- **E-17** User taps **Return** on a loan and confirms.
  - Accept: `returned_at` = now, loan status returned, item becomes Available and the loan moves from My loans to the History tab. (Items with return check behave differently; see X10.)
  - Optional field: a note on any problems (shown to admin on the loan). Replaced by the item's return checklist once X8 ships.
- **E-18** User can see their own loan history (History tab of My loans).
- **E-19** A user can only return their own loans; admins can return any (E-06).

### Business rules (v1)

1. One current loan per item (in v1 always active; awaiting check is added with X10); a user may have several current loans.
2. Borrow and return are self-service, with no admin approval in v1; admin approval of returns comes with return check (X10).
3. Returns are trust-based in v1; return check (X10) and QR scan-to-return (X-19) come later.
4. Archived items and deactivated users cannot take part in new loans.

## Essential — Accounts

v1 supports many accounts from day one: accounts are created by the platform operator and confirmed by sign-up invitation, data is isolated per account, and each account has one owner.

- **E-31 Account sign-up.** The platform operator creates an account for an email from the CLI (E-38). The account starts unconfirmed, with no name and no users, and the system emails a sign-up invitation to that address. The recipient opens the link, enters the organisation name, their own name and phone, and becomes the account's owner; the account is then confirmed.
  - Accounts are only created from the CLI; there is no operator page.
  - An unconfirmed account whose sign-up invitation expires (E-37) is permanently purged by the daily purge, with no 30-day restore.
  - Creating an account for an email that already has an unconfirmed account resends: the same account gets a new link and a fresh 7-day expiry, and the earlier link stops working.
  - Creating an account for an email that already belongs to a user is rejected (E-33).
  - Accept: before confirmation the account has no users and nobody can sign in to it; after it, the account has a name and exactly one user, its owner.
- **E-32 Account isolation.** Users only ever see data from their own account, enforced on the server for every read and write.
  - Accept: requesting another account's item, user or loan by id returns 404.
- **E-33 One account per email.** Inviting an email that already belongs to another account is rejected with a clear message.
- **E-34 Admin management.** Admins can promote members to admin, demote other admins (never the owner; see E-02) and edit account settings (name, time zone).
- **E-35 Transfer ownership.** The owner can hand ownership to an existing admin; the old owner becomes an admin.
- **E-36 Delete account.** The owner can delete the account after typing its name to confirm. All users lose access at once. The account and its data are kept for 30 days, during which the platform operator can restore it on request from the CLI (E-38); after 30 days everything is permanently purged, including photos.
- **E-37 Invitation links.** Invitations and sign-up invitations are single-use and expire after 7 days. An invitation is pending until it is accepted, revoked or expired. An admin can resend or revoke a pending invitation to their account; sign-up invitations are sent by the system when the platform operator creates an account, and resent only from the CLI (E-31, E-38).
  - Revoke sets `revoked_at` and `revoked_by`; the link stops working at once and the invitation leaves Pending invitations (E-01). The row is kept for the audit trail.
  - Resend emails a new link with a fresh 7-day expiry; the earlier link stops working.
  - Accept: opening a revoked, expired, used or replaced invitation link shows that the invitation is no longer valid and to ask an admin for a new one.
  - Accept: opening an expired, used or replaced sign-up invitation link shows only that the link is no longer valid, with no actions; the message is the same whether or not the unconfirmed account has been purged.
- **E-38 Platform operator CLI.** The platform operator works only through a command-line tool run with access to the server. It has two commands: create an account for an email, which sends its sign-up invitation (E-31), and restore a deleted account within its 30 days (E-36). There is no operator page, app or sign-in, in v1 or later.
  - Accept: no web page or endpoint offers operator functions.
  - Accept: creating an account from the CLI creates an unconfirmed account and a sign-up invitation with no `invited_by`; accepting it creates the owner and confirms the account.

## Essential — Cross-cutting

These apply to every v1 feature and should be in place before the first release.

- **E-20 Authentication.** Users join by accepting an invitation (E-02), then sign in with a magic link sent to their email (no passwords). Every page except sign-in and invitation acceptance requires a session. Platform operators have no sign-in; they use the CLI (E-38).
  - Accept: opening an expired or used sign-in link shows that the link has expired, with a link back to sign-in to request a new one; the app does not resend on its own.
- **E-21 Authorisation.** Role checks are enforced on the server, not only hidden in the UI; a user calling an admin endpoint gets 403.
- **E-22 Concurrency.** Borrow uses a transaction or unique constraint (one current loan per item\_id, i.e. a partial unique index on loans where status is active or awaiting\_check) so double-borrowing is impossible.
- **E-23 Audit trail.** Every create, update, archive, borrow and return records who did it and when; visible on item detail and in loan history.
  - Stored as append-only audit events, written in the same transaction as the change and never edited (see `audit_events` in data-model.dbml).
- **E-24 Validation.** Required fields and uniqueness checked on client and server, with plain-language errors.
- **E-25 Responsive UI.** One responsive web app, installable as a PWA (manifest, icon, add to home screen) from v1. Admin screens work on desktop and tablet; user borrow / return screens work on a phone (min. 360 px wide).
- **E-26 Accessibility.** WCAG 2.1 AA: keyboard reachable, labelled inputs, 4.5:1 text contrast, status never shown by colour alone.
- **E-27 Performance.** Expected size per account: 50–200 items and 20–100 users. Lists load in under 2 s with up to 1,000 items and 500 users in one account.
- **E-28 Data.** Daily backups; timestamps stored in UTC and shown in the account's time zone (default Europe/Copenhagen).

## Extra features

The Extras fall into ten epics. Each builds on the v1 entities; most add fields to Item or Loan, not new core concepts.

### X1 · Due dates and overdue tracking

- **X-01** Required due date on every loan, capped by the item's max loan length.
- **X-02** Overdue status (due date passed, not returned), shown as a badge in lists and on user rows.
- **X-03** Admin can extend a loan (new due date, logged).
- **X-04** Filters: Overdue, Due today.

### X2 · Reservations and calendar

- **X-05** Reserve future dates from admin New loan or the user Reserve dates screen.
- **X-06** Conflict check: a reservation may not overlap another loan or reservation of the same item; suggest an identical free item or shorter dates.
- **X-07** Borrow-now due date limited to the day before the next reservation.
- **X-08** Item availability calendar (month view) on item detail and on the phone.
- **X-09** Timeline calendar: one row per item, bars per loan, today marker, week / month / timeline views, category filter.
- **X-10** Selected reservation panel: pick up now, change dates, cancel.
- **X-11** Multi-item loans: one loan request covering several items for one borrower.
- **X-12** Reservation approval for items with borrow policy "needs approval" (Requests tab for users, reservation requests queue for admins).

### X3 · QR stickers

- **X-13** Each item gets a unique QR code linking to `[domain]/q/<qr_code_id>`; works with any phone camera.
- **X-14** On Add item: generate a new code, or link a pre-printed blank sticker by scanning or typing its ID.
- **X-15** QR stickers page: items missing a sticker or reported damaged; multi-select; print to A4 sticker sheets or a label-printer roll; download PDF.
- **X-16** Each sticker shows the QR code, item name, asset tag, "Scan to borrow or reserve" and organisation name.
- **X-17** Replacement keeps the same code; sticker record stores printed date and last scanned date and user.
- **X-18** Scanning shows role-based actions: members see borrow / reserve; admins also see return on the borrower's behalf.
- **X-19** Scan to return: returning requires scanning the item's sticker (proof the item is back).
- **X-20** Users can report a damaged or unreadable sticker.

### X4 · Borrower phone app

- **X-21** Phone app adds Scan, My loans and Browse tabs to the PWA that ships in v1 (E-25).
- **X-22** In-app camera scanner with torch and manual code entry.
- **X-23** Ask to extend; change or cancel own reservations.

### X5 · Admin dashboard

- **X-24** Summary counts: on loan, due today, overdue, available.
- **X-25** Needs attention list (overdue, due today) with Send reminder and Mark returned.
- **X-26** Starting in the next 7 days list; this-week out / back strip.

### X6 · Notifications

- **X-27** Email confirmation on borrow and reservation.
- **X-28** Reminder 1 day before return and on pick-up day; overdue reminders; manual Send reminder.

### X7 · Richer records

- **X-29** Item photo, structured included-accessories list (replacing v1's free-text field), max loan length, borrow policy.
- **X-30** Condition at pick-up and return is captured by admin-defined checklists (see X8), replacing fixed condition fields.
- **X-32** Borrower stats: total loans, overdue count, last loan; "only overdue" filter.

### X8 · Pick-up and return checklists

Admins build checklists that users must complete when they pick up and return an item, making loans fully self-service. Answers are the item's condition record.

- **X-33 Checklist builder.** Admin can create, edit, reorder and archive checklists. Each checklist has a name and one stage: Pick-up or Return.
- **X-34 Questions.** A checklist holds ordered questions, each with a prompt, optional help text and a required / optional switch. Answer types: Photo, Yes / No, Multiple choice (admin-defined options), Free text.
  - Example pick-up: photo of the item in its slot · Is anything missing? · Is anything damaged? · Were the batteries charged?
  - Example return: photo of the item in its slot · Did you charge the batteries? · Is the case clean?
- **X-35 Follow-ups.** On a Yes / No or Multiple choice question the admin picks which answers trigger a follow-up and whether it asks for text, a photo or both, e.g. Damaged = Yes → "Describe and photograph the damage". A triggered follow-up is required.
  - Accept: a problem answer does not block the loan or notify an admin; it is recorded on the loan.
- **X-36 Assignment.** A checklist is assigned to one or more items and/or one or more categories. An item assignment overrides its category's. Each item resolves to at most one pick-up checklist and one return checklist.
  - Accept: assigning a second pick-up checklist to an item or category asks to replace the existing one.
- **X-37 Pick-up.** Borrowing an item with a pick-up checklist walks the user through it; the loan becomes active only when the checklist is complete. Abandoning it creates no loan.
  - The item is held for that user while they answer (5 min; when the hold lapses the checklist restarts) so nobody else can borrow it mid-checklist.
- **X-38 Return.** Returning an item with a return checklist walks the user through it; the loan closes only when the checklist is complete. An unfinished return leaves the loan current.
- **X-39 Photos.** Photo questions require a new photo taken with the device camera; choosing from the gallery or uploading an existing file is not allowed. Photos are compressed (target ≤ 2 MB) and stored with the answer.
- **X-40 Review.** Answers show in loan history and on item detail, with pick-up and return answers side by side for each loan.
- **X-41 Versioning.** Editing a checklist never changes past answers: each answer keeps the question text as asked, and the response records the checklist version.
- **X-42 No checklist.** Items with no assigned checklist keep the one-tap borrow and return from v1.

### X9 · Billing

- **X-43 Plans and billing.** Subscription plans per account, payment, invoices; the owner manages them.

### X10 · Return check

Admins can require that returns of particular items are approved before the item is available again. Moved out of v1 on 5 Dec 2026 (was E-29 and E-30); the data model fields it uses are marked X10.

- **X-45 Return check setting.** On each item the admin can turn on "Returns need admin check". Default off.
  - Accept: when a user returns such an item, `user_returned_at` = now, loan status awaiting\_check, `returned_at` stays null; the item status is Awaiting check and nobody can borrow it. The loan stays in My loans marked "Awaiting admin check" and moves to History when an admin approves.
- **X-46 Approve returns.** Admin sees the Returns queue: returns awaiting check (item, user, returned at, user's note), and approves each; the loan then gets `returned_at`, `approved_by` and `approved_at`, its status becomes returned, and the item becomes Available. Every admin in the account gets an email when a return starts waiting, with a link to the Returns queue.
  - Accept: an item with return check on, returned by a user, cannot be borrowed until an admin approves it.
- **X-47 Admin return counts as approval.** When an admin marks a loan returned (E-06) on an item with return check on, `approved_by` / `approved_at` are set and the loan goes straight to returned.
- **X-48 Awaiting check on v1 screens.** The user page (E-03) keeps an awaiting-check loan listed, marked Awaiting check, until it is approved; the equipment list status filter (E-08) gains Awaiting check; an item awaiting check cannot be archived (E-11): admin is told it is awaiting check and linked to the Returns queue.

## Screens mapped to Essential and Extra

Nine screens are needed for v1, most with Extra parts added later; the rest are Extra only.

| Screen | v1 scope (Essential) | Deferred (Extra) |
| --- | --- | --- |
| Sign in and sign-up | Magic-link sign-in; accept an invitation (name, phone); accept a sign-up invitation to confirm the account (organisation name, name, phone); dead-link pages for invitations, sign-in links and sign-up invitations | — |
| Equipment list | Table, search, category + status filter, Add item | Overdue / Reserved tabs, next reservation column, QR stickers button |
| Item detail | Fields, current borrower, loan history, edit / archive, Mark returned | Availability calendar, next reservations, QR sticker card, extend loan |
| Add item | Item details form (create + edit) | Photo, max loan length, borrow policy, QR sticker section, sticker preview |
| Users | User list, pending invitations, current loans per user, open a user's loans | Overdue, upcoming, total loans, Start a loan for this user |
| Item page (user) | Item info, Available / On loan, Borrow now | Arrived via scan, 2-week strip, return-by limit, Reserve for later |
| My loans | Current loans with Return, History tab | Scan to return, Ask to extend, Reserved section, Requests tab |
| Account settings | Name, time zone, promote / demote admins, transfer ownership, delete account | Plans and billing (X-43) |
| Dashboard | — | All (X5) |
| Calendar timeline | — | All (X2) |
| New loan (admin) | — | All (X2); v1 admins borrow via the user screens |
| QR stickers | — | All (X3) |
| Scan sticker | — | All (X3 / X4) |
| Reserve dates | — | All (X2) |
| Returns queue | — | All (X10) |
| Checklist builder (admin) and step-by-step checklist (phone) | — | All (X8) |

## Suggested implementation plan

Ship v1 after two phases (foundations, then the Essential features), then add the Extras in three phases ordered by dependency.

&#91;embedded content: implementation roadmap · 5 phases, v1 gate after Phase 1\]

Due dates come before reservations because conflict checks need due dates; QR only needs item pages, so it can start earlier.

**v1 work breakdown (Phase 0–1)**

1. Data model and migrations for Account, Invitation, User, Item, Loan, sessions, verification tokens, auth identities and audit events, with account\_id scoping, row-level security, the one-owner-per-account index and the one-current-loan-per-item constraint (active or awaiting\_check, ready for X10).
2. Auth (invitation acceptance with name and phone, magic-link sign-in, sessions) and role middleware.
3. Admin equipment: list, detail, create / edit form, archive.
4. Admin users: list with pending invitations, user detail with current loans and loan history, invite / edit / deactivate / reactivate.
5. Borrowing screens: browse, item page, borrow, My loans, return, History tab.
6. Audit events and loan history views.
7. Account features: platform operator CLI (create account, restore account), admin management, ownership transfer, account deletion (E-31–E-38). Tests: role access, cross-account isolation, double-borrow race, archive with a current loan, return by admin, owner deactivation blocked, deactivation with a current loan blocked, a second owner rejected, CLI creates an unconfirmed account and accepting its sign-up invitation creates the owner and confirms it, an unconfirmed account is purged once its sign-up invitation expires, creating an account again for the same email resends, a dead invitation, sign-in or sign-up link each shows its own message, CLI restore within 30 days, an audit event for every create, update, archive, borrow and return, a loan whose account differs from its item's rejected.

**Decisions (5 Dec 2026)**

| Question | Decision | Spec |
| --- | --- | --- |
| How users join | Admin invites by email; user adds name and phone; magic-link sign-in | E-02, E-20 |
| Accounts | Many accounts; 50–200 items and 20–100 users per account | E-27, E-31–E-37 |
| Account creation | The platform operator creates an unconfirmed account from the CLI and the system sends a sign-up invitation; the recipient confirms the account and becomes owner (changed 5 Dec) | E-31 |
| Unconfirmed accounts | Purged when the sign-up invitation expires after 7 days, with no restore; creating the account again for the same email resends | E-31, E-37 |
| Membership | One account per email | E-33 |
| Owner-only rights | Transfer ownership, delete account | E-35, E-36 |
| Billing | Not yet (Extra) | X-43 |
| Due date in v1 | None; due dates come with X1 | E-13, Loan.due\_at |
| Admin check on returns | Per-item setting; moved to Extra (X10), so v1 returns are self-service | X-45–X-48 |
| Devices | Responsive web, installable PWA from v1 | E-25 |
| Checklists | Extra; assigned to items or categories; photo, yes/no, choice, text; follow-ups on problem answers | X8 |
| Checklist photos | Camera only, no gallery | X-39 |
| Mid-checklist | 5 min hold at pick-up; unfinished return keeps the loan current | X-37, X-38 |
| Data after account deletion | Locked at once, restorable by the platform operator (CLI) for 30 days, then purged | E-36 |
| Invitation and sign-up invitation expiry | 7 days, single-use; admin can resend or revoke | E-37 |
| Revoking an invitation | Sets revoked_at and revoked_by; the row is kept | E-37, data-model.dbml |
| Resending an invitation | New link and a fresh 7-day expiry on the same invitation; the old link stops working | E-37 |
| Dead links | Invitation: ask an admin for a new one. Sign-in: link back to sign-in to request a new one (no one-tap resend). Sign-up invitation: dead end, no actions, same message whether or not the account was purged | E-20, E-37 |
| Loan state while awaiting check | Loan stays current (status awaiting\_check, `returned_at` null) and the item stays occupied until an admin approves | X-45, X-46, E-22 |
| Archiving an item awaiting check | Blocked; admin approves the return first | X-48 |
| Deactivated users | Reversible; an admin can reactivate them | E-02 |
| Vocabulary | Agreed terms live in GLOSSARY.md; this spec uses them | GLOSSARY.md |
| Deactivating the owner | Not allowed; owner must transfer ownership first | E-02, E-34, E-35 |
| Included items | Free text in v1; structured accessories list with X-29 | Item, X-29 |
| Alert for returns awaiting check | Email to every admin of the account, per waiting return, when X10 ships | X-46 |
| Platform operator tooling | CLI only, now and later: create accounts, restore deleted accounts; no operator page or app (changed 5 Dec) | E-31, E-38 |
| Checklists per item, checklist edits | At most one pick-up and one return checklist per item; edits create a new version, past answers unchanged | X-36, X-41 |
| When a User is created | When the invitation is accepted; pending invitations live only in Invitation and are listed on the Users page | User, E-01, E-02 |
| Where ownership is stored | Only in User.role = owner; one owner per account, enforced by a unique index | User, E-35 |
| Deactivating a user with a current loan | Blocked for any current loan, active or awaiting check | E-02 |
| Platform operator records | None; the CLI runs with server access, so sign-up invitations have no `invited_by` | E-38, data-model.dbml |
| Old wireframes | Dropped: they no longer match the spec; screens are listed by name only | Screen table |
| Where the data model lives | data-model.dbml; the spec keeps only the rules (scoping, item status) | data-model.dbml |
| Loan.created\_by in v1 | Always the borrower; admin-created loans come with X-05 | Loan |
| Audit trail storage | Append-only audit\_events table, written in the same transaction as the change | E-23, data-model.dbml |
| Sign-in storage | Sessions and magic-link tokens in our own Postgres (Better Auth); Better Auth's user is our users table | E-20, data-model.dbml |
| Account on loans | Loans carry account\_id, copied from the item and enforced to match by composite foreign keys, for row-level security | E-32, data-model.dbml |

**Open questions**

None open as of 5 Dec 2026; every question above has a decision.
