# Glossary

The project's agreed vocabulary. Each entry says what a thing *is*; words under _Avoid_ are rejected synonyms. No implementation details or spec here: see SPEC.md.

## Account
One organisation's private space in Safe Return; every user, item and loan belongs to exactly one account. An account is unconfirmed, with no users, until its sign-up invitation is accepted.
_Avoid_: organisation, tenant, workspace

## Platform operator
A person who runs Safe Return itself and creates accounts from a command-line tool; not a member of any account, with no page or sign-in in the app.
_Avoid_: operator (on its own), super admin, staff

## Owner
The highest role in an account, above Admin: has every admin right plus transferring ownership and deleting the account. Each account has exactly one owner.
_Avoid_: account holder

## Admin
A role that manages an account's items and users and returns loans on anyone's behalf (and, with return check, approves returns); an admin can also borrow.
_Avoid_: equipment manager, manager, administrator

## User
Any person who belongs to an account, whatever their role (owner, admin or member).
_Avoid_: member (for people in general), account user, person

## Member
The basic role: a user who can browse, borrow and return their own loans, but not manage items or users.
_Avoid_: user (as a role name), borrower (as a role name), regular user

## Invitation
An emailed, single-use link that lets someone join an existing account as an admin or a member; they become a user only when they accept it.
_Avoid_: invite (as a noun), invite link

## Sign-up invitation
An invitation the system sends when the platform operator creates an account; accepting it confirms the account and makes the recipient its owner.
_Avoid_: sign-up link, account invite

## Deactivate
To switch off a user's access: they can no longer sign in or borrow, but their loan history is kept. An admin can reactivate them.
_Avoid_: delete user, remove user, disable, suspend

## Item
One physical thing an account lends out, identified by its asset tag. "Equipment" only refers to an account's items collectively, as in "the equipment list".
_Avoid_: an equipment, asset, gear, device

## Archive
To take an item out of use: it disappears from lists and can't be borrowed, but its loan history is kept. The action is called Archive everywhere, including in the app.
_Avoid_: delete, remove, retire, remove from circulation

## Loan
One user having one item, from the moment they borrow it until the return is complete.
_Avoid_: checkout, rental, lending (as a noun)

## Borrow
To start a loan: a user takes an available item.
_Avoid_: lend, check out, take out

## Return
To hand an item back and end a loan. With return check (Extra), the loan only ends once an admin approves the return.
_Avoid_: deposit, check in, hand in

## Current loan
A loan that hasn't ended yet. In v1 every current loan is active; with return check (Extra) it can also be awaiting check. An item has at most one current loan.
_Avoid_: open loan, ongoing loan

## Active loan
A current loan where the user still has the item.
_Avoid_: outstanding loan, live loan

## Borrower
The user a loan belongs to. Any user can be a borrower, whatever their role.
_Avoid_: holder, current holder, held by, lender

## Item status
Where an item stands right now, worked out from its current loan: **Available** (no current loan), **On loan** (active loan) or **Awaiting check** (handed back, not yet approved; Extra). Archived items have no status.
_Avoid_: derived status, state, availability

## Return check
A per-item setting: when it's on, a return only ends the loan once an admin approves it. (Extra: not in v1.)
_Avoid_: return verification, inspection

## Approve (a return)
An admin accepting a returned item as back, which ends the loan. (Extra: not in v1.)
_Avoid_: confirm, verify, check off, sign off

## Returns queue
The list of returns waiting for an admin to approve them. (Extra: not in v1.)
_Avoid_: confirm queue, check queue, approval queue

## My loans
A user's own page listing their current loans, with a History tab for loans that have ended.
_Avoid_: my items, my equipment, my borrowings

## Loan history
The ended loans of a user or an item, newest first.
_Avoid_: past loans, item history

## Audit trail
The record of who did what and when: creating, editing, archiving, borrowing and returning.
_Avoid_: activity log, change log

## Due date
The day a loan must be returned by. (Extra: not in v1.)
_Avoid_: return date, return-by date, deadline

## Overdue
An active loan whose due date has passed; shown as an item status alongside On loan. (Extra: not in v1.)
_Avoid_: late, past due, expired

## Reservation
A planned loan for future dates that hasn't started yet; it becomes an active loan at pick-up. An item with a reservation starting soon has the item status **Reserved**. (Extra: not in v1.)
_Avoid_: booking, scheduled loan, booking request

## QR sticker
The physical sticker on an item; scanning it opens that item's page. Each sticker carries a QR code that stays the same even when the sticker is replaced. (Extra: not in v1.)
_Avoid_: label, tag, QR label

## Checklist
An admin-built list of questions a borrower must answer at pick-up or at return; the answers are the item's condition record. (Extra: not in v1.)
_Avoid_: question flow, flow, form, survey, inspection

## Pick-up
The moment a borrower physically takes an item and the loan becomes active, whether they borrow on the spot or collect a reservation. (Extra: not in v1.)
_Avoid_: collection, handover, checkout

## Wireframe
A layout sketch of one screen, showing its content and controls but not its final look; names and numbers in it are sample data.
_Avoid_: mockup, design, screen (for the sketch itself)
