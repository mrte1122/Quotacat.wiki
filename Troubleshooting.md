**The easiest way to report a problem:** click **Feedback → Report a Bug…** in the popover footer, or **Settings → General → Feedback**. It opens GitHub's bug form with your Quotacat version, macOS version, and **diagnostics** already filled in. Diagnostics are a summary of what Quotacat sees: account, credential, scopes, every metric, and any errors. They never include your token. Review the form before you submit it.

**Feedback → Copy Diagnostics** copies the same summary to your clipboard, and the Terminal equivalent is:

```bash
/Applications/Quotacat.app/Contents/MacOS/Quotacat --once
```

---

## Sign-in

### The device page sends me to my dashboard
If you weren't logged in to GitHub, logging in can drop you on your dashboard instead of the code page. Open **[github.com/login/device](https://github.com/login/device)** again. You should see **Device Activation** with 8 boxes.

### I entered the code but Quotacat is still waiting
After **Continue**, GitHub shows a second page with a green **Authorize Quotacat** button. You must click it. You'll end on "Congratulations, you're all set!"

### "The code expired before it was approved"
Codes last 15 minutes. Click **Sign in with GitHub** again for a new one.

### Quotacat signed me out by itself
GitHub rejected the token, usually because access was revoked at github.com/settings/applications. Sign in again.

## Missing or wrong data

### Actions or Copilot says "Needs the `user` token scope"
Your login can't read billing. Either use **Sign in with GitHub**, which includes it, or add the scope to your CLI login:
```bash
gh auth refresh -h github.com -s user
```

### "Billing data unavailable (404)"
GitHub's personal billing API only works for accounts on its enhanced billing platform, and with the `user` scope. If your token has the scope and this persists, please [open a bug report](https://github.com/mrte1122/Quotacat/issues/new/choose) with your `--once` output.

<a id="actions-minutes-dont-match-github"></a>
### Actions minutes don't match GitHub
- **Different units:** Quotacat shows *Linux-equivalent* minutes, the unit your allowance uses. GitHub's usage page may show raw minutes per runner. See [how minutes are counted](Actions-Minutes-and-Budgets#how-github-counts-actions-minutes).
- **Wrong allowance:** check **Settings → Quotas → Actions minutes**. With the `user` scope, your plan is detected automatically.
- **Timing:** GitHub's billing data updates a few times a day.
- **Not counted:** public repositories (free), larger runners (never part of the allowance), and storage.

If it's still off, a bug report with your `--once` output and a screenshot of github.com/settings/billing helps a lot.

### Copilot shows $0.00
Either you haven't used credits this month (code completions are free), or the usage hasn't reached GitHub's billing data yet. If you're on an annual plan, the card switches to **Premium Requests** once there's usage.

<a id="organization-repositories-are-missing"></a>
### Organization repositories are missing
Some organizations restrict OAuth apps. Go to **[github.com/settings/applications](https://github.com/settings/applications)** → **Quotacat**, and request access for the organization, or ask an owner to approve Quotacat. Alternatively, sign in with the GitHub CLI or a personal access token that already has access.

### A repository isn't in the Actions tab
By default, only repositories pushed in the last 30 days are watched (up to 20). Switch to **Repositories I choose** in **Settings → Activity**. Archived repositories are always skipped.

## The app

### I can't find the menu-bar icon
- On Macs with a notch, icons can be hidden behind it when the menu bar is full. Quit a few other menu-bar apps, use a menu-bar manager, or make Quotacat narrower (fewer meters, **Text Only** style).
- Check that Quotacat is allowed in **System Settings → Menu Bar**.
- Check that it's running: open **Activity Monitor** and search for "Quotacat".

<a id="move-quotacat-to-applications-banner"></a>
### "Move Quotacat to Applications" banner
macOS is running a temporary read-only copy, because the app was opened from the folder it was downloaded to. Drag Quotacat from Downloads into **Applications**. The banner then changes to **Quotacat is in Applications now**. Click **Relaunch from Applications**, which quits the temporary copy and opens the real one.

If you move the app while it's running, opening it again from Applications just brings back the running temporary copy. That's why the relaunch button exists. If you're on a version before 1.7.2, quit Quotacat first, then open it from Applications.

### Standard (non-admin) Mac accounts
A standard account can't change the **Applications** folder itself, but it can update a Quotacat.app it installed there. From 1.7.2, updates replace the app's contents in place, so they work normally without a banner. On 1.7.1 or earlier, a standard account shows the banner wrongly and can't update itself: [download the latest release](https://github.com/mrte1122/Quotacat/releases/latest/download/Quotacat.zip) once and replace the app.

### The Actions meter is full on one Mac account but not another
Settings, including your Actions budget, are stored **per macOS user**. GitHub doesn't share personal budgets through its API, so each account needs it entered once in **Settings → Quotas → Actions budget**. When included minutes are used up and no budget is set, the Actions card says so.

### An update failed
The installed version is left untouched. Usually this means the app isn't in Applications (see above), or the download was interrupted. Try again from **Settings → General → Check for Updates**, or download the latest release manually.

<a id="no-notifications"></a>
### No notifications
1. Check **System Settings → Notifications → Quotacat**: allowed, with a style other than None.
2. Check that a Focus mode isn't hiding them.
3. Check the switches in **Settings → General → Notifications** and **Settings → Activity**.
4. Alerts fire once per threshold per window, and existing problems don't alert at launch. See [Notifications](Notifications).

### Launch at login doesn't work
Turn **Settings → General → Launch at login** off and on again, then check that Quotacat is enabled in **System Settings → General → Login Items**.

### macOS asks whether Quotacat can use a Keychain item
This can happen once after an update if you saved a personal access token. Click **Always Allow**. Sign in with GitHub and GitHub CLI logins aren't affected.

### It's using a lot of my rate limit
From 1.7.1, Quotacat uses about 30 REST requests an hour, whatever the refresh interval. If your usage is much higher, check for other tools or scripts using the same token. Before 1.7.1 it was about 4 requests per refresh, so update if you're on an older version. See the [FAQ](FAQ#how-much-of-my-api-rate-limit-does-it-use).

---

Still stuck? [Ask in Q&A](https://github.com/mrte1122/Quotacat/discussions/categories/q-a), or use **Feedback → Report a Bug…** in the app.
