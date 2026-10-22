# Copilot AI Credits

On **June 1, 2026**, GitHub moved Copilot to **usage-based billing**. Instead of a number of premium requests, each plan now includes a monthly allowance of **AI Credits**. Credits are measured in dollars and spent per token, at each model's price.

| Plan | Included AI Credits / month |
|---|---|
| Copilot Pro | $10 |
| Copilot Pro+ | $39 |

Code completions don't use credits. Chat, agents, and other features do. Unused credits don't roll over. Since the same change, **Copilot code review** uses your **Actions minutes**, which Quotacat's [Actions card](Actions-Minutes-and-Budgets) already includes.

## What Quotacat shows

```
✦ Copilot AI Credits                        71%
[██████████████████████|░░░░░░░░░]
$7.12 / $10.00                     Resets in 11d
Will hit limit · projected 112% by reset
```

- **Spend vs. allowance**, in dollars
- **Pace projection** to the end of the month
- **Details:** spend by model, and a daily chart
- **"$X.XX billed"** if you've gone past the allowance

## Setting your plan

GitHub doesn't report your Copilot plan, so choose it in **Settings → Quotas → Copilot → Plan**: **Pro ($10)**, **Pro+ ($39)**, or **Custom**. The default is Pro.

## Annual plans (premium requests)

If you're on an **annual** Copilot plan bought before the switch, you keep **premium requests** until it renews. Quotacat detects this automatically. If your account has premium-request usage but no AI Credit usage, the card is titled **Copilot Premium Requests** and counts requests. Set your monthly allowance in **Settings → Quotas → Copilot → Premium requests / month**.

## Requirements

Copilot data comes from GitHub's billing API, which needs the **`user`** scope. [Sign in with GitHub](Signing-In) includes it. For the GitHub CLI, see [Billing access](Signing-In#billing-access).
