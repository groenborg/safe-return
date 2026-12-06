# Safe Return: product outline

Dec 6, 2026 · @Simon Grønborg Olsen

What we are building and the rules it must keep. This outline is deliberately short: it describes behaviour and rules, not screens, acceptance criteria or implementation. Words follow [GLOSSARY.md](GLOSSARY.md); the schema is [data-model.dbml](../architecture/data-model.dbml). [SPEC.md](SPEC.md) is the frozen, detailed version this was distilled from on 6 Dec 2026.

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

## Who uses it

```mermaid
flowchart LR
  M["Member"] -- "reserves, requests loans, returns" --> SR(("Safe Return"))
  A["Admin or owner"] -- "manages items and users, approves requests and returns, creates loans" --> SR
  P["Platform operator"] -- "creates and restores accounts (CLI only)" --> SR
  Q["QR sticker on an item"] -- "scanned" --> SR
  SR -- "requests, decisions, receipts, reminders" --> E["Email"]
```

Everyone in an account is a user and can borrow. The owner is an admin who can also transfer ownership and delete the account. The platform operator belongs to no account and has no page or sign-in.

## Journeys

### Borrow now

```mermaid
flowchart TB
  subgraph User
    U1["Gather items in the equipment room"] --> U2["Scan stickers, or pick items without one from the list"]
    U4["Pick a due date and send the loan request"]
    U6["Gets the receipt"]
    U7["Sees the rejection and any reason"]
  end
  subgraph App
    S1["Overview: blocks unavailable items, highlights later reservations"]
    S2["Caps the due date: max loan period, next reservation"]
    S3["Re-checks every item"]
    S4["Creates one active loan per item"]
  end
  subgraph Admin
    A1{"Requests queue: approve or reject"}
  end
  U2 --> S1 --> S2 --> U4 --> A1
  A1 -- "approve" --> S3 --> S4 --> U6
  A1 -- "reject" --> U7
```

### Reserve and collect

```mermaid
flowchart TB
  subgraph User
    U1["Select items, pick start and end"]
    U3["At pick-up: send a collecting loan request"]
    U5["Gets the receipt"]
  end
  subgraph App
    S1["Checks no clash and the max loan period"]
    S2["Reservation made, no approval"]
    S3{"Collecting request sent within 2 hours of start?"}
    S4["Reservation expires, items freed"]
    S5["Creates the loans, reservation collected"]
  end
  subgraph Admin
    A1{"Requests queue: approve or reject"}
  end
  U1 --> S1 --> S2 --> S3
  S3 -- "yes" --> U3 --> A1
  S3 -- "no" --> S4
  A1 -- "approve" --> S5 --> U5
  A1 -- "reject: reservation stays" --> S3
```

### Loan an admin creates for a user

```mermaid
sequenceDiagram
  actor Admin
  participant App
  actor User
  Admin->>App: New loan: user, items, due date
  App->>App: Loans awaiting pick-up, items held
  App-->>User: Email and My loans: a loan was created for you
  alt Verified the same day
    User->>App: Verify at pick-up
    App-->>User: Loans active, receipt
  else Not verified by midnight
    App->>App: Loans cancelled, items freed
  end
```

## States

### Loan request

```mermaid
stateDiagram-v2
  [*] --> Pending: user sends (borrow now or collecting a reservation)
  Pending --> Approved: admin approves the whole request
  Pending --> Rejected: admin rejects, optional reason
  Pending --> Cancelled: user cancels, or user deactivated
  Approved --> [*]
  Rejected --> [*]
  Cancelled --> [*]
```

### Reservation

```mermaid
stateDiagram-v2
  [*] --> Reserved: user reserves, no approval
  Reserved --> Collected: collecting request approved
  Reserved --> Cancelled: user or admin cancels, or user deactivated
  Reserved --> Expired: no collecting request by its expiry (R11)
  Collected --> [*]
  Cancelled --> [*]
  Expired --> [*]
```

### Loan

```mermaid
stateDiagram-v2
  state "Awaiting pick-up" as AwaitingPickup
  state "Awaiting check" as AwaitingCheck
  [*] --> Active: loan request approved
  [*] --> AwaitingPickup: admin creates the loan
  AwaitingPickup --> Active: user verifies at pick-up
  AwaitingPickup --> Cancelled: admin cancels, or midnight passes
  Active --> AwaitingCheck: user returns
  Active --> Returned: admin marks returned
  AwaitingCheck --> Returned: admin approves the return
  Returned --> [*]
  Cancelled --> [*]
```

Overdue is not a loan state: it is an active loan past its due date.

### Item status

Worked out, never stored:

| Status | When |
| --- | --- |
| Available | No current loan, no started reservation. A later reservation is highlighted. |
| Reserved | A reservation has started and is not yet collected, cancelled or expired |
| Awaiting pick-up | Has a loan awaiting pick-up |
| On loan | Has an active loan |
| Overdue | Has an active loan past its due date (shown instead of On loan) |
| Awaiting check | Has a loan awaiting check |
| — | Archived items have no status and are not listed |

## Business rules

Numbered so diagrams, code and tests can point to them. Ids are stable: retire a rule rather than renumber.

**Loans**

- **R1** An item has at most one current loan (awaiting pick-up, active or awaiting check). A user may have several.
- **R2** No user starts a loan alone: an admin approves their loan request, or an admin creates the loan and the user verifies it at pick-up. Admins may approve their own requests; the audit trail shows who approved.
- **R3** A loan request is approved or rejected as a whole. A rejection may carry a reason.
- **R4** Pending loan requests hold no items. Approval re-checks that every item is free until the due date and not archived, that the due date is still in the future and that the borrower is active. The first request approved wins.
- **R5** Every loan has a due date: a date and time in the account's time zone, no later than the shortest max loan period of its items counted from when the request is sent, and before the items' next reservation.
- **R6** Every item has a max loan period, 14 days by default, set per item by an admin. A change applies only to new requests and reservations.
- **R7** A loan an admin created that is not verified by midnight (account time zone) is cancelled.

**Reservations**

- **R8** Reserving needs no approval. The start is in the future, with no limit on how far ahead; the length is at most the shortest max loan period of its items.
- **R9** A reservation never overlaps another reservation or a current loan of the same item.
- **R10** Collecting a reservation means sending a loan request from it, with its end as the due date. It may be collected early if every item is free until the start and the loan still fits the max loan period counted from now.
- **R11** A reservation expires if no collecting request is sent within 2 hours of its start. A rejected collection restarts a lapsed window. If an item is still on loan at the start, the user and admins are emailed and the window starts only when that item's return is approved.
- **R12** Users cancel their own reservations; admins can cancel any.

**Returns and overdue**

- **R13** Every return is approved by an admin; until then the loan stays current and the item occupied. An admin marking a loan returned counts as approval.
- **R14** A loan is overdue when active past its due date. The borrower gets a reminder 24 hours before, one when it becomes overdue, then one a day until it is returned.

**Items and users**

- **R15** Items are archived, never deleted. Archiving is blocked while the item has a current loan or an upcoming reservation.
- **R16** A user with a current loan can't be deactivated. Deactivating cancels their pending requests and reservations. Archived items and deactivated users take part in nothing new; deactivation is reversible.
- **R17** The owner can't be deactivated or demoted; they transfer ownership first.

**Accounts**

- **R18** Every user, item, loan, request and reservation belongs to one account and is invisible to others (another account's record is "not found"). One account per email.
- **R19** Accounts are created only by the platform operator's CLI and confirmed when the sign-up invitation is accepted. An unconfirmed account is purged when its invitation expires; a deleted account can be restored for 30 days, then is purged.
- **R20** Invitations are single-use and expire after 7 days; admins can resend or revoke them.
- **R21** Every create, update and archive, and every loan request, decision, reservation, pick-up and return, is recorded in an append-only audit trail.

## Decision tables

**Can an item go into a borrow-now loan request?**

| Current loan | Started reservation | Later reservation | Result |
| --- | --- | --- | --- |
| Yes | any | any | No: shown with its status |
| No | Yes | any | No: Reserved (the reserving user collects it instead) |
| No | No | Yes | Yes, highlighted; due date capped before it (R5) |
| No | No | No | Yes |

Archived items are not listed at all.

**Who hears about what**

| Event | Who | Email | In the app |
| --- | --- | --- | --- |
| New loan request | Every admin | Yes | Requests queue |
| Request approved | Borrower | Receipt | My loans, receipt |
| Request rejected | Borrower | Yes, with any reason | My loans |
| Loan created for a user | That user | Yes | My loans, with Verify |
| Return handed back | Every admin | Yes | Returns queue |
| Item not back when a reservation starts | Reserving user, every admin | Yes | On the reservation |
| Due in 24 hours, overdue, still overdue (daily) | Borrower | Yes | Overdue badge |

## Worked examples

1. Ana and Ben both request the same camera. An admin approves Ana's first; Ben's request can no longer be approved, so the admin rejects it (R4).
2. A reservation starts at 10:00 and no collecting request is sent by 12:00: it expires at 12:00 (R11).
3. Same reservation; the collecting request is sent at 11:30 and rejected at 12:15. The reservation stays, with a new window until 14:15 (R11).
4. Same reservation; the camera is still overdue with someone else. At 10:00 the user and admins are emailed; the return is approved at 13:00, so the window runs 13:00–15:00 (R11).
5. A camera (max 14 days) is reserved from next Monday 09:00. Borrowing it now on Wednesday, the latest due date is just before Monday 09:00 (R5).
6. A 5-day item is reserved Monday 09:00 to Friday 09:00. Collecting it early on the Saturday before is refused: Saturday to Friday is longer than 5 days (R10). Collecting on Sunday at 09:00 is fine (exactly 5 days) if the item is free until Monday.

## Domain model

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

## Open questions

1. If one item of a reservation is still on loan at its start, can the user collect the other items, or must they wait for all of them (R3, R11)?
2. How reservation overlaps (R9) are enforced in the database is still to be decided in [ARCHITECTURE.md](../architecture/ARCHITECTURE.md).

## Decisions

One dated line per decision from now on. Earlier decisions, up to 6 Dec 2026, are in the Decisions table of [SPEC.md](SPEC.md).

- 6 Dec 2026: This outline replaces SPEC.md as the living description of the product; SPEC.md is frozen.
