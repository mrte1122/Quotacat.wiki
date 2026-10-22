# Shell Prompt Integration

Each time Quotacat refreshes, it writes a small JSON file. Your shell can read that file, so your prompt can show usage without making any API calls.

**File:** `~/Library/Application Support/Quotacat/usage.json`

```json
{
  "login": "you",
  "updatedAt": "2026-10-21T15:04:05Z",
  "metrics": [
    { "kind": "core",    "used": 3120, "limit": 5000, "percent": 62,  "resetAt": "2026-10-21T15:26:00Z" },
    { "kind": "graphql", "used": 410,  "limit": 5000, "percent": 8,   "resetAt": "2026-10-21T15:45:00Z" },
    { "kind": "search",  "used": 4,    "limit": 30,   "percent": 13,  "resetAt": "2026-10-21T15:05:00Z" },
    { "kind": "actions", "used": 3000, "limit": 3000, "percent": 100, "resetAt": "2026-11-01T00:00:00Z" },
    { "kind": "copilot", "used": 7.12, "limit": 10,   "percent": 71,  "resetAt": "2026-11-01T00:00:00Z" }
  ],
  "pullRequests":  { "waitingOnYou": 3, "yours": 3 },
  "actionsFailing": 2,
  "actionsBudget": { "amount": 20, "spent": 6.4, "stopsUsage": true }
}
```

- **`kind`** is one of `core` (REST), `graphql`, `search`, `actions`, or `copilot`.
- **Actions `used` / `limit`** are in Linux-equivalent minutes. **Copilot** values are in dollars.
- **`pullRequests`**, **`actionsFailing`**, and **`actionsBudget`** only appear when those features are on, or when a budget is set.

All examples below need [`jq`](https://jqlang.github.io/jq/) (`brew install jq`).

## A tiny helper script

Save this as `~/.local/bin/quotacat-prompt` and make it executable with `chmod +x ~/.local/bin/quotacat-prompt`:

```bash
#!/bin/bash
# Prints e.g. "⚙ 100% ✦ 71% ⇆ 62% ⟲3 ✕2" from Quotacat's cache. Prints nothing if Quotacat isn't running.
f="$HOME/Library/Application Support/Quotacat/usage.json"
[ -f "$f" ] || exit 0
jq -r '
  ([.metrics[] | {(.kind): .percent}] | add) as $p
  | [ (if $p.actions then "⚙ \($p.actions)%" else empty end),
      (if $p.copilot then "✦ \($p.copilot)%" else empty end),
      (if $p.core    then "⇆ \($p.core)%"    else empty end),
      (if (.pullRequests.waitingOnYou // 0) > 0 then "⟲\(.pullRequests.waitingOnYou)" else empty end),
      (if (.actionsFailing // 0) > 0 then "✕\(.actionsFailing)" else empty end) ]
  | join(" ")' "$f"
```

## zsh

Add this to `~/.zshrc`:

```zsh
setopt PROMPT_SUBST
RPROMPT='%F{8}$(quotacat-prompt)%f'
```

## bash

Add this to `~/.bashrc`:

```bash
PS1='$(quotacat-prompt) '"$PS1"
```

## Starship

Add this to `~/.config/starship.toml`:

```toml
[custom.quotacat]
command = "quotacat-prompt"
when = "test -f \"$HOME/Library/Application Support/Quotacat/usage.json\""
format = "[$output]($style) "
style = "dimmed white"
```

## SwiftBar / xbar

Save this as `quotacat.5m.sh` in your plugins folder:

```bash
#!/bin/bash
export PATH="$HOME/.local/bin:/opt/homebrew/bin:$PATH"
echo "$(quotacat-prompt)"
```

## Just one number

```bash
# Actions percent
jq -r '.metrics[] | select(.kind=="actions") | .percent' ~/Library/Application\ Support/Quotacat/usage.json

# Budget left, in dollars
jq -r '.actionsBudget | (.amount - .spent) * 100 | round / 100 | "$\(.)"' ~/Library/Application\ Support/Quotacat/usage.json
```

## Notes

- The file is updated on every refresh (every 60 seconds by default).
- Check `updatedAt` if you want to ignore stale data, for example when Quotacat isn't running.
- The file contains usage numbers and your username only. It never contains a token.
