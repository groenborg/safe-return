# C20 · Return

[All context cards](../PRODUCT.md#context-cards)

**Goal.** The user hands items back and an admin is told to check them.

**Started by.** The Borrower, from My loans.

**Parts**

- **Borrower**: the user whose loans they are
- **Loans**: one or more of their active loans
- **Admins**: every admin and the owner

```mermaid
sequenceDiagram
  autonumber
  actor Borrower
  participant Loans
  actor Admins
  Borrower->>Loans: return the selected loans, with an optional note on any problems
  Loans->>Loans: each awaiting check, items stay occupied
  Loans-->>Admins: one email, listed together in the Returns queue
  Loans-->>Borrower: shown in My loans as Awaiting admin check
```

**Interaction**

1. The Borrower selects one or more active Loans in My loans and returns them in one action, optionally with a note on any problems.
2. Each Loan is awaiting check; the items stay occupied and nobody can borrow them.
3. Every admin gets one email for the return, and the loans appear together in the Returns queue.
4. In My loans each loan is marked "Awaiting admin check".

**Variations**

- An item has a pending pass-on request: it stays pending, and becomes a loan request to the admins once the return is approved ([C25](C25-approve-or-reject-a-pass-on-request.md) 2a).

**Rules**

- Returning several items is a bulk action: each loan moves to awaiting check on its own, with no group state.
- A user can return only their own loans; admins record other returns with [C22](C22-mark-returned.md).

**Moves.** Each loan: Active → Awaiting check.  
**Next.** [C21](C21-approve-a-return.md).
