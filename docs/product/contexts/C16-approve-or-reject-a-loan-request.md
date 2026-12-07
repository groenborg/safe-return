# C16 · Approve or reject a loan request

[All context cards](../PRODUCT.md#context-cards)

**Goal.** The borrower leaves with items from the shelf, and the account knows who has what until when.

**Started by.** An admin or the owner, from the Requests queue.

**Parts**

- **Approver**: any admin or the owner, including the borrower themselves
- **Request**: the pending loan request
- **RequestedItems**: its items
- **Borrower**: the user who sent it

```mermaid
sequenceDiagram
  autonumber
  actor Approver
  participant Request
  participant RequestedItems
  actor Borrower
  Approver->>Request: approve
  Request->>RequestedItems: still free until the due date, not archived?
  Request->>Borrower: still active?
  Request->>Request: create one active loan per item
  Request-->>Borrower: receipt by email and in My loans
```

**Interaction**

1. The Approver approves the Request from the Requests queue. Items someone else has reserved are flagged.
2. Every RequestedItem is still free until the due date and not archived, and the due date is still in the future.
3. The Borrower is still active.
4. The Request creates one active loan per item, borrowed now, due at its due date. A collecting request also marks its items collected on the reservation.
5. The Borrower gets a receipt by email and in My loans: items, due date, who approved, and where to return each item.

**Variations**

- 1a. The Approver rejects the Request, with an optional reason: no loans are created and the Borrower is told by email and in My loans.
- 2a. An item has been taken or archived since: approval is blocked, naming the item, and the Approver rejects instead.
- 1b. The Request began as a pass-on request whose keeper returned the item ([C25](C25-approve-or-reject-a-pass-on-request.md) 2a): it is decided like any loan request.
- Two admins approving requests for the same item at the same moment: exactly one succeeds.

**Rules**

- A request is approved or rejected as a whole. Approval is a bulk operation: each item gets its own loan, all or nothing. There is no partly approved state: if only two of three items can be lent, the request is rejected and the user sends a new one.
- Flags do not block: the Approver decides.
- The due-date cap is not applied again on approval.
- Approving your own request is allowed; the audit trail shows who approved.

**Examples**

- Ana and Ben both request the same camera. Ana's is approved first; Ben's can no longer be approved, so the admin rejects it.

**Moves.** Loan request: Pending → Approved or Rejected. Loan: new → Active. Reservation: its items collected.  
**Next.** [C20](C20-return.md) (return) or [C22](C22-mark-returned.md) (mark returned).
