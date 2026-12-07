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

- At the start, an item is still on loan (for example overdue): the Borrower and every admin get an email. The free items can be collected as usual. For the missing item the collector either sends its keeper a pass-on request ([C25](C25-approve-or-reject-a-pass-on-request.md)) or waits: it then gets its own 2-hour window, which starts when its return is approved, and the reserver is told by email and in My loans that it is back.
- A missing item that is not back by the reservation's end, or not collected within its own window: only that item drops out of the reservation and is freed; items already collected carry on as normal loans.
- A reservation counts as collected once every item has been collected or has dropped out, with at least one collected; it expires only if none was.
- A collecting request was rejected after the window had passed: a new 2-hour window starts at the rejection ([C13](C13-collect-a-reservation.md)). If the Borrower cancelled it instead, there is no new window and the reservation expires at once ([C15](C15-cancel-a-loan-request.md)).

**Examples**

- A reservation starts at 10:00 and nobody collects it: it expires at 12:00.
- The collecting request is sent at 11:30 and rejected at 12:15: the reservation stays, with a new window until 14:15.
- A camera, tripod and microphone are reserved from 10:00; the microphone is still overdue with someone else. At 10:00 the user and admins are emailed, and the user collects the camera and tripod. The microphone's return is approved at 13:00; the user is emailed and has until 15:00 to collect it.

**Moves.** Reservation: Reserved → Expired.
