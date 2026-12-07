# C06 · Transfer ownership

[All context cards](../PRODUCT.md#context-cards)

**Goal.** Hand the account to another admin.

**Started by.** The owner, from Account settings.

**Parts**

- **Owner**: the current owner
- **NewOwner**: an existing admin
- **Account**: the account

```mermaid
sequenceDiagram
  autonumber
  actor Owner
  actor NewOwner
  participant Account
  Owner->>NewOwner: transfer ownership
  NewOwner->>NewOwner: is an admin?
  NewOwner->>Account: become the owner
  Account->>Owner: become an admin
```

**Interaction**

1. The Owner picks the NewOwner and transfers ownership.
2. The NewOwner is an admin of the account.
3. The NewOwner becomes the Account's owner.
4. The old Owner becomes an admin.

**Variations**

- 2a. There is no other admin yet: promote someone first ([C05](C05-manage-admins-and-settings.md)).

**Rules**

- Every account has exactly one owner at all times.
- Only the owner can transfer ownership or delete the account.
- The new and old owner get their new rights at their next sign-in renewal, up to an hour later ([C02](C02-sign-in.md)).
