The **Quotas** tab is the heart of Quotacat. Every card shows how much you've used, when it resets, and where you're heading.

## What each card shows

| Card | Limit | Resets |
|---|---|---|
| **REST API** | Usually 5,000 requests per hour | Hourly, on GitHub's rolling window |
| **GraphQL API** | Usually 5,000 points per hour | Hourly |
| **Search API** | Usually 30 requests per minute | Every minute |
| **Actions Minutes** | Your plan's included minutes | The 1st of each month (UTC) |
| **Copilot AI Credits** | Your Copilot plan's included credits | The 1st of each month (UTC) |

Rate limits come from GitHub's `/rate_limit` endpoint, which doesn't count against your rate limit itself, so frequent refreshes are free. For the monthly cards, see [Actions Minutes and Budgets](Actions-Minutes-and-Budgets) and [Copilot AI Credits](Copilot-AI-Credits).

## Reading a card

```
⇆ REST API                                   62%
[████████████████████|░░░░░░░░░░]
3120 / 5000 requests                Resets in 22m
Pressing · projected 99% by reset
```

- **Percentage and color.** Green under 60%, orange under 85%, and red at 85% or more.
- **Bar.** How much of the limit you've used.
- **Time marker** (the thin vertical tick). How far through the reset window you are. If the bar is ahead of the tick, you're using the limit faster than the clock.
- **Resets in…** Hover over it to see the exact reset time.
- **Pace line.** Your usage projected to the end of the window at your current rate.

## Pace projections

Once at least 3% of the window has passed, Quotacat projects where you'll land by the reset:

| Projected at reset | Label | Color |
|---|---|---|
| Under 50% | Comfortable | Green |
| Under 75% | On track | Teal |
| Under 90% | Warming up | Yellow |
| Under 100% | Pressing | Orange |
| Under 120% | Will hit limit | Red |
| 120% or more | Runaway | Purple |

With **Pace-aware meter colors** on (the default), bars use the pace color instead of the plain usage color. That way a bar that's only 40% full can still turn red when you're burning through the limit fast. Change this in **Settings → Appearance → Pace**.

## Details

The Actions and Copilot cards have a **Details** section. Expand it to see:

- A **daily chart** for the current month
- A **breakdown**: by repository for Actions, and by model for Copilot, with any amount billed

## Bars or rings

Prefer gauges? Turn on **Settings → Appearance → Popover → Radial meters instead of bars**. Each card then shows a ring with the percentage inside it.

## Refreshing

Quotacat refreshes every **60 seconds** by default. You can set anything from 10 seconds to 5 minutes in **Settings → General → Refresh interval**. Rate limits update on every refresh. Billing data (Actions and Copilot) updates every 10 minutes, since GitHub itself only updates it a few times a day. It also refreshes right after your Mac wakes up and when the network comes back. Click **↻** in the popover to refresh immediately.
