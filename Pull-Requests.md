# Pull Requests

The **Pull requests** tab shows two lists:

| List | What's in it |
|---|---|
| **Waiting on your review** | Open PRs where you, or a team you're on, is a requested reviewer. Oldest first. |
| **Your open pull requests** | PRs you opened that are still open, with their review status. Oldest first. |

Click any row to open the PR on GitHub. **See all** opens GitHub's full lists ([review requested](https://github.com/pulls/review-requested) and [yours](https://github.com/pulls)). Each list shows up to 6 PRs, followed by a **+N more on GitHub** link.

## Age colors

Review requests get warmer as they wait:

| Age | Color |
|---|---|
| Under 3 days | Grey |
| 3–6 days | **Orange** |
| 7 days or more | **Red** |

Hover over an age to see exactly when the PR was opened.

## Review status (your PRs)

| Chip | Meaning |
|---|---|
| **Approved** | Ready to merge |
| **Changes requested** | A reviewer asked for changes |
| **Awaiting review** | Review required and not yet given |
| **Draft** | Still a draft |
| *(none)* | The repository doesn't require reviews |

## Menu bar badge

A pull-request icon with a number shows **how many reviews are waiting on you**. It turns **orange** when any of them has waited 3 days or more, and it only appears when something is waiting.

## Notifications

Quotacat notifies you when a **new** review request arrives, showing the repository, number, title, and who asked. Requests that were already waiting when Quotacat started don't notify, so restarting won't flood you.

## How often it updates

Pull requests refresh **at most every 2 minutes**, and immediately when you click **↻**. Quotacat fetches both lists with a single GraphQL request, so this uses about one point of your 5,000-per-hour GraphQL limit.

## Settings

In **Settings → Activity → Pull requests**:

- **Show pull requests**: the tab, badge, and checks
- **Show reviews waiting on me in the menu bar**
- **Notify me about new review requests**

## Notes

- Archived repositories are skipped.
- Pull requests in organizations that restrict OAuth app access may not appear until an organization owner approves Quotacat. See [Troubleshooting](Troubleshooting#organization-repositories-are-missing).
