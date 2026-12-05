# Equipment Lending — Requirements & Specification

Dec 3, 2026 · @Simon Grønborg Olsen

## Overview

Version 1 is a small web app where an admin manages equipment and sees who has what, and users borrow and return items themselves. Everything else in the wireframes (calendar, scheduling, QR stickers, pick-up and return checklists, dashboard, reminders, phone app) is an Extra, built on top of the v1 data model.

**Multi-tenant.** Each organisation has its own **Account**; every user, item and loan belongs to exactly one account and is never visible to another. The platform operator creates accounts by invitation; the person who accepts becomes the account's owner and invites their team. Expected size: 50–200 items and 20–100 users per account.

**Problem.** Equipment is lent to many people, and there is no single place showing what exists, who has each item, and when it comes back.

**How to read this spec**

- **Essential (E)** = must ship in v1. Requirement ids `E-xx`. Scope is exactly: admin sees a user list, sees each user's equipment, and can create/read/update/delete equipment; users can borrow and deposit (return) an item.
- **Extra (X)** = later releases. Requirement ids `X-xx`, grouped into epics.
- Each requirement has acceptance criteria written so a developer or tester can check it.
- Names, dates and counts in the wireframes are sample data, not requirements.

## Roles and permissions

v1 has two roles: **Admin** (equipment manager) and **User** (borrower). An admin can also borrow, using the same user screens.

Multi-tenancy adds two more: **Owner** is the one admin per account who can also transfer ownership or delete the account. **Platform operator** runs the platform, creates accounts by sending sign-up invitations, and is not a member of any account.

| Capability | Admin | User | Release |
| --- | --- | --- | --- |
| Sign in | Yes | Yes | Essential |
| View list of users | Yes | No | Essential |
| View equipment held by any user | Yes | Own only | Essential |
| Create, edit, delete equipment | Yes | No | Essential |
| Browse available equipment | Yes | Yes | Essential |
| Borrow an item | Yes | Yes | Essential |
| Return (deposit) an item | Yes, for anyone | Own loans only | Essential |
| Book future dates | Yes | Yes | Extra |
| Create and print QR labels | Yes | No | Extra |
| Scan QR sticker | Admin actions | Borrow / return | Extra |
| Approve booking requests | Yes | No | Extra |
| Build and assign pick-up / return question flows | Yes | No | Extra |
| Answer a question flow at pick-up and return | Yes | Yes | Extra |
| Invite users | Yes | No | Essential |
| Confirm returns (items with return check) | Yes | No | Essential |
| Create an account (send sign-up invitation) | Platform operator only | No | Essential |
| Promote / demote admins, edit account settings | Yes | No | Essential |
| Transfer ownership, delete account | Owner only | No | Essential |

## Core data model

v1 needs five entities: Account (the tenant), Invitation, **User**, **Equipment** and **Loan**. A loan links one user to one item for a period; the item's status is derived from whether it has an open loan.

**Tenant scoping.** Every table carries `account_id`, directly or through its parent (Loan via Equipment, question-flow tables via QuestionFlow), and every query is filtered to the signed-in user's account on the server. Platform operators are stored separately from account users.

**Account**

| Field | Type | Notes | Release |
| --- | --- | --- | --- |
| id | UUID |  | E |
| name | text | required, the organisation's name | E |
| owner\_id | FK user | exactly one owner | E |
| time\_zone | text | default Europe/Copenhagen | E |
| deleted\_at | timestamp | set when the owner deletes the account; purge runs 30 days later unless restored | E |
| created\_at | timestamp |  | E |

**Invitation**

| Field | Type | Notes | Release |
| --- | --- | --- | --- |
| id | UUID |  | E |
| account\_id | FK, nullable | null = sign-up invitation for a new account | E |
| email | text | required | E |
| role | enum: owner, admin, user | owner only for new-account invitations | E |
| token\_hash | text | the link's secret, stored hashed | E |
| invited\_by | FK user or operator |  | E |
| expires\_at | timestamp |  | E |
| accepted\_at | timestamp | null until used | E |

**User**

| Field | Type | Notes | Release |
| --- | --- | --- | --- |
| id | UUID |  | E |
| account\_id | FK Account | exactly one account per user | E |
| name | text | required; entered by the user when accepting the invite | E |
| email | text | required, globally unique (one account per email), used to sign in | E |
| role | enum: owner, admin, user | default user | E |
| status | enum: invited, active, deactivated | invited until the user completes sign-up | E |
| phone | text | required; entered by the user when accepting the invite | E |
| created\_at | timestamp |  | E |

**Equipment**

| Field | Type | Notes | Release |
| --- | --- | --- | --- |
| id | UUID |  | E |
| name | text | required | E |
| asset\_tag | text | required, unique within the account, e.g. CAM-004 | E |
| category | text / enum | e.g. Camera, Audio | E |
| description / included items | text | e.g. body, lens, 2 batteries | E |
| storage\_location | text | e.g. Cabinet B, shelf 2 | E |
| photo | image | optional | X |
| max\_loan\_days | integer | e.g. 14 | X |
| borrow\_policy | enum: self-service, needs approval, admins only |  | X |
| qr\_code\_id | text | e.g. QR-7F3K, globally unique | X |
| archived\_at | timestamp | soft delete, keeps history | E |
| created\_at | timestamp |  | E |
| return\_check | boolean | returns need admin confirmation before the item is Available; default false | E |
| account\_id | FK Account | owning account | E |

**Loan**

| Field | Type | Notes | Release |
| --- | --- | --- | --- |
| id | UUID |  | E |
| equipment\_id | FK |  | E |
| user\_id | FK | the borrower | E |
| borrowed\_at | timestamp | set when borrowed | E |
| due\_at | date | added with due dates (X1); not in v1 | X |
| returned\_at | timestamp | null while out | E |
| checked\_by / checked\_at | FK user / timestamp | admin who confirmed the return; items with return check only | E |
| notes | text |  | E |
| status | enum: scheduled, active, awaiting\_check, returned, cancelled | v1 uses active, awaiting\_check and returned | E |
| created\_by | FK user | admin or self | E |

**Question flows (Extra, epic X8)**

Five tables hold the admin-defined pick-up and return checklists and the answers given on each loan. They replace the removed condition fields.

*QuestionFlow* — a named checklist for one stage.

| Field | Type | Notes |
| --- | --- | --- |
| id | UUID |  |
| name | text | required, e.g. "Camera pick-up" |
| stage | enum: pickup, return |  |
| version | integer | +1 each time an edited flow is saved |
| archived\_at | timestamp | soft delete |
| created\_by | FK user | admin |
| created\_at / updated\_at | timestamp |  |

*FlowQuestion* — one ordered question in a flow.

| Field | Type | Notes |
| --- | --- | --- |
| id | UUID |  |
| flow\_id | FK QuestionFlow |  |
| position | integer | order within the flow |
| prompt | text | required, e.g. "Is anything damaged?" |
| help\_text | text | optional |
| answer\_type | enum: photo, yes\_no, multiple\_choice, text |  |
| options | text\[\] | multiple\_choice only |
| required | boolean | default true |
| follow\_up\_on | text\[\] | answers that trigger a follow-up, e.g. \["yes"\] |
| follow\_up\_type | enum: text, photo, text\_and\_photo | set when follow\_up\_on is set |
| follow\_up\_prompt | text | e.g. "Describe and photograph the damage" |

*FlowAssignment* — links a flow to items or categories.

| Field | Type | Notes |
| --- | --- | --- |
| id | UUID |  |
| flow\_id | FK QuestionFlow |  |
| equipment\_id | FK Equipment, nullable | set for an item assignment |
| category | text, nullable | set for a category assignment |

Rules: exactly one of equipment\_id or category is set; an item or category has at most one flow per stage.

*FlowResponse* — one per loan per stage.

| Field | Type | Notes |
| --- | --- | --- |
| id | UUID |  |
| loan\_id | FK Loan |  |
| flow\_id | FK QuestionFlow |  |
| flow\_version | integer | the version answered |
| stage | enum: pickup, return |  |
| user\_id | FK user | who answered |
| started\_at | timestamp |  |
| completed\_at | timestamp | null until finished |

*Answer* — one per question answered.

| Field | Type | Notes |
| --- | --- | --- |
| id | UUID |  |
| response\_id | FK FlowResponse |  |
| question\_id | FK FlowQuestion |  |
| prompt\_snapshot | text | question text as the user saw it |
| value\_bool | boolean | yes\_no |
| value\_choice | text | multiple\_choice |
| value\_text | text | text |
| photo\_url | text | photo |
| follow\_up\_text | text | when a follow-up was triggered |
| follow\_up\_photo\_url | text | when a follow-up was triggered |
| answered\_at | timestamp |  |

**Derived equipment status**

- **Available** = no active loan and not archived.
- **On loan** = has an active loan (`returned_at` is null). Awaiting check (v1, items with return check on) = returned by the user, not yet confirmed by an admin; cannot be borrowed.
- **Overdue** (Extra) = on loan and `due_at` is in the past.
- **Reserved** (Extra) = has a scheduled loan starting soon.
- Rule: an item has at most one active loan at any time.

## Essential — Admin

Three admin capabilities ship in v1: a user list, each user's equipment, and full equipment management. Based on the Borrowers, Equipment list, Equipment detail and Add equipment screens, without their Extra parts.

### A1 · User list

- **E-01** Admin can open a Users page listing every user.
  - Columns: name, email, phone, role, status (Invited, Active, Deactivated), number of items held now.
  - Sorted by name; search by name or email.
  - Accept: a newly registered user appears in the list; a user holding 2 items shows "2".
- **E-02** Admin invites a user by entering their email and role. The user gets a link, enters their name and phone number, and sets up sign-in. Invited users cannot borrow until they finish. Admin can edit or deactivate users.
  - Accept: a deactivated user cannot sign in or borrow; their loan history is kept.
  - Accept: a user with items still out cannot be deactivated until they are returned (warning shown).

### A2 · Equipment per user

- **E-03** From the user list, admin opens a user and sees the items that user has now.
  - Per item: name, asset tag, borrowed date.
  - Accept: an item borrowed by the user appears immediately; it disappears when returned.
- **E-04** The user page also shows the user's past loans (item, borrowed, returned), newest first.
- **E-05** On the equipment list and equipment detail, admin sees who holds an item that is on loan, linking to that user.
- **E-06** Admin can mark any active loan as returned on the user's behalf (e.g. item handed back at the desk).
  - Accept: the loan gets `returned_at` = now and the item becomes Available.

### A3 · Equipment CRUD

- **E-07 Create.** Admin adds an item with name, asset tag, category, description and storage location.
  - Name, asset tag and category are required; asset tag must be unique.
  - Accept: a duplicate asset tag is rejected with a clear message.
- **E-08 Read (list).** Admin sees all equipment in a table: name, asset tag, category, status, held by.
  - Search by name or asset tag; filter by category and by status (All, Available, On loan).
  - Paginated or virtualised beyond 50 rows.
- **E-09 Read (detail).** Admin opens an item to see all its fields, current loan (who, since when) and loan history.
- **E-10 Update.** Admin edits any field of an item.
  - Accept: changing the asset tag to one in use is rejected.
- **E-11 Delete.** Admin removes an item from circulation.
  - Implemented as archive (soft delete) so loan history stays intact.
  - An item on loan cannot be deleted; admin is told who has it.
  - Accept: an archived item no longer appears in lists or for borrowing, but its loans still show in user history.

* **E-29 Return check setting.** On each item the admin can turn on "Returns need admin check". Default off.
* **E-30 Confirm returns.** Admin sees returns awaiting check (item, user, returned at, user's note) and confirms each; the item then becomes Available. Every admin in the account gets an email when a return starts waiting, with a link to the queue.
  - Accept: an item with return check on, returned by a user, cannot be borrowed until an admin confirms it.

## Essential — User

In v1 a user borrows an available item now and returns it later; there is no advance booking. Based on the phone screens Scanned item and My loans, reached by browsing instead of scanning.

### U1 · Borrow

- **E-12** User can browse and search available equipment (name, category, photo placeholder, status).
  - Items on loan are shown as unavailable, without the borrower's name.
- **E-13** User opens an item and taps **Borrow**.
  - No return date in v1; due dates arrive with X1.
  - Accept: a Loan is created with `borrowed_at` = now, status active; the item shows On loan everywhere at once.
- **E-14** Borrowing is blocked if the item already has an active loan.
  - Accept: two users tapping Borrow at the same moment → exactly one succeeds; the other sees "Just borrowed by someone else".
- **E-15** Borrow confirmation shows the item, borrowed date and where to return it (storage location).

### U2 · Deposit (return)

- **E-16** User has a **My loans** page listing their active loans: item and borrowed date.
- **E-17** User taps **Return** on a loan and confirms.
  - Accept: `returned_at` = now, loan status returned, item becomes Available (or Awaiting check if the item has return check on, E-29) and leaves My loans.
  - Optional field: a note on any problems (shown to admin on the loan). Replaced by the item's return flow once X8 ships.
- **E-18** User can see their own past loans (History tab).
- **E-19** A user can only return their own loans; admins can return any (E-06).

### Business rules (v1)

1. One active loan per item; a user may hold several items.
2. Borrow and return are self-service, with no admin approval in v1.
3. Returns are trust-based unless the item has return check on (E-29); QR scan-to-return comes later (X-19).
4. Archived items and deactivated users cannot take part in new loans.

## Essential — Accounts (multi-tenancy)

v1 is multi-tenant from day one: accounts are created by invitation, data is isolated per account, and each account has one owner.

- **E-31 Account sign-up.** The platform operator sends a sign-up invitation to an email. The recipient opens the link, enters the organisation name, their own name and phone, and becomes the new account's owner.
  - v1 includes a small operator-only admin page: send sign-up invitations, list accounts, and restore deleted accounts within 30 days. It grows into the operator console (X-44).
- **E-32 Tenant isolation.** Users only ever see data from their own account, enforced on the server for every read and write.
  - Accept: requesting another account's item, user or loan by id returns 404.
- **E-33 One account per email.** Inviting an email that already belongs to another account is rejected with a clear message.
- **E-34 Admin management.** Admins can promote users to admin, demote other admins (not the owner) and edit account settings (name, time zone).
- **E-35 Transfer ownership.** The owner can hand ownership to an existing admin; the old owner becomes an admin.
- **E-36 Delete account.** The owner can delete the account after typing its name to confirm. All members lose access at once. The account and its data are kept for 30 days, during which the platform operator can restore it on request; after 30 days everything is permanently purged, including photos.
- **E-37 Invitation links.** Invite and sign-up links are single-use and expire after 7 days; an admin can resend or revoke a pending invite.

## Essential — Cross-cutting

These apply to every v1 feature and should be in place before the first release.

- **E-20 Authentication.** Users join through an admin invite link (E-02), then sign in with a magic link sent to their email (no passwords). Every page except sign-in requires a session.
- **E-21 Authorisation.** Role checks are enforced on the server, not only hidden in the UI; a user calling an admin endpoint gets 403.
- **E-22 Concurrency.** Borrow uses a transaction or unique constraint (one active loan per equipment\_id) so double-borrowing is impossible.
- **E-23 Audit trail.** Every create, update, archive, borrow and return records who did it and when; visible as loan history and item history.
- **E-24 Validation.** Required fields and uniqueness checked on client and server, with plain-language errors.
- **E-25 Responsive UI.** One responsive web app, installable as a PWA (manifest, icon, add to home screen) from v1. Admin screens work on desktop and tablet; user borrow / return screens work on a phone (min. 360 px wide).
- **E-26 Accessibility.** WCAG 2.1 AA: keyboard reachable, labelled inputs, 4.5:1 text contrast, status never shown by colour alone.
- **E-27 Performance.** Expected size per account: 50–200 items and 20–100 users. Lists load in under 2 s with up to 1,000 items and 500 users in one account.
- **E-28 Data.** Daily backups; timestamps stored in UTC and shown in the account's time zone (default Europe/Copenhagen).

## Extra features

The Extras fall into nine epics. Each builds on the v1 entities; most add fields to Equipment or Loan, not new core concepts.

### X1 · Due dates and overdue tracking

- **X-01** Required return date on every loan, capped by the item's max loan length.
- **X-02** Overdue status (due date passed, not returned), shown as a badge in lists and on user rows.
- **X-03** Admin can extend a loan (new due date, logged).
- **X-04** Filters: Overdue, Due today.

### X2 · Scheduling and calendar

- **X-05** Book future dates (scheduled loan) from admin New loan or the user Book dates screen.
- **X-06** Conflict check: a booking may not overlap another loan or booking of the same item; suggest an identical free item or shorter dates.
- **X-07** Borrow-now return date limited to the day before the next booking.
- **X-08** Item availability calendar (month view) on equipment detail and on the phone.
- **X-09** Timeline calendar: one row per item, bars per loan, today marker, week / month / timeline views, category filter.
- **X-10** Selected booking panel: check out now, change dates, cancel.
- **X-11** Multi-item loans: one loan request covering several items for one borrower.
- **X-12** Booking approval for items with borrow policy "needs approval" (Requests tab for users, approval queue for admins).

### X3 · QR stickers

- **X-13** Each item gets a unique QR code linking to `[domain]/q/<qr_code_id>`; works with any phone camera.
- **X-14** On Add equipment: generate a new code, or link a pre-printed blank sticker by scanning or typing its ID.
- **X-15** QR labels page: items missing a sticker or reported damaged; multi-select; print to A4 label sheets or label-printer roll; download PDF.
- **X-16** Label shows QR, item name, asset tag, "Scan to borrow or book" and organisation name.
- **X-17** Replacement keeps the same code; sticker record stores printed date and last scanned date and user.
- **X-18** Scanning shows role-based actions: borrowers see borrow / book; admins see check out / check in.
- **X-19** Scan to return: returning requires scanning the item's sticker (proof the item is back).
- **X-20** Users can report a damaged or unreadable sticker.

### X4 · Borrower phone app

- **X-21** Phone app adds Scan, My loans and Browse tabs to the PWA that ships in v1 (E-25).
- **X-22** In-app camera scanner with torch and manual code entry.
- **X-23** Ask to extend; change or cancel own bookings.

### X5 · Admin dashboard

- **X-24** Summary counts: on loan, due today, overdue, available.
- **X-25** Needs attention list (overdue, due today) with Send reminder and Mark returned.
- **X-26** Starting in the next 7 days list; this-week out / back strip.

### X6 · Notifications

- **X-27** Email confirmation on borrow and booking.
- **X-28** Reminder 1 day before return and on pick-up day; overdue reminders; manual Send reminder.

### X7 · Richer records

- **X-29** Equipment photo, included accessories, max loan length, borrow policy.
- **X-30** Condition at pick-up and return is captured by admin-defined question flows (see X8), replacing fixed condition fields.
- **X-31** Phone number moved to Essential (E-02).
- **X-32** Borrower stats: total loans, overdue count, last loan; "only overdue" filter.

### X8 · Pick-up and return question flows

Admins build checklists that users must complete when they pick up and return an item, making loans fully self-service. Answers are the item's condition record.

- **X-33 Flow builder.** Admin can create, edit, reorder and archive question flows. Each flow has a name and one stage: Pick-up or Return.
- **X-34 Questions.** A flow holds ordered questions, each with a prompt, optional help text and a required / optional switch. Answer types: Photo, Yes / No, Multiple choice (admin-defined options), Free text.
  - Example pick-up: photo of the item in its slot · Is anything missing? · Is anything damaged? · Were the batteries charged?
  - Example return: photo of the item in its slot · Did you charge the batteries? · Is the case clean?
- **X-35 Follow-ups.** On a Yes / No or Multiple choice question the admin picks which answers trigger a follow-up and whether it asks for text, a photo or both, e.g. Damaged = Yes → "Describe and photograph the damage". A triggered follow-up is required.
  - Accept: a problem answer does not block the loan or notify an admin; it is recorded on the loan.
- **X-36 Assignment.** A flow is assigned to one or more items and/or one or more categories. An item assignment overrides its category's. Each item resolves to at most one pick-up flow and one return flow.
  - Accept: assigning a second pick-up flow to an item or category asks to replace the existing one.
- **X-37 Pick-up.** Borrowing an item with a pick-up flow walks the user through it; the loan becomes active only when the flow is complete. Abandoning it creates no loan.
  - The item is held for that user while they answer (5 min; when the hold lapses the flow restarts) so nobody else can borrow it mid-flow.
- **X-38 Return.** Returning an item with a return flow walks the user through it; the loan closes only when the flow is complete. An unfinished return leaves the loan open.
- **X-39 Photos.** Photo questions require a new photo taken with the device camera; choosing from the gallery or uploading an existing file is not allowed. Photos are compressed (target ≤ 2 MB) and stored with the answer.
- **X-40 Review.** Answers show in loan history and on equipment detail, with pick-up and return answers side by side for each loan.
- **X-41 Versioning.** Editing a flow never changes past answers: each answer keeps the question text as asked, and the response records the flow version.
- **X-42 No flow.** Items with no assigned flow keep the one-tap borrow and return from v1.

### X9 · Platform and billing

- **X-43 Plans and billing.** Subscription plans per account, payment, invoices; the owner manages them.
- **X-44 Operator console.** Platform operator lists accounts, sees usage, resends sign-up invitations and suspends an account.

## Wireframe screens mapped to Essential and Extra

Six of the twelve wireframe screens are needed in a reduced form for v1; the rest are Extra. Question flows (X8) have no wireframe yet: they need an admin flow builder and a step-by-step checklist on the phone.

| # | Screen | v1 scope (Essential) | Deferred (Extra) |
| --- | --- | --- | --- |
| 2 | Equipment list | Table, search, category + status filter, Add equipment | Overdue / Reserved tabs, next booking column, QR labels button |
| 3 | Equipment detail | Fields, current holder, loan history, edit / archive, Mark returned | Availability calendar, next bookings, QR sticker card, extend loan |
| 6 | Borrowers → Users | User list, items held now, open user's loans | Overdue, upcoming, total loans, Lend to |
| 7 | Add equipment | Item details form (create + edit) | Photo, max loan length, borrow policy, QR sticker section, label preview |
| 10 | Scanned item → Item page (user) | Item info, Available / On loan, Borrow now | Arrived via scan, 2-week strip, return-by limit, Book for later |
| 12 | My loans | Active loans with Return, History tab | Scan to return, Ask to extend, Booked section, Requests tab |
| 1 | Dashboard | — | All (X5) |
| 4 | Calendar timeline | — | All (X2) |
| 5 | New loan (admin) | — | All (X2); v1 admins borrow via the user screens |
| 8 | QR labels | — | All (X3) |
| 9 | Scan sticker | — | All (X3 / X4) |
| 11 | Book dates | — | All (X2) |

## Suggested implementation plan

Ship v1 after two phases (foundations, then the Essential features), then add the Extras in three phases ordered by dependency.

&#91;embedded content: implementation roadmap · 5 phases, v1 gate after Phase 1\]

Due dates come before scheduling because conflict checks need return dates; QR only needs item pages, so it can start earlier.

**v1 work breakdown (Phase 0–1)**

1. Data model and migrations for Account, Invitation, User, Equipment, Loan, with account\_id scoping and the one-active-loan-per-item constraint.
2. Auth (invite link, sign-up with name and phone, sign-in, sessions) and role middleware.
3. Admin equipment: list, detail, create / edit form, archive.
4. Admin users: list, user detail with current and past loans, invite / edit / deactivate.
5. User flow: browse, item page, borrow, My loans, return, history; admin return-check queue (E-29, E-30).
6. Audit fields and loan history views.
7. Account flows: operator sign-up invitation, admin management, ownership transfer, account deletion (E-31–E-37). Tests: role access, cross-account isolation, double-borrow race, archive with active loan, return by admin.

**Decisions (5 Dec 2026)**

| Question | Decision | Spec |
| --- | --- | --- |
| How users join | Admin invites by email; user adds name and phone; magic-link sign-in | E-02, E-20 |
| Tenancy | Multi-tenant; 50–200 items and 20–100 users per account | E-27, E-31–E-37 |
| Account creation | By invitation from the platform operator; recipient becomes owner | E-31 |
| Membership | One account per email | E-33 |
| Owner-only rights | Transfer ownership, delete account | E-35, E-36 |
| Billing | Not yet (Extra) | X-43 |
| Return date in v1 | None; due dates come with X1 | E-13, Loan.due\_at |
| Admin check on returns | Per-item setting | E-29, E-30 |
| Devices | Responsive web, installable PWA from v1 | E-25 |
| Question flows | Extra; assigned to items or categories; photo, yes/no, choice, text; follow-ups on problem answers | X8 |
| Flow photos | Camera only, no gallery | X-39 |
| Mid-flow | 5 min hold at pick-up; unfinished return keeps the loan open | X-37, X-38 |
| Data after account deletion | Locked at once, restorable by the operator for 30 days, then purged | E-36 |
| Invite and sign-up link expiry | 7 days, single-use; admin can resend or revoke | E-37 |
| Alert for returns awaiting check | Email to every admin of the account, per waiting return, in v1 | E-30 |
| Operator tooling in v1 | Small operator-only web page: invite, list, restore | E-31, X-44 |
| Flows per item, flow edits | At most one pick-up and one return flow per item; edits create a new version, past answers unchanged | X-36, X-41 |

**Open questions**

None open as of 5 Dec 2026; every question above has a decision.
