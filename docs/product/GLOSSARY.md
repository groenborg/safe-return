# Glossary

The project's agreed vocabulary. Each entry says what a thing *is*; words under _Avoid_ are rejected synonyms. No implementation details or rules here: see PRODUCT.md.

## Account
One organisation's private space in Shelfed; every user, item and loan belongs to exactly one account. An account is unconfirmed, with no users, until its sign-up invitation is accepted.
_Avoid_: organisation, tenant, workspace

## Platform operator
A person who runs Shelfed itself and creates accounts from a command-line tool; not a member of any account, with no page or sign-in in the app.
_Avoid_: operator (on its own), super admin, staff

## Owner
The highest role in an account, above Admin: has every admin right plus transferring ownership and deleting the account. Each account has exactly one owner.
_Avoid_: account holder

## Admin
A role that manages an account's items and users, approves or rejects loan requests and approves returns; an admin can also borrow.
_Avoid_: equipment manager, manager, administrator

## User
Any person who belongs to an account, whatever their role (owner, admin or member).
_Avoid_: member (for people in general), account user, person

## Member
The basic role: a user who can browse, reserve, send loan requests and return their own loans, but not manage items or users or approve anything.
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
To take an item out of use: it disappears from lists and can't be borrowed, but its loan history is kept, and an admin can unarchive it. The action is called Archive everywhere, including in the app.
_Avoid_: delete, remove, retire, remove from circulation

## Loan
One user having one item, from the moment their loan request or pass-on request is approved until an admin approves the return, or until the user passes it on. Every loan has a due date.
_Avoid_: checkout, rental, lending (as a noun)

## Loan request
A user's request, sent from the app, to borrow one or more free items for themselves until a due date, either now or when collecting a reservation. An admin approves or rejects it as a whole; while it waits it holds no items.
_Avoid_: borrow request, checkout request, order, application

## Pass-on request
A request for items someone else has on loan, sent to that person (the keeper) instead of the admins. If the keeper approves, their loan ends as passed on and the requester's loan starts.
_Avoid_: transfer request, hand-over request

## Pass on
To hand an item on loan straight to the next borrower, with the keeper's approval, without returning it to the admins.
_Avoid_: hand over, transfer, lend on

## Keeper
The borrower of an item's active loan, seen from someone who wants it passed on; the keeper approves or rejects pass-on requests.
_Avoid_: holder, current holder, owner

## Borrow
To start a loan: an admin approves a user's loan request for available items. Users can't borrow without an admin.
_Avoid_: lend, check out, take out

## Return
To hand an item back and end a loan. The loan ends only once an admin approves the return.
_Avoid_: deposit, check in, hand in

## Current loan
A loan that hasn't ended yet: active or awaiting check. An item has at most one current loan.
_Avoid_: open loan, ongoing loan

## Active loan
A current loan where the user still has the item.
_Avoid_: outstanding loan, live loan

## Borrower
The user a loan belongs to. Any user can be a borrower, whatever their role.
_Avoid_: holder, current holder, held by, lender

## Item status
Where an item stands right now, worked out from its current loan and reservations: **Available**, **Reserved** (a reservation has started and not been collected), **On loan**, **Overdue** (on loan past its due date) or **Awaiting check** (handed back, return not yet approved). Archived items have no status.
_Avoid_: derived status, state, availability

## Approve
An admin accepting a loan request, which starts its loans, or accepting a returned item as back, which ends the loan; or a keeper accepting a pass-on request.
_Avoid_: confirm, check off, sign off

## Reject
An admin turning down a loan request, optionally with a reason; no loans are created.
_Avoid_: decline, deny, refuse

## Receipt
What a borrower gets when their loans start: the items, due date, who approved or created the loan and where to return each item; shown in the app and emailed.
_Avoid_: confirmation, ticket, loan slip

## Requests queue
The list of loan requests waiting for an admin to approve or reject them.
_Avoid_: approval queue, inbox, pending list

## Returns queue
The list of returns waiting for an admin to approve them.
_Avoid_: confirm queue, check queue, approval queue

## My loans
A user's own page listing their current loans, pending loan requests and reservations, the pass-on requests waiting for them as keeper, and a History tab for loans that have ended.
_Avoid_: my items, my equipment, my borrowings

## Loan history
The ended loans of a user or an item, newest first.
_Avoid_: past loans, item history

## Audit trail
The record of who did what and when: creating, editing and archiving items, and every loan request, approval, rejection, reservation, pick-up and return.
_Avoid_: activity log, change log

## Due date
The date and time a loan must be returned by. Every loan has one, no later than the item's max loan period allows and before the item's next reservation.
_Avoid_: return date, return-by date, deadline

## Overdue
An active loan whose due date has passed; shown as an item status instead of On loan.
_Avoid_: late, past due, expired

## Reservation
A user's claim on one or more items for a future period, made in the app without approval. It does not stop others borrowing the items (that is only flagged) unless the account makes reservations blocking. Its pick-up audience says who may collect it. It is collected at pick-up by a loan request, and expires if none is sent within its 2-hour window, which runs from its start or, when items were still on loan then, from when the last of them is back. An item whose reservation has started has the item status **Reserved**.
_Avoid_: booking, scheduled loan, booking request

## Pick-up audience
Who may collect a reservation: **private** (only the reserver, the default), **targeted** (the reserver and the people whose emails they listed) or **open** (anyone in the account, who confirms the reservation was made for them).
_Avoid_: visibility, sharing, access list

## Blocking reservations
An account setting, off by default: when on, nobody else can borrow an item whose reservation has started, and due dates stop before others' reservations.
_Avoid_: exclusive reservation, hard reservation

## QR sticker
The physical sticker on an item; scanning it opens that item's page. Each sticker carries a QR code that stays the same even when the sticker is replaced.
_Avoid_: label, tag, QR label

## Checklist
An admin-built list of questions a borrower must answer at pick-up or at return; the answers are the item's condition record. (Extra: not in v1.)
_Avoid_: question flow, flow, form, survey, inspection

## Pick-up
The moment a borrower collects reserved items: sending the loan request that collects a reservation.
_Avoid_: collection, handover, checkout

## Context card
One use case of the product, written down in DCI style: its goal, who starts it, its parts, a sequence diagram of the interaction, its variations and its own rules. The cards together describe what the product does.
_Avoid_: user story, feature spec, requirement

## Part
The part a user or thing plays in one context card, such as Approver, Borrower or RequestedItems. Not the same as an account role: an Approver is played by any admin or the owner.
_Avoid_: role (for a part), actor

## Wireframe
A layout sketch of one screen, showing its content and controls but not its final look; names and numbers in it are sample data.
_Avoid_: mockup, design, screen (for the sketch itself)

## High-fidelity mockup
A picture of one screen as it will look in the app: final layout, colours, type and components, built from its wireframe; names and numbers in it are sample data.
_Avoid_: mockup (on its own), hi-fi, high-fidelity design, comp, visual design
