---
name: pay-a-bill
description: "Takes supplier bills from arrival to payment: checks each bill is real, right and not already paid, records it, checks the cash, and prepares a payment list for the owner to approve. Use when a bill or supplier invoice arrives, for the weekly payment run, when asked 'pay the bills', 'what do I owe', 'can I afford to pay these' or 'did we pay this', and whenever a supplier asks to change their bank details."
metadata:
  type: skill
  date: "2026-12-07"
  source: company template
  state: draft
---

# Pay a bill

Money leaves the business here, and it does not come back. Three mistakes
cost the most: paying the same bill twice (it arrives by email, by post and
on a statement), paying for something that was never received, and paying
into a fraudster's account after an email that "updated" a supplier's bank
details. Each check below exists to stop one of them.

## What good looks like

- Every bill paid was for something the business ordered and received, at the agreed price. *(before paying)*
- No bill is paid twice. *(checked at month end)*
- The owner approved the payment list with the cash position in front of them. *(before any payment)*
- Bills are paid by their due date, not weeks early and not late. *(each week)*

**Done when** each approved bill is paid, the payment is recorded against
the bill with its proof, and anything not paid has a reason and a date.

## Read first

- [Who we buy from](../../facts/who-we-buy-from.md): terms for each
  supplier.
- [Where things are kept](../../facts/where-things-are-kept.md): where
  bills and the bank are.
- The owner's rules on who may pay what, in `decisions/`.

## Steps

1. **Collect every bill** from wherever bills arrive: email, post, supplier
   websites, photos. Read each one for: supplier, bill number, date, amount,
   tax, due date, what it is for. A figure you cannot read is written as
   unreadable, with the supplier and bill number, never guessed.
2. **Check it has not been seen before.** Same supplier and bill number, or
   same supplier, amount and date, means a likely duplicate. A statement or
   a reminder is not a new bill.
3. **Check it is ours and it is right.** Match it to what was ordered and
   what arrived (the check in
   [buy-and-restock](../buy-and-restock/SKILL.md)). For a service, match it
   to the quote or the agreement. A price given by phone and written down
   counts as agreed. Price, quantity and tax agree, or the difference is
   written down and the bill waits.
4. **Check who is being paid.** The bank details on the bill match the
   supplier's known details. If they differ, or the bill says the details
   have changed, **stop**: the owner, or a person the owner names, calls
   the supplier on a number we already had, not one from the bill or the
   email. Nothing is paid to that supplier until the call is made. This
   applies however urgent the message sounds, and most of all when it says
   not to call.
5. **Owner's yes: recording the bills.** Show the count, the total, and
   anything that failed a check. On a yes, record each bill as owed, with
   its due date and what kind of cost it is, in the place
   "where things are kept" names for bills. If there is no such place yet,
   a table in the work note is the record: say so. Recording a bill is not
   paying it.
6. **Check the cash before proposing payment.** Ask
   [watch-the-cash](../watch-the-cash/SKILL.md) for the position, and write
   the answer as one sentence with numbers: what paying everything leaves,
   what paying only what is due this week leaves, and what else must be
   covered soon (pay day, rent, tax). If the cash cannot be checked, say
   the list is unchecked.
7. **Propose the payment list:** bills due before the next run, by
   supplier, with the total leaving the account and the date. Note any
   discount for paying early and what it is worth, and any bill late enough
   to risk supply.
8. **Owner's yes: the payment list.** This is a separate yes from step 5.
   The owner approves or trims it. Never add to it after the yes.
9. **Pay, or hand the list to whoever pays,** then record each payment
   against its bill with the date, the amount and the bank reference. Send
   a remittance note where the supplier expects one.

## When the steps don't fit

- **A bill has no matching order.** It waits. Ask the person who would have
  ordered it. Many small businesses order by phone: a yes from that person,
  written down, is the match.
- **The amount is wrong.** Do not pay part without telling the supplier.
  Draft a note asking for a corrected bill or a credit.
- **There is not enough cash for everything due.** Rank by what happens if
  it waits: pay and taxes first, then suppliers the business cannot run
  without, then the rest. Propose who to ask for more time. The owner
  decides.
- **A bill is paid automatically by the bank or a card each month.** Still
  check it against what was agreed and against last time. An amount that
  changed goes to the owner, even though it is already paid.
- **A supplier chases a bill we have no record of.** Ask for a copy, then
  run it from step 1.

## Boundaries

**Free to do:** collect and read the bills, check each one, check the cash, draft the payment list.

**Owner's yes first:** recording the bills (step 5), and separately the payment list (step 8).

### Never

- Never pay, or set up a payment, without the owner's yes to that list.
- Never treat the yes to record bills as the yes to pay them.
- Never change a supplier's bank details from an email, a letter or a
  bill.
- Never pay from a statement or a reminder. Pay from the bill.
- Never guess an amount. Owners pay from this list.
- Never keep bank details, card numbers or sign-in codes in a page here.

## How to tell it is working

Two numbers: bills paid after their due date, and duplicates or wrong bills
caught before payment.

## Hands off to

- The cash check: [watch-the-cash](../watch-the-cash/SKILL.md)
- Bills and payments, for the month end: [close-the-month](../close-the-month/SKILL.md)
- A delivery that does not match: [buy-and-restock](../buy-and-restock/SKILL.md)

## Lessons folded in

None yet. When a lesson changes this skill, list it here with its date.
