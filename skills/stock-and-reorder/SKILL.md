---
name: stock-and-reorder
description: Check Amazon stock cover, reorder dates and inbound shipments with the Relentless Retail connector. Use when someone asks what will run out of stock, what to reorder and when, how many days of cover they have, or where their FBA inbound shipments are.
---

# Stock and reorder check

Use the Relentless Retail connector's tools. If they are not available, say the Relentless Retail connector
needs to be connected first.

## Steps

1. Call `rr_get_context` for the account ids and marketplaces.
2. Read `rr_read_inventory` with report `forecast_rows` for the products and marketplaces asked about. It gives each
   product's urgency, reorder-by date, days overdue and suggested reorder quantity.
3. For stock already on its way, read `rr_read_inventory` with report `inbound_shipments`.
4. For a per-country view, read `rr_read_inventory` with report `country_summary`.
5. If a read answers with `status: "running"` and a `job_id`, fetch it with `rr_get_job`.

## How to answer

- List the most urgent products first: product title with ASIN or SKU, urgency, reorder-by date and the
  suggested quantity, exactly as the read gives them.
- Say when stock is already inbound and when it is expected.
- Do not work out quantities yourself; the suggested quantity already allows for planned promotions.
- If `rr_show_card` is listed, call it once after your last read with the card ids that best fit the answer.
