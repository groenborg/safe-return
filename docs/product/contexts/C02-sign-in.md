# C02 · Sign in

[All context cards](../PRODUCT.md#context-cards)

**Goal.** A user gets into their account without a password.

**Started by.** Any user, on the sign-in page.

**Parts**

- **Visitor**: the person signing in
- **MagicLink**: a one-time sign-in link
- **User**: the user record for the email

```mermaid
sequenceDiagram
  autonumber
  actor Visitor
  participant MagicLink
  participant User
  Visitor->>MagicLink: ask for a link for an email
  MagicLink-->>Visitor: email the link, valid 15 minutes
  Visitor->>MagicLink: open the link
  MagicLink->>User: active, and account not deleted?
  User-->>Visitor: signed in with a JWT valid 1 hour, renewed silently
```

**Interaction**

1. The Visitor asks for a sign-in link for their email.
2. A MagicLink is emailed, valid for 15 minutes.
3. The Visitor opens it.
4. The MagicLink checks that the User is active and their account not deleted.
5. The Visitor is signed in with a JWT valid for 1 hour. It is renewed silently while they keep using the app, for up to 30 days from last use; each renewal checks again that the user is active and the account not deleted.

**Variations**

- 1a. No user has that email: the same "check your inbox" answer, and no email is sent.
- 1b. More than 3 requests for one email within 15 minutes: refused.
- 1c. The user is deactivated, or their account deleted: the same "check your inbox" answer, but instead of a link the email explains that their access is switched off (ask an admin) or that the account has been deleted (ask its owner).
- 3a. The link has expired or been used: a page says so, with a link back to sign-in. Nothing is resent automatically.
- 4a. The user was deactivated, or the account deleted, after the link was sent: not signed in; the plain sign-in page, with no reason given.
- 5a. A renewal finds the user deactivated or the account deleted: the renewal is refused and they land on the plain sign-in page, with no reason given.

**Rules**

- Every page except sign-in and invitation acceptance needs a session.
- Deactivating a user or deleting an account takes effect at the next renewal, within an hour; until then their JWT still works. Sign-in is kept simple on purpose: nothing checks the user's status between renewals.
