# C13 · Collect a reservation

[All context cards](../PRODUCT.md#context-cards)

**Goal.** The user picks up what they reserved, once an admin approves.

**Started by.** The user who reserved, at pick-up.

**Parts**

- **Borrower**: the user who reserved
- **Reservation**: their reservation
- **Request**: the collecting loan request

```mermaid
sequenceDiagram
  autonumber
  actor Borrower
  participant Reservation
  participant Request
  Borrower->>Reservation: collect
  Reservation->>Request: create a loan request for its items, due at its end
  Request->>Reservation: stop the expiry while pending
  Request-->>Borrower: waiting for approval
```

**Interaction**

1. The Borrower collects the Reservation, at or after its start.
2. The Reservation creates a loan Request for its items, marked "Collecting reservation", with the reservation's end as the due date.
3. While the Request is pending, the Reservation does not expire.
4. The Borrower sees "Waiting for approval"; admins are told as in Borrow now.

**Variations**

- 1a. Early collection: allowed only if every item is free from now until the start and the loan still fits the shortest max loan period counted from now. The due date stays the reservation's end.
- 1b. An item is still on loan: it cannot be collected yet (whether the rest can is an open question).
- Rejected ([C16](C16-approve-or-reject-a-loan-request.md)): the Reservation stays reserved. If its 2-hour window has passed, a new one starts at the rejection.

**Examples**

- A 5-day item is reserved Monday 09:00 to Friday 09:00. Collecting on the Saturday before is refused (longer than 5 days); collecting on Sunday 09:00 is fine if the item is free until Monday.

**Moves.** Loan request: new → Pending. Reservation stays Reserved until the request is approved.  
**Next.** [C16](C16-approve-or-reject-a-loan-request.md).
