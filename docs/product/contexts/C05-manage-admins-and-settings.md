# C05 · Manage admins and account settings

[All context cards](../PRODUCT.md#context-cards)

**Goal.** Keep the account's admins and settings right.

**Started by.** An admin or the owner, from Account settings.

**Parts**

- **Admin**: an admin or the owner
- **AffectedUser**: the user being promoted or demoted
- **Account**: the account

```mermaid
sequenceDiagram
  autonumber
  actor Admin
  participant AffectedUser
  participant Account
  Admin->>AffectedUser: promote a member to admin, or demote an admin
  AffectedUser->>AffectedUser: not the owner?
  Admin->>Account: change its name, time zone or whether reservations block
  Account-->>Admin: saved, times shown in the new zone
```

**Interaction**

1. The Admin promotes a member to admin, or demotes an admin to member.
2. The AffectedUser is not the owner.
3. The Admin changes the Account's name, time zone, or whether reservations block borrowing.
4. The change is saved; times are shown in the account's time zone from now on.

**Variations**

- 2a. The AffectedUser is the owner: they cannot be demoted.

**Rules**

- The time zone defaults to Europe/Copenhagen; times are stored in UTC.
- A promotion or demotion takes effect at the user's next sign-in renewal, up to an hour later ([C02](C02-sign-in.md)).
- Reservations block borrowing: off by default. When on, nobody else can borrow an item whose reservation has started, due dates are capped before others' reservations, and reservations cannot overlap a loan ([C11](C11-borrow-now.md), [C12](C12-reserve.md)).
