Open Settings from the popover footer (**Settings…**). Defaults are shown in *italics*.

## General

| Setting | Default | Notes |
|---|---|---|
| **Refresh interval** | *60 seconds* | 10 s (real-time) up to 300 s (battery saver). Rate-limit checks are free. |
| **Alert at 75%, 90%, and 95%, and when a limit resets** | *On* | All quota and budget alerts. See [Notifications](Notifications). |
| **Launch at login** | *Off* | Starts Quotacat when you log in |
| **Version** | | The installed version |
| **Check for Updates** / **Install X.Y.Z** | | Checks GitHub now, or installs an available update |
| **Check for updates automatically (daily)** | *On* | See [Updates](Updates) |
| **Source on GitHub** / **Buy me a coffee** | | Links |
| **Feedback** | | **Report a Bug…** (pre-filled GitHub form), **Suggest a Feature…**, **Copy Diagnostics** |

## Activity

| Setting | Default | Notes |
|---|---|---|
| **Show pull requests** | *On* | The Pull requests tab, badge, and checks |
| **Show reviews waiting on me in the menu bar** | *On* | The PR badge |
| **Notify me about new review requests** | *On* | |
| **Show failing workflows** | *On* | The Actions tab, badge, and checks |
| **Show the failure count in the menu bar** | *On* | The red ✕ badge |
| **Notify me when a workflow fails or recovers** | *On* | |
| **Watch** | *Repositories pushed in the last 30 days* | Or **Repositories I choose**, with a filterable checklist |

## Appearance

| Setting | Default | Notes |
|---|---|---|
| **Theme: Popover and Settings** | *System* | System, Light, or Dark |
| **Icon style** | *Progress Bar* | Progress Bar, Battery, Radial, Percentage, Text Only |
| **Show REST API / GraphQL API / Search API / Actions Minutes / Copilot AI Credits** | *REST, Actions, Copilot on* | Which meters appear in the menu bar |
| **Show labels (R, G, S, A, C)** | *On* | |
| **Show time until reset (→2H)** | *Off* | |
| **Show remaining instead of used** | *Off* | |
| **Monochrome** | *Off* | |
| **Radial meters instead of bars** | *Off* | In the popover |
| **Pace-aware meter colors** | *On* | Color by projected usage instead of current usage |
| **Show time marker on bars and rings** | *On* | |

## Account

| Setting | Notes |
|---|---|
| **Connection** | Your account, the credential in use, token scopes, and where the GitHub CLI is installed |
| **GitHub sign-in** | Sign in with GitHub, or **Sign Out** |
| **Billing access** | How to add the `user` scope to a GitHub CLI login |
| **Personal access token** | **Save to Keychain** / **Remove**, a **Create token** link, and **Prefer this token over the GitHub CLI login** (*off*) |

## Quotas

| Setting | Default | Notes |
|---|---|---|
| **Use my plan's allowance** | *On* | Detected from your plan when the token has the `user` scope |
| **Included minutes / month** | *2,000* | Used when plan detection is off or unavailable |
| **Monthly budget beyond included minutes ($)** | *0 (none)* | See [budgets](Actions-Minutes-and-Budgets#the-budget-view) |
| **GitHub stops Actions when the budget runs out** | *Off* | Match your budget's setting on GitHub |
| **Copilot plan** | *Pro ($10)* | Pro ($10), Pro+ ($39), or Custom |
| **Included AI Credits ($ / month)** | *10.00* | |
| **Premium requests / month (annual plans)** | *300* | Only used by annual Copilot plans |

Settings are stored in `~/Library/Preferences/io.github.mrte1122.Quotacat.plist`. Tokens are stored in the Keychain, never in that file.
