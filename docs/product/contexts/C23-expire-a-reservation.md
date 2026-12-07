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
  Clock->>Reservation: window or end passed, no pending collecting request?
  Reservation->>Reservation: expired
  Reservation->>ReservedItems: free them
```

**Interaction**

1. The Clock finds a Reservation whose 2-hour window has passed, or whose end has come, with no pending collecting request and nothing collected. The window runs from its start.
2. The Reservation expires.
3. Its items are freed.

**Variations**

- At the start, an item is still on loan (for example overdue): the user who reserved and every admin get an email, and the window does not start yet. The free items can be collected at once. For the missing item the collector either sends its keeper a pass-on request ([C25](C25-approve-or-reject-a-pass-on-request.md)) or waits.
- The window then starts when the last missing item is back: its return is approved ([C21](C21-approve-a-return.md), [C22](C22-mark-returned.md)) or its keeper passes it on to the collector. This shows on the reservation in My loans; no email is sent.
- The window never runs past the reservation's end: an item not back by then is never collected.
- Some items were collected: when the window passes or the end comes, the uncollected items drop out and are freed, and the reservation counts as collected. Items already collected carry on as normal loans. It expires only if none was collected.
- A collecting request was rejected after the window had passed: a new 2-hour window starts at the rejection, ending no later than the reservation's end ([C13](C13-collect-a-reservation.md)). If the Borrower cancelled it instead, there is no new window and the reservation expires at once ([C15](C15-cancel-a-loan-request.md)).

**Examples**

- A reservation starts at 10:00 and nobody collects it: it expires at 12:00.
- The collecting request is sent at 11:30 and rejected at 12:15: the reservation stays, with a new window until 14:15.
- A camera, tripod and microphone are reserved from 10:00; the microphone is still overdue with someone else. At 10:00 the user and admins are emailed, and the user collects the camera and tripod. The microphone's return is approved at 13:00; the user has until 15:00 to collect it.
- The same reservation, but nobody collects anything: the camera and tripod stay reserved while the microphone is out. Its return is approved at 13:00, so all three can be collected until 15:00; after that the reservation expires. Had the reservation ended at 14:00, the window would end at 14:00.

**Moves.** Reservation: Reserved → Expired.
