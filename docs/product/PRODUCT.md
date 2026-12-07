# Shelfed: product outline

Dec 6, 2026 · @Simon Grønborg Olsen

What we are building and the rules it must keep, kept short on purpose: behaviour and rules, not screens, acceptance criteria or implementation. Words follow [GLOSSARY.md](GLOSSARY.md); the schema is [data-model.dbml](../architecture/data-model.dbml). [SPEC.md](SPEC.md) is the frozen, detailed version this was distilled from on 6 Dec 2026.

## Purpose

Organisations lend equipment to their people. Shelfed shows what exists, who has each item and when it comes back, and makes every loan and every return pass through an admin.

## Scope

| Now (v1) | Later |
| --- | --- |
| Accounts created by the platform operator; invitations; owner, admin and member roles | Billing |
| Items with asset tag, category, storage location and max loan period; archive and unarchive | Photos, structured accessories list |
| QR codes, sticker printing (A4 sheets, PDF), in-app scanner | Pre-printed blank stickers, label printers, damaged-sticker reports, scan to return |
| Loan requests for one or more items, approved or rejected by an admin | — |
| Passing items on: a pass-on request answered by the current keeper | — |
| Reservations: reserve, collect, cancel, expire; pick-up audience (private, targeted, open); not blocking by default, blocking as an account setting | Admin reserving for a user, change dates, suggest alternatives on a clash |
| Due dates, overdue status, email reminders | Extending loans, pick-up day reminder, manual reminders |
| Admin approval of every return | Pick-up and return checklists |
| Item availability calendar, admin timeline calendar | Admin dashboard |
| Email and in-app messages for requests, decisions, receipts and returns | Reservation confirmation email |
| Responsive, installable web app; WCAG 2.1 AA; audit trail | Phone app tabs |

## How this outline is organised

It follows DCI (Data, Context, Interaction):

- **Data** is what the system *is*: accounts, users, items, loan requests, reservations and loans, their states and how they relate. It changes slowly. See [Data](#data) below.
- **Context cards** are what the system *does*: one card per use case, in [contexts/](contexts/). Each card names its **parts** (the part each user or thing plays in that use case, such as Approver or RequestedItems), shows the interaction as a sequence diagram whose numbers match its steps, and lists its variations and local rules. Parts are not account roles: an Approver is played by any admin or the owner.
- **Rules that hold everywhere** are the few rules no single card owns. See [below](#rules-that-hold-everywhere).

A change in behaviour usually means editing one or two cards; a new state or transition also changes the state diagrams below.

## Context maps

Borrowing, by who starts each context:

```mermaid
flowchart LR
  subgraph users [Any user, or the keeper for C25]
    C12["C12 Reserve"]
    C11["C11 Borrow now"]
    C13["C13 Collect a reservation"]
    C14["C14 Cancel a reservation"]
    C15["C15 Cancel a loan request"]
    C20["C20 Return"]
    C25["C25 Approve or reject a pass-on request"]
  end
  subgraph admins [Admin or owner]
    C16["C16 Approve or reject a loan request"]
    C21["C21 Approve a return"]
    C22["C22 Mark returned"]
  end
  subgraph clock [Scheduled]
    C23["C23 Expire a reservation"]
    C24["C24 Remind about due and overdue loans"]
  end
  C12 --> C13 --> C16
  C12 --> C14
  C12 --> C23
  C11 --> C16
  C11 --> C15
  C13 --> C15
  C16 --> C20 --> C21
  C16 --> C22
  C16 --> C24
  C11 --> C25 --> C20
  C13 --> C25
  C25 --> C24
```

Accounts, people and equipment:

```mermaid
flowchart LR
  subgraph operator [Platform operator]
    C01["C01 Create an account"]
  end
  subgraph owner [Owner]
    C06["C06 Transfer ownership"]
    C07["C07 Delete or restore an account"]
  end
  subgraph admins [Admin or owner]
    C03["C03 Invite a user"]
    C04["C04 Deactivate or reactivate a user"]
    C05["C05 Manage admins and settings"]
    C08["C08 Add or edit an item"]
    C09["C09 Print QR stickers"]
    C10["C10 Archive or unarchive an item"]
  end
  subgraph users [Any user]
    C02["C02 Sign in"]
  end
  C01 --> C02
  C01 --> C03 --> C02
  C05 --> C06
  C08 --> C09
  C08 --> C10
```

## Context cards

| Card | Started by | Parts | Moves |
| --- | --- | --- | --- |
| **Accounts and people** | | | |
| [C01 Create an account](contexts/C01-create-an-account.md) | The platform operator | Operator, Account, Invitation, Owner | Account: unconfirmed → confirmed. |
| [C02 Sign in](contexts/C02-sign-in.md) | Any user | Visitor, MagicLink, User | — |
| [C03 Invite a user](contexts/C03-invite-a-user.md) | An admin or the owner | Inviter, Invitation, Invitee | — |
| [C04 Deactivate or reactivate a user](contexts/C04-deactivate-or-reactivate-a-user.md) | An admin or the owner | Admin, AffectedUser, Claims | User: active ↔ deactivated. Loan request: Pending → Cancelled. Reservation: Reserved → Cancelled. |
| [C05 Manage admins and account settings](contexts/C05-manage-admins-and-settings.md) | An admin or the owner | Admin, AffectedUser, Account | — |
| [C06 Transfer ownership](contexts/C06-transfer-ownership.md) | The owner | Owner, NewOwner, Account | — |
| [C07 Delete or restore an account](contexts/C07-delete-or-restore-an-account.md) | The owner deletes; the platform operator restores | Owner, Account, Operator | Account: confirmed → deleted → confirmed (restored) or purged. |
| **Equipment** | | | |
| [C08 Add or edit an item](contexts/C08-add-or-edit-an-item.md) | An admin or the owner | Admin, Item | — |
| [C09 Print QR stickers](contexts/C09-print-qr-stickers.md) | An admin or the owner | Admin, Items, Sheet | — |
| [C10 Archive or unarchive an item](contexts/C10-archive-an-item.md) | An admin or the owner | Admin, Item | Item: in use ↔ archived. |
| **Borrowing** | | | |
| [C11 Borrow now](contexts/C11-borrow-now.md) | Any user | Borrower, RequestedItems, Requests, Admins, Keepers | Loan request: new → Pending (a loan request, and a pass-on request per keeper). |
| [C12 Reserve](contexts/C12-reserve.md) | Any user | Reserver, ReservedItems, Reservation | Reservation: new → Reserved. |
| [C13 Collect a reservation](contexts/C13-collect-a-reservation.md) | The reserver, its audience, or anyone if open | Collector, Reservation, Request | Loan request: new → Pending. Reservation stays Reserved until each item is settled. |
| [C14 Cancel a reservation](contexts/C14-cancel-a-reservation.md) | The user who reserved, or any admin | Canceller, Reservation, ReservedItems | Reservation: Reserved → Cancelled. |
| [C15 Cancel a loan request](contexts/C15-cancel-a-loan-request.md) | The user who sent it | Borrower, Request | Loan request: Pending → Cancelled. |
| [C16 Approve or reject a loan request](contexts/C16-approve-or-reject-a-loan-request.md) | An admin or the owner | Approver, Request, RequestedItems, Borrower | Loan request: Pending → Approved or Rejected. Loan: new → Active. Reservation: its items collected. |
| [C20 Return](contexts/C20-return.md) | The Borrower | Borrower, Loan, Admins | Loan: Active → Awaiting check. |
| [C21 Approve a return](contexts/C21-approve-a-return.md) | An admin or the owner | Approver, Loan, Item, Borrower | Loan: Awaiting check → Returned. |
| [C22 Mark returned](contexts/C22-mark-returned.md) | An admin or the owner | Admin, Loan, Item | Loan: Active or Awaiting check → Returned. |
| [C23 Expire a reservation](contexts/C23-expire-a-reservation.md) | A scheduled job | Clock, Reservation, ReservedItems | Reservation: Reserved → Expired. |
| [C24 Remind about due and overdue loans](contexts/C24-remind-about-due-and-overdue-loans.md) | A scheduled job | Clock, Loan, Borrower | — |
| [C25 Approve or reject a pass-on request](contexts/C25-approve-or-reject-a-pass-on-request.md) | The keeper | Keeper, PassOnRequest, KeeperLoans, Requester | Loan request (pass-on): Pending → Approved or Rejected. Keeper's loans: Active → Passed on. New loans: new → Active. |

Retired: C17 Create a loan for a user, C18 Verify a loan and C19 Cancel an unverified loan (7 Dec 2026: loans are no longer created on behalf of others). Their files remain as stubs; the ids are not reused.

## Data

### Domain model

```mermaid
erDiagram
  ACCOUNT ||--o{ USER : has
  ACCOUNT ||--o{ ITEM : owns
  ACCOUNT ||--o{ INVITATION : sends
  USER ||--o{ LOAN_REQUEST : sends
  LOAN_REQUEST }o--|{ ITEM : "asks for"
  USER ||--o{ RESERVATION : makes
  RESERVATION }o--|{ ITEM : claims
  RESERVATION |o--o{ LOAN_REQUEST : "collected by"
  LOAN_REQUEST ||--o{ LOAN : "creates on approval"
  LOAN_REQUEST }o--o| LOAN : "passes on"
  USER ||--o{ LOAN : borrows
  ITEM ||--o{ LOAN : "is lent in"
```

Every loan comes from an approved loan request. A pass-on request names the keeper's loans it would end. Columns, types and constraints live in [data-model.dbml](../architecture/data-model.dbml).

### Lifecycles

Each transition is labelled with the card that causes it.

**Loan request**

```mermaid
stateDiagram-v2
  [*] --> Pending: C11 Borrow now, C13 Collect a reservation
  Pending --> Approved: C16 Approve, C25 Keeper approves
  Pending --> Rejected: C16 Reject, C25 Keeper rejects
  Pending --> Cancelled: C15 Cancel, C04 Deactivate
  Approved --> [*]
  Rejected --> [*]
  Cancelled --> [*]
```

A loan request goes to the admins (C16); a pass-on request goes to the keeper (C25). A pass-on request whose keeper returns the item instead becomes a loan request to the admins, still pending (C25 2a).

**Reservation**

```mermaid
stateDiagram-v2
  [*] --> Reserved: C12 Reserve
  Reserved --> Collected: C16 Approve (last item collected)
  Reserved --> Cancelled: C14 Cancel, C04 Deactivate
  Reserved --> Expired: C23 Expire (no item collected)
  Collected --> [*]
  Cancelled --> [*]
  Expired --> [*]
```

A reservation can be collected in part: free items at once, an item still on loan at the start once it is back. It has one 2-hour window to be collected, which waits until the last such item is back and never runs past the reservation's end; whatever is not collected by then drops out (C13, C23). The reservation stays Reserved until every item is settled.

**Loan**

```mermaid
stateDiagram-v2
  state "Awaiting check" as AwaitingCheck
  state "Passed on" as PassedOn
  [*] --> Active: C16 Approve, C25 Keeper approves
  Active --> AwaitingCheck: C20 Return
  Active --> Returned: C22 Mark returned
  Active --> PassedOn: C25 Keeper approves
  AwaitingCheck --> Returned: C21 Approve a return, C22 Mark returned
  Returned --> [*]
  PassedOn --> [*]
```

Overdue is not a loan state: it is an active loan past its due date (C24).

**Account**

```mermaid
stateDiagram-v2
  [*] --> Unconfirmed: C01 Create
  Unconfirmed --> Confirmed: C01 Sign-up invitation accepted
  Unconfirmed --> Purged: C01 Invitation expired
  Confirmed --> Deleted: C07 Delete
  Deleted --> Confirmed: C07 Restore, within 30 days
  Deleted --> Purged: after 30 days
  Purged --> [*]
```

### Item status

Worked out from loans and reservations, never stored:

| Status | When |
| --- | --- |
| Available | No current loan, no started reservation. A later reservation is highlighted. |
| Reserved | A reservation has started and is not yet collected, cancelled or expired. Others can still borrow it, flagged, unless reservations are blocking. |
| On loan | Has an active loan; others can ask its keeper to pass it on |
| Overdue | Has an active loan past its due date (shown instead of On loan) |
| Awaiting check | Has a loan awaiting check |
| — | Archived items have no status and are listed only under "Show archived" |

## Rules that hold everywhere

Rules no single card owns. Ids are stable; R3, R4, R6–R12, R14, R15, R17, R19 and R20 moved into the cards on 6 Dec 2026 and are retired.

- **R1** An item has at most one current loan (active or awaiting check). A user may have several.
- **R2** No user starts a loan alone, and nobody requests one for someone else: an admin approves the loan request (C16), or the keeper approves the pass-on request (C25).
- **R5** Every loan has a due date: a date and time in the account's time zone, no later than the shortest max loan period of its items allows and, when reservations are blocking, before anyone else's next reservation of them (C11, C13, C25).
- **R13** Every return is approved by an admin (C21) or recorded by one (C22); until then the loan stays current and the item occupied. A loan passed on to the next borrower (C25) ends without a return.
- **R16** Archived items and deactivated users take part in no new loans, loan requests or reservations.
- **R18** Every user, item, loan, request and reservation belongs to one account and is invisible to others (another account's record is "not found"). One account per email.
- **R21** Every create, update and archive, and every loan request, decision, reservation, pick-up and return, is recorded in an append-only audit trail; scheduled jobs are recorded with no actor.
- **R22** Actions on several items are bulk operations: each item gets its own loan, and each loan moves on its own. Creating loans (C16, C25) is all or nothing, with no partly approved state; returning, approving returns and marking returned (C20–C22) act on each loan separately, with no group state.
- **R23** Reservations do not block borrowing unless the account turns blocking on (C05). Borrowing an item someone else has reserved is flagged to the borrower and the approver, never to the reserver; collecting a reservation one may collect (own, targeted to one's email, or open with consent) is not flagged (C11, C12, C13, C16, C25).

## Who hears about what

| Event | Who | Email | In the app | Card |
| --- | --- | --- | --- | --- |
| New loan request | Every admin | Yes | Requests queue | C11, C13 |
| Loan request approved | Borrower | Receipt | My loans, receipt | C16 |
| Loan request rejected | Borrower | Yes, with any reason | My loans | C16 |
| Pass-on request | The keeper | No | My loans, Requests for your items | C11, C13 |
| Reservation collected by someone else | The reserver | No | On the reservation: who and when | C13 |
| Pass-on approved | Requester | Receipt | My loans, receipt | C25 |
| Pass-on rejected | Requester | Yes, with any reason | My loans | C25 |
| Pass-on request became a loan request | Requester | Yes | My loans | C25 |
| Return handed back (one or more items) | Every admin | One email per return | Returns queue, grouped | C20 |
| Item not back when a reservation starts | Reserving user, every admin | Yes | On the reservation | C23 |
| The last missing item is back, collect within 2 hours | Reserving user | No | On the reservation | C21, C23 |
| Due in 24 hours, overdue, still overdue (daily) | Borrower | Yes | Overdue badge | C24 |
| Sign-in asked by a deactivated user or a deleted account's user | That user | Explains why, no link | Same "check your inbox" screen | C02 |

## Open questions

None open as of 7 Dec 2026.

## Decisions

One dated line per decision from now on. Earlier decisions, up to 6 Dec 2026, are in the Decisions table of [SPEC.md](SPEC.md).

- 6 Dec 2026: This outline replaces SPEC.md as the living description of the product; SPEC.md is frozen.
- 6 Dec 2026: The outline follows DCI: data here, one context card per use case in contexts/, each with a sequence diagram. DCI roles are called parts, to keep "role" for owner, admin and member.
- 6 Dec 2026: Reservation overlaps and double-booking are enforced by locking the item rows before the check ([ARCHITECTURE.md](../architecture/ARCHITECTURE.md#borrowing-reservations-and-concurrency-r1-r2-r5-r13-r16)) (C12, C16).
- 7 Dec 2026: A reservation can be collected in part. An item still on loan at its start stays reserved and gets its own 2-hour window once its return is approved, with an email to the user; it drops out if not back by the reservation's end or not collected in time (C13, C21, C23).
- 7 Dec 2026 (replaces the line above): A reservation has one 2-hour window, not one per item. When items are still on loan at its start, the window starts once the last of them is back (return approved, or passed on to the collector) and never runs past the reservation's end; free items can be collected meanwhile. Whatever is uncollected when the window or the reservation ends drops out. Nobody is emailed when a missing item comes back; it shows on the reservation (C13, C21, C23, C25).
- 7 Dec 2026: Cancelling a collecting request never restarts the reservation's expiry window; if it has passed, the reservation expires at once. Only an admin's rejection restarts it (C13, C15, C23).
- 7 Dec 2026: A deactivated user, or a user of a deleted account, asking to sign in sees the usual "check your inbox" screen and gets an email explaining why, with no link; a signed-in user cut off mid-session lands on the plain sign-in page with no reason (C02, C04, C07).
- 7 Dec 2026: Admins can view archived items ("Show archived" filter) and unarchive them; an archived item keeps its asset tag, so it cannot be reused while archived (C08, C10).
- 7 Dec 2026: Only the owner can ask for a deleted account to be restored, from their account email; how to ask is on a public support page, not in the product (C07).
- 7 Dec 2026: Sign-in uses JWTs valid for 1 hour, renewed silently; deactivating a user or deleting an account takes effect at the next renewal, with no checks in between. Requests made in that hour cannot be approved, and a scheduled job cancels any requests or reservations of deactivated users within minutes (C02, C04, C07).
- 7 Dec 2026: Multi-item actions are bulk operations, one loan per item: creating loans is all or nothing with no partly approved state; returns are bulk and approved per loan, with Approve all as a shortcut; Mark returned is bulk too (R22, C16, C17, C20–C22).
- 7 Dec 2026: Role changes (promote, demote, transfer ownership) also take effect at the next JWT renewal, up to an hour later; auth will be revisited once the system is running (C05, C06).
- 7 Dec 2026: Loans are no longer created on behalf of others; C17–C19 are retired and loans have no awaiting pick-up state (R2).
- 7 Dec 2026: Items on loan can be passed on: a request for them becomes a pass-on request to the keeper, answered in My loans with no email. The keeper's loan ends as passed on, with no return check, and the requester gets a new loan with their own due date; only active loans qualify; admins are not asked. Mixed requests split automatically into a loan request and one pass-on request per keeper. If the keeper returns the item instead, the request becomes a loan request; unanswered requests wait (C11, C25).
- 7 Dec 2026: Reservations no longer block borrowing; an account setting makes them blocking. Borrowing a reserved item is flagged but not capped, and the reserver is not told; reservations still never overlap each other (R23, C05, C11, C12).
- 7 Dec 2026: Reservations have a pick-up audience: private (default), targeted (a list of emails, accepted without checking) or open (anyone, who confirms it was made for them). Whoever collects becomes the borrower. An item still on loan at the start can be asked of its keeper or waited for; the 2-hour expiry stays (C12, C13, C23).
- 7 Dec 2026: The app does not tell a targeted audience about a reservation, or about its cancellation or expiry; the reserver tells them, and members discover it when they open or scan an item. When someone else collects a reservation, the reserver sees who and when in My loans, with no email, and no loan details (C12, C13).
