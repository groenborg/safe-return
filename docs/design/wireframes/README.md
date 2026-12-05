# Wireframes — v1 (Essential)

Low-fidelity wireframes for the Essential scope in [SPEC.md](../../product/SPEC.md). Each screen is tagged with the requirement ids it covers; boxes tagged **NEW** are flows the spec does not describe yet.

- Live canvas (source of truth): https://claude.ai/artifact/M414QDe3bJsYL5TG265JKK
- Snapshot saved: 5 Dec 2026

Names, dates and counts are sample data, not requirements (see SPEC.md).

## Files

`canvas.json` lays the artboards out on the canvas. Each `.dc.html` is one artboard; they open in a browser as plain HTML, though the canvas renders them more faithfully.

| File | Shows |
| --- | --- |
| `Main.dc.html` | Sitemap and flows by role |
| `M-Auth.dc.html` | Mobile: sign in, check email, accept invitation, accept sign-up invitation, dead invitation / sign-in / sign-up links |
| `M-Borrow.dc.html` | Mobile: browse, item page, borrowed, "Just borrowed by someone else", item I'm borrowing |
| `M-Return.dc.html` | Mobile: My loans (Current, History), confirm return, Me |
| `D-Equipment.dc.html` | Desktop: equipment list |
| `D-Item.dc.html` | Desktop: item detail with current loan, loan history, audit trail |
| `D-ItemForm.dc.html` | Desktop: add / edit item with validation errors |
| `D-Users.dc.html` | Desktop: users, pending invitations, invite drawer |
| `D-User.dc.html` | Desktop: user detail, current loans, loan history, edit user |
| `D-Settings.dc.html` | Desktop: account settings, admins, owner-only actions |
| `D-Dialogs.dc.html` | Desktop: archive, mark returned, deactivate, transfer ownership, delete account |
| `D-Borrow.dc.html` | Desktop: browse and My loans on a wide screen |
