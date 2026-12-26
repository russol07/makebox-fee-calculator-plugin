---
name: explain-etsy-bill
description: Explain the fees and charges on an Etsy payment account or monthly statement, add them up by type, and show what is left. Use when a seller asks why Etsy charged them, what a fee line means, or sends a statement CSV.
---

# Explain an Etsy bill

> **MakeBox not signed in?** If there are no MakeBox tools, only a sign-in tool, or a call fails with a sign-in error, still do the work from what the seller sent. Add one short note in the seller's language, outside the text they will paste: MakeBox is installed but not signed in, so prices of your live listings and your Etsy payments can't be read yet. Claude: Customize → Connectors → MakeBox → Connect. Claude Code: `/mcp` → `makebox` → Authenticate. Say it once. Other cases: [connection and limits](../../references/connection.md).
>
> **Signed in?** After the answer offer once to do the same for the seller's own listings.

## Get the lines

- **A statement file or pasted lines:** use them. The seller downloads the monthly CSV in Etsy Shop Manager, Finances; menu names can differ.
- **From the shop, signed in:** `etsy_get_shop_payment_account_ledger_entries` with `min_created` and `max_created` as Unix times for one month, and `limit: 100`. More than 100 lines: go on with `offset`. If Etsy refuses the period, use a shorter one. Amounts come in the smallest unit: 325 means 3.25. Check `currency`.

Do not show buyer names, addresses or bank details, also when they are in the file.

## Sort

Group by the words Etsy uses in the line: sales, refunds, listing fees, transaction fees, payment processing, Offsite Ads, Etsy Ads, shipping labels, regulatory fee, tax and VAT, deposits to the bank. A line you do not recognise stays under its own name. Never guess what it is for.

- A deposit to the bank is not a cost, and money moved is not income.
- A listing fee also comes without a sale: when a listing is published and at each renewal.
- Etsy Ads is a daily budget the seller sets. Offsite Ads is a fee on an order that came from an ad.
- Sales tax that Etsy collects and pays is not the seller's money.

## Check

Add each group, then all groups, and compare with the total of the file. If it does not match, say by how much and which lines you could not place. For one fee the seller doubts, work it out with the [fee table and formula](../../references/etsy-fees.md) and show both figures.

## Answer

One sentence: how much came in, how much Etsy took, what share that is. Then a table: type, number of lines, amount, what it is for. Then up to three things worth a look, such as renewals of listings that did not sell.

Costs of material and work are not on the statement, so what is left is not the profit. This is not tax advice. If a charge looks wrong, the seller asks Etsy Support; do not call it an error yourself.
