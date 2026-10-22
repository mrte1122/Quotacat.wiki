## The menu-bar icon

The menu-bar icon shows a small meter for each metric you choose, followed by activity badges:

<img src="https://raw.githubusercontent.com/mrte1122/Quotacat/main/docs/menubar-dark.png" height="28" alt="Menu bar, dark">

From left to right:
- **Meters** for the metrics you choose. The defaults are **R** (REST API), **A** (Actions), and **C** (Copilot).
- **Pull-request badge:** reviews waiting on you. It turns orange if one has waited 3+ days.
- **Red ✕ badge:** workflows failing on your watched repositories.

Click the icon to open the popover, and click again (or click anywhere else) to close it. Hover over it for a tooltip listing every percentage.

When there's nothing to show, the icon becomes a simple chart symbol. It switches to a warning triangle if Quotacat can't load data.

## Choosing metrics

In **Settings → Appearance → Menu bar**, switch each meter on or off: **REST API**, **GraphQL API**, **Search API**, **Actions Minutes**, and **Copilot AI Credits**. Badges are controlled separately, under **Settings → Activity**.

## Icon styles

**Settings → Appearance → Menu bar → Icon style**:

| Style | Looks like |
|---|---|
| **Progress Bar** (default) | A small horizontal bar with a time marker |
| **Battery** | A battery that fills up |
| **Radial** | A small ring gauge with a time tick |
| **Percentage** | Colored text, such as `42%` |
| **Text Only** | Plain text in the menu-bar color |

## Menu bar options

| Option | What it does |
|---|---|
| **Show labels (R, G, S, A, C)** | Letter prefixes, so you can tell the meters apart |
| **Show time until reset (→2H)** | A compact countdown after each meter |
| **Show remaining instead of used** | Fills the meters like a battery: full means plenty left |
| **Monochrome** | Draws everything in the menu-bar color, adapting to light and dark menu bars and wallpapers |

## Colors

With **Pace-aware meter colors** on (the default), meters show where you're *heading*: green, teal, yellow, orange, red, then purple as the projected usage rises. With it off, they show current usage: green under 60%, orange under 85%, and red above. Find this in **Settings → Appearance → Pace**, along with **Show time marker on bars and rings**. See [Pace projections](Quotas-and-Rate-Limits#pace-projections).

## The popover

- **Tabs:** **Quotas**, **Pull requests (N)**, and **Actions (N)**. The counts show what needs attention. If you turn off pull requests or Actions in Settings, their tabs disappear.
- **Radial meters:** **Settings → Appearance → Popover → Radial meters instead of bars**.
- **Theme:** **Settings → Appearance → Theme** offers **System** (the default, following your Mac), **Light**, or **Dark** for the popover and Settings window. The menu-bar icon always matches the menu bar.
- **Footer:** **Settings…**, **Billing** (opens GitHub's billing page), **Feedback** (Report a Bug…, Suggest a Feature…, Copy Diagnostics), **♥** (the developer's [Ko-fi](https://ko-fi.com/mrte90)), and **Quit**.
