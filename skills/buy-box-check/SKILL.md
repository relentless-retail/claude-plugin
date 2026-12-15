---
name: buy-box-check
description: Check where an Amazon seller is winning or losing the Buy Box, to whom and why, with the Relentless Retail connector. Use when someone asks about lost Buy Box, who is beating them on price, Buy Box percentage, or why a product stopped selling.
---

# Buy Box check

Use the Relentless Retail connector's tools. If they are not available, say the Relentless Retail connector
needs to be connected first.

## Steps

1. Call `rr_get_context` for the account ids and marketplaces.
2. Read `rr_read_buybox` with report `summary` for the period asked (default: yesterday).
3. For one product, read `rr_read_buybox` with report `asin_deep_dive`, and `rr_read_pricing` with report `buybox_diagnosis` for why.
4. For what the repricer did and why (seller accounts only), read `rr_read_buybox` with report `price_decisions`.
5. If a read answers with `status: "running"` and a `job_id`, fetch it with `rr_get_job`.

## How to answer

- Lead with the products losing the most value, then the winning seller and price for each.
- Values are in each marketplace's own currency. Keep them separate.
- Quote figures exactly as the reads give them.
- Change repricer rules only when the person asks; the tool returns a preview and nothing changes until they
  confirm it.
