# Privacy and Security

## What Quotacat sends, and where

| Request | Goes to | Carries your token? |
|---|---|---|
| Your usage, rate limits, pull requests, workflow runs | `api.github.com` | Yes |
| Sign in with GitHub | `github.com/login/device`, `github.com/login/oauth` | No (it obtains the token) |
| Daily update check | `api.github.com` (this repo's public releases) | **No**, sent anonymously |
| Update download | `github.com` (release assets) | No |

There's **no telemetry, no analytics, and no Quotacat server**. Your data never goes anywhere except GitHub.

## What's stored on your Mac

| What | Where |
|---|---|
| Tokens (sign-in or personal access token) | **macOS Keychain**, under the service **Quotacat** |
| Settings | `~/Library/Preferences/io.github.mrte1122.Quotacat.plist` |
| Usage cache (for [shell prompts](Shell-Prompt-Integration)) | `~/Library/Application Support/Quotacat/usage.json`: numbers and your username, never a token |

A GitHub CLI login stays in the GitHub CLI's own storage. Quotacat asks `gh` for the token when it needs it and doesn't copy it.

## Permissions

[Sign in with GitHub](Signing-In) requests `repo`, `user`, and `read:org`. Quotacat only **reads**: it never creates, changes, or deletes anything on GitHub. `repo` is the narrowest classic scope that can read private repositories' pull requests and workflow runs, and `user` is required by GitHub's billing API.

You can review or revoke Quotacat's access at any time at **[github.com/settings/applications](https://github.com/settings/applications)**.

## Signing and updates

- Releases are **signed with an Apple Developer ID and notarized by Apple**.
- Every update is checked twice before it's installed. Its **Ed25519 signature** must match the key built into the app, and the new app must be **signed by the same Apple Developer ID**. Anything that fails either check is discarded. See [Updates](Updates).
- Sign-in uses GitHub's device flow, so there's **no client secret** in the app to leak.

## Verifying a download yourself

```bash
spctl --assess --type execute -vv /Applications/Quotacat.app
# → accepted, source=Notarized Developer ID, origin=Developer ID Application: Tyler Lovelady (GP4AR58J56)

codesign -dv /Applications/Quotacat.app 2>&1 | grep TeamIdentifier
# → TeamIdentifier=GP4AR58J56
```

## Reporting a security issue

Please don't open a public issue for a security vulnerability. Use [GitHub's private vulnerability reporting](https://github.com/mrte1122/Quotacat/security/advisories/new) instead.
