# Signing In

Quotacat needs a GitHub token to read your usage. There are three ways to provide one, and you only need one of them.

| Method | Best for | Billing data |
|---|---|---|
| **Sign in with GitHub** (recommended) | Everyone | ✅ Included |
| **GitHub CLI** (`gh`) | People who already use `gh` | Needs the `user` scope added |
| **Personal access token** | Special setups | Needs the `user` scope |

## Sign in with GitHub

1. Click the menu-bar icon, then **Sign in with GitHub**. You can also find this in **Settings → Account**.
2. Quotacat shows a short code, such as `A252-C0F8`. Click **Copy Code and Open GitHub**.
3. On **github.com/login/device**, paste the code and click **Continue**.
4. Click the green **Authorize Quotacat** button. This is a separate step, so don't miss it.
5. You'll see "Congratulations, you're all set!" Quotacat fills in within a few seconds.

Quotacat asks for these permissions:

| Scope | Why |
|---|---|
| `repo` | Pull requests and workflow runs in your private repositories |
| `user` | Billing usage (Actions minutes, Copilot credits) and your plan's allowance |
| `read:org` | Repositories you can see through organizations |

The token is stored in your Mac's **Keychain** and only ever sent to `api.github.com`. Sign-in uses GitHub's device flow, so the app contains no secret.

**Signing out:** go to **Settings → Account → GitHub sign-in → Sign Out**. This removes the token from your Mac. To revoke access on GitHub too, open **[github.com/settings/applications](https://github.com/settings/applications)** → **Authorized OAuth Apps** → **Quotacat** → **Revoke**. If you revoke on GitHub first, Quotacat notices and shows the sign-in card again.

## GitHub CLI

If `gh auth status` shows you're logged in, Quotacat uses that login automatically. It looks for `gh` in `/opt/homebrew/bin`, `/usr/local/bin`, and `/usr/bin`.

<a id="billing-access"></a>
### Billing access

Rate limits, pull requests, and failing workflows work with any login. **Actions minutes and Copilot usage** come from GitHub's billing API, which requires the **`user`** scope. To add it to your `gh` login:

```bash
gh auth refresh -h github.com -s user
```

Then click refresh (↻) in the popover. With the `user` scope, Quotacat also reads your plan and sets your included Actions minutes automatically.

## Personal access token

1. Create a **classic** token at [github.com/settings/tokens/new](https://github.com/settings/tokens/new?scopes=repo,user,read:org&description=Quotacat) with the `repo`, `user`, and `read:org` scopes.
2. Paste it in **Settings → Account → Personal access token**, then click **Save to Keychain**.
3. If you also use `gh` and want this token used instead, turn on **Prefer this token over the GitHub CLI login**.

Fine-grained tokens may work for some features, but they don't report scopes, and GitHub's billing and search APIs have tighter rules for them. Sign in with GitHub or a classic token is more reliable.

## Which login wins?

If more than one is available, Quotacat uses the first one it finds in this order:

1. **Sign in with GitHub**
2. **Personal access token**, if **Prefer this token** is on
3. **GitHub CLI**
4. **Personal access token**

**Settings → Account → Connection** shows which credential is in use, your account, and the token's scopes.
