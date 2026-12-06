# C14 · Cancel a reservation

[All context cards](../PRODUCT.md#context-cards)

**Goal.** Free items that are no longer needed.

**Started by.** The user who reserved, or any admin.

**Parts**

- **Canceller**: the user who reserved, or any admin or the owner
- **Reservation**: the reservation
- **ReservedItems**: its items

```mermaid
sequenceDiagram
  autonumber
  actor Canceller
  participant Reservation
  participant ReservedItems
  Canceller->>Reservation: cancel
  Reservation->>Reservation: not yet collected?
  Reservation->>ReservedItems: free them
  Reservation-->>Canceller: cancelled
```

**Interaction**

1. The Canceller cancels the Reservation.
2. It has not been collected yet.
3. Its items are freed at once.
4. It shows as cancelled.

**Variations**

- Deactivating the user cancels their reservations too ([C04](C04-deactivate-or-reactivate-a-user.md)).

**Rules**

- A user can cancel only their own reservations; admins can cancel any in the account.

**Moves.** Reservation: Reserved → Cancelled.
