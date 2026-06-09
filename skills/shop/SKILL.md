---
name: shop
description: Find and compare products across hundreds of stores with Silicon. Use whenever the user wants to buy something, find the best price, or shop for a product by description.
---

# Shop with Silicon

When the user wants to find or buy a product, use the `silicon` CLI:

1. **Find candidates** — run:
   `silicon search "<what they're looking for>" --region <UK|US>`
   (default UK). This returns matching products across retailers with prices.

2. **Compare the best match** — for the most relevant result, run:
   `silicon compare "<product name>"`
   to get the per-retailer offers and the low/high price range.

3. **Present it** — show the user the best pick: product name, **lowest price +
   which retailer**, and one or two alternatives. Always call out the cheapest
   option and any meaningful price spread.

If the user pastes a product URL, skip search and run
`silicon product <url>` for that product's full details instead.

## Notes

- Output is JSON — read the fields you need (`price`, `currency`, `retailer`,
  `price_range`, `offers`).
- If a command reports **"Not signed in"**, tell the user to run
  `silicon auth login` (a 5-second browser sign-in, no API keys).
