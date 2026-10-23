Quotacat keeps itself up to date. You don't need Homebrew or the App Store for that.

## How it works

1. **Check.** About 15 seconds after launch, and then once a day, Quotacat asks GitHub for the [latest release](https://github.com/mrte1122/Quotacat/releases/latest). This request is anonymous: no token, no identifiers.
2. **Offer.** If there's a newer version, the popover shows **Quotacat X.Y.Z is available**, with **What's new** and **Update** buttons. You also get one notification per new version.
3. **Verify.** When you click **Update**, Quotacat downloads `Quotacat.zip` and its signature, then checks that:
   - the **Ed25519 signature** matches the key built into the app
   - the bundle is Quotacat, and it's the version the release claims
   - the code signature is intact, and signed by the **same Apple Developer ID** as your installed copy
4. **Install.** Quotacat replaces itself in place and restarts. If anything fails, your installed version is left untouched, and you get a link to download manually.

## Checking manually

**Settings → General → About → Check for Updates.** To turn off the daily check, switch off **Check for updates automatically (daily)**.

From Terminal:

```bash
/Applications/Quotacat.app/Contents/MacOS/Quotacat --check-update   # what's the latest?
/Applications/Quotacat.app/Contents/MacOS/Quotacat --update         # download, verify, install
```

## Standard (non-admin) accounts

A standard account can't change the Applications folder, but it can update a Quotacat.app it installed there. Quotacat then replaces the app's contents instead of the whole app (from 1.7.2).

## Updates need the app in Applications

If the app runs from the folder it was downloaded to, macOS runs a read-only copy, and updates can't install there. Quotacat shows a **Move Quotacat to Applications** banner and offers a manual **Download** link instead. See [Troubleshooting](Troubleshooting#move-quotacat-to-applications-banner).

## Upgrading from 1.1.0 or 1.2.0

Version 1.3.0 introduced a new update-signing key, so 1.1.0 and 1.2.0 can't install newer versions themselves. [Download the latest release](https://github.com/mrte1122/Quotacat/releases/latest/download/Quotacat.zip) once and replace the app. Your settings carry over, and updates are automatic after that.

## Release notes

Every version's changes are on the [Releases page](https://github.com/mrte1122/Quotacat/releases).
