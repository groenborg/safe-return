# C15 · Cancel a loan request

[All context cards](../PRODUCT.md#context-cards)

**Goal.** Withdraw a request that is no longer wanted.

**Started by.** The user who sent it.

**Parts**

- **Borrower**: the user who sent the request
- **Request**: their pending loan request or pass-on request

```mermaid
sequenceDiagram
  autonumber
  actor Borrower
  participant Request
  Borrower->>Request: cancel
  Request->>Request: still pending?
  Request-->>Borrower: cancelled, gone from the queue or the keeper's list
```

**Interaction**

1. The Borrower cancels the Request.
2. It is still pending.
3. It is cancelled and leaves the Requests queue, or the keeper's list for a pass-on request.

**Variations**

- Deactivating the user cancels their pending requests too ([C04](C04-deactivate-or-reactivate-a-user.md)).
- A collecting request: the reservation stays, but its expiry runs from the original time, with no restart. If the window has already passed, the uncollected items are freed at once: the reservation expires, or counts as collected if some of its items already were.

**Rules**

- Cancelling never restarts a reservation's expiry window, so sending and cancelling cannot hold items.

**Moves.** Loan request: Pending → Cancelled.
