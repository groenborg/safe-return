# C12 · Reserve

[All context cards](../PRODUCT.md#context-cards)

**Goal.** Items are set aside for a future period, for the reserver or for the people they choose.

**Started by.** Any user, from the app.

**Parts**

- **Reserver**: the user reserving
- **ReservedItems**: the items they select
- **Reservation**: the new reservation

```mermaid
sequenceDiagram
  autonumber
  actor Reserver
  participant ReservedItems
  participant Reservation
  Reserver->>ReservedItems: select items from the list
  Reserver->>Reservation: pick a start, an end and a pick-up audience
  Reservation->>ReservedItems: no other reservation in the period?
  Reservation->>Reservation: start in the future, length within the max loan period?
  Reservation-->>Reserver: reserved, in My loans and the calendars
```

**Interaction**

1. The Reserver selects ReservedItems from the list.
2. They pick a start and an end (dates and times) and the pick-up audience: private (the default: only they can collect it), targeted (they also list the emails of people who may collect it) or open (anyone in the account may collect it).
3. No other reservation of any of the items overlaps the period.
4. The start is in the future, and the length is within the shortest max loan period among the items.
5. The Reservation is made at once, with no approval, and shows in My loans and on the calendars.

**Variations**

- 3a. Another reservation overlaps: refused, naming the item. (Later: suggest a free identical item or shorter dates.)
- 3b. An item is on loan during the period: allowed and flagged. When reservations are blocking, refused.
- 4a. The period is too long: refused, showing the longest allowed.
- Two users reserving overlapping periods of the same item at the same moment: exactly one succeeds.

**Rules**

- Reservations never overlap each other.
- Reservations do not block borrowing unless the account turns blocking on ([C05](C05-manage-admins-and-settings.md)). Anyone else who borrows a reserved item is flagged; the Reserver is not told.
- A targeted audience is a list of emails. Any email is accepted without checking, so the list reveals nothing about who is in the account; only a user of the account with a listed email can collect.
- There is no limit on how far ahead a reservation can start.
- The app does not tell a targeted audience about the reservation, or about its cancellation or expiry: the Reserver tells them. Audience members see that they may collect it when they open or scan one of its items ([C11](C11-borrow-now.md) 1c).

**Moves.** Reservation: new → Reserved.  
**Next.** [C13](C13-collect-a-reservation.md), [C14](C14-cancel-a-reservation.md) or [C23](C23-expire-a-reservation.md).
