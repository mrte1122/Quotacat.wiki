## How GitHub counts Actions minutes

Your plan includes a monthly allowance of **standard Linux minutes** for **private** repositories:

| Plan | Included minutes / month |
|---|---|
| Free | 2,000 |
| Pro | 3,000 |
| Team | 3,000 |
| Enterprise | 50,000 |

Other runners use that allowance faster, because GitHub charges more per minute for them:

| Runner | Counts as |
|---|---|
| Linux | 1× |
| Windows | about 2× |
| macOS | about **10×** |
| Larger runners | Never covered by the allowance; always billed |

**Public repositories are free** and don't touch your allowance.

So 340 minutes of macOS CI on a private repo uses roughly **3,400** of your included minutes. That's more than a Pro plan's whole allowance.

## How Quotacat counts them

Quotacat counts minutes exactly the way your bill does. GitHub's billing data applies your allowance as a dollar discount, so Quotacat divides that discount by the Linux per-minute price. The result is shown in **Linux-equivalent minutes**, which is the same unit as your allowance. Public repositories are left out.

The card notes this whenever you've used non-Linux runners:

> Counted as Linux minutes: macOS runners use about 10×, Windows 2×. Public repos are free.

Anything beyond the allowance appears as **"$X.XX billed"**.

**Included minutes are detected automatically** from your plan when your token has the `user` scope. You can override this in **Settings → Quotas → Actions minutes**.

## The budget view

GitHub lets you set a **budget** for Actions usage beyond your included minutes. A budget can either just alert you or **stop Actions** when it's reached. If you have one, tell Quotacat about it:

1. Check your budget at **[github.com/settings/billing/budgets](https://github.com/settings/billing/budgets)**.
2. In Quotacat, open **Settings → Quotas → Actions budget**, enter the amount, and turn on **GitHub stops Actions when the budget runs out** if your budget blocks usage.

GitHub doesn't share personal-account budgets through its API, so this is the one thing you enter by hand.

Once your included minutes are used up, the Actions card switches to the budget:

```
⚙ Actions Minutes                                 Budget 16%
[████████ included ████████|██░░░░░░ budget ]
3000 / 3000 min · $3.22 of $20.00 budget          Resets in 11d
≈ 270 macOS or 2,796 Linux min left
Projected $8.40 of $20.00 by reset
```

- **Two-part bar.** Your included minutes (greyed out once used up), then your budget.
- **Headline percentage.** Switches to **Budget %**. The menu-bar meter and alerts follow the budget too.
- **Runway.** How many more minutes the remaining budget buys on each runner type you've used this month.
- **Projection.** Your spend over the last 7 days, extended to the end of the month. If you'll run out before the reset, it shows the approximate date instead, and says **Actions will stop** if your budget blocks usage.

Before your included minutes run out, the card shows a quiet reminder of what comes next, such as *"Then a $20.00 budget; Actions stops when it runs out."*

If your included minutes are used up and **no budget is set**, the card shows a full bar and explains how to add your budget to see your runway. Settings are per macOS user, so each account on your Mac needs the budget entered once.

## Related

- [How to set up an Actions budget](How-To-Guides#set-up-an-actions-budget)
- [How to use fewer macOS minutes](How-To-Guides#use-fewer-macos-minutes)
- [My Actions minutes don't match GitHub](Troubleshooting#actions-minutes-dont-match-github)
