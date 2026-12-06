# C03 · Invite a user

[All context cards](../PRODUCT.md#context-cards)

**Goal.** A new person joins the account as an admin or a member.

**Started by.** An admin or the owner, from Users.

**Parts**

- **Inviter**: an admin or the owner
- **Invitation**: the invitation for one email
- **Invitee**: the person at the email

```mermaid
sequenceDiagram
  autonumber
  actor Inviter
  participant Invitation
  actor Invitee
  Inviter->>Invitation: create for an email, as admin or member
  Invitation-->>Invitee: email the link, valid 7 days
  Invitee->>Invitation: accept with name and phone
  Invitation->>Invitation: create the user, mark accepted
  Invitation-->>Invitee: signed in
```

**Interaction**

1. The Inviter creates an Invitation for an email, as admin or member.
2. The Invitation emails its link to the Invitee, valid for 7 days.
3. The Invitee opens it and enters their name and phone.
4. The Invitation creates the user and is marked accepted.
5. The Invitee is signed in.

**Variations**

- 1a. The email already belongs to a user, in this or another account: refused with a clear message.
- 1b. Resend: a new link and a fresh 7 days; the earlier link stops working.
- 1c. Revoke: the link stops working at once and the invitation leaves Pending invitations; it is kept for the audit trail.
- 3a. The link has been revoked, expired, used or replaced: a page says it is no longer valid and to ask an admin for a new one.

**Rules**

- The user exists only once the invitation is accepted, so nobody can sign in or borrow before that.
- Pending invitations are listed above the users, with who invited and when they expire.
