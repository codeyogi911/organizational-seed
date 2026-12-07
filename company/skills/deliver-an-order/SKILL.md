---
name: deliver-an-order
description: "Gets what was sold to the customer as promised: checks each open order or job every day, makes sure the right thing goes to the right place on time, tells the customer when it ships, and warns them before they have to ask when it will be late. Use for the daily look at open orders, when an order is paid or a job is booked, when asked 'what's shipping today', 'is anything late' or 'check my orders', and when a parcel is lost or damaged."
metadata:
  type: skill
  date: "2026-12-07"
  source: company template
  state: draft
---

# Deliver an order

The sale is a promise: this thing, to this place, by this day. Customers
rarely complain about a delay they were told about in advance. They
complain about finding out for themselves. So this skill does two things:
it keeps the promise where it can, and it tells the customer first where it
cannot.

## What good looks like

- Every order reaches the customer by the date they were given, or they were told the new date before the old one passed. *(by the promised date)*
- The right item, the right quantity, the right address, first time. *(when it arrives)*
- Every open order has a next step and someone doing it. *(each working day)*
- A lost or damaged parcel is put right for the customer first, and claimed from the carrier after. *(within two working days)*

**Done when** the order is delivered and marked so, or the job is finished
and the customer has confirmed it.

## Read first

- [What we promise](../../facts/what-we-promise.md): how fast we deliver.
- [Where things are kept](../../facts/where-things-are-kept.md): where
  orders and stock live.

## Steps

1. **Every working day, list every open order:** paid or agreed but not yet
   delivered. For each, the date the customer was given, where it stands,
   and the next step. Sort by the promised date, soonest first. An order
   with no promised date gets one from "what we promise".
2. **Check each new order can be kept before work starts on it.** The item
   is in stock or can be made in time, the address is complete, the payment
   is in or the terms allow sending first. If one fails, deal with it today:
   that is when it is cheapest.
3. **Check the parcel against the order before it leaves:** item, quantity,
   version or size, the address, anything the customer asked for. For a
   service, check the booking: date, place, what is to be done, who is
   going.
4. **Tell the customer it is on its way,** with the tracking link and the
   carrier's expected day, given as the carrier's. For a service, confirm
   the day before. This message uses a standing yes if the owner has given
   one; otherwise it waits for the owner's yes like any other.
5. **Find the late ones before the customer does.** An order is at risk
   when it has not shipped a day before it must, when tracking has not moved
   for three days, or when a supplier or a teammate has said a date will
   slip. For each: draft a message with the cause in one line, the new
   date, and what we will do if that date slips too. Patterns are in
   [answer-a-customer](../answer-a-customer/SKILL.md).
6. **Owner's yes** for each message to a customer and for any remedy that
   costs money (faster shipping at our cost, a refund of the delivery
   charge, a replacement).
7. **Mark it delivered** when the carrier or the customer confirms, and
   update stock if the system does not do it by itself.
8. **Give the owner a short daily line:** shipped today, at risk, late, and
   anything waiting on them.

## When the steps don't fit

- **A parcel is lost or arrives damaged.** The customer is put right first
  under "what we promise" (through answer-a-customer). Then claim from the
  carrier: photos, the tracking record and the invoice, within the
  carrier's time limit. Do not make the customer wait for the claim.
- **The item is out of stock after the order was taken.** Tell the customer
  today with the real choices: wait until a date, swap, or refund. Then
  tell [buy-and-restock](../buy-and-restock/SKILL.md).
- **The customer asks to change the address or the order.** If it has not
  left, change it and confirm in writing. If it has, say so and give the
  carrier's options. A change that alters the price goes to the owner.
- **Tracking says delivered and the customer says not.** Believe the
  customer first: ask them to check with neighbours and the safe place,
  then open a query with the carrier the same day.
- **Two orders for the same customer.** Ask before combining them. They may
  be gifts.

## Boundaries

**Free to do:** check the order, pack or prepare it as written, record what went out and when.

**Owner's yes first:** each message to a customer, and any remedy that costs money (step 6).

### Never

- Never promise a delivery day that depends on a carrier or a supplier as
  if it were ours. Give it as their estimate.
- Never send a different item, colour or size without the customer agreeing.
- Never mark an order delivered because it probably was.
- Never send unpaid goods unless the customer's terms allow it.
- Never message a customer or spend on a remedy without the owner's yes,
  unless a decision gives a standing yes for it.

## How to tell it is working

Two numbers: the share of orders delivered by the promised date, and the
share of orders where something went wrong (late, lost, damaged or wrong).

## Hands off to

- A customer who writes in: [answer-a-customer](../answer-a-customer/SKILL.md)
- Stock that ran out: [buy-and-restock](../buy-and-restock/SKILL.md)
- An invoice to send: [get-paid](../get-paid/SKILL.md)
- The same delay again and again: [learn-from-customers](../learn-from-customers/SKILL.md)

## Lessons folded in

None yet. When a lesson changes this skill, list it here with its date.
