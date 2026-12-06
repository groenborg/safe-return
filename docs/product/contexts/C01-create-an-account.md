# C01 · Create an account

[All context cards](../PRODUCT.md#context-cards)

**Goal.** A new organisation gets its own private account, run by its owner.

**Started by.** The platform operator, from the command-line tool. There is no operator page, app or sign-in.

**Parts**

- **Operator**: the platform operator
- **Account**: the new account, unconfirmed until accepted
- **Invitation**: its sign-up invitation
- **Owner**: the person at the email, who becomes the owner

```mermaid
sequenceDiagram
  autonumber
  actor Operator
  participant Account
  participant Invitation
  actor Owner
  Operator->>Account: create for an email (unconfirmed, no name, no users)
  Account->>Invitation: create a sign-up invitation, valid 7 days
  Invitation-->>Owner: email the link
  Owner->>Invitation: accept with organisation name, own name and phone
  Invitation->>Account: confirm, set its name, add the Owner as owner
```

**Interaction**

1. The Operator creates an Account for an email. It starts unconfirmed, with no name and no users.
2. The Account creates its sign-up Invitation, valid for 7 days.
3. The Invitation emails its link to the Owner.
4. The Owner opens it and enters the organisation name, their name and phone.
5. The Invitation confirms the Account, names it and makes the Owner its owner.

**Variations**

- 1a. The email already has an unconfirmed account: that account gets a new link and a fresh 7 days, and the earlier link stops working.
- 1b. The email already belongs to a user: refused (one account per email).
- 4a. The link has expired, been used or been replaced: a dead-end page says it is no longer valid, the same whether or not the account still exists.
- 4b. Nobody accepts within 7 days: the daily purge deletes the unconfirmed account, with no restore.

**Rules**

- Accounts are created only from the command-line tool.
- Before confirmation the account has no users and nobody can sign in to it; afterwards it has exactly one user, its owner.

**Moves.** Account: unconfirmed → confirmed.  
**Next.** [C03](C03-invite-a-user.md) to invite the team.
