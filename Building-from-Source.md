# Building from Source

## Requirements

- macOS 14 or later
- The Swift toolchain: Xcode, or just the Command Line Tools (`xcode-select --install`)

No other dependencies are needed. Quotacat uses only Apple frameworks.

## Build and run

```bash
git clone https://github.com/mrte1122/Quotacat.git
cd Quotacat
./scripts/build-app.sh --install     # builds a universal Quotacat.app into ./build and copies it to ~/Applications
open ~/Applications/Quotacat.app
```

`build-app.sh` builds Apple silicon and Intel separately and merges them. It signs with your **Developer ID** certificate if you have one in your Keychain, and with an ad-hoc signature otherwise. Ad-hoc builds run fine on your own Mac.

Run the checks:

```bash
build/Quotacat.app/Contents/MacOS/Quotacat --selftest
```

Every push and pull request also runs the [build workflow](https://github.com/mrte1122/Quotacat/actions/workflows/build.yml): a universal build, the self-tests, and a check that the app still targets macOS 14.

## Project layout

```
Sources/Quotacat/
  Entry.swift            entry point; command-line modes
  App.swift              status item, popover, settings window
  UsageStore.swift       refresh loop, billing math (Actions, budget, Copilot), cache file
  GitHubClient.swift     REST calls and decoding
  PullRequests.swift     PR queue (one GraphQL request)
  Actions.swift          failing-workflow rule; ETag-caching fetcher
  SignIn.swift           Sign in with GitHub (OAuth device flow)
  Credentials.swift      Keychain, GitHub CLI token lookup
  Updater.swift          signed, verified self-update
  Notifier.swift         all notifications and their deduplication
  MenuBarIcon.swift      menu-bar renderer (styles and badges)
  PopoverView.swift, PullRequestsView.swift, ActionsView.swift, SettingsView.swift
  UsageMath.swift        pace, countdowns, formatting, self-tests
scripts/
  build-app.sh           universal build, icon, signing; --install, --zip, --notarize
  release.sh             maintainers: signed + notarized release, Homebrew bump
  sign-update.swift      Ed25519 update signing
  make-gif.swift         screen recording → README GIF
  make-social-preview.swift, make-icon.swift, clean-icon.swift
```

[DESIGN.md](https://github.com/mrte1122/Quotacat/blob/main/DESIGN.md) documents the data sources, billing math, and architecture decisions.

## Handy for development

- **Screenshots:** `--snapshot DIR --demo` renders every tab and menu-bar style with sample data, which is how the README images are made.
- **Demo mode:** launch with `open -n build/Quotacat.app --args --demo` to run the menu-bar app with sample data, no network calls, and no notifications. This is good for screen recordings. *(Not yet in a released version.)*
- **Converting a recording to a GIF:** `swift scripts/make-gif.swift in.mov out.gif [start] [end] [fps] [width] [crop]`

## Contributing

Pull requests are welcome. For anything bigger than a small fix, start a thread in [Ideas](https://github.com/mrte1122/Quotacat/discussions/categories/ideas) first. Please keep:

- **No third-party dependencies**
- **No telemetry**
- **Read-only access to GitHub**
- **`--selftest` passing**, with new checks for new math
