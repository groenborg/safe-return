# Safe Return: product outline

Dec 6, 2026 · @Simon Grønborg Olsen

What we are building and the rules it must keep, kept short on purpose: behaviour and rules, not screens, acceptance criteria or implementation. Words follow [GLOSSARY.md](GLOSSARY.md); the schema is [data-model.dbml](../architecture/data-model.dbml). [SPEC.md](SPEC.md) is the frozen, detailed version this was distilled from on 6 Dec 2026.

## Purpose

Organisations lend equipment to their people. Safe Return shows what exists, who has each item and when it comes back, and makes every loan and every return pass through an admin.

## Scope

| Now (v1) | Later |
| --- | --- |
| Accounts created by the platform operator; invitations; owner, admin and member roles | Billing |
| Items with asset tag, category, storage location and max loan period; archive | Photos, structured accessories list |
| QR codes, sticker printing (A4 sheets, PDF), in-app scanner | Pre-printed blank stickers, label printers, damaged-sticker reports, scan to return |
| Loan requests for one or more items, approved or rejected by an admin | — |
| Loans an admin creates for a user, verified at pick-up | Admin reserving for a user |
| Reservations: reserve, collect, cancel, expire | Change dates, suggest alternatives on a clash |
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
  subgraph users [Any user]
    C12["C12 Reserve"]
    C11["C11 Borrow now"]
    C13["C13 Collect a reservation"]
    C14["C14 Cancel a reservation"]
    C15["C15 Cancel a loan request"]
    C18["C18 Verify a loan"]
    C20["C20 Return"]
  end
  subgraph admins [Admin or owner]
    C16["C16 Approve or reject a loan request"]
    C17["C17 Create a loan for a user"]
    C19["C19 Cancel an unverified loan"]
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
  C17 --> C18 --> C20
  C17 --> C19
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
    C10["C10 Archive an item"]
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
| [C10 Archive an item](contexts/C10-archive-an-item.md) | An admin or the owner | Admin, Item | Item: in use → archived. |
| **Borrowing** | | | |
| [C11 Borrow now](contexts/C11-borrow-now.md) | Any user | Borrower, RequestedItems, Request, Admins | Loan request: new → Pending. |
| [C12 Reserve](contexts/C12-reserve.md) | Any user | Borrower, ReservedItems, Reservation | Reservation: new → Reserved. |
| [C13 Collect a reservation](contexts/C13-collect-a-reservation.md) | The user who reserved | Borrower, Reservation, Request | Loan request: new → Pending. Reservation stays Reserved until the request is approved. |
| [C14 Cancel a reservation](contexts/C14-cancel-a-reservation.md) | The user who reserved, or any admin | Canceller, Reservation, ReservedItems | Reservation: Reserved → Cancelled. |
| [C15 Cancel a loan request](contexts/C15-cancel-a-loan-request.md) | The user who sent it | Borrower, Request | Loan request: Pending → Cancelled. |
| [C16 Approve or reject a loan request](contexts/C16-approve-or-reject-a-loan-request.md) | An admin or the owner | Approver, Request, RequestedItems, Borrower | Loan request: Pending → Approved or Rejected. Loan: new → Active. Reservation: Reserved → Collected. |
| [C17 Create a loan for a user](contexts/C17-create-a-loan-for-a-user.md) | An admin or the owner | Admin, LoanItems, Loans, Borrower | Loan: new → Awaiting pick-up. |
| [C18 Verify a loan](contexts/C18-verify-a-loan.md) | The Borrower | Borrower, Loans | Loan: Awaiting pick-up → Active. |
| [C19 Cancel an unverified loan](contexts/C19-cancel-an-unverified-loan.md) | An admin or the owner, or the midnight job | Canceller, Loan, Item | Loan: Awaiting pick-up → Cancelled. |
| [C20 Return](contexts/C20-return.md) | The Borrower | Borrower, Loan, Admins | Loan: Active → Awaiting check. |
| [C21 Approve a return](contexts/C21-approve-a-return.md) | An admin or the owner | Approver, Loan, Item, Borrower | Loan: Awaiting check → Returned. |
| [C22 Mark returned](contexts/C22-mark-returned.md) | An admin or the owner | Admin, Loan, Item | Loan: Active or Awaiting check → Returned. |
| [C23 Expire a reservation](contexts/C23-expire-a-reservation.md) | A scheduled job | Clock, Reservation, ReservedItems | Reservation: Reserved → Expired. |
| [C24 Remind about due and overdue loans](contexts/C24-remind-about-due-and-overdue-loans.md) | A scheduled job | Clock, Loan, Borrower | — |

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
  LOAN_REQUEST |o--o{ LOAN : "creates on approval"
  USER ||--o{ LOAN : borrows
  ITEM ||--o{ LOAN : "is lent in"
```

Loans an admin creates for a user have no loan request. Columns, types and constraints live in [data-model.dbml](../architecture/data-model.dbml).

### Lifecycles

Each transition is labelled with the card that causes it.

**Loan request**

```mermaid
stateDiagram-v2
  [*] --> Pending: C11 Borrow now, C13 Collect a reservation
  Pending --> Approved: C16 Approve
  Pending --> Rejected: C16 Reject
  Pending --> Cancelled: C15 Cancel, C04 Deactivate
  Approved --> [*]
  Rejected --> [*]
  Cancelled --> [*]
```

**Reservation**

```mermaid
stateDiagram-v2
  [*] --> Reserved: C12 Reserve
  Reserved --> Collected: C16 Approve (collecting request)
  Reserved --> Cancelled: C14 Cancel, C04 Deactivate
  Reserved --> Expired: C23 Expire
  Collected --> [*]
  Cancelled --> [*]
  Expired --> [*]
```

**Loan**

```mermaid
stateDiagram-v2
  state "Awaiting pick-up" as AwaitingPickup
  state "Awaiting check" as AwaitingCheck
  [*] --> Active: C16 Approve
  [*] --> AwaitingPickup: C17 Create a loan for a user
  AwaitingPickup --> Active: C18 Verify
  AwaitingPickup --> Cancelled: C19 Cancel
  Active --> AwaitingCheck: C20 Return
  Active --> Returned: C22 Mark returned
  AwaitingCheck --> Returned: C21 Approve a return, C22 Mark returned
  Returned --> [*]
  Cancelled --> [*]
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
| Reserved | A reservation has started and is not yet collected, cancelled or expired |
| Awaiting pick-up | Has a loan awaiting pick-up |
| On loan | Has an active loan |
| Overdue | Has an active loan past its due date (shown instead of On loan) |
| Awaiting check | Has a loan awaiting check |
| — | Archived items have no status and are not listed |

## Rules that hold everywhere

Rules no single card owns. Ids are stable; R3, R4, R6–R12, R14, R15, R17, R19 and R20 moved into the cards on 6 Dec 2026 and are retired.

- **R1** An item has at most one current loan (awaiting pick-up, active or awaiting check). A user may have several.
- **R2** No user starts a loan alone: an admin approves their loan request (C16), or an admin creates the loan and the user verifies it at pick-up (C17, C18).
- **R5** Every loan has a due date: a date and time in the account's time zone, no later than the shortest max loan period of its items allows and before the items' next reservation (C11, C13, C17).
- **R13** Every return is approved by an admin (C21) or recorded by one (C22); until then the loan stays current and the item occupied.
- **R16** Archived items and deactivated users take part in no new loans, loan requests or reservations.
- **R18** Every user, item, loan, request and reservation belongs to one account and is invisible to others (another account's record is "not found"). One account per email.
- **R21** Every create, update and archive, and every loan request, decision, reservation, pick-up and return, is recorded in an append-only audit trail; scheduled jobs are recorded with no actor.

## Who hears about what

| Event | Who | Email | In the app | Card |
| --- | --- | --- | --- | --- |
| New loan request | Every admin | Yes | Requests queue | C11, C13 |
| Request approved | Borrower | Receipt | My loans, receipt | C16 |
| Request rejected | Borrower | Yes, with any reason | My loans | C16 |
| Loan created for a user | That user | Yes | My loans, with Verify | C17 |
| Return handed back | Every admin | Yes | Returns queue | C20 |
| Item not back when a reservation starts | Reserving user, every admin | Yes | On the reservation | C23 |
| Due in 24 hours, overdue, still overdue (daily) | Borrower | Yes | Overdue badge | C24 |

## Open questions

1. If one item of a reservation is still on loan at its start, can the user collect the other items, or must they wait for all of them (C13, C16)?
2. When a collecting loan request is cancelled, does the reservation's expiry window restart, as after a rejection (C13, C15)?
3. What does a deactivated user, or a user of a deleted account, see when signing in (C02)?
4. Can an archived item be brought back, and can admins view archived items (C10)?
5. How do people reach the platform operator to ask for a restore (C07)?

## Decisions

One dated line per decision from now on. Earlier decisions, up to 6 Dec 2026, are in the Decisions table of [SPEC.md](SPEC.md).

- 6 Dec 2026: This outline replaces SPEC.md as the living description of the product; SPEC.md is frozen.
- 6 Dec 2026: The outline follows DCI: data here, one context card per use case in contexts/, each with a sequence diagram. DCI roles are called parts, to keep "role" for owner, admin and member.
- 6 Dec 2026: Reservation overlaps and double-booking are enforced by locking the item rows before the check ([ARCHITECTURE.md](../architecture/ARCHITECTURE.md#borrowing-reservations-and-concurrency-r1-r2-r5-r13-r16)) (C12, C16).
