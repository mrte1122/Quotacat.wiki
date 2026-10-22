The Quotacat app binary also has a few command-line modes, which are handy for scripting, debugging, and bug reports. They don't affect the running menu-bar app.

```bash
Q=/Applications/Quotacat.app/Contents/MacOS/Quotacat
```

| Command | What it does |
|---|---|
| `$Q --once` | Fetches everything once and prints a summary: app and macOS versions, account, credential, scopes, every metric with its pace, your budget, pull requests, and failing workflows. It **never prints your token**. It's the same summary as **Feedback → Copy Diagnostics** in the app. |
| `$Q --sign-in` | Runs [Sign in with GitHub](Signing-In) in the terminal: prints a code, waits for you to approve it, then confirms the account. |
| `$Q --check-update` | Prints the installed and latest versions, and whether updates can install from where the app lives |
| `$Q --update` | Downloads, verifies, and installs the latest release (no restart) |
| `$Q --launch-at-login on` / `off` | Same as the **Launch at login** setting |
| `$Q --selftest` | Runs the built-in checks for the pace, billing, budget, and countdown math |
| `$Q --snapshot DIR --demo` | Renders the popover (every tab, light and dark) and every menu-bar style to PNG files, using sample data |

## Example: `--once`

```text
login: you | credential: GitHub sign-in | scopes: read:org,repo,user
REST API                  31 / 5000 requests            1%    resets in 50m       pace: Comfortable (4%)
GraphQL API               9 / 5000 points               0%    resets in 9m        pace: Comfortable (0%)
Search API                0 / 30 requests               0%    resets in 59s       pace: n/a
Actions Minutes           3000 / 3000 min ($3.22 billed) 100%  resets in 11d 8h    pace: Runaway (157%)
Copilot AI Credits        $0.00 / $10.00                0%    resets in 11d 8h    pace: Comfortable (0%)
actions budget: $3.22 of $20.00 (stops Actions) | runway: 270 macOS / 2796 Linux min | projected: $8.44
pull requests waiting on you: 0 | yours open: 0
actions: watching 5 repos, 0 failing
cache: /Users/you/Library/Application Support/Quotacat/usage.json
```

Exit status is `0` on success, or `1` if the fetch failed, so you can use it in scripts.

If you installed into `~/Applications` instead, use `~/Applications/Quotacat.app/Contents/MacOS/Quotacat`.
