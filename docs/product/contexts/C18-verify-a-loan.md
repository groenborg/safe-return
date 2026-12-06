# C18 · Verify a loan

[All context cards](../PRODUCT.md#context-cards)

**Goal.** The loan starts when the user actually has the items.

**Started by.** The Borrower, at pick-up.

**Parts**

- **Borrower**: the user the loans were created for
- **Loans**: their loans awaiting pick-up

```mermaid
sequenceDiagram
  autonumber
  actor Borrower
  participant Loans
  Borrower->>Loans: verify at pick-up
  Loans->>Loans: become active, borrowed now
  Loans-->>Borrower: receipt
```

**Interaction**

1. The Borrower verifies the Loans in the app at pick-up.
2. The Loans become active, borrowed now.
3. The Borrower gets their receipt.

**Variations**

- Not verified by midnight: [C19](C19-cancel-an-unverified-loan.md).

**Moves.** Loan: Awaiting pick-up → Active.  
**Next.** [C20](C20-return.md).
