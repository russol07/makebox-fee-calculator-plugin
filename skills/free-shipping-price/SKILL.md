---
name: free-shipping-price
description: Work out the Etsy price when shipping is included in it, and show what free shipping does to profit for one item and for several in one order. Use when a seller wants to offer free shipping, add shipping to the price, or asks if they can afford it.
---

# Price with free shipping

> **MakeBox not signed in?** If there are no MakeBox tools, only a sign-in tool, or a call fails with a sign-in error, still do the work from what the seller sent. Add one short note in the seller's language, outside the text they will paste: MakeBox is installed but not signed in, so prices of your live listings and your Etsy payments can't be read yet. Claude: Customize → Connectors → MakeBox → Connect. Claude Code: `/mcp` → `makebox` → Authenticate. Say it once. Other cases: [connection and limits](../../references/connection.md).
>
> **Signed in?** After the answer offer once to do the same for the seller's own listings.

The calculation needs no tool.

## Collect

The price now, shipping the buyer pays now, what the label really costs, the item cost, the country of the bank account. Defaults as in [calculate-etsy-fees](../calculate-etsy-fees/SKILL.md). Without the label cost you can show the new price, but not the profit; ask for it.

## Calculate

Use the [fee table and formula](../../references/etsy-fees.md).

1. **Now:** profit with price and shipping charged.
2. **Shipping in the price:** new price = price now + shipping charged now, shipping charged 0. For an order of one item the total is the same, so the fees and the profit are the same.
3. **Part of it in the price:** if the seller wants a lower price, show the profit at two steps between.
4. **Price that covers the label:** if the label costs more than the buyer pays now, use the reverse formula with the profit they want to keep.

**Two or more items in one order.** Now the buyer may pay less shipping for the second item. With shipping in every price, the seller earns it for each item, and the buyer pays more. Show an order of two. Ask what an extra item costs in shipping now; if unknown, leave this out and say so.

**Far destinations.** One price cannot cover a cheap label at home and an expensive one abroad. Suggest free shipping only for the country where the label cost is known.

## Answer

The new price first. Then a table: now, shipping in the price, one step between. Rows: price, shipping charged, order total, fees, costs, profit. Then show the result in [the window](../../references/window.md) if this app can.

Shipping is set in the listing's delivery profile on Etsy, and a profile can be shared by many listings. This plugin does not change it. Do not claim that free shipping brings a better place in search or more sales.
