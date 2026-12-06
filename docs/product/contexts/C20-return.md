# C20 · Return

[All context cards](../PRODUCT.md#context-cards)

**Goal.** The user hands items back and an admin is told to check them.

**Started by.** The Borrower, from My loans.

**Parts**

- **Borrower**: the user whose loan it is
- **Loan**: their active loan
- **Admins**: every admin and the owner

```mermaid
sequenceDiagram
  autonumber
  actor Borrower
  participant Loan
  actor Admins
  Borrower->>Loan: return, with an optional note on any problems
  Loan->>Loan: awaiting check, item stays occupied
  Loan-->>Admins: email, and listed in the Returns queue
  Loan-->>Borrower: shown in My loans as Awaiting admin check
```

**Interaction**

1. The Borrower returns the Loan, optionally with a note on any problems.
2. The Loan is awaiting check; its item stays occupied and nobody can borrow it.
3. Every admin gets an email and the return appears in the Returns queue.
4. In My loans the loan is marked "Awaiting admin check".

**Rules**

- A user can return only their own loans; admins record other returns with [C22](C22-mark-returned.md).

**Moves.** Loan: Active → Awaiting check.  
**Next.** [C21](C21-approve-a-return.md).
