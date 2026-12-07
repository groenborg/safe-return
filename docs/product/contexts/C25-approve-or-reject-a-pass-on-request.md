# C25 · Approve or reject a pass-on request

[All context cards](../PRODUCT.md#context-cards)

**Goal.** An item moves straight from one borrower to the next, with the current keeper's agreement.

**Started by.** The keeper, from "Requests for your items" in My loans.

**Parts**

- **Keeper**: the borrower of the requested items' active loans
- **PassOnRequest**: the pending pass-on request
- **KeeperLoans**: the Keeper's active loans of those items
- **Requester**: the user who sent it, the next borrower

```mermaid
sequenceDiagram
  autonumber
  actor Keeper
  participant PassOnRequest
  participant KeeperLoans
  actor Requester
  Keeper->>PassOnRequest: approve
  PassOnRequest->>KeeperLoans: still active and the Keeper's?
  PassOnRequest->>Requester: still active?
  PassOnRequest->>KeeperLoans: end as passed on
  PassOnRequest->>PassOnRequest: create one active loan per item for the Requester
  PassOnRequest-->>Requester: receipt by email and in My loans
```

**Interaction**

1. The Keeper approves the PassOnRequest. Items someone else has reserved are flagged.
2. Each KeeperLoan is still active and still the Keeper's.
3. The Requester is still active.
4. The KeeperLoans end as passed on, with no return check: the items never went back to the admins.
5. One active loan per item is created for the Requester, borrowed now, due at the request's due date.
6. The Requester gets a receipt by email and in My loans; the Keeper's loans move to their History.

**Variations**

- 1a. The Keeper rejects, with an optional reason: nothing changes, and the Requester is told by email and in My loans.
- 2a. The Keeper has returned an item instead ([C20](C20-return.md)). Once the return is approved ([C21](C21-approve-a-return.md), [C22](C22-mark-returned.md)), the pass-on request becomes a normal loan request to the admins ([C16](C16-approve-or-reject-a-loan-request.md)), and the Requester is told by email and in My loans.
- 5a. The request collects an item of a reservation that was still on loan at its start ([C13](C13-collect-a-reservation.md) 3a): the item is collected on the reservation. If it was the last one missing, the reservation's 2-hour window for its uncollected items starts now ([C23](C23-expire-a-reservation.md)).
- The Keeper never answers: the request stays pending until they answer, the Requester cancels it ([C15](C15-cancel-a-loan-request.md)), or it becomes a loan request (2a).

**Rules**

- Only the keeper decides. Admins are not asked, but see every pass-on in the audit trail and the item's history.
- Only active loans can be passed on; items awaiting check are with the admins.
- Approval is all or nothing, like a loan request: each item gets its own loan.
- The due date is the Requester's: within the max loan period counted from when the request was sent, and before anyone else's reservation when reservations are blocking.

**Examples**

- Ana has the tripod until Friday. On Wednesday Ben asks for it, due the following Wednesday. Ana approves: her loan ends as passed on and Ben's starts, due when he chose.

**Moves.** Loan request (pass-on): Pending → Approved or Rejected. Keeper's loans: Active → Passed on. New loans: new → Active.  
**Next.** [C20](C20-return.md).
