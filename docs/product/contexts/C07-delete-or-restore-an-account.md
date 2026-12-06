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
  Account->>Account: lock, end every session
  Operator->>Account: restore on request, within 30 days
  Account-->>Owner: users sign in again with a new link
```

**Interaction**

1. The Owner deletes the Account, typing its name to confirm.
2. The Account is locked at once: every session ends and nobody can sign in.
3. Within 30 days the Operator can restore it on request.
4. After a restore, users sign in again with a new magic link.

**Variations**

- 3a. Not restored within 30 days: the account and all its data are purged, with no way back.

**Rules**

- Restore is only possible from the command-line tool.

**Moves.** Account: confirmed → deleted → confirmed (restored) or purged.
