---
name: product-lookup
description: Look up a product from its URL with Silicon — title, price, availability, identifiers (GTIN/MPN), images, specs. Use when the user pastes or references a product page link.
---

# Look up a product with Silicon

When the user pastes a product page URL (or asks about a specific product page),
run:

`silicon product <url>`

It returns the product's details — title, brand, price + currency,
availability/stock, description, rating, images, identifiers (GTIN, MPN, SKU),
features, specifications, and variants (whatever the retailer publishes).

Summarise the useful fields for the user: title, price + currency, in stock or
not, and any identifiers or key specs they asked about. The full JSON is
available if they want a specific field.

If the URL's store isn't supported the command returns an error — tell the user
and offer to `silicon search` for the product instead.

If a command reports **"Not signed in"**, ask the user to run
`silicon auth login`.
