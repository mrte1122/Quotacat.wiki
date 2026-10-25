Quotacat runs on **macOS 14 (Sonoma) or later**, on both Apple silicon and Intel Macs.

## Option 1: Download

1. Download **[Quotacat.zip](https://github.com/mrte1122/Quotacat/releases/latest/download/Quotacat.zip)**. This link always points to the newest release.
2. Unzip it, then drag **Quotacat.app** into your **Applications** folder.
3. Open it. Quotacat is signed with an Apple Developer ID and notarized by Apple, so it opens without security warnings.
4. Look for the meters in your **menu bar**. Quotacat has no Dock icon.

> **Move it to Applications before you open it.** If you open the app straight from your Downloads folder, macOS runs it from a temporary read-only copy, and updates can't install. Quotacat warns you with a yellow **Move Quotacat to Applications** banner if this happens. See [Troubleshooting](Troubleshooting#move-quotacat-to-applications-banner).

## Option 2: Homebrew

```bash
brew trust mrte1122/tap
brew install --cask mrte1122/tap/quotacat
```

Recent Homebrew versions only load casks from third-party taps you've trusted, so the first line is needed once. Without it, Homebrew stops with "Refusing to load cask … from untrusted tap".

The cask lives in [mrte1122/homebrew-tap](https://github.com/mrte1122/homebrew-tap) and is updated with every release. Quotacat also updates itself, so you don't need to run `brew upgrade` for it.

## Option 3: Build from source

See [Building from Source](Building-from-Source).

## First launch

1. Click the Quotacat icon in the menu bar. You'll see **Connect your GitHub account**.
2. Click **Sign in with GitHub**, then follow [Signing In](Signing-In). It takes about 30 seconds.
3. The meters fill in. For Actions minutes and Copilot data, see [Signing In → Billing access](Signing-In#billing-access).
4. Optionally, turn on **Launch at login** in **Settings → General → Startup**.

If you already use the [GitHub CLI](https://cli.github.com), Quotacat picks up your `gh` login automatically and skips step 2.

## Uninstalling

1. Quit Quotacat: click the menu-bar icon, then **Quit**.
2. Delete **Quotacat.app** from Applications. If you installed with Homebrew, run `brew uninstall --cask --zap quotacat` instead.
3. Optionally, remove its data:
   - Settings: `~/Library/Preferences/io.github.mrte1122.Quotacat.plist`
   - Usage cache: `~/Library/Application Support/Quotacat/`
   - Tokens: open **Keychain Access** and delete the items named **Quotacat** (`github-sign-in` and `personal-access-token`)
4. To revoke GitHub access entirely, open **[github.com/settings/applications](https://github.com/settings/applications)** → **Authorized OAuth Apps** → **Quotacat** → **Revoke**.

If you turned on **Launch at login**, turn it off in Settings before deleting the app, or remove Quotacat under **System Settings → General → Login Items**.
