---
name: business-review
description: Review how an Amazon business did over a period with the Relentless Retail connector - sales, traffic, advertising, the products that moved most and profit. Use when someone asks how their Amazon sales, a marketplace or the account did last week, last month or year to date, or wants a weekly or monthly business review.
---

# Amazon business review

Use the Relentless Retail connector's tools. If they are not available, say the Relentless Retail connector
needs to be connected first.

## Steps

1. Call `rr_get_context`. Use only the account ids and marketplace codes it returns. Note any reads listed
   in `reads_not_on_plan`, and say so if the person asks for one of them rather than guessing the figures.
2. Read the headline with `rr_read_sales` with report `summary` for the period asked. When no period is given, use the last
   complete week compared with the week before.
3. Read what moved with `rr_read_sales` with report `product_movers` for the same windows.
4. Read advertising with `rr_read_advertising` with report `account_summary` for the same windows.
5. Only if the person asks about profit or margin, read `rr_read_finance` with report `pnl_summary`.
6. If a read answers with `status: "running"` and a `job_id`, fetch it with `rr_get_job`.

## How to answer

- Lead with the one or two changes that matter most, then the supporting figures.
- Quote figures exactly as the reads give them. Do not add, average or recompute them.
- Keep each currency separate. Combine currencies only when the read gives a converted figure, and name the
  rate and date it states.
- Say when a figure is labelled as an estimate or projection.
- Name each product by its title with its ASIN or SKU.
- If `rr_show_card` is listed, call it once after your last read with the card ids that best fit the answer.
- End with at most three suggested next steps. Do not make any change unless the person asks for it.
