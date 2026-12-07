# C21 · Approve a return

[All context cards](../PRODUCT.md#context-cards)

**Goal.** An admin confirms the item is back, and it can be lent again.

**Started by.** An admin or the owner, from the Returns queue.

**Parts**

- **Approver**: any admin or the owner
- **Loans**: one or more loans awaiting check, from one return
- **Items**: their items
- **Borrower**: the user whose loans they were

```mermaid
sequenceDiagram
  autonumber
  actor Approver
  participant Loans
  participant Items
  actor Borrower
  Approver->>Loans: approve one return, or Approve all for the group
  Loans->>Loans: each returned, with who approved and when
  Loans->>Items: available again
  Loans-->>Borrower: moved to History in My loans
```

**Interaction**

1. In the Returns queue, loans returned together are grouped. The Approver approves them one by one, or all at once with Approve all, seeing the user's note.
2. Each approved Loan is returned, recording who approved it and when.
3. Their Items are available again.
4. The loans move to the History tab of the Borrower's My loans.

**Variations**

- 1a. One item is damaged or missing: the Approver approves the others and leaves that loan awaiting check.
- 3a. A started reservation was waiting for one of the Items: if it was the last one missing, the reservation's 2-hour window to be collected starts now, ending no later than the reservation's end. This shows on the reservation in My loans; no email is sent ([C23](C23-expire-a-reservation.md)).
- 3b. An Item has a pending pass-on request: it becomes a loan request to the admins, and the requester is told ([C25](C25-approve-or-reject-a-pass-on-request.md) 2a).

**Rules**

- Each loan is approved on its own; Approve all is a shortcut, not a group state.

**Moves.** Each loan: Awaiting check → Returned.
