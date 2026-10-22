# How-To Guides

- [Set up an Actions budget](#set-up-an-actions-budget)
- [Use fewer macOS minutes](#use-fewer-macos-minutes)
- [Watch specific repositories for failing workflows](#watch-specific-repositories-for-failing-workflows)
- [Keep the menu bar minimal](#keep-the-menu-bar-minimal)
- [Get alerted only about what matters](#get-alerted-only-about-what-matters)
- [Switch between a GitHub CLI login and Sign in with GitHub](#switch-between-a-github-cli-login-and-sign-in-with-github)
- [Show usage in your terminal prompt](#show-usage-in-your-terminal-prompt)
- [Save battery](#save-battery)

---

## Set up an Actions budget

A budget limits what you can spend on Actions beyond your included minutes.

1. On GitHub, open **[Settings → Billing → Budgets and alerts](https://github.com/settings/billing/budgets)** and click **New budget**.
2. Choose **Actions**, set an amount (for example $20), and decide whether to **stop usage when the budget limit is reached**. Save it.
3. In Quotacat, open **Settings → Quotas → Actions budget**, enter the same amount, and turn on **GitHub stops Actions when the budget runs out** if you chose to stop usage.

Once your included minutes are used up, the Actions card shows your budget: what's spent, the remaining runway in minutes, and a projected spend or run-out date. See [The budget view](Actions-Minutes-and-Budgets#the-budget-view).

## Use fewer macOS minutes

macOS runners use your allowance about **10× faster** than Linux runners. To see which repositories use the most, expand **Details** on the Actions card. Then:

- **Run only what needs macOS on macOS.** Linting, tests for shared code, and docs can usually run on `ubuntu-latest`.
- **Cancel superseded runs** so a new push stops the old run:
  ```yaml
  concurrency:
    group: ${{ github.workflow }}-${{ github.ref }}
    cancel-in-progress: true
  ```
- **Skip runs that don't need CI**, using `paths:` / `paths-ignore:` filters (for example, docs-only changes).
- **Cache dependencies** (SwiftPM, CocoaPods, DerivedData) with `actions/cache`.
- **Run expensive jobs less often**, for example only on `main`, on tags, or nightly.
- **Use a self-hosted runner** on a Mac you already own. Self-hosted minutes are free.
- **Make the repo public** if it can be. Public repositories don't use your allowance at all.

## Watch specific repositories for failing workflows

1. **Settings → Activity → GitHub Actions → Watch → Repositories I choose**.
2. Type in **Filter repositories**, then tick the repositories you care about.
3. The Actions tab updates right away. Its footer shows how many repositories are being watched.

## Keep the menu bar minimal

- Show just one meter: in **Settings → Appearance → Menu bar**, turn off everything except **Actions Minutes**.
- Choose **Icon style → Percentage** or **Text Only** for the narrowest icon.
- Turn off **Show labels**.
- Hide the badges in **Settings → Activity**, if you only want them in the popover.
- Turn on **Monochrome** so the icon matches the rest of your menu bar.

## Get alerted only about what matters

Each type of alert can be switched off on its own. See [Notifications](Notifications). A common setup:

- Keep **General → Alert at 75%, 90%, and 95%** on for billing.
- Turn off **Notify me about new review requests** if GitHub already emails you about them.
- Keep **Notify me when a workflow fails or recovers** on, but switch **Watch** to just your important repositories.

## Switch between a GitHub CLI login and Sign in with GitHub

- **To use Sign in with GitHub:** go to **Settings → Account → Sign in with GitHub**. It takes priority over `gh` automatically.
- **To go back to the GitHub CLI:** go to **Settings → Account → Sign Out**. Quotacat falls back to your `gh` login.

See [Which login wins?](Signing-In#which-login-wins)

## Show usage in your terminal prompt

See [Shell Prompt Integration](Shell-Prompt-Integration).

## Save battery

- Raise **Settings → General → Refresh interval** to 2–5 minutes. Billing data only changes a few times a day anyway.
- Pull requests and workflows already refresh at most every 2 minutes, whatever the interval.
