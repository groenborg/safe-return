# C04 · Deactivate or reactivate a user

[All context cards](../PRODUCT.md#context-cards)

**Goal.** Switch someone's access off, or back on, without losing their history.

**Started by.** An admin or the owner, from the user's page.

**Parts**

- **Admin**: an admin or the owner
- **AffectedUser**: the user being deactivated
- **Claims**: the AffectedUser's pending loan requests, pass-on requests and reservations

```mermaid
sequenceDiagram
  autonumber
  actor Admin
  participant AffectedUser
  participant Claims
  Admin->>AffectedUser: deactivate
  AffectedUser->>AffectedUser: no current loans, not the owner?
  AffectedUser->>Claims: cancel pending loan requests and reservations
  AffectedUser->>AffectedUser: access ends at the next JWT renewal
  AffectedUser-->>Admin: deactivated, loan history kept
```

**Interaction**

1. The Admin deactivates the AffectedUser; the dialog lists their pending loan requests and reservations first.
2. The AffectedUser has no current loan and is not the owner.
3. Their Claims are cancelled and the items freed.
4. Their access ends when their JWT is next renewed, within an hour; then they land on the plain sign-in page, with no reason given.
5. They are deactivated; their loan history is kept.

**Variations**

- 2a. They have a current loan (active or awaiting check): refused, with a warning naming it.
- 2b. They are the owner: refused; ownership must be transferred first ([C06](C06-transfer-ownership.md)).
- Reactivate: the Admin reactivates the user, who can sign in and borrow again with their history intact.

**Rules**

- Deactivation is reversible.
- Deactivated users take part in no new loans, loan requests or reservations.
- Until their JWT expires they can still send loan requests and reserve: no request can be approved, since approval checks the borrower is active ([C16](C16-approve-or-reject-a-loan-request.md)), and a scheduled job cancels any pending requests or reservations of deactivated users within minutes, catching any made in that window.

**Moves.** User: active ↔ deactivated. Loan request: Pending → Cancelled. Reservation: Reserved → Cancelled.
