---
name: buy-and-restock
description: "Decides what to buy from suppliers and how much, from what is actually selling: works out when each item will run out, sizes the order, checks the cash, drafts the order for the owner to approve, and checks what arrives against what was ordered. Use for the weekly stock look, when asked 'what do I need to reorder', 'are we going to run out', 'draft an order for the supplier' or 'how much money is sitting in stock', and when a delivery or a supplier's bill arrives."
metadata:
  type: skill
  date: "2026-12-07"
  source: company template
  state: draft
---

# Buy and restock

Stock is cash sitting on a shelf. Too little and sales stop; too much and
the money that should pay the bills is tied up in boxes. Both mistakes come
from ordering by feel. This skill orders from the numbers: how fast each
item sells, how long the supplier takes, and what is already on its way.

## What good looks like

- No item that sells every week runs out. *(checked weekly)*
- Every order to a supplier was approved by the owner with its total cost and its effect on cash in front of them. *(before it is sent)*
- What arrived matches what was ordered and what was billed, or the difference is raised with the supplier within two working days. *(on arrival)*
- Money tied up in stock that has not sold for 90 days goes down. *(each quarter)*

**Done when** the order is sent and recorded, or the delivery is checked in
and stock is updated.

## Read first

- [Who we buy from](../../facts/who-we-buy-from.md): days to arrive,
  smallest order, how we pay.
- [What we sell](../../facts/what-we-sell.md): what each item costs.
- [Where things are kept](../../facts/where-things-are-kept.md): where
  sales and stock are recorded.

## Steps

1. **For each item, get four numbers:** units sold in the last 4 weeks and
   the last 13 weeks; units on hand; units already ordered and not yet
   arrived; days the supplier takes. Work through
   [references/how-much-to-order.md](references/how-much-to-order.md) for
   the sums and a worked example.
2. **Correct the sales rate for days out of stock.** An item that was
   unavailable for two of the four weeks did not sell slowly: it sold for
   two weeks. Divide by the days it was on sale.
3. **Work out when each item runs out,** and compare with how long a new
   order takes to arrive. Anything that runs out before a new order could
   land, plus a safety margin, is on the buy list.
4. **Size each line:** enough to cover the supplier's lead time plus the
   time until the next order, minus what is on hand and what is already
   coming, rounded up to the supplier's pack size and smallest order.
5. **List the slow movers separately:** items with stock and no sales in 90
   days, with the money tied up in each. They are never reordered. Propose
   what to do with them (a bundle, a lower price through
   [set-a-price](../set-a-price/SKILL.md), a return to the supplier).
6. **Check the cash.** Total the order, say when it must be paid, and ask
   [watch-the-cash](../watch-the-cash/SKILL.md) what that does to the lowest
   point in the weeks ahead.
7. **Owner's yes: the buy list.** Show each line with its rate of sale,
   days of cover, quantity and cost, the total, and the cash effect. The
   owner approves, trims or changes it.
8. **Owner's yes: sending the order.** This is a second, separate yes.
   Agreeing what to buy is not yet committing the money. State the
   supplier, the lines, the total and the payment terms. Then send it, and
   record the order where orders to suppliers are kept, with the expected
   arrival date.
9. **When it arrives, check three things against each other:** what was
   ordered, what was delivered (count it), and what the supplier billed.
   Record any shortage, damage or price difference and draft a note to the
   supplier. Update stock. Pass the bill to
   [pay-a-bill](../pay-a-bill/SKILL.md) with the result of the check.

## When the steps don't fit

- **An item has less than four weeks of sales history.** Say so by name. Do
  not invent a rate. Propose a small first order and a date to look again.
- **Sales are seasonal or a promotion is coming.** Use the same weeks last
  year if there are records, and ask the owner about anything planned.
- **The supplier's smallest order is far more than is needed.** Show the
  money and the months of stock it buys, and let the owner decide.
- **A supplier raises a price.** The order waits. Send the new cost to
  set-a-price before buying at it.
- **The supplier is late.** Ask for a firm date in writing, then tell
  [deliver-an-order](../deliver-an-order/SKILL.md) which customer orders
  are affected.

## Boundaries

**Free to do:** count stock, work out what to order and how much, draft the order, check a delivery against the order.

**Owner's yes first:** the buy list (step 7), and separately sending the order to a supplier (step 8). Paying is not done here; it is pay-a-bill.

### Never

- Never send an order to a supplier without the owner's yes.
- Never treat the yes to the buy list as the yes to send.
- Never reorder an item that has not sold.
- Never size an order without subtracting what is already on its way.
- Never invent a rate of sale, a lead time or a stock count. An item that is
  not counted is unknown, not zero.
- Never pay here. Paying is pay-a-bill.

## How to tell it is working

Two numbers: days in the month that a regular seller was out of stock, and
money tied up in stock older than 90 days.

## Hands off to

- The supplier's bill: [pay-a-bill](../pay-a-bill/SKILL.md)
- The cash effect: [watch-the-cash](../watch-the-cash/SKILL.md)
- Customer orders waiting on stock: [deliver-an-order](../deliver-an-order/SKILL.md)
- A changed cost: [set-a-price](../set-a-price/SKILL.md)

## Lessons folded in

None yet. When a lesson changes this skill, list it here with its date.
