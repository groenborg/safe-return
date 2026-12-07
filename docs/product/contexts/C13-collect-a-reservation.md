# C13 · Collect a reservation

[All context cards](../PRODUCT.md#context-cards)

**Goal.** The reserved items are picked up by someone the reservation was made for, once approved.

**Started by.** The reserver, someone in its targeted audience, or anyone for an open reservation; at pick-up.

**Parts**

- **Collector**: the person picking up, who becomes the borrower
- **Reservation**: the reservation
- **Request**: the collecting loan request for its free items

```mermaid
sequenceDiagram
  autonumber
  actor Collector
  participant Reservation
  participant Request
  Collector->>Reservation: collect
  Reservation->>Reservation: may this Collector collect?
  Reservation->>Request: create a collecting loan request for the free items, due at its end
  Request->>Reservation: stop the expiry while pending
  Request-->>Collector: waiting for approval
```

**Interaction**

1. The Collector collects the Reservation, at or after its start. For an open reservation, they first confirm that it was made for them.
2. The Reservation checks that the Collector may collect it: the reserver, a user whose email is in its targeted audience, or, for an open reservation, anyone in the account.
3. It creates a loan Request for its free items, marked "Collecting reservation", with the reservation's end as the due date and the Collector as the borrower.
4. While the Request is pending, the Reservation does not expire.
5. The Collector sees "Waiting for approval"; admins are told as in [C11](C11-borrow-now.md).

**Variations**

- 1a. Early collection: allowed only if every item is free from now until the start and the loan still fits the shortest max loan period counted from now. The due date stays the reservation's end.
- 2a. The person may not collect it: they can still borrow the items through [C11](C11-borrow-now.md), flagged as reserved by someone else (refused while reservations are blocking).
- 3a. An item is still on loan: for that item the Collector chooses to send its keeper a pass-on request now ([C25](C25-approve-or-reject-a-pass-on-request.md)), or to wait. If they wait, the item stays reserved, and the reservation's 2-hour window starts only once the last missing item is back ([C23](C23-expire-a-reservation.md)).
- Rejected ([C16](C16-approve-or-reject-a-loan-request.md)): the Reservation stays reserved. If its 2-hour window has passed, a new one starts at the rejection, ending no later than the reservation's end.
- Cancelled by the Collector ([C15](C15-cancel-a-loan-request.md)): the Reservation stays reserved, but its window is not restarted; if it has passed, the Reservation expires at once.

**Rules**

- Whoever collects becomes the borrower and is responsible for the items; the reservation still records who made it.
- Collecting a reservation one may collect is never flagged.
- Consent on an open reservation is recorded with the request.
- When someone other than the reserver collects it, the reserver's reservation in My loans shows who collected it and when, once approved; no email. The loan itself is the Collector's: only they and admins see its details.

**Examples**

- Mia reserves a projector for Monday, targeted to the emails of two colleagues. Jonas, one of them, collects it on Monday and becomes the borrower.
- A 5-day item is reserved Monday 09:00 to Friday 09:00. Collecting on the Saturday before is refused (longer than 5 days); collecting on Sunday 09:00 is fine if the item is free until Monday.

**Moves.** Loan request: new → Pending. Reservation stays Reserved until each item is collected or drops out.  
**Next.** [C16](C16-approve-or-reject-a-loan-request.md) or [C25](C25-approve-or-reject-a-pass-on-request.md).
