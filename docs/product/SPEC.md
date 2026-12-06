# Equipment Lending — Requirements & Specification

Dec 3, 2026 · @Simon Grønborg Olsen

> **Frozen on 6 Dec 2026.** The living description of the product is [PRODUCT.md](PRODUCT.md). This document keeps the detailed requirements (E-xx, X-xx) and the decisions up to that date for reference; it is no longer updated.

## Overview

Version 1 is a small web app where an admin manages equipment and sees who has what, and users reserve items, send loan requests and return items, with an admin approving every loan and every return. Every loan has a due date, capped by the item's max loan period. Users pick items by scanning their QR stickers or from a list. Everything else in the wireframes (extending loans, dashboard, pick-up and return checklists, phone app tabs, sticker management beyond printing) is an Extra, built on top of the v1 data model.

**Accounts.** Each organisation that uses Safe Return has its own **Account**; every user, item and loan belongs to exactly one account and is never visible to another. The platform operator creates each account for an email address and the system sends a sign-up invitation to it; the person who accepts confirms the account, becomes its owner and invites their team. Expected size: 50–200 items and 20–100 users per account.

**Problem.** Equipment is borrowed by many people, and there is no single place showing what exists, who has each item, and when it comes back.

**How to read this spec**

- **Essential (E)** = must ship in v1. Requirement ids `E-xx`. Scope: admin sees a user list and each user's current loans, invites and manages users, and can create, read, update and archive items; users reserve items and send loan requests, which an admin approves or rejects, and return items, which an admin approves; due dates and max loan periods, overdue status and reminders, QR stickers and scanning, and the availability and timeline calendars; accounts are created by the platform operator and confirmed by sign-up invitation, kept apart from each other and run by their owner; plus the cross-cutting requirements E-20–E-28.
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
| Create, edit, archive items (incl. max loan period) | Yes | Yes | No | Essential |
| Create and print QR stickers | Yes | Yes | No | Essential |
| Browse equipment, scan QR stickers | Yes | Yes | Yes | Essential |
| Send a loan request (borrow now or collect a reservation) | Yes | Yes | Yes | Essential |
| Approve or reject loan requests | Yes | Yes | No | Essential |
| Create a loan for another user | Yes | Yes | No | Essential |
| Reserve future dates | Yes | Yes | Yes | Essential |
| Cancel a reservation | Any | Any | Own only | Essential |
| Return an item | Yes, for anyone | Yes, for anyone | Own loans only | Essential |
| Approve returns | Yes | Yes | No | Essential |
| View the timeline calendar | Yes | Yes | No | Essential |
| Invite users | Yes | Yes | No | Essential |
| Promote / demote admins, edit account settings | Yes | Yes | No | Essential |
| Transfer ownership, delete account | Yes | No | No | Essential |
| Extend a loan | Yes | Yes | No | Extra |
| Build and assign pick-up / return checklists | Yes | Yes | No | Extra |
| Answer a checklist at pick-up and return | Yes | Yes | Yes | Extra |

## Core data model

The schema lives in [`data-model.dbml`](../architecture/data-model.dbml): tables, columns, types, enums, relations, indexes, and which parts are Essential or Extra. This section keeps only the rules the schema relies on.

v1 needs thirteen tables: accounts, invitations, users, items, loans, loan requests and reservations (each with a table of their items), plus sessions, verification tokens and auth identities for sign-in and audit events for the audit trail. Pick-up and return checklists (X8) add five more. A loan request asks for one or more items until a due date; when an admin approves it, each item gets its own loan, linking one user to one item. A reservation claims one or more items for a future period and is collected by a loan request. An item's status is worked out from its current loan and its reservations.

**Account scoping.** Every table carries `account_id`, directly or through its parent (checklist tables via checklists), and every query is filtered to the signed-in user's account on the server, in code and by Postgres row-level security. Loans, loan requests, reservations and their item rows carry `account_id`, enforced to match their item's and borrower's. The sign-in tables are the exception: they are read before the account is known. Platform operators are not stored: they work through the CLI (E-38), so the app has no operator records.

**Loan status**

- **Awaiting pick-up** = an admin created the loan for the user (E-42); the item is held until the user verifies it at pick-up.
- **Active** = the user has the item.
- **Awaiting check** = the user has handed the item back (E-17) but no admin has approved the return (E-50).
- **Returned** = an admin approved the return or marked it returned (E-06). **Cancelled** = an admin cancelled it while it was awaiting pick-up.
- A loan is **current** while it is awaiting pick-up, active or awaiting check.
- Every loan has a due date (`due_at`): a date and time in the account's time zone (E-39).

**Item status**

- **Available** = no current loan, no started reservation, and not archived. An available item with a later reservation is highlighted with that reservation's start.
- **Reserved** = no current loan, and one of its reservations has started and has not been collected, cancelled or expired (E-44).
- **Awaiting pick-up** = has a loan awaiting pick-up.
- **On loan** = has an active loan. **Overdue** = has an active loan whose due date has passed; shown instead of On loan (E-48).
- **Awaiting check** = has a loan awaiting check. The item stays occupied, so nobody can borrow it.
- Archived items have no status.
- Rule: an item has at most one current loan at any time, and its reservations never overlap each other or the period of a current loan (from its start to its due date).

## Essential — Admin

Four admin capabilities ship in v1: a user list, each user's equipment, full equipment management with QR stickers, and handling loan requests and returns. Based on the Users, Equipment list, Item detail, Add item, QR stickers, Requests queue, Returns queue, New loan and Calendar timeline screens, without their Extra parts.

### A1 · User list

- **E-01** Admin can open a Users page listing every user.
  - Columns: name, email, phone, role, status (Active, Deactivated), number of current loans.
  - Sorted by name; search by name or email.
  - Pending invitations (email, role, invited by, expires) are listed in their own section above the users, with Resend and Revoke (E-37).
  - Accept: an invited person appears under Pending invitations and moves to the user list once they accept; a user with 2 current loans shows "2".
- **E-02** Admin invites a user by entering their email and role. The user gets a link, enters their name and phone number, and sets up sign-in. The User is created only when they finish, so they cannot sign in or borrow before that. Admin can edit, deactivate and reactivate users.
  - Accept: a deactivated user cannot sign in or borrow; their loan history is kept.
  - Accept: a reactivated user can sign in and borrow again, with their history intact.
  - Accept: a user with any current loan (awaiting pick-up, active or awaiting check) cannot be deactivated until it has ended (warning shown).
  - Accept: deactivating a user cancels their pending loan requests and upcoming reservations, which the deactivate dialog lists first; their items are freed.
  - Accept: the owner cannot be deactivated or demoted; they must first transfer ownership (E-35), after which they can be treated like any other admin.

### A2 · Items per user

- **E-03** From the user list, admin opens a user and sees that user's current loans.
  - Per loan: item name, asset tag, borrowed date, due date, status (Awaiting pick-up, On loan, Overdue, Awaiting check).
  - The page also lists the user's pending loan requests and upcoming reservations.
  - Accept: an item appears as soon as the user's loan request is approved; it disappears when the return is approved.
- **E-04** The user page also shows the user's loan history (item, borrowed, returned), newest first.
- **E-05** On the equipment list and item detail, admin sees the borrower of an item that is on loan, linking to that user.
- **E-06** Admin can mark any active or awaiting-check loan as returned on the user's behalf (e.g. item handed back at the desk); this counts as approving the return (was X-47).
  - Accept: the loan gets `returned_at`, `return_approved_by` and `return_approved_at`, its status becomes returned, and the item becomes Available.

### A3 · Equipment CRUD

- **E-07 Create.** Admin adds an item with name, asset tag, category, description, storage location and max loan period (E-40). The item gets its QR code (E-51).
  - Name, asset tag, category and max loan period are required; asset tag must be unique.
  - Accept: a duplicate asset tag is rejected with a clear message.
- **E-08 Read (list).** Admin sees all equipment in a table: name, asset tag, category, status, borrower, due date.
  - Search by name or asset tag; filter by category, by status (All, Available, Reserved, Awaiting pick-up, On loan, Overdue, Awaiting check) and by Due today (E-48).
  - Paginated or virtualised beyond 50 rows.
- **E-09 Read (detail).** Admin opens an item to see all its fields, current loan (who, since when, due date), upcoming reservations, its availability calendar (E-46) and loan history.
- **E-10 Update.** Admin edits any field of an item.
  - Accept: changing the asset tag to one in use is rejected.
- **E-11 Archive.** Admin archives an item; the action is called Archive in the app, never Delete.
  - Archiving is a soft delete, so loan history stays intact.
  - An item with a current loan or an upcoming reservation cannot be archived; admin is told who has it or who reserved it.
  - Accept: an archived item no longer appears in lists or for borrowing, but its loans still show in the user's loan history.
- **E-51 QR stickers (was X-13, X-15, X-16).** Every item gets a unique QR code when it is created, linking to `[domain]/q/<qr_code_id>`; it works with any phone camera.
  - Admin prints a sticker for one item from item detail, or for several from the QR stickers page (search, category filter, multi-select), on A4 sticker sheets or as a PDF download.
  - Each sticker shows the QR code, item name, asset tag, "Scan to borrow or reserve" and the account's name.
  - Accept: scanning a printed sticker opens that item's page; a code from another account's item is treated as not found.

### A4 · Loan requests, returns and calendar

- **E-41 Requests queue.** Admin sees the Requests queue: pending loan requests with the borrower, items, whether it borrows now or collects a reservation, due date and when it was sent. Admin approves or rejects each request as a whole; a rejection can carry an optional reason.
  - Every admin in the account gets an email for each new loan request, with a link to the Requests queue.
  - Accept: approving creates one active loan per item, with `borrowed_at` = now and the request's due date, and the borrower gets their receipt (E-15).
  - Accept: rejecting creates no loans; the user sees the rejection, with any reason, in My loans and by email.
  - Accept: an admin cannot approve part of a request; for different items the user sends a new request.
  - An admin can approve their own loan request, like anyone's; the audit trail records who approved it.
- **E-42 Loan for another user.** Admin creates a loan for a user from New loan: the user, the items (scanned or picked from the list) and a due date within the limits of E-39. No approval step is needed; the loans start as awaiting pick-up and their items are held.
  - The user gets an email and sees in My loans that a loan has been created for them. At pick-up they verify it in the app, which makes the loans active (`borrowed_at` = now) and shows their receipt (E-15).
  - An admin can cancel a loan that is still awaiting pick-up; its item is freed. An admin can also create a loan for themselves.
  - A loan not verified by the end of the day it was created (midnight in the account's time zone) is cancelled automatically and its item freed.
  - Accept: until the user verifies, the item shows Awaiting pick-up and nobody else can request or reserve it for that period.
- **E-50 Approve returns (was X-46, X-48).** Admin sees the Returns queue: returns awaiting check (item, user, handed back at, user's note) and approves each. The loan then gets `returned_at`, `return_approved_by` and `return_approved_at`, its status becomes returned, and the item becomes Available. Every admin in the account gets an email when a return starts waiting, with a link to the Returns queue.
  - Accept: an item awaiting check cannot be borrowed or archived until an admin approves its return; on archive, the admin is told it is awaiting check and linked to the Returns queue.
- **E-47 Timeline calendar (was X-09).** Admin sees a timeline: one row per item, a bar per loan and reservation, a today marker, week / month / timeline views and a category filter.

## Essential — Borrowing

In v1 every loan needs an admin. A user borrows now by gathering items in the equipment room and sending a loan request, or reserves items for later and sends a loan request when collecting them; an admin approves or rejects each request. Every loan has a due date, and every return is approved by an admin. Based on the phone screens Scan sticker, Item page, Loan request, Reserve dates and My loans.

### U1 · Borrow now

- **E-12** User can browse and search equipment (name, category, photo placeholder, status) and open an item's availability calendar (E-46).
  - Items that have a current loan or a started reservation are shown as unavailable, without the borrower's name.
- **E-52 Scan (was X-22).** The app has a camera scanner with manual code entry. Scanning an item's QR sticker opens the item and offers to add it to the user's loan request.
- **E-13 Loan request.** The user adds items to a loan request by scanning their stickers or, for items missing a sticker, picking them from the list. They see an overview of the selected items, pick a due date (date and time) and send the request.
  - The overview shows each item's status. Items that are on loan, awaiting pick-up or check, or reserved right now cannot be added. Items with a later reservation are highlighted with its start and can still be borrowed; the due date is capped before it (E-39).
  - Accept: sending creates a pending loan request and no loans; it shows in My loans as "Waiting for approval" and in the Requests queue (E-41).
- **E-14 Approval re-checks the items.** A pending loan request does not hold its items: other users can request or reserve them. On approval the app checks again that every item is free until the due date and not archived, that the due date is still in the future, and that the borrower is active.
  - Accept: two users request the same item; the first request approved gets it, and approving the other is blocked with a message naming the item, so the admin rejects it.
  - Accept: two admins approving requests for the same item at the same moment → exactly one succeeds.
- **E-53 Cancel a loan request.** A user can cancel their own pending loan request; it leaves the Requests queue.
- **E-15 Loan receipt.** When a loan request is approved, or the user verifies a loan created for them (E-42), the user gets a receipt in the app and by email: items, asset tags, borrowed date and time, due date, who approved or created it, and where to return each item (storage location).
- **E-39 Due date (was X-01).** Every loan has a due date: a date and time in the account's time zone, chosen in the loan request (or by the admin, E-42).
  - It must be in the future, no later than the shortest max loan period (E-40) among the items counted from when the request is sent (approval does not re-apply the cap), and before the start of any later reservation of those items (was X-07).
  - Accept: a due date past either limit cannot be picked; the picker shows the latest allowed date and time and why.
- **E-40 Max loan period (was part of X-29).** Every item has a max loan period in days, 14 by default for a new item, which an admin can change on the item (E-07, E-10).
  - Accept: a change applies to new loan requests and reservations only; existing loans and reservations keep their dates.

### U2 · Reserve

- **E-43 Reserve (was X-05, X-06, X-11).** A user selects one or more items from the list, picks a start and an end (dates and times) and reserves them. No approval is needed: the reservation is made at once if the items are free.
  - The start is in the future, with no limit on how far ahead, and the period may not be longer than the shortest max loan period among the items (E-40).
  - A reservation may not overlap another reservation or a current loan's period of the same item; the user is told which item clashes.
  - Accept: two users reserving the same item for overlapping periods at the same moment → exactly one succeeds.
- **E-44 Collect a reservation.** At pick-up the user sends a loan request from the reservation, marked "Collecting reservation", for its items, with its end as the due date. Admins approve or reject it like any loan request (E-41); approval creates the loans and the reservation becomes collected.
  - A reservation expires if no collecting loan request has been sent within 2 hours of its start; its items are freed. A pending collecting request stops the expiry.
  - Early collection: the user can collect before the start if every item is free from now until the start (no current loan or other reservation) and the loan still fits the shortest max loan period counted from now; the due date stays the reservation's end.
  - Rejected collection: if the collecting request is rejected, the reservation stays reserved and the user can send a new one. If its 2-hour window has already passed, a new 2-hour window starts at the rejection.
  - Item not back: if an item is still on loan (for example overdue) when the reservation starts, the reservation shows that item as not yet returned, the reserving user and every admin get an email, and the 2-hour window starts only when that item's return is approved.
  - Accept: a reservation starting at 10:00 with no collecting request sent by 12:00 expires at 12:00, and its items show Available.
- **E-45 Cancel a reservation (was part of X-10).** A user can cancel their own reservation before it is collected; an admin can cancel any reservation in the account. Its items are freed at once.
- **E-46 Item availability calendar (was X-08).** Item detail and the user's item page show a month view of the item's loans and reservations, used when picking dates.

### U3 · Return

- **E-16** User has a **My loans** page listing their current loans (item, borrowed date, due date, status), their pending loan requests and their upcoming reservations, each with its receipt or details.
- **E-17** User taps **Return** on an active loan and confirms (was X-45).
  - Accept: `user_returned_at` = now, loan status awaiting check, `returned_at` stays null; the item shows Awaiting check and nobody can borrow it. The loan stays in My loans marked "Awaiting admin check" and moves to the History tab once an admin approves the return (E-50).
  - Optional field: a note on any problems (shown to admin in the Returns queue and on the loan). Replaced by the item's return checklist once X8 ships.
- **E-18** User can see their own loan history (History tab of My loans).
- **E-19** A user can only return their own loans; admins can return any (E-06).
- **E-48 Overdue (was X-02, X-04).** An active loan whose due date has passed is overdue: shown as a badge in lists, on user rows (E-01) and in My loans. The equipment list has Overdue and Due today filters.
- **E-49 Reminders (was part of X-28).** The borrower gets an email reminder 24 hours before the due date another when the loan becomes overdue, and then one a day until it is returned.

### Business rules (v1)

1. One current loan per item; a user may have several current loans.
2. Every loan needs an admin: an admin approves the user's loan request, or an admin creates the loan and the user verifies it at pick-up. No user can start a loan on their own.
3. Every return is approved by an admin (E-50) or recorded by one (E-06).
4. Every loan has a due date within the item's max loan period and before the item's next reservation.
5. Reserving needs no approval; collecting a reservation does. A reservation expires if no collecting loan request is sent within 2 hours of its start.
6. Pending loan requests do not hold items; approval re-checks them, and the first request approved wins.
7. Archived items and deactivated users cannot take part in new loans, loan requests or reservations.
8. QR scan-to-return (X-19) comes later; in v1 an admin's approval is the check that an item is back.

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
- **E-22 Concurrency.** Approving a loan request, creating a loan for a user (E-42) and reserving each run in one transaction. A partial unique index on loans (one current loan per item: awaiting pick-up, active or awaiting check) and an overlap check on reservations and current loans make double-borrowing and double-reserving impossible.
- **E-23 Audit trail.** Every create, update and archive, and every loan request, approval, rejection, cancellation, reservation, expiry, pick-up and return, records who did it (none, for an expiry) and when; visible on item detail and in loan history.
  - Stored as append-only audit events, written in the same transaction as the change and never edited (see `audit_events` in data-model.dbml).
- **E-24 Validation.** Required fields and uniqueness checked on client and server, with plain-language errors.
- **E-25 Responsive UI.** One responsive web app, installable as a PWA (manifest, icon, add to home screen) from v1. Admin screens work on desktop and tablet; user scan, loan request, reserve and return screens work on a phone (min. 360 px wide); the scanner uses the phone camera.
- **E-26 Accessibility.** WCAG 2.1 AA: keyboard reachable, labelled inputs, 4.5:1 text contrast, status never shown by colour alone.
- **E-27 Performance.** Expected size per account: 50–200 items and 20–100 users. Lists load in under 2 s with up to 1,000 items and 500 users in one account.
- **E-28 Data.** Daily backups; timestamps stored in UTC and shown in the account's time zone (default Europe/Copenhagen).

## Extra features

The Extras fall into nine epics. Each builds on the v1 entities; most add fields to Item or Loan, not new core concepts. On 6 Dec 2026 due dates, overdue tracking, reservations, calendars, QR stickers and scanning, part of notifications and the max loan period moved into v1 (see each epic), and return check (X10) was folded into v1: every return is now approved by an admin (E-17, E-50), so its per-item setting (X-45) was dropped.

### X1 · Extending loans

Due dates (X-01), overdue status (X-02) and the Overdue and Due today filters (X-04) moved to v1 on 6 Dec 2026 (now E-39, E-48).

- **X-03** Admin can extend a loan (new due date within the max loan period and before the item's next reservation, logged).

### X2 · More reservation features

Reserving (X-05 for users), the conflict check (X-06), the borrow-now cap (X-07), the availability and timeline calendars (X-08, X-09), cancelling (part of X-10) and multi-item loans (X-11) moved to v1 on 6 Dec 2026 (now E-43, E-39, E-46, E-47, E-45, E-13). Reservation approval (X-12) was dropped: every collection is approved instead (E-44).

- **X-05** Admin reserves future dates for another user from New loan.
- **X-06** On a reservation conflict, suggest an identical free item or shorter dates.
- **X-10** Selected reservation panel: pick up now, change dates.

### X3 · Sticker management

QR codes, printing on A4 sheets and as PDF, and the sticker layout (X-13, X-15, X-16) moved to v1 on 6 Dec 2026 (now E-51).

- **X-14** On Add item: link a pre-printed blank sticker by scanning or typing its ID, instead of using the generated code.
- **X-15** Print to a label-printer roll; the QR stickers page lists items missing a sticker or reported damaged.
- **X-17** Replacement keeps the same code; sticker record stores printed date and last scanned date and user.
- **X-18** Scanning shows role-based actions: members see borrow / reserve; admins also see return on the borrower's behalf.
- **X-19** Scan to return: returning requires scanning the item's sticker (proof the item is back).
- **X-20** Users can report a damaged or unreadable sticker.

### X4 · Borrower phone app

The in-app scanner (X-22) moved to v1 on 6 Dec 2026 (now E-52).

- **X-21** Phone app adds Scan, My loans and Browse tabs to the PWA that ships in v1 (E-25).
- **X-23** Ask to extend; change the dates of own reservations (cancelling is in v1, E-45).

### X5 · Admin dashboard

- **X-24** Summary counts: on loan, due today, overdue, available.
- **X-25** Needs attention list (overdue, due today) with Send reminder and Mark returned.
- **X-26** Starting in the next 7 days list; this-week out / back strip.

### X6 · Notifications

The receipt email (part of X-27) and the due-date and overdue reminders (part of X-28) moved to v1 on 6 Dec 2026 (now E-15, E-49).

- **X-27** Email confirmation when a reservation is made.
- **X-28** Reminder on pick-up day; manual Send reminder.

### X7 · Richer records

- **X-29** Item photo and a structured included-accessories list (replacing v1's free-text field). The max loan period moved to v1 (E-40); borrow policy was dropped on 6 Dec 2026, since every loan now needs approval.
- **X-30** Condition at pick-up and return is captured by admin-defined checklists (see X8), replacing fixed condition fields.
- **X-32** Borrower stats: total loans, overdue count, last loan; "only overdue" filter.

### X8 · Pick-up and return checklists

Admins build checklists that users must complete when they pick up and return an item, so the admin approving a loan request or a return sees the item's condition. Answers are the item's condition record.

- **X-33 Checklist builder.** Admin can create, edit, reorder and archive checklists. Each checklist has a name and one stage: Pick-up or Return.
- **X-34 Questions.** A checklist holds ordered questions, each with a prompt, optional help text and a required / optional switch. Answer types: Photo, Yes / No, Multiple choice (admin-defined options), Free text.
  - Example pick-up: photo of the item in its slot · Is anything missing? · Is anything damaged? · Were the batteries charged?
  - Example return: photo of the item in its slot · Did you charge the batteries? · Is the case clean?
- **X-35 Follow-ups.** On a Yes / No or Multiple choice question the admin picks which answers trigger a follow-up and whether it asks for text, a photo or both, e.g. Damaged = Yes → "Describe and photograph the damage". A triggered follow-up is required.
  - Accept: a problem answer does not block the loan or notify an admin; it is recorded on the loan.
- **X-36 Assignment.** A checklist is assigned to one or more items and/or one or more categories. An item assignment overrides its category's. Each item resolves to at most one pick-up checklist and one return checklist.
  - Accept: assigning a second pick-up checklist to an item or category asks to replace the existing one.
- **X-37 Pick-up.** An item with a pick-up checklist must have it completed before its loan request is sent (borrowing now or collecting a reservation), or, for a loan an admin created, before the user verifies it (E-42). Abandoning the checklist sends nothing. There is no hold: pending loan requests never hold items (E-14).
- **X-38 Return.** Returning an item with a return checklist walks the user through it; the loan moves to awaiting check only when the checklist is complete. An unfinished return leaves the loan active.
- **X-39 Photos.** Photo questions require a new photo taken with the device camera; choosing from the gallery or uploading an existing file is not allowed. Photos are compressed (target ≤ 2 MB) and stored with the answer.
- **X-40 Review.** Answers show in loan history and on item detail, with pick-up and return answers side by side for each loan.
- **X-41 Versioning.** Editing a checklist never changes past answers: each answer keeps the question text as asked, and the response records the checklist version.
- **X-42 No checklist.** Items with no assigned checklist keep the v1 loan request and return, with no questions.

### X9 · Billing

- **X-43 Plans and billing.** Subscription plans per account, payment, invoices; the owner manages them.

## Screens mapped to Essential and Extra

Sixteen screens are needed for v1, several with Extra parts added later; the dashboard and checklist screens are Extra only.

| Screen | v1 scope (Essential) | Deferred (Extra) |
| --- | --- | --- |
| Sign in and sign-up | Magic-link sign-in; accept an invitation (name, phone); accept a sign-up invitation to confirm the account (organisation name, name, phone); dead-link pages for invitations, sign-in links and sign-up invitations | — |
| Equipment list | Table with due date, search, category, status and Due today filters, Add item, QR stickers button | Next reservation column |
| Item detail | Fields incl. max loan period, current borrower and due date, upcoming reservations, availability calendar, loan history, edit / archive, Mark returned, print QR sticker | Extend loan, sticker record |
| Add item | Item details form incl. max loan period (create + edit); QR code generated | Photo, link a pre-printed sticker |
| QR stickers | Select items, print to A4 sticker sheets, download PDF | Label-printer roll, missing and damaged stickers |
| Users | User list with overdue badges, pending invitations, current loans per user, open a user's loans, requests and reservations | Upcoming, total loans |
| Requests queue | Pending loan requests; approve or reject, with an optional reason | — |
| Returns queue | Returns awaiting check; approve | — |
| New loan (admin) | Create a loan for a user: user, items, due date (E-42) | Reserve for a user (X-05) |
| Calendar timeline | One row per item, bars per loan and reservation (E-47) | — |
| Scan sticker | Camera scanner, manual code entry (E-52) | Scan to return (X-19) |
| Item page (user) | Item info, status, availability calendar, later reservation highlighted, Add to loan request, Reserve | 2-week strip |
| Loan request | Overview of the selected items, due-date picker with its cap, send; Collecting reservation variant | Pick-up checklist (X8) |
| Reserve dates | Pick items, start and end, clash message | Suggest alternatives (X-06), change dates (X-10) |
| My loans | Current loans with status and Return, pending loan requests with Cancel, reservations with Cancel and Collect, receipts, loans created for the user with Verify, History tab | Ask to extend |
| Account settings | Name, time zone, promote / demote admins, transfer ownership, delete account | Plans and billing (X-43) |
| Dashboard | — | All (X5) |
| Checklist builder (admin) and step-by-step checklist (phone) | — | All (X8) |

## Suggested implementation plan

Ship v1 after two phases (foundations, then the Essential features), then add the Extras in three phases ordered by dependency.

&#91;embedded content: implementation roadmap · 5 phases, v1 gate after Phase 1\]

Within v1, due dates and max loan periods come before reservations, because the conflict check needs due dates; QR stickers only need item pages, so they can start earlier. The roadmap above predates the 6 Dec change and still shows these as Extras.

**v1 work breakdown (Phase 0–1)**

1. Data model and migrations for Account, Invitation, User, Item, Loan, LoanRequest and Reservation (with their item tables), sessions, verification tokens, auth identities and audit events, with account\_id scoping, row-level security, the one-owner-per-account index, the one-current-loan-per-item constraint (awaiting pick-up, active or awaiting check) and the reservation overlap check.
2. Auth (invitation acceptance with name and phone, magic-link sign-in, sessions) and role middleware.
3. Admin equipment: list with status filters, detail with availability calendar, create / edit form with max loan period, archive, QR codes and sticker printing.
4. Admin users: list with pending invitations, user detail with current loans, loan requests, reservations and loan history, invite / edit / deactivate / reactivate.
5. Borrowing screens: browse, scanner, item page, loan request with the due-date cap, reserve, collect and cancel a reservation, cancel a loan request, My loans with receipts and Verify, return, History tab.
6. Admin loan screens: Requests queue (approve / reject), Returns queue, New loan for a user, timeline calendar.
7. Email and scheduled jobs: new loan requests, returns awaiting check and items not back for a starting reservation to admins; decisions, receipts and loans created for a user to users; due-date and daily overdue reminders; reservation expiry; end-of-day cancellation of unverified loans.
8. Audit events and loan history views.
9. Account features: platform operator CLI (create account, restore account), admin management, ownership transfer, account deletion (E-31–E-38).

Tests: role access (a member approving gets 403), cross-account isolation, a loan request creates no loan until approved, rejection creates none and shows the reason, approving a request whose item has since been taken is blocked, two approvals for the same item at once (exactly one succeeds), a due date beyond the max loan period or past the next reservation rejected, overlapping reservations rejected (including two at once), a reservation with no collecting request within 2 hours expires, a pending collecting request stops the expiry, a rejected collecting request keeps the reservation and restarts a lapsed window, early collection only when the items are free and the max loan period fits, an item still on loan at a reservation's start pauses its expiry and emails the user and admins, an admin approving their own request is audited, deactivation cancels pending loan requests and reservations, a loan created for a user and not verified by midnight is cancelled, a loan created for a user stays awaiting pick-up and holds its item until verified, a user return waits for approval and an admin return counts as approval, overdue status after the due date, reminders 24 hours before, when overdue and daily after, scanning a sticker opens its item, archive with a current loan or upcoming reservation blocked, owner deactivation blocked, deactivation with a current loan blocked, a second owner rejected, CLI creates an unconfirmed account and accepting its sign-up invitation creates the owner and confirms it, an unconfirmed account is purged once its sign-up invitation expires, creating an account again for the same email resends, a dead invitation, sign-in or sign-up link each shows its own message, CLI restore within 30 days, an audit event for every create, update, archive, loan request, decision, reservation, pick-up and return, a loan whose account differs from its item's rejected.

**Decisions (5–6 Dec 2026)**

| Question | Decision | Spec |
| --- | --- | --- |
| How users join | Admin invites by email; user adds name and phone; magic-link sign-in | E-02, E-20 |
| Accounts | Many accounts; 50–200 items and 20–100 users per account | E-27, E-31–E-37 |
| Account creation | The platform operator creates an unconfirmed account from the CLI and the system sends a sign-up invitation; the recipient confirms the account and becomes owner (changed 5 Dec) | E-31 |
| Unconfirmed accounts | Purged when the sign-up invitation expires after 7 days, with no restore; creating the account again for the same email resends | E-31, E-37 |
| Membership | One account per email | E-33 |
| Owner-only rights | Transfer ownership, delete account | E-35, E-36 |
| Billing | Not yet (Extra) | X-43 |
| Due date in v1 | Required on every loan: a date and time, capped by the item's max loan period and its next reservation (changed 6 Dec) | E-39, Loan.due\_at |
| Admin check on returns | Every return is approved by an admin in v1; the per-item return check setting is dropped (changed 6 Dec) | E-17, E-50 |
| Devices | Responsive web, installable PWA from v1 | E-25 |
| Checklists | Extra; assigned to items or categories; photo, yes/no, choice, text; follow-ups on problem answers | X8 |
| Checklist photos | Camera only, no gallery | X-39 |
| Mid-checklist | A pick-up checklist is completed before the loan request is sent, with no hold; an unfinished return leaves the loan active (changed 6 Dec) | X-37, X-38 |
| Data after account deletion | Locked at once, restorable by the platform operator (CLI) for 30 days, then purged | E-36 |
| Invitation and sign-up invitation expiry | 7 days, single-use; admin can resend or revoke | E-37 |
| Revoking an invitation | Sets revoked_at and revoked_by; the row is kept | E-37, data-model.dbml |
| Resending an invitation | New link and a fresh 7-day expiry on the same invitation; the old link stops working | E-37 |
| Dead links | Invitation: ask an admin for a new one. Sign-in: link back to sign-in to request a new one (no one-tap resend). Sign-up invitation: dead end, no actions, same message whether or not the account was purged | E-20, E-37 |
| Loan state while awaiting check | Loan stays current (status awaiting\_check, `returned_at` null) and the item stays occupied until an admin approves | E-17, E-50, E-22 |
| Archiving an item awaiting check | Blocked; admin approves the return first | E-50 |
| Deactivated users | Reversible; an admin can reactivate them | E-02 |
| Vocabulary | Agreed terms live in GLOSSARY.md; this spec uses them | GLOSSARY.md |
| Deactivating the owner | Not allowed; owner must transfer ownership first | E-02, E-34, E-35 |
| Included items | Free text in v1; structured accessories list with X-29 | Item, X-29 |
| Alert for returns awaiting check | Email to every admin of the account, per waiting return | E-50 |
| Platform operator tooling | CLI only, now and later: create accounts, restore deleted accounts; no operator page or app (changed 5 Dec) | E-31, E-38 |
| Checklists per item, checklist edits | At most one pick-up and one return checklist per item; edits create a new version, past answers unchanged | X-36, X-41 |
| When a User is created | When the invitation is accepted; pending invitations live only in Invitation and are listed on the Users page | User, E-01, E-02 |
| Where ownership is stored | Only in User.role = owner; one owner per account, enforced by a unique index | User, E-35 |
| Deactivating a user with a current loan | Blocked for any current loan, active or awaiting check | E-02 |
| Platform operator records | None; the CLI runs with server access, so sign-up invitations have no `invited_by` | E-38, data-model.dbml |
| Old wireframes | Dropped: they no longer match the spec; screens are listed by name only | Screen table |
| Where the data model lives | data-model.dbml; the spec keeps only the rules (scoping, item status) | data-model.dbml |
| Loan.created\_by in v1 | The admin who approved the loan request or created the loan for the user (changed 6 Dec) | Loan, E-41, E-42 |
| Audit trail storage | Append-only audit\_events table, written in the same transaction as the change | E-23, data-model.dbml |
| Sign-in storage | Sessions and magic-link tokens in our own Postgres (Better Auth); Better Auth's user is our users table | E-20, data-model.dbml |
| Account on loans | Loans carry account\_id, copied from the item and enforced to match by composite foreign keys, for row-level security | E-32, data-model.dbml |
| Borrowing | No self-service: every loan needs an admin, through an approved loan request or a loan an admin creates that the user verifies at pick-up (changed 6 Dec) | E-13, E-41, E-42 |
| Who approves loan requests | Owner and admins; no separate equipment manager role | Roles, E-41 |
| Multi-item loan requests | Approved or rejected as a whole; optional rejection reason | E-41 |
| Pending loan requests | Hold no items; approval re-checks them and the first approved wins | E-14 |
| Loans created by an admin | Start as awaiting pick-up with the item held; active when the user verifies at pick-up | E-42 |
| Reservations | In v1; reserving needs no approval, collecting it is a loan request that does | E-43, E-44 |
| Reservation expiry and cancelling | Expires 2 hours after its start if no collecting loan request has been sent; users cancel their own, admins any | E-44, E-45 |
| Time granularity | Due dates and reservations are dates and times in the account's time zone | E-39, E-43 |
| Max loan period | Required on every item, 14 days by default, changed per item; no account-wide default | E-40 |
| QR stickers in v1 | Codes, sticker printing (A4, PDF) and an in-app scanner; blanks, label printers, damage reports and sticker records stay Extra | E-51, E-52, X3 |
| Overdue in v1 | Overdue status, Overdue and Due today filters, email reminders; extending loans stays Extra | E-48, E-49, X-03 |
| Loan notifications | Email and in-app for loan requests, decisions, receipts, loans created for a user and returns awaiting approval | E-15, E-41, E-42, E-50 |
| Calendars in v1 | Item availability calendar and admin timeline; dashboard stays Extra | E-46, E-47, X5 |
| Borrow policy | Dropped with reservation approval (X-12), since every loan needs approval | X-29 |
| Admins' own loans | An admin may approve their own loan request or create a loan for themselves; the audit trail shows who approved | E-41, E-42 |
| Rejected collecting request | The reservation stays; a lapsed 2-hour window restarts at the rejection | E-44 |
| Early collection | Allowed if every item is free until the start and the loan fits the max loan period from now; the due date stays the reservation's end | E-44 |
| Unverified loans created for a user | Cancelled automatically at the end of the day they were created | E-42 |
| Overdue reminders | 24 hours before the due date, when overdue, then daily until returned | E-49 |
| Deactivating a user with requests or reservations | Allowed; their pending loan requests and reservations are cancelled | E-02 |
| Item still on loan when a reservation starts | Shown as not yet returned; email to the reserving user and admins; the 2-hour window starts when the return is approved | E-44 |
| Reservation horizon | No limit on how far ahead | E-43 |
| Due-date cap | Counted from when the loan request is sent; approval does not re-apply it | E-39, E-14 |

**Open questions** (6 Dec 2026; nine earlier questions were decided, see the last rows above)

1. When an item of a reservation is still on loan at its start, can the user collect the other items, or must they wait for all of them (E-44, E-41)?
