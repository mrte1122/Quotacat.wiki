# FAQ

### Is Quotacat free?
Yes. It's free and open source under the MIT license. If it saves you a surprise bill, you can [buy the developer a coffee](https://ko-fi.com/mrte90), but there's no paid version.

### Which Macs does it run on?
macOS 14 (Sonoma) or later, on Apple silicon and Intel.

### Is it affiliated with GitHub?
No. Quotacat is an independent project. "GitHub" and "Copilot" are trademarks of GitHub, Inc.

### Is my GitHub token safe?
Your token is stored in the macOS Keychain and only ever sent to `api.github.com`. There's no telemetry, analytics, or server of Quotacat's own, and the full source is [on GitHub](https://github.com/mrte1122/Quotacat). See [Privacy and Security](Privacy-and-Security).

### Why does it need the `user` scope?
GitHub's billing API (Actions minutes, Copilot usage, and your plan) requires it. Rate limits, pull requests, and failing workflows work without it.

### GitHub already emails me at 90%. Why use this?
GitHub's emails tell you when you've already used 90% or 100%. Quotacat shows the trend earlier: it projects where you'll land by the reset, shows which repositories used the minutes, and turns a budget into concrete runway. If the emails are enough for you, you may not need it. Those emails are worth turning on either way.

### Why do my Actions minutes look so much higher than my actual run time?
Because macOS runners count about **10×** against your allowance, and Windows about **2×**. Quotacat shows the same Linux-equivalent minutes your bill uses. See [How GitHub counts Actions minutes](Actions-Minutes-and-Budgets#how-github-counts-actions-minutes).

### Do public repositories count?
No. Public repositories' Actions minutes are free and are left out.

### Does it support organization billing?
Not yet. Quotacat reads your **personal** account's billing. Pull requests and failing workflows do include organization repositories you can access. Want org billing? [Suggest it in Ideas](https://github.com/mrte1122/Quotacat/discussions/categories/ideas).

### Does it work with GitHub Enterprise Server?
No. It talks to github.com only.

### How much of my API rate limit does it use?
Each refresh makes about 4 REST requests, mostly billing reports. The rate-limit check itself is free. At the default 60-second interval, that's roughly **240 of your 5,000 requests per hour**. Pull requests use about 1 GraphQL point every 2 minutes. Workflow checks are mostly free, because unchanged repositories return "304 Not Modified".

### How often does billing data update?
GitHub updates billing usage a few times a day, not in real time, so Actions and Copilot numbers can lag a little behind your actual runs.

### Can I use more than one GitHub account?
One account at a time. Switch accounts by signing out and in again under **Settings → Account**.

### Is there a Windows or Linux version?
No, it's a native Mac app. The billing math is documented in [DESIGN.md](https://github.com/mrte1122/Quotacat/blob/main/DESIGN.md) if you'd like to port it.

### How do updates work?
Quotacat checks once a day and offers an **Update** button. Updates are cryptographically verified before they're installed. See [Updates](Updates).

### Was this built with AI?
Yes. Quotacat was built with the help of Claude, which is why some commits list it as a co-author. The design, testing against real billing data, and releases are by the developer, and every line of code is open for review.

### How do I report a bug or request a feature?
Bugs: [open a bug report](https://github.com/mrte1122/Quotacat/issues/new/choose). Ideas and questions: [Discussions](https://github.com/mrte1122/Quotacat/discussions).
