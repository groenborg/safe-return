# C11 · Borrow now

[All context cards](../PRODUCT.md#context-cards)

**Goal.** A user gets the items they need: from the shelf with an admin's approval, or from whoever has them with that person's agreement.

**Started by.** Any user, in the equipment room or anywhere in the app.

**Parts**

- **Borrower**: the user borrowing, always the person sending
- **RequestedItems**: the items they gather
- **Requests**: what sending creates: one loan request for free items, one pass-on request per keeper
- **Admins**: every admin and the owner
- **Keepers**: users who have some of the items on loan

```mermaid
sequenceDiagram
  autonumber
  actor Borrower
  participant RequestedItems
  participant Requests
  actor Admins
  actor Keepers
  Borrower->>RequestedItems: scan stickers, or pick items from the list
  RequestedItems-->>Borrower: overview with status, keepers and flags
  Borrower->>Requests: pick a due date and time
  Requests->>Requests: cap it by the max loan period, and by blocking reservations
  Borrower->>Requests: send
  Requests->>Requests: split into a loan request and one pass-on request per keeper
  Requests-->>Admins: loan request by email and in the Requests queue
  Requests-->>Keepers: pass-on request in My loans
```

**Interaction**

1. The Borrower adds RequestedItems by scanning their stickers, or picks them from the list (items without a sticker, or not in the room).
2. They see an overview: each item's status, who has it if it is on loan, and a flag on any item someone else has reserved for an overlapping period.
3. They pick one due date and time for all the items.
4. The cap: no later than the shortest max loan period among the items, counted from now. When reservations are blocking (account setting, C05), also before anyone else's later reservation.
5. They send.
6. Sending splits the items: free ones go into one loan request; items on loan go into one pass-on request per keeper. Each request is pending, holds no items, is decided on its own and shows in My loans as "Waiting for approval".
7. Every admin gets an email and the loan request appears in the Requests queue ([C16](C16-approve-or-reject-a-loan-request.md)).
8. Each keeper sees their pass-on request in My loans, under "Requests for your items", with no email ([C25](C25-approve-or-reject-a-pass-on-request.md)).

**Variations**

- 1a. An item awaiting check cannot be added: it is with the admins.
- 1b. Reservations are blocking and someone else's reservation of the item has started: it cannot be added.
- 1c. The item is under a reservation the Borrower may collect (their own, one targeted to their email, or an open one): they collect it instead ([C13](C13-collect-a-reservation.md)).
- 4a. A due date past the cap cannot be picked; the picker shows the latest allowed and why.

**Rules**

- Nobody sends a request for someone else.
- Borrowing an item someone else has reserved is allowed unless reservations are blocking. It is flagged to the Borrower and to whoever approves; the person who reserved it is not told.
- Due dates are dates and times in the account's time zone.

**Can an item go into the request?**

| Item | Reservations not blocking (default) | Reservations blocking |
| --- | --- | --- |
| Free, no one else's reservation | Yes, loan request | Yes, loan request |
| Active loan with someone | Yes, pass-on request to its keeper | Yes, pass-on request to its keeper |
| Awaiting check | No | No |
| Someone else's reservation has started | Yes, flagged | No |
| Someone else's reservation starts later | Yes, flagged | Yes; due date capped before it |
| A reservation the Borrower may collect | Collect it instead (C13) | Collect it instead (C13) |

Archived items are not listed.

**Examples**

- Ben needs a camera and a tripod. The camera is on the shelf; Ana has the tripod. Sending creates a loan request for the camera, to the admins, and a pass-on request for the tripod, to Ana.

**Moves.** Loan request: new → Pending (the loan request, and each pass-on request).  
**Next.** [C16](C16-approve-or-reject-a-loan-request.md), [C25](C25-approve-or-reject-a-pass-on-request.md) or [C15](C15-cancel-a-loan-request.md).
