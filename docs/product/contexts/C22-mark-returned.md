# C22 · Mark returned

[All context cards](../PRODUCT.md#context-cards)

**Goal.** Record a return handed in at the desk.

**Started by.** An admin or the owner, from item detail or the user's page.

**Parts**

- **Admin**: an admin or the owner
- **Loan**: an active or awaiting-check loan
- **Item**: its item

```mermaid
sequenceDiagram
  autonumber
  actor Admin
  participant Loan
  participant Item
  Admin->>Loan: mark returned
  Loan->>Loan: returned, counts as approving the return
  Loan->>Item: available again
```

**Interaction**

1. The Admin marks the Loan returned on the borrower's behalf.
2. The Loan is returned; this counts as approving the return.
3. The Item is available again.

**Variations**

- 3a. Same as [C21](C21-approve-a-return.md) 3a.

**Moves.** Loan: Active or Awaiting check → Returned.
