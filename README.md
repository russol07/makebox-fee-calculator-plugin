# Product Pricing for Etsy

Set a price that leaves you the profit you want, after every Etsy fee.

## Start

1. Install the plugin and connect MakeBox: in Claude open Customize, Connectors, MakeBox, Connect. In Claude Code use `/mcp`, choose `makebox`, then Authenticate.
2. Create or open your MakeBox account and connect your Etsy shop.
3. See what each plan includes and choose one, or stay on the free allowance.
4. Ask Claude to price a product or one of your listings.

## What you can do

- **Calculate fees.** Every Etsy fee on one line each, for nine countries.
- **Find your price.** Start with the profit you want and get the price to set.
- **Check an Offsite Ads order.** See the profit with and without the ad fee.
- **Include shipping in the price.** See the new price and what free shipping leaves you.
- **Explain a bill.** Your Etsy statement, added up by type of fee.

## Try it

- "How much does Etsy take from a 30 dollar sale with 5 dollars shipping?"
- "What price do I need to make 15 dollars profit on Etsy in the UK?"
- "Is this order still profitable with the 15% Offsite Ads fee?"
- "I want to offer free shipping. What should the price be?"

## The window in the chat

Type price, shipping and costs, choose your country and see every fee, your profit and the price you would need. It appears where the app can show an artifact or an inline visual; elsewhere you get a normal table or list. The window itself changes nothing. Its button hands your choice back to the chat.

## What it changes

Nothing. It only calculates.

The plugin connects to the MakeBox server at `https://mcp.makebox.ai/mcp`. That server also has tools this plugin does not use, such as deleting listings, changing shop settings, working with orders and using your MakeBox AI allowance. Claude can use them only if you ask for that work.

## What you need

A MakeBox account with your Etsy shop connected, so Claude can use the prices of your listings and your Etsy payments. Prices you type in the chat work before you connect. MakeBox has a free allowance and paid plans. Your account page shows your plan and limits: https://app.makebox.ai/account

This plugin is part of the MakeBox app and uses the same account as the other MakeBox plugins. Choose this one for the price of a product. To check a discount across many listings, use Sale & Profit Check for Etsy. MakeBox for Etsy covers the whole shop, including orders.

## Data

Claude sends MakeBox the request it needs: nothing for a calculation, a listing ID if you ask it to read a price, and the dates if you ask it to read your payment account. MakeBox reads and updates Etsy with the permission you gave when you connected your shop. When it reads or updates a listing from your connected shop, it also keeps a copy in your MakeBox account. The plugin contains no scripts that run on your computer, no hooks and no keys. The window is one HTML page with no outside requests. See the [privacy policy](https://makebox.ai/privacy) and [terms](https://makebox.ai/terms).

## Good to know

The rates come from Etsy Help and were read on December 24, 2026. Etsy can change them, and VAT on fees depends on your tax status. Your Etsy statement decides. This is not tax or financial advice.

Help: https://makebox.ai/contact

The term 'Etsy' is a trademark of Etsy, Inc. This application uses the Etsy API but is not endorsed or certified by Etsy, Inc.
