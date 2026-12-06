# C19 · Cancel an unverified loan

[All context cards](../PRODUCT.md#context-cards)

**Goal.** Items are not held forever for loans nobody picks up.

**Started by.** An admin or the owner at any time, or automatically at midnight (account time zone) on the day the loan was created.

**Parts**

- **Canceller**: an admin or the owner, or the midnight job
- **Loan**: a loan awaiting pick-up
- **Item**: its item

```mermaid
sequenceDiagram
  autonumber
  actor Canceller
  participant Loan
  participant Item
  Canceller->>Loan: cancel
  Loan->>Loan: still awaiting pick-up?
  Loan->>Item: free it
```

**Interaction**

1. The Canceller cancels the Loan.
2. It is still awaiting pick-up.
3. Its Item is freed.

**Rules**

- An automatic cancellation is recorded in the audit trail with no actor.

**Moves.** Loan: Awaiting pick-up → Cancelled.
