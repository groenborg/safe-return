# C23 · Expire a reservation

[All context cards](../PRODUCT.md#context-cards)

**Goal.** Reserved items are freed when nobody comes for them.

**Started by.** A scheduled job.

**Parts**

- **Clock**: the scheduled job
- **Reservation**: a reservation that is still reserved
- **ReservedItems**: its items

```mermaid
sequenceDiagram
  autonumber
  participant Clock
  participant Reservation
  participant ReservedItems
  Clock->>Reservation: expiry passed, no pending or approved collecting request?
  Reservation->>Reservation: expired
  Reservation->>ReservedItems: free them
```

**Interaction**

1. The Clock finds a Reservation whose expiry time has passed with no pending or approved collecting request. The expiry time is 2 hours after its start.
2. The Reservation expires.
3. Its items are freed.

**Variations**

- At the start, an item is still on loan (for example overdue): the Borrower and every admin get an email, and the 2-hour window starts only when that item's return is approved.
- A collecting request was rejected after the window had passed: a new 2-hour window starts at the rejection ([C13](C13-collect-a-reservation.md)).

**Examples**

- A reservation starts at 10:00 and nobody collects it: it expires at 12:00.
- The collecting request is sent at 11:30 and rejected at 12:15: the reservation stays, with a new window until 14:15.
- The item is still overdue with someone else at 10:00: the user and admins are emailed; its return is approved at 13:00, so the window runs 13:00–15:00.

**Moves.** Reservation: Reserved → Expired.
