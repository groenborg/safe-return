# C24 · Remind about due and overdue loans

[All context cards](../PRODUCT.md#context-cards)

**Goal.** Items come back on time, or someone notices when they do not.

**Started by.** A scheduled job.

**Parts**

- **Clock**: the scheduled job
- **Loan**: an active loan
- **Borrower**: the user whose loan it is

```mermaid
sequenceDiagram
  autonumber
  participant Clock
  participant Loan
  actor Borrower
  Clock->>Loan: due in 24 hours?
  Loan-->>Borrower: reminder email
  Clock->>Loan: due date passed and still active?
  Loan->>Loan: overdue, badge in lists and My loans
  Loan-->>Borrower: overdue email, then one a day until returned
```

**Interaction**

1. The Clock finds a Loan due in 24 hours.
2. The Borrower gets a reminder email.
3. The Clock finds an active Loan past its due date.
4. The Loan shows as Overdue: a badge in lists, on the user's row and in My loans, and in the Overdue filter.
5. The Borrower gets an overdue email, then one a day until the item is returned.

**Variations**

- A loan awaiting check is not overdue: the item has been handed back.

**Rules**

- Overdue is worked out from the due date, never stored.
