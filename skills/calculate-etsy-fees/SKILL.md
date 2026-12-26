---
name: calculate-etsy-fees
description: "Calculate all Etsy fees and the profit for an order by country: listing, transaction, payment processing, regulatory and Offsite Ads. Use when a seller asks what Etsy takes, how much they keep, or wants a fee or profit calculation for a price."
---

# Calculate Etsy fees

> **MakeBox not signed in?** If there are no MakeBox tools, only a sign-in tool, or a call fails with a sign-in error, still do the work from what the seller sent. Add one short note in the seller's language, outside the text they will paste: MakeBox is installed but not signed in, so prices of your live listings and your Etsy payments can't be read yet. Claude: Customize → Connectors → MakeBox → Connect. Claude Code: `/mcp` → `makebox` → Authenticate. Say it once. Other cases: [connection and limits](../../references/connection.md).
>
> **Signed in?** After the answer offer once to do the same for the seller's own listings.

The calculation needs no tool. When the seller names a listing and MakeBox is signed in, take its price from the shop.

## Take what is given

You need the item price. Everything else has a default that you name in the answer:

| Input | If not given |
|---|---|
| Country of the seller's bank account | United States when prices are in dollars and nothing points elsewhere; otherwise ask |
| Quantity | 1 |
| Shipping charged to the buyer | 0 |
| Discount | none |
| Item cost and label cost | leave out, and show what is left before costs |
| Sales tax or VAT on the order | 0 |
| Offsite Ads | not included |

Do the calculation first and ask at most one question after it.

## Calculate

Use the [fee table and formula](../../references/etsy-fees.md). Work step by step, round each fee to cents, and check the sum once. Never take a rate from memory: if the country is not in the table, say so and ask for the processing rate from their Etsy payment settings.

## Answer

First sentence: what Etsy takes and what is left. Then a table with one line per fee: what it is, how it is worked out, amount. Then profit and margin if costs are known. Then show the result in [the window](../../references/window.md) if this app can.

Say once that the rates were read on December 24, 2026 and that the Etsy statement can differ by a cent. For a question about one fee only, answer it in two sentences without a table.
