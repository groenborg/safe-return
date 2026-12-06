# C12 · Reserve

[All context cards](../PRODUCT.md#context-cards)

**Goal.** A user is sure the items they need will be there later.

**Started by.** Any user, from the app.

**Parts**

- **Borrower**: the user reserving
- **ReservedItems**: the items they select
- **Reservation**: the new reservation

```mermaid
sequenceDiagram
  autonumber
  actor Borrower
  participant ReservedItems
  participant Reservation
  Borrower->>ReservedItems: select items from the list
  Borrower->>Reservation: pick a start and an end
  Reservation->>ReservedItems: free for the whole period?
  Reservation->>Reservation: start in the future, length within the max loan period?
  Reservation-->>Borrower: reserved, in My loans and the calendars
```

**Interaction**

1. The Borrower selects ReservedItems from the list.
2. They pick a start and an end (dates and times).
3. Every item is free for the whole period: no other reservation and no current loan overlaps it.
4. The start is in the future, and the length is within the shortest max loan period among the items.
5. The Reservation is made at once, with no approval, and shows in My loans and on the calendars.

**Variations**

- 3a. An item clashes: refused, naming the item. (Later: suggest a free identical item or shorter dates.)
- 4a. The period is too long: refused, showing the longest allowed.
- Two users reserving overlapping periods of the same item at the same moment: exactly one succeeds.

**Rules**

- There is no limit on how far ahead a reservation can start.

**Moves.** Reservation: new → Reserved.  
**Next.** [C13](C13-collect-a-reservation.md), [C14](C14-cancel-a-reservation.md) or [C23](C23-expire-a-reservation.md).
