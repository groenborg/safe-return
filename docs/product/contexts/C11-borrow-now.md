# C11 · Borrow now

[All context cards](../PRODUCT.md#context-cards)

**Goal.** A user leaves the equipment room with what they need, once an admin approves.

**Started by.** Any user, in the equipment room.

**Parts**

- **Borrower**: the user borrowing
- **RequestedItems**: the items they gather
- **Request**: their new loan request
- **Admins**: every admin and the owner

```mermaid
sequenceDiagram
  autonumber
  actor Borrower
  participant RequestedItems
  participant Request
  actor Admins
  Borrower->>RequestedItems: scan stickers, or pick items without one from the list
  RequestedItems-->>Borrower: overview with status, later reservations highlighted
  Borrower->>Request: pick a due date and time
  Request->>Request: cap it by max loan period and the next reservation
  Borrower->>Request: send
  Request-->>Admins: email, and listed in the Requests queue
```

**Interaction**

1. The Borrower adds RequestedItems by scanning their stickers, or picks items that have no sticker from the list.
2. They see an overview of the items: each status, with any later reservation highlighted.
3. They pick a due date and time.
4. The Request caps it: no later than the shortest max loan period among the items, counted from now, and before any later reservation of them.
5. They send the Request. It is pending, holds no items and shows in My loans as "Waiting for approval".
6. Every admin gets an email and the Request appears in the Requests queue.

**Variations**

- 1a. An item that is on loan, awaiting pick-up or check, or reserved right now cannot be added (see the table).
- 1b. The item is under the Borrower's own started reservation: collect it instead ([C13](C13-collect-a-reservation.md)).
- 4a. A due date past the cap cannot be picked; the picker shows the latest allowed and why.

**Rules**

- Sending creates no loans and holds no items: others can still request or reserve them.
- Due dates are dates and times in the account's time zone.

**Can an item go into the request?**

| Current loan | Started reservation | Later reservation | Result |
| --- | --- | --- | --- |
| Yes | any | any | No: shown with its status |
| No | Yes | any | No: Reserved |
| No | No | Yes | Yes, highlighted; due date capped before it |
| No | No | No | Yes |

Archived items are not listed.

**Examples**

- A camera (max 14 days) is reserved by someone from next Monday 09:00. Borrowing it on Wednesday, the latest due date is just before Monday 09:00.

**Moves.** Loan request: new → Pending.  
**Next.** [C16](C16-approve-or-reject-a-loan-request.md) (approve or reject), or [C15](C15-cancel-a-loan-request.md) (cancel).
