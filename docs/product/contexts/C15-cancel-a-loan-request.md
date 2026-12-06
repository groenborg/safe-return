# C15 · Cancel a loan request

[All context cards](../PRODUCT.md#context-cards)

**Goal.** Withdraw a request that is no longer wanted.

**Started by.** The user who sent it.

**Parts**

- **Borrower**: the user who sent the request
- **Request**: the pending loan request

```mermaid
sequenceDiagram
  autonumber
  actor Borrower
  participant Request
  Borrower->>Request: cancel
  Request->>Request: still pending?
  Request-->>Borrower: cancelled, gone from the Requests queue
```

**Interaction**

1. The Borrower cancels the Request.
2. It is still pending.
3. It is cancelled and leaves the Requests queue.

**Variations**

- Deactivating the user cancels their pending requests too ([C04](C04-deactivate-or-reactivate-a-user.md)).
- Cancelling a collecting request: what happens to the reservation's expiry is an open question.

**Moves.** Loan request: Pending → Cancelled.
