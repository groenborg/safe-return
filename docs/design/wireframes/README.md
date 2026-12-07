# Wireframes — v1

Low-fidelity wireframes for the v1 scope in [PRODUCT.md](../../product/PRODUCT.md). Each screen is tagged with the context cards (`C01`–`C25`) and the rules that hold everywhere (`R1`, `R2`, `R5`, `R13`, `R21`–`R23`) it covers. Boxes tagged **NEW** are not in PRODUCT.md yet; **OPEN** marks one of its open questions (none as of 7 Dec 2026). The sign-in screens (`M-Auth`) still carry the old SPEC.md ids.

- Live canvas (source of truth): https://claude.ai/artifact/PPa7AJqp52yPV18Gkdxtjt
- Snapshot saved: 7 Dec 2026

Names, dates and counts are sample data, not requirements.

## Files

`canvas.json` lays the artboards out on the canvas. Each `.dc.html` is one artboard; they open in a browser as plain HTML, though the canvas renders them more faithfully.

| File | Shows |
| --- | --- |
| `Main.dc.html` | Sitemap and flows by role |
| `M-Auth.dc.html` | Mobile: sign in, check email, accept invitation, accept sign-up invitation, dead links |
| `M-Borrow.dc.html` | Mobile: borrow now — scan, overview (who has each item, reserved items flagged), due date, sent (loan request + pass-on request), receipt, rejected |
| `M-PassOn.dc.html` | Mobile: pass on — item on loan, keeper's Requests for your items, approve or reject, requester's receipt, other outcomes |
| `M-Reserve.dc.html` | Mobile: reserve and collect — item page, dates and pick-up audience, reserved, collect (targeted, open), one item not back, reserver's view |
| `M-Return.dc.html` | Mobile: My loans, select to return, return sheet, awaiting admin check, history (incl. passed on), Me |
| `D-Requests.dc.html` | Desktop: requests queue (approve or reject) |
| `D-Returns.dc.html` | Desktop: returns queue, grouped by return, Approve all |
| `D-Equipment.dc.html` | Desktop: equipment list, Show archived |
| `D-Item.dc.html` | Desktop: item detail with availability, current loan, reservations, QR sticker, loan history, audit trail |
| `D-ItemForm.dc.html` | Desktop: add / edit item with validation errors |
| `D-Stickers.dc.html` | Desktop: QR stickers (print or PDF) |
| `D-Calendar.dc.html` | Desktop: admin timeline calendar |
| `D-Users.dc.html` | Desktop: users, pending invitations, invite drawer |
| `D-User.dc.html` | Desktop: user detail, current loans (bulk Mark returned), requests and reservations, loan history, edit user |
| `D-Settings.dc.html` | Desktop: account settings incl. blocking reservations, admins, owner-only actions |
| `D-Borrow.dc.html` | Desktop: browse and borrow on a wide screen |
| `D-Dialogs.dc.html` | Desktop: confirm and blocked dialogs |
