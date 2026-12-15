---
name: ad-spend-review
description: Find wasted Amazon Ads spend with the Relentless Retail connector - campaigns, keywords and search terms that spend without selling - and prepare changes the person confirms. Use when someone asks where their Amazon ad spend is wasted, which campaigns or keywords spend without sales, how to cut ACOS, or what to negate or harvest.
---

# Amazon ad spend review

Use the Relentless Retail connector's tools. If they are not available, say the Relentless Retail connector
needs to be connected first.

## Steps

1. Call `rr_get_context`. Use only its account ids, ad profile ids and marketplace codes. Check whether this
   person may make changes before offering any.
2. Rank campaigns with `rr_read_advertising` with report `campaign_efficiency` for the period asked (default: month to date).
3. For the campaigns that stand out, read `rr_read_advertising` with report `keyword_performance` and
   `rr_read_advertising` with report `search_term_opportunities`.
4. For negatives and harvesting, read `rr_read_search_term_harvest` with report `read_recommendations`.
5. Before suggesting any bid, bid limit, bid automation or placement change, follow the `bid-advice` skill.
6. If a read answers with `status: "running"` and a `job_id`, fetch it with `rr_get_job`.

## How to answer

- Show the biggest wasters first: spend, clicks, orders and ACOS or ROAS as the reads give them.
- Quote figures exactly. Keep each currency separate.
- Suggest changes as a short list, each with its reason from the data.

## Making a change

- Only when the person asks for it. Use the matching connector tool (for example
  `rr_campaign_edits_apply_changes`, `rr_campaign_automation_set_base_budget` or
  `rr_search_term_harvest_apply_decisions`).
- The tool returns a preview. Show it, including any credit cost. The change applies only after the person
  confirms it in their AI app; never tell them it has been applied before the result says so.
- If changes are not allowed for this person or account, explain that an account admin can allow them when
  connecting.
