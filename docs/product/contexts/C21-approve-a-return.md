# C21 · Approve a return

[All context cards](../PRODUCT.md#context-cards)

**Goal.** An admin confirms the item is back, and it can be lent again.

**Started by.** An admin or the owner, from the Returns queue.

**Parts**

- **Approver**: any admin or the owner
- **Loan**: the loan awaiting check
- **Item**: its item
- **Borrower**: the user whose loan it was

```mermaid
sequenceDiagram
  autonumber
  actor Approver
  participant Loan
  participant Item
  actor Borrower
  Approver->>Loan: approve the return
  Loan->>Loan: returned, with who approved and when
  Loan->>Item: available again
  Loan-->>Borrower: moves to History in My loans
```

**Interaction**

1. The Approver approves the return from the Returns queue, seeing the user's note.
2. The Loan is returned, recording who approved it and when.
3. The Item is available again.
4. The loan moves to the History tab of the Borrower's My loans.

**Variations**

- 3a. A reservation of the Item has started and its expiry was waiting for this return: its 2-hour window starts now ([C23](C23-expire-a-reservation.md)).

**Moves.** Loan: Awaiting check → Returned.
