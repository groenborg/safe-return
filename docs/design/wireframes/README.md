# Wireframes — v1

Low-fidelity wireframes for the v1 scope in [PRODUCT.md](../../product/PRODUCT.md). Each screen is tagged with the context cards (`C01`–`C24`) and the rules that hold everywhere (`R1`, `R2`, `R5`, `R13`, `R21`) it covers. Boxes tagged **NEW** are not in PRODUCT.md yet; **OPEN** marks one of its open questions. The sign-in screens (`M-Auth`) are unchanged and still carry the old SPEC.md ids.

- Live canvas (source of truth): https://claude.ai/artifact/PPa7AJqp52yPV18Gkdxtjt
- Snapshot saved: 6 Dec 2026

Names, dates and counts are sample data, not requirements.

## Files

`canvas.json` lays the artboards out on the canvas. Each `.dc.html` is one artboard; they open in a browser as plain HTML, though the canvas renders them more faithfully.

| File | Shows |
| --- | --- |
| `Main.dc.html` | Sitemap and flows by role |
| `M-Auth.dc.html` | Mobile: sign in, check email, accept invitation, accept sign-up invitation, dead links |
| `M-Borrow.dc.html` | Mobile: borrow now — scan, overview, due date, request sent, receipt, rejected |
| `M-Reserve.dc.html` | Mobile: reserve and collect — item page with availability, pick dates, reserved, collect, item not back yet |
| `M-Return.dc.html` | Mobile: My loans, verify at pick-up, hand back, awaiting admin check, history, Me |
| `D-Requests.dc.html` | Desktop: requests queue (approve or reject) |
| `D-Returns.dc.html` | Desktop: returns queue (approve returns) |
| `D-Equipment.dc.html` | Desktop: equipment list |
| `D-Item.dc.html` | Desktop: item detail with availability, current loan, reservations, QR sticker, loan history, audit trail |
| `D-ItemForm.dc.html` | Desktop: add / edit item with validation errors |
| `D-Stickers.dc.html` | Desktop: QR stickers (print or PDF) |
| `D-NewLoan.dc.html` | Desktop: new loan for a user |
| `D-Calendar.dc.html` | Desktop: admin timeline calendar |
| `D-Users.dc.html` | Desktop: users, pending invitations, invite drawer |
| `D-User.dc.html` | Desktop: user detail, current loans, requests and reservations, loan history, edit user |
| `D-Settings.dc.html` | Desktop: account settings, admins, owner-only actions |
| `D-Borrow.dc.html` | Desktop: browse and loan request on a wide screen |
| `D-Dialogs.dc.html` | Desktop: confirm and blocked dialogs |
