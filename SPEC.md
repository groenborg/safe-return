# Equipment Lending — Requirements & Specification

Dec 3, 2026 · @Simon Grønborg Olsen

## Overview

Version 1 is a small web app where an admin manages equipment and sees who has what, and users borrow and return items themselves. Everything else in the wireframes (calendar, reservations, QR stickers, return check, pick-up and return checklists, dashboard, reminders, phone app) is an Extra, built on top of the v1 data model.

**Accounts.** Each organisation that uses Safe Return has its own **Account**; every user, item and loan belongs to exactly one account and is never visible to another. The platform operator creates accounts by invitation; the person who accepts becomes the account's owner and invites their team. Expected size: 50–200 items and 20–100 users per account.

**Problem.** Equipment is borrowed by many people, and there is no single place showing what exists, who has each item, and when it comes back.

**How to read this spec**

- **Essential (E)** = must ship in v1. Requirement ids `E-xx`. Scope: admin sees a user list and each user's current loans, invites and manages users, and can create, read, update and archive items; users can borrow and return an item; accounts are created by sign-up invitation, kept apart from each other and run by their owner; plus the cross-cutting requirements E-20–E-28.
- **Extra (X)** = later releases. Requirement ids `X-xx`, grouped into epics.
- Each requirement has acceptance criteria written so a developer or tester can check it.
- Names, dates and counts in the wireframes are sample data, not requirements.

## Roles and permissions

An account has three roles: **Owner**, **Admin** and **Member**. Everyone in an account is a **user**, whatever their role; owners and admins can also borrow, using the same screens as members.

**Owner** is a role above Admin, one per account, with every admin right plus transferring ownership and deleting the account. **Platform operator** runs the platform, creates accounts by sending sign-up invitations (E-31), and does not belong to any account, so it has no column below.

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

v1 needs six entities: Account, Invitation, Platform operator, **User**, **Item** and **Loan**. A loan links one user to one item for a period; the item's status is worked out from whether it has a current loan.

**Account scoping.** Every table carries `account_id`, directly or through its parent (Loan via Item, checklist tables via Checklist), and every query is filtered to the signed-in user's account on the server. Platform operators are stored in their own table, separate from account users.

**Account**

| Field | Type | Notes | Release |
| --- | --- | --- | --- |
| id | UUID |  | E |
| name | text | required, the organisation's name | E |
| time\_zone | text | default Europe/Copenhagen | E |
| deleted\_at | timestamp | set when the owner deletes the account; purge runs 30 days later unless restored | E |
| created\_at | timestamp |  | E |

**Invitation**

| Field | Type | Notes | Release |
| --- | --- | --- | --- |
| id | UUID |  | E |
| account\_id | FK, nullable | null = sign-up invitation for a new account | E |
| email | text | required | E |
| role | enum: owner, admin, member | owner only for new-account invitations | E |
| token\_hash | text | the link's secret, stored hashed | E |
| invited\_by | FK user or operator |  | E |
| expires\_at | timestamp |  | E |
| accepted\_at | timestamp | null until used; the User is created at that moment | E |

**Platform operator**

| Field | Type | Notes | Release |
| --- | --- | --- | --- |
| id | UUID |  | E |
| name | text | required | E |
| email | text | required, unique; used for magic-link sign-in | E |
| totp\_secret | text | second factor (E-38), stored encrypted | E |
| created\_at | timestamp | created from configuration, never by sign-up | E |

**User**

| Field | Type | Notes | Release |
| --- | --- | --- | --- |
| id | UUID |  | E |
| account\_id | FK Account | exactly one account per user | E |
| name | text | required; entered by the user when accepting the invitation | E |
| email | text | required, globally unique (one account per email), used to sign in | E |
| role | enum: owner, admin, member | default member; the only record of ownership: exactly one owner per account, enforced by a partial unique index on account\_id where role = owner | E |
| status | enum: active, deactivated | a User is created only when an invitation is accepted, so there is no invited status; pending invitations live in Invitation | E |
| phone | text | required; entered by the user when accepting the invitation | E |
| created\_at | timestamp |  | E |

**Item**

| Field | Type | Notes | Release |
| --- | --- | --- | --- |
| id | UUID |  | E |
| name | text | required | E |
| asset\_tag | text | required, unique within the account, e.g. CAM-004 | E |
| category | text / enum | e.g. Camera, Audio | E |
| description / included items | text | free text, e.g. body, lens, 2 batteries; a structured accessories list comes with X-29 | E |
| storage\_location | text | e.g. Cabinet B, shelf 2 | E |
| photo | image | optional | X |
| max\_loan\_days | integer | e.g. 14 | X |
| borrow\_policy | enum: self-service, needs approval, admins only |  | X |
| qr\_code\_id | text | e.g. QR-7F3K, globally unique | X |
| archived\_at | timestamp | soft delete, keeps history | E |
| created\_at | timestamp |  | E |
| return\_check | boolean | returns need admin approval before the item is Available; default false (X10) | X |
| account\_id | FK Account | owning account | E |

**Loan**

| Field | Type | Notes | Release |
| --- | --- | --- | --- |
| id | UUID |  | E |
| item\_id | FK |  | E |
| user\_id | FK | the borrower | E |
| borrowed\_at | timestamp | set when borrowed | E |
| due\_at | date | added with due dates (X1); not in v1 | X |
| user\_returned\_at | timestamp | when the user handed the item back; set only for items with return check, while the loan is awaiting\_check (X10) | X |
| returned\_at | timestamp | null while the loan is current; set on return (for items with return check, X10, set when an admin approves) | E |
| approved\_by / approved\_at | FK user / timestamp | admin who approved the return; items with return check only (X10) | X |
| notes | text |  | E |
| status | enum: reserved, active, awaiting\_check, returned, cancelled | v1 uses active and returned; awaiting\_check comes with return check (X10) | E |
| created\_by | FK user | in v1 always the borrower; admins create loans for others with X-05 | E |

**Checklists (Extra, epic X8)**

Five tables hold the admin-defined pick-up and return checklists and the answers given on each loan. They replace the removed condition fields.

*Checklist* — a named list of questions for one stage.

| Field | Type | Notes |
| --- | --- | --- |
| id | UUID |  |
| name | text | required, e.g. "Camera pick-up" |
| stage | enum: pickup, return |  |
| version | integer | +1 each time an edited checklist is saved |
| archived\_at | timestamp | soft delete |
| created\_by | FK user | admin |
| created\_at / updated\_at | timestamp |  |

*ChecklistQuestion* — one ordered question in a checklist.

| Field | Type | Notes |
| --- | --- | --- |
| id | UUID |  |
| checklist\_id | FK Checklist |  |
| position | integer | order within the checklist |
| prompt | text | required, e.g. "Is anything damaged?" |
| help\_text | text | optional |
| answer\_type | enum: photo, yes\_no, multiple\_choice, text |  |
| options | text\[\] | multiple\_choice only |
| required | boolean | default true |
| follow\_up\_on | text\[\] | answers that trigger a follow-up, e.g. \["yes"\] |
| follow\_up\_type | enum: text, photo, text\_and\_photo | set when follow\_up\_on is set |
| follow\_up\_prompt | text | e.g. "Describe and photograph the damage" |

*ChecklistAssignment* — links a checklist to items or categories.

| Field | Type | Notes |
| --- | --- | --- |
| id | UUID |  |
| checklist\_id | FK Checklist |  |
| item\_id | FK Item, nullable | set for an item assignment |
| category | text, nullable | set for a category assignment |

Rules: exactly one of item\_id or category is set; an item or category has at most one checklist per stage.

*ChecklistResponse* — one per loan per stage.

| Field | Type | Notes |
| --- | --- | --- |
| id | UUID |  |
| loan\_id | FK Loan |  |
| checklist\_id | FK Checklist |  |
| checklist\_version | integer | the version answered |
| stage | enum: pickup, return |  |
| user\_id | FK user | who answered |
| started\_at | timestamp |  |
| completed\_at | timestamp | null until finished |

*Answer* — one per question answered.

| Field | Type | Notes |
| --- | --- | --- |
| id | UUID |  |
| response\_id | FK ChecklistResponse |  |
| question\_id | FK ChecklistQuestion |  |
| prompt\_snapshot | text | question text as the user saw it |
| value\_bool | boolean | yes\_no |
| value\_choice | text | multiple\_choice |
| value\_text | text | text |
| photo\_url | text | photo |
| follow\_up\_text | text | when a follow-up was triggered |
| follow\_up\_photo\_url | text | when a follow-up was triggered |
| answered\_at | timestamp |  |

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

v1 supports many accounts from day one: accounts are created by invitation, data is isolated per account, and each account has one owner.

- **E-31 Account sign-up.** The platform operator sends a sign-up invitation to an email. The recipient opens the link, enters the organisation name, their own name and phone, and becomes the new account's owner.
  - v1 includes a small operator-only admin page: send sign-up invitations, list accounts, and restore deleted accounts within 30 days. It grows into the operator console (X-44).
- **E-32 Account isolation.** Users only ever see data from their own account, enforced on the server for every read and write.
  - Accept: requesting another account's item, user or loan by id returns 404.
- **E-33 One account per email.** Inviting an email that already belongs to another account is rejected with a clear message.
- **E-34 Admin management.** Admins can promote members to admin, demote other admins (never the owner; see E-02) and edit account settings (name, time zone).
- **E-35 Transfer ownership.** The owner can hand ownership to an existing admin; the old owner becomes an admin.
- **E-36 Delete account.** The owner can delete the account after typing its name to confirm. All users lose access at once. The account and its data are kept for 30 days, during which the platform operator can restore it on request; after 30 days everything is permanently purged, including photos.
- **E-37 Invitation links.** Invitations and sign-up invitations are single-use and expire after 7 days; an admin can resend or revoke a pending invitation.
- **E-38 Operator sign-in.** Platform operators sign in on a separate operator route with a magic link plus a TOTP code from an authenticator app, because they can see and restore every account. Platform operators are created from configuration, never by sign-up.
  - Accept: a valid magic link without a correct TOTP code does not start a session.
  - Accept: an account user's session gets 403 on every operator page and endpoint.

## Essential — Cross-cutting

These apply to every v1 feature and should be in place before the first release.

- **E-20 Authentication.** Users join by accepting an invitation (E-02), then sign in with a magic link sent to their email (no passwords). Every page except sign-in and invitation acceptance requires a session. Platform operators sign in separately (E-38).
- **E-21 Authorisation.** Role checks are enforced on the server, not only hidden in the UI; a user calling an admin endpoint gets 403.
- **E-22 Concurrency.** Borrow uses a transaction or unique constraint (one current loan per item\_id, i.e. a partial unique index on loans where status is active or awaiting\_check) so double-borrowing is impossible.
- **E-23 Audit trail.** Every create, update, archive, borrow and return records who did it and when; visible on item detail and in loan history.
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

### X9 · Platform and billing

- **X-43 Plans and billing.** Subscription plans per account, payment, invoices; the owner manages them.
- **X-44 Operator console.** Platform operator lists accounts, sees usage, resends sign-up invitations and suspends an account.

### X10 · Return check

Admins can require that returns of particular items are approved before the item is available again. Moved out of v1 on 5 Dec 2026 (was E-29 and E-30); the data model fields it uses are marked X10.

- **X-45 Return check setting.** On each item the admin can turn on "Returns need admin check". Default off.
  - Accept: when a user returns such an item, `user_returned_at` = now, loan status awaiting\_check, `returned_at` stays null; the item status is Awaiting check and nobody can borrow it. The loan stays in My loans marked "Awaiting admin check" and moves to History when an admin approves.
- **X-46 Approve returns.** Admin sees the Returns queue: returns awaiting check (item, user, returned at, user's note), and approves each; the loan then gets `returned_at`, `approved_by` and `approved_at`, its status becomes returned, and the item becomes Available. Every admin in the account gets an email when a return starts waiting, with a link to the Returns queue.
  - Accept: an item with return check on, returned by a user, cannot be borrowed until an admin approves it.
- **X-47 Admin return counts as approval.** When an admin marks a loan returned (E-06) on an item with return check on, `approved_by` / `approved_at` are set and the loan goes straight to returned.
- **X-48 Awaiting check on v1 screens.** The user page (E-03) keeps an awaiting-check loan listed, marked Awaiting check, until it is approved; the equipment list status filter (E-08) gains Awaiting check; an item awaiting check cannot be archived (E-11): admin is told it is awaiting check and linked to the Returns queue.

## Wireframe screens mapped to Essential and Extra

Six of the twelve wireframe screens are needed in a reduced form for v1; the rest are Extra. v1 also needs three screens that have no wireframe yet (N1–N3 below), and X10 adds a fourth (N4); each needs a wireframe before it is built. Checklists (X8) have no wireframe yet: they need an admin checklist builder and a step-by-step checklist on the phone.

| # | Screen | v1 scope (Essential) | Deferred (Extra) |
| --- | --- | --- | --- |
| 2 | Equipment list | Table, search, category + status filter, Add item | Overdue / Reserved tabs, next reservation column, QR stickers button |
| 3 | Equipment detail → Item detail | Fields, current borrower, loan history, edit / archive, Mark returned | Availability calendar, next reservations, QR sticker card, extend loan |
| 6 | Borrowers → Users | User list, pending invitations, current loans per user, open a user's loans | Overdue, upcoming, total loans, Start a loan for this user |
| 7 | Add equipment → Add item | Item details form (create + edit) | Photo, max loan length, borrow policy, QR sticker section, sticker preview |
| 10 | Scanned item → Item page (user) | Item info, Available / On loan, Borrow now | Arrived via scan, 2-week strip, return-by limit, Reserve for later |
| 12 | My loans | Current loans with Return, History tab | Scan to return, Ask to extend, Reserved section, Requests tab |
| 1 | Dashboard | — | All (X5) |
| 4 | Calendar timeline | — | All (X2) |
| 5 | New loan (admin) | — | All (X2); v1 admins borrow via the user screens |
| 8 | QR labels → QR stickers | — | All (X3) |
| 9 | Scan sticker | — | All (X3 / X4) |
| 11 | Book dates → Reserve dates | — | All (X2) |
| N1 | Sign in and sign-up (new, no wireframe) | Magic-link sign-in; accept an invitation (name, phone); accept a sign-up invitation (organisation name, name, phone) | — |
| N2 | Account settings (new, no wireframe) | Name, time zone, promote / demote admins, transfer ownership, delete account | Plans and billing (X-43) |
| N3 | Operator page (new, no wireframe) | Operator sign-in with second factor, send sign-up invitations, list accounts, restore deleted accounts | Operator console (X-44) |
| N4 | Returns queue (new, no wireframe) | — | All (X10) |

## Suggested implementation plan

Ship v1 after two phases (foundations, then the Essential features), then add the Extras in three phases ordered by dependency.

&#91;embedded content: implementation roadmap · 5 phases, v1 gate after Phase 1\]

Due dates come before reservations because conflict checks need due dates; QR only needs item pages, so it can start earlier.

**v1 work breakdown (Phase 0–1)**

1. Data model and migrations for Account, Invitation, Platform operator, User, Item, Loan, with account\_id scoping, the one-owner-per-account index and the one-current-loan-per-item constraint (active or awaiting\_check, ready for X10).
2. Auth (invitation acceptance with name and phone, magic-link sign-in, sessions, operator sign-in with TOTP) and role middleware.
3. Admin equipment: list, detail, create / edit form, archive.
4. Admin users: list with pending invitations, user detail with current loans and loan history, invite / edit / deactivate / reactivate.
5. Borrowing screens: browse, item page, borrow, My loans, return, History tab.
6. Audit fields and loan history views.
7. Account features: operator sign-up invitation, admin management, ownership transfer, account deletion (E-31–E-38). Tests: role access, cross-account isolation, double-borrow race, archive with a current loan, return by admin, owner deactivation blocked, deactivation with a current loan blocked, a second owner rejected, operator sign-in without TOTP refused.

**Decisions (5 Dec 2026)**

| Question | Decision | Spec |
| --- | --- | --- |
| How users join | Admin invites by email; user adds name and phone; magic-link sign-in | E-02, E-20 |
| Accounts | Many accounts; 50–200 items and 20–100 users per account | E-27, E-31–E-37 |
| Account creation | By invitation from the platform operator; recipient becomes owner | E-31 |
| Membership | One account per email | E-33 |
| Owner-only rights | Transfer ownership, delete account | E-35, E-36 |
| Billing | Not yet (Extra) | X-43 |
| Due date in v1 | None; due dates come with X1 | E-13, Loan.due\_at |
| Admin check on returns | Per-item setting; moved to Extra (X10), so v1 returns are self-service | X-45–X-48 |
| Devices | Responsive web, installable PWA from v1 | E-25 |
| Checklists | Extra; assigned to items or categories; photo, yes/no, choice, text; follow-ups on problem answers | X8 |
| Checklist photos | Camera only, no gallery | X-39 |
| Mid-checklist | 5 min hold at pick-up; unfinished return keeps the loan current | X-37, X-38 |
| Data after account deletion | Locked at once, restorable by the operator for 30 days, then purged | E-36 |
| Invitation and sign-up invitation expiry | 7 days, single-use; admin can resend or revoke | E-37 |
| Loan state while awaiting check | Loan stays current (status awaiting\_check, `returned_at` null) and the item stays occupied until an admin approves | X-45, X-46, E-22 |
| Archiving an item awaiting check | Blocked; admin approves the return first | X-48 |
| Deactivated users | Reversible; an admin can reactivate them | E-02 |
| Vocabulary | Agreed terms live in GLOSSARY.md; this spec uses them | GLOSSARY.md |
| Deactivating the owner | Not allowed; owner must transfer ownership first | E-02, E-34, E-35 |
| Included items | Free text in v1; structured accessories list with X-29 | Item, X-29 |
| Alert for returns awaiting check | Email to every admin of the account, per waiting return, when X10 ships | X-46 |
| Operator tooling in v1 | Small operator-only web page: invite, list, restore | E-31, X-44 |
| Checklists per item, checklist edits | At most one pick-up and one return checklist per item; edits create a new version, past answers unchanged | X-36, X-41 |
| When a User is created | When the invitation is accepted; pending invitations live only in Invitation and are listed on the Users page | User, E-01, E-02 |
| Where ownership is stored | Only in User.role = owner; one owner per account, enforced by a unique index | User, E-35 |
| Deactivating a user with a current loan | Blocked for any current loan, active or awaiting check | E-02 |
| Platform operator sign-in | Magic link plus TOTP second factor; platform operators created from configuration | E-38 |
| Screens without wireframes | Listed as N1–N4; wireframes needed before build | Screen table |
| Loan.created\_by in v1 | Always the borrower; admin-created loans come with X-05 | Loan |

**Open questions**

None open as of 5 Dec 2026; every question above has a decision.
