# C10 · Archive or unarchive an item

[All context cards](../PRODUCT.md#context-cards)

**Goal.** Take an item out of use while keeping its history.

**Started by.** An admin or the owner, from item detail.

**Parts**

- **Admin**: an admin or the owner
- **Item**: the item

```mermaid
sequenceDiagram
  autonumber
  actor Admin
  participant Item
  Admin->>Item: archive
  Item->>Item: no current loan and no upcoming reservation?
  Item-->>Admin: archived, loans kept in history
```

**Interaction**

1. The Admin archives the Item.
2. The Item has no current loan and no upcoming reservation.
3. It disappears from lists and borrowing; its loans stay in loan history.

**Variations**

- 2a. It has a current loan: refused, saying who has it. If it is awaiting check, the admin is linked to the Returns queue.
- 2b. It has an upcoming reservation: refused, saying who reserved it.
- Unarchive: the Admin finds the item with the "Show archived" filter on the equipment list and unarchives it. It is Available again with the same QR code, asset tag and loan history.

**Rules**

- The action is called Archive everywhere, never Delete.
- An archived item keeps its asset tag, so unarchiving never clashes. To reuse the tag, the admin first edits the archived item's tag.

**Moves.** Item: in use ↔ archived.
