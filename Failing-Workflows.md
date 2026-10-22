# Failing Workflows

The **Actions** tab lists GitHub Actions workflows that are **currently failing** on each watched repository's **default branch** (usually `main`).

## What counts as failing

For each workflow, Quotacat looks at its **most recent completed run** on the default branch:

| Latest completed run | Shown as |
|---|---|
| Failed | **Failed** |
| Timed out | **Timed out** |
| Couldn't start (`startup_failure`) | **Couldn't start** |
| Succeeded | Not listed |
| Cancelled | Not listed |

Only the latest run matters. Once a workflow passes again, it drops off the list. Runs on other branches and pull requests aren't included, so a failing feature branch won't show up.

Each row shows the workflow name, repository, branch, run number, and how long ago it failed. Click a row to open that run on GitHub.

When nothing is failing, you'll see **All workflows passing**.

## Which repositories are watched

Choose in **Settings → Activity → GitHub Actions → Watch**:

| Option | Watches |
|---|---|
| **Repositories pushed in the last 30 days** (default) | Your most recently pushed repositories, up to 20, including organization repositories you can access |
| **Repositories I choose** | Exactly the ones you tick in the list. Use the filter box to find them. |

The footer of the tab shows how many repositories are being watched. Hover over it to see the list, or click **Change…** to adjust it. Archived repositories are always skipped.

## Menu bar badge and notifications

- A red **✕** badge with the number of failing workflows appears next to the meters.
- Notifications:
  - **CI failing: owner/repo** when a workflow starts failing
  - **CI passing again: owner/repo** when it recovers

  Problems that already existed when Quotacat started don't notify.

Switch these off in **Settings → Activity → GitHub Actions**.

## API usage

Quotacat checks workflows **every 2 minutes**, and immediately when you click **↻**. It uses conditional requests (ETags): when a repository hasn't changed, GitHub replies "304 Not Modified", which **doesn't count against your rate limit**. Watching 20 repositories therefore costs very little. The repository list itself refreshes every 30 minutes.
