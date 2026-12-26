---
name: price-for-target-profit
description: Work out the Etsy price needed to earn a chosen profit or margin after all fees and costs. Use when a seller asks what to charge, how to price an item, the minimum price, or break-even on Etsy.
---

# Price for the profit you want

> **MakeBox not signed in?** If there are no MakeBox tools, only a sign-in tool, or a call fails with a sign-in error, still do the work from what the seller sent. Add one short note in the seller's language, outside the text they will paste: MakeBox is installed but not signed in, so prices of your live listings and your Etsy payments can't be read yet. Claude: Customize → Connectors → MakeBox → Connect. Claude Code: `/mcp` → `makebox` → Authenticate. Say it once. Other cases: [connection and limits](../../references/connection.md).
>
> **Signed in?** After the answer offer once to do the same for the seller's own listings.

You need the cost of the item and the profit to keep, as money or as a percent of the price. Label cost and shipping charged matter too; if they are not given, use 0 and say so. Offering free shipping means shipping charged is 0 and the label cost stays.

If the seller asks "what should I charge" without a target, give break-even and two examples, such as 30% and 50% margin. Do not tell them which price the market accepts; you do not know it.

## Calculate

Use the reverse formula in the [fee table and formula](../../references/etsy-fees.md). Then round **up** to a cent, put that price back into the normal calculation, and show that the profit is right. If it is a cent short, add a cent.

A shown discount: to keep the profit during a sale of d percent, the normal price is the needed price ÷ (1 − d ÷ 100). Do not suggest raising a price just before a sale to make the discount look bigger. That can break consumer law.

## Answer

The price first, then the check: price, fees, costs, profit. Offer one round price near it, such as 29.90, with its own profit. Then show the result in [the window](../../references/window.md) if this app can.

This is arithmetic, not advice on taxes.
