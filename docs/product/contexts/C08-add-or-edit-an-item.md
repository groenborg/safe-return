# C08 · Add or edit an item

[All context cards](../PRODUCT.md#context-cards)

**Goal.** The equipment list shows every item, with what borrowers need to know.

**Started by.** An admin or the owner, from the equipment list or item detail.

**Parts**

- **Admin**: an admin or the owner
- **Item**: the item being added or edited

```mermaid
sequenceDiagram
  autonumber
  actor Admin
  participant Item
  Admin->>Item: name, asset tag, category, description, storage location, max loan period
  Item->>Item: required fields present, asset tag unique in the account?
  Item->>Item: generate its QR code (new items only)
  Item-->>Admin: saved, shown in the equipment list
```

**Interaction**

1. The Admin enters name, asset tag, category, description, storage location and max loan period.
2. The Item checks the required fields and that the asset tag is unique in the account.
3. A new Item gets its QR code.
4. The Item is saved and appears in the equipment list.

**Variations**

- 2a. The asset tag is already used, by an item in use or an archived one: rejected with a clear message.
- Edit: any field can change. A new max loan period applies only to new loan requests and reservations; existing ones keep their dates.

**Rules**

- Name, asset tag, category and max loan period are required; the max loan period is 14 days by default.
- The QR code is globally unique and never changes.

**Next.** [C09](C09-print-qr-stickers.md) to print its sticker.
