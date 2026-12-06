# C09 · Print QR stickers

[All context cards](../PRODUCT.md#context-cards)

**Goal.** Every item carries a sticker that opens it when scanned.

**Started by.** An admin or the owner, from item detail or the QR stickers page.

**Parts**

- **Admin**: an admin or the owner
- **Items**: the items selected
- **Sheet**: the printable stickers

```mermaid
sequenceDiagram
  autonumber
  actor Admin
  participant Items
  participant Sheet
  Admin->>Items: select one on item detail, or several on QR stickers
  Items->>Sheet: lay out code, name, asset tag, account name
  Sheet-->>Admin: print on A4 sticker sheets or download a PDF
```

**Interaction**

1. The Admin selects one item on its detail page, or several on the QR stickers page (search, category filter).
2. Each sticker shows the QR code, item name, asset tag, "Scan to borrow or reserve" and the account name.
3. The Admin prints on A4 sticker sheets or downloads a PDF.

**Rules**

- Reprinting keeps the same code.
- Scanning a code from another account's item shows it as not found.
- Later: label printers, pre-printed blank stickers, damaged-sticker reports, scan to return.
