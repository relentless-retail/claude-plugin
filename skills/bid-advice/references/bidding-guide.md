Bidding guide: placement multipliers and bid automation

Placement multipliers (Amazon)
- A keyword or target has a base bid. A campaign can add a percentage on top of it for where the ad shows. Sponsored Products: top of search (the first row of the first results page), rest of search, product pages and Amazon Business, each 0% to +900%, so +900% means ten times the base bid in that placement. Sponsored Brands has its own placement list and an option that lets Amazon set the adjustments itself.
- The adjustment only applies in its own placement: with +900% on top of search and 0% elsewhere, the same keyword bids ten times as much at the top of search as it does in rest of search and on product pages.
- Adjustments multiply, they never add: a placement adjustment and an audience adjustment on the same campaign stack on top of each other. Amazon's dynamic bidding setting (down only, or up and down) can move the bid further in real time.
- Sponsored Display works differently: bids are set per target, and these placement and audience adjustments do not apply to it here.

How the bid automation works with them
- The bid automation sets the base bids of the keywords and targets. It reads the campaign's placement and audience adjustments and allows for them; it never changes them on its own. They change only when the user changes them: in the campaign's settings, or by ticking a placement under placement focus in the bid automation settings, which sets the ticked placements to +900% and the others to 0% and has the automation judge keywords on that placement's results.
- The min bid and max bid are limits on the effective bid (the base bid with the adjustments applied), measured in the campaign's highest-adjusted placement, and including the audience adjustment unless "Cap audiences at max bid" is off. So a high adjustment shrinks the room for base bids: with +900% on top of search, base bids can only go up to a tenth of the max bid. The base bid never goes below Amazon's minimum for the marketplace.
- Target Mode (formerly Advanced Mode), switched on per keyword, works to win and hold a chosen position (a top-of-search slot, a rest-of-search position, a product-page position or an organic rank) by moving that keyword's base bid, allowing for the placement adjustment. It never changes adjustments. The normal automation leaves those keywords to it, and its guard-rail override can let them bid past the campaign's max bid.

Reading a campaign with a high top-of-search adjustment
- Small base bids are not cheap bids: at +900% each one is ten times bigger at the top of search. Compare bids and costs per click in effective terms, never base bids against cost per click.
- Much of the spend then tends to go to top of search, and the other placements get only the base bid, so they can see little traffic; a placement read shows the actual split.
- Headroom for more volume is about the effective ceiling against what clicks cost where they are bought, not about the base bids.
- Raising base bids raises the top-of-search price ten times as fast. To win more volume elsewhere, suggest lowering the top-of-search adjustment and raising base bids. When top of search sells well within the target, the limit on volume there is the max bid. When it costs more per sale than the other placements, suggest lowering the adjustment.
- Whether a placement performs is a placement question: answer it from the placement read (data source advertising.placement_performance; on MCP rr_read_advertising with report placement_performance) or a placement breakdown. Sponsored Products placement figures there come from the live stream only. Never infer placement performance from campaign or keyword totals.
- Sales count purchases within an attribution window after the ad click. Each advertising read states it per ad type (attribution_window_days): quote it, never assume another, and say the latest days can still rise until it has passed.

Breathing room: why suggested limits leave space
- Limits give the bid automation room to work in both directions, so they are never set at exactly what the campaign achieves today. The gap is deliberate; never present it as slack to tighten.
- The ROAS or ACOS limit is a guard rail, not a target. A keyword's results swing from week to week, and a line drawn at today's average would cut good keywords on an ordinary bad week. The suggestion leaves a margin beyond today's results and tightens a limit only when there is wasted spend to cut.
- The min bid is how low the automation can go. It stays low, so a keyword that keeps missing can be bid down to almost nothing, like a negative without removing it.
- The max bid is how high it can go. A cost per click is only an average: the same keyword is bought at a range of prices through the day, across placements and from week to week. Room above the usual price lets a keyword that sells win more of its auctions.
- That room is what lets the automation explore: try keywords, back the ones that sell, starve the ones that don't. Say this plainly when you explain suggested limits.

Sponsored Brands and Display: multi-touch targets
- Last click undercounts Sponsored Brands and Display, which often open a shopper's path that a Sponsored Products click closes. An SB or SD campaign may run below its last-click target only when the upper-funnel assessment allows it (automation_upper_funnel_assessment; on MCP rr_read_campaign_automation with report upper_funnel_assessment). Call it before any SB or SD target, guard rail, bid limit or backup target; the bid limits suggestion already includes it.
- It allows relief only when AMC credits the campaign more on first touch than on last click, the campaign works with Sponsored Products on the same products (shared keywords, ASINs or a remarketing audience, judged by SB format and SD targeting type), and it and those campaigns still meet the target together. Without AMC the relief is small. Quote its lenses, crossing and relief as given; never relax an SB or SD target yourself.

What you must not do
- Never describe or guess how the bid automation decides (its inputs, formulas, weights, thresholds or timing); describe what it controls and what the user can set.
- Never work out bids, limits or ceilings yourself. For limits, use the bid limits suggestion and quote its figures as given: its max bid is already the effective ceiling, and it gives the base bid ceiling that follows. When you can see keywords bidding above that base ceiling, say these limits would lower their bids.
- Never present the max bid as a target, never add adjustments together, and never promise an outcome from a change.
