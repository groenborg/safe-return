# C22 · Mark returned

[All context cards](../PRODUCT.md#context-cards)

**Goal.** Record a return handed in at the desk.

**Started by.** An admin or the owner, from item detail or the user's page.

**Parts**

- **Admin**: an admin or the owner
- **Loans**: one or more active or awaiting-check loans of one borrower
- **Items**: their items

```mermaid
sequenceDiagram
  autonumber
  actor Admin
  participant Loans
  participant Items
  Admin->>Loans: mark the selected loans returned
  Loans->>Loans: each returned, counts as approving the return
  Loans->>Items: available again
```

**Interaction**

1. The Admin selects one or more Loans of a borrower and marks them returned on the borrower's behalf.
2. Each Loan is returned; this counts as approving the return.
3. Their Items are available again.

**Variations**

- 3a. Same as [C21](C21-approve-a-return.md) 3a.
- 3b. An Item has a pending pass-on request: it becomes a loan request to the admins, and the requester is told ([C25](C25-approve-or-reject-a-pass-on-request.md) 2a).

**Rules**

- Marking several loans returned is a bulk action: each loan is returned on its own.

**Moves.** Each loan: Active or Awaiting check → Returned.
