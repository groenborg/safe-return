# C07 · Delete or restore an account

[All context cards](../PRODUCT.md#context-cards)

**Goal.** An organisation can leave, with a 30-day safety net.

**Started by.** The owner deletes; the platform operator restores, on request, from the command-line tool.

**Parts**

- **Owner**: the account owner
- **Account**: the account
- **Operator**: the platform operator

```mermaid
sequenceDiagram
  autonumber
  actor Owner
  participant Account
  actor Operator
  Owner->>Account: delete, typing its name to confirm
  Account->>Account: lock, access ends at the next JWT renewal
  Operator->>Account: restore on request, within 30 days
  Account-->>Owner: users sign in again with a new link
```

**Interaction**

1. The Owner deletes the Account, typing its name to confirm.
2. The Account is locked: nobody can sign in, and each user's access ends when their JWT is next renewed, within an hour; then they land on the plain sign-in page.
3. Within 30 days the Operator can restore it, on a request from the Owner.
4. After a restore, users sign in again with a new magic link.

**Variations**

- 3a. Not restored within 30 days: the account and all its data are purged, with no way back.

**Rules**

- Restore is only possible from the command-line tool.
- Only the owner can ask for a restore: the Operator acts only on a request sent from the owner's account email.
- How to ask is on a public support page with the support address; the product itself does not point to it.

**Moves.** Account: confirmed → deleted → confirmed (restored) or purged.
