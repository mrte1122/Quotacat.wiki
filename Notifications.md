# Notifications

Quotacat uses standard macOS notifications. The first time it needs to send one, macOS asks for permission. You can manage this later in **System Settings → Notifications → Quotacat**.

## Every notification Quotacat sends

| Notification | When | Turn it off in |
|---|---|---|
| **REST API / GraphQL API / Actions / Copilot at 75%, 90%, 95%** | Usage crosses a threshold | General → Notifications |
| **… reset** | A limit resets after you'd passed 75% | General → Notifications |
| **Included Actions minutes used up** | Your plan's allowance runs out and your budget starts paying | General → Notifications |
| **Actions budget at 75%, 90%, 100%** | Budget spend crosses a threshold | General → Notifications |
| **Review requested: owner/repo #N** | Someone requests your review | Activity → Pull requests |
| **CI failing: owner/repo** | A workflow starts failing on a default branch | Activity → GitHub Actions |
| **CI passing again: owner/repo** | A failing workflow recovers | Activity → GitHub Actions |
| **Quotacat X.Y.Z is available** | A new version is released (once per version) | General → About → Check for updates automatically |

## Avoiding notification spam

- **One alert per threshold per window.** If usage jumps from 10% to 96% at once, you get one alert, not three.
- **The Search API never alerts.** Its window is only one minute, so alerts would be noise.
- **No alerts at launch for things that already happened.** Existing review requests and existing failures are noted silently. Only new ones notify.
- **At most 3 review-request notifications** per check.

## Not getting notifications?

See [Troubleshooting → No notifications](Troubleshooting#no-notifications).
