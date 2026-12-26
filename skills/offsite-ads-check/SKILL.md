---
name: offsite-ads-check
description: Show what the Etsy Offsite Ads fee does to the profit of an order and explain the 12% and 15% rates. Use when a seller asks about Offsite Ads fees, opting out, or why a fee on an order is so high.
---

# Offsite Ads check

> **MakeBox not signed in?** If there are no MakeBox tools, only a sign-in tool, or a call fails with a sign-in error, still do the work from what the seller sent. Add one short note in the seller's language, outside the text they will paste: MakeBox is installed but not signed in, so prices of your live listings and your Etsy payments can't be read yet. Claude: Customize → Connectors → MakeBox → Connect. Claude Code: `/mcp` → `makebox` → Authenticate. Say it once. Other cases: [connection and limits](../../references/connection.md).
>
> **Signed in?** After the answer offer once to do the same for the seller's own listings.

## The rule

- The fee is charged only when a buyer clicked an Offsite Ad and ordered from the shop within 30 days.
- 15% for a shop under 10,000 US dollars in 365 days. Such a shop can turn Offsite Ads off.
- 12% for a shop that reached 10,000 US dollars in 365 days. It cannot turn them off after that.
- At most 100 US dollars for one order.
- It comes on top of the other fees.

Source: [Etsy Help](https://help.etsy.com/hc/en-us/articles/360000338367).

## Calculate

Do the normal calculation with the [fee table and formula](../../references/etsy-fees.md) twice: without and with the ad fee. If you do not know the shop's rate, use 15% and show the 12% result too.

Then give the price at which an order from an ad still breaks even.

## Answer

Two columns: normal order, order from an ad. One sentence on the difference in money. Then show the result in [the window](../../references/window.md) if this app can.

Whether to stay in is the seller's choice. Give the figures for both sides: the profit that remains from an ad order, and that without the ad this order might not have come. Do not claim to know which. The switch is in Shop Manager, Settings, Offsite Ads; menu names can differ.
