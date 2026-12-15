---
name: bid-advice
description: Advise on Amazon Ads bids, bid limits, bid automation, dayparting and placement adjustments using Relentless Retail's own bidding guide and data. Use whenever someone asks what to bid, whether to raise or lower bids, how to set bid limits or bid automation, or about top-of-search or placement multipliers.
---

# Bid advice

Use the Relentless Retail connector's tools. If they are not available, say the Relentless Retail connector
needs to be connected first.

## Steps

1. Read `references/bidding-guide.md` in this skill first. It explains how Amazon's placement multipliers and
   Relentless Retail's bid automation work together, so advice does not fight the automation.
2. Call `rr_get_context` for the account ids, ad profile ids and marketplaces.
3. Read the evidence for the campaigns in question:
   - `rr_read_advertising` with report `keyword_performance` for keyword bids;
   - `rr_read_advertising` with report `placement_performance` for placement adjustments;
   - `rr_read_advertising` with report `hour_day_profile` for dayparting;
   - `rr_read_campaign_automation` with report `suggest_bid_bounds` for bid limits under bid automation.
4. If a read answers with `status: "running"` and a `job_id`, fetch it with `rr_get_job`.

## How to answer

- Say what the data shows, then the recommendation, then what would prove it right or wrong.
- Quote figures exactly as the reads give them.
- When a campaign is on bid automation, advise on its limits and targets, not on hand-set bids that the
  automation will replace.

## Making a change

- Only when the person asks. `rr_read_campaign_automation` with report `suggest_bid_bounds` returns the arguments for
  `rr_campaign_automation_set_bid_automation`; that call returns a preview, and nothing changes until the
  person confirms it.
