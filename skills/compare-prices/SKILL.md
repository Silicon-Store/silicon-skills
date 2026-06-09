---
name: compare-prices
description: Compare a specific product's price across retailers with Silicon. Use when the user names a product and wants the cheapest price or a price comparison.
---

# Compare prices with Silicon

When the user names a specific product and wants the best price, run:

`silicon compare "<product name>" --region <UK|US>`

The result includes:
- `offers` — each retailer's price, currency, stock, and URL.
- `price_range` — `low`, `high`, `currency`, and how many retailers were found.

Present it as: the **cheapest price + retailer** first, the price range
(low–high), and a short list of the other offers. Note anything out of stock.

If the user gives a product URL instead of a name, run
`silicon product <url>` to read its details, then compare by its title.

If a command reports **"Not signed in"**, ask the user to run
`silicon auth login`.
