# Relentless Retail for Claude

Skills that help Claude work with your Amazon business through the
[Relentless Retail](https://www.relentlessretail.com) connector: Seller Central (3P) and Vendor Central (1P)
accounts and their Amazon Ads profiles, in the UK, Europe and the US.

The plugin holds skills only. Your data comes from the Relentless Retail connector, which you connect
separately in Claude and sign in to with your Relentless Retail account.

## Install

In Claude Code:

```
/plugin install relentless-retail --marketplace relentless-retail/claude-plugin
```

## Skills

| Skill | Use it to |
|---|---|
| `business-review` | Review sales, traffic, advertising, top movers and profit for a period. |
| `ad-spend-review` | Find ad spend that is not selling and prepare changes you confirm. |
| `bid-advice` | Get advice on bids, bid limits, bid automation, dayparting and placements, following Relentless Retail's bidding guide. |
| `stock-and-reorder` | See what will run out, what to reorder and when, and what is already inbound. |
| `buy-box-check` | See where you are losing the Buy Box, to whom and why. |

## Requirements

- A Relentless Retail account on the Growth, Pro, Custom or Pay as you go plan with at least one Amazon
  account connected. Vendor (1P) accounts need the Pro plan.
- The Relentless Retail connector added and connected in Claude.

## Changes need your confirmation

Some skills can prepare changes such as budgets, bids, negatives or repricer rules. Every change is shown to
you first and is applied only after you confirm it. Only account admins who allowed changes when connecting
can make them.

## Support

support@relentlessretail.com · [Documentation](https://www.relentlessretail.com/amazon-mcp) ·
[Privacy policy](https://www.relentlessretail.com/legal/privacy)
