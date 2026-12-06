# C17 · Create a loan for a user

[All context cards](../PRODUCT.md#context-cards)

**Goal.** An admin hands out equipment on someone's behalf.

**Started by.** An admin or the owner, from New loan.

**Parts**

- **Admin**: an admin or the owner, possibly lending to themselves
- **LoanItems**: the items
- **Loans**: the new loans, one per item
- **Borrower**: the user receiving them

```mermaid
sequenceDiagram
  autonumber
  actor Admin
  participant LoanItems
  participant Loans
  actor Borrower
  Admin->>LoanItems: scan or pick the items
  Admin->>Loans: choose the Borrower and a due date
  Loans->>LoanItems: free until the due date, not archived?
  Loans->>Loans: one loan per item, awaiting pick-up, items held
  Loans-->>Borrower: email and My loans, a loan was created for you
```

**Interaction**

1. The Admin scans or picks the LoanItems.
2. They choose the Borrower and a due date, within the same cap as Borrow now.
3. Every item is free until the due date and not archived.
4. One loan per item is created, awaiting pick-up; the items are held.
5. The Borrower gets an email and sees the loans in My loans, with Verify.

**Variations**

- 3a. An item is not free: refused, naming it.

**Rules**

- No approval step: the admin creating it is the approval.

**Moves.** Loan: new → Awaiting pick-up.  
**Next.** [C18](C18-verify-a-loan.md) (verify) or [C19](C19-cancel-an-unverified-loan.md) (cancel).
