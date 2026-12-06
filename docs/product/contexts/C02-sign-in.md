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
  User-->>Visitor: signed in, session lasts 30 days from last use
```

**Interaction**

1. The Visitor asks for a sign-in link for their email.
2. A MagicLink is emailed, valid for 15 minutes.
3. The Visitor opens it.
4. The MagicLink checks that the User is active and their account not deleted.
5. The Visitor is signed in; the session lasts 30 days from last use.

**Variations**

- 1a. No user has that email: the same "check your inbox" answer, and no email is sent.
- 1b. More than 3 requests for one email within 15 minutes: refused.
- 3a. The link has expired or been used: a page says so, with a link back to sign-in. Nothing is resent automatically.
- 4a. The user is deactivated or the account deleted: not signed in (what the page says is an open question).

**Rules**

- Every page except sign-in and invitation acceptance needs a session.
- Deactivating a user or deleting an account ends their sessions at once.
