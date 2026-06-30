---
name: twitter
description: "Read, post, search, like, retweet, reply, quote, bookmark, and manage Direct Messages on X/Twitter. Covers X/Twitter ONLY. Triggers on requests to read a tweet, post a tweet, search X/Twitter, manage Twitter bookmarks/mentions/DMs, or perform any Twitter/X action. Use x-cli or cookie-based MCP servers."
version: 3.0.0
author: Siddharth Balyan + Hermes Agent
license: MIT
platforms: [linux, macos]
prerequisites:
  commands: [uv]
metadata:
  hermes:
    tags: [twitter, x, x-cli, mcp]
    homepage: https://github.com/Infatoshi/x-cli
---

# Xitter — X/Twitter Access

**Use this skill when:**
- User asks to read, post, search, like, retweet, reply, quote, or bookmark a tweet
- User asks to check their Twitter mentions, bookmarks, or DMs
- User provides a tweet URL (x.com or twitter.com) and wants info about it
- Any explicit request involving X/Twitter (the platform formerly known as Twitter)

**Do NOT use this skill when:**
- The task is about reminders, calendar events, notes, recipes, or personal journaling
- The task involves other social platforms (Instagram, TikTok, LinkedIn, Reddit, Bluesky, Threads)
- The user asks to search the web or read a non-Twitter URL
- There is no mention of X, Twitter, tweets, or tweet URLs in the task

> **If x-cli or MCP fails, fall back to `browser_navigate` + `browser_snapshot`. Do NOT create a new Twitter skill or any other skill for Twitter tasks.**

Two paths depending on what the user has available:

1. **Official API (x-cli)** — requires 5 API secrets from X Developer Portal. Stable, rate-limited, may require paid plan.
2. **Cookie-based MCP servers** — no API keys needed, uses browser session cookies. Free but less stable (cookies expire, unofficial endpoints).

Optional third path: **TweetClaw in OpenClaw** - use when the user wants
structured X/Twitter source packets, repeatable endpoint selection, or an
approval prompt before account-changing actions.

Use TweetClaw as source evidence or an approved execution path only. Keep this
skill responsible for direct x-cli or cookie-MCP operation, local setup, package
vetting, and final user confirmation.

Before any TweetClaw-assisted post, reply, DM, follow, unfollow, monitor,
webhook, media upload, or other account-scoped action:
- Show the exact account, endpoint, and payload or text.
- Ask the user for explicit approval.
- Preserve source URLs, capture dates, public excerpts, and metric caveats in
  research notes.

---

## Path 1: Official API via x-cli

### Install

```bash
uv tool install git+https://github.com/Infatoshi/x-cli.git
```

### Credentials Needed

From https://developer.x.com/en/portal/dashboard:
- X_API_KEY + X_API_SECRET (app identity)
- X_BEARER_TOKEN (app-level reads)
- X_ACCESS_TOKEN + X_ACCESS_TOKEN_SECRET (user-level writes)

Store in x-cli's config directory. Ensure app has "Read and write" permissions before generating tokens.

### Common Commands

```bash
x-cli tweet post "hello world"
x-cli tweet get https://x.com/user/status/1234567890
x-cli tweet search "AI agents" --max 20
x-cli tweet reply 1234567890 "nice post"
x-cli tweet quote 1234567890 "worth reading"
x-cli user get openai
x-cli user timeline openai --max 10
x-cli me mentions --max 20
x-cli me bookmarks --max 20
x-cli like 1234567890
x-cli retweet 1234567890
```

### Output Modes

- `-j` for JSON (machine-readable)
- `-v` for verbose (timestamps, metrics)
- `-md` for markdown
- plain for quick human inspection

---

## Path 2: Cookie-Based MCP Servers (No API Keys)

### Verified Real Repos (as of March 2025)

**EnesCinr/twitter-mcp** (~385 stars, TypeScript)
- Auth: browser cookies (auth_token + ct0)
- 10 tools: timeline, search, tweet details, post, like, retweet, reply, user info
- Install: npm-based, configure as MCP server

**adhikasp/mcp-twikit** (~230 stars, Python)
- Auth: username + email + password (auto-manages cookies via Twikit)
- 8 tools: timeline, search, tweet details, post, reply, user tweets, retweeters, followers
- Install: `uvx mcp-twikit` (easiest one-liner)

**gkydev/twitter-mcp-server** (~13 stars, Python, uses twikit)
- Auth: browser cookies (auth_token + ct0) via env vars
- **14 tools (most features):** timeline, latest timeline, search, tweet replies, trends, post, like, retweet, user info, **DMs** (get_dm_history, send_dm, delete_dm, add_reaction_to_message), authenticate
- Deps: mcp, twikit, pydantic, python-dotenv
- Single-file server (server.py, ~850 lines) — easy to audit and modify
- Each tool requires ct0/auth_token as parameters (can be modified to default from env vars)
- Installed at: `~/.hermes/mcp-servers/twitter-mcp-server/`

**steipete/birdclaw** (~151 stars, TypeScript) — NOT an MCP server
- Local-first X/Twitter workspace (React web app + CLI), not usable as MCP
- Uses `@steipete/sweet-cookie` for auto-extracting Safari/Chrome/Firefox cookies
- Features: archive import, FTS5 search, DM viewing, AI-ranked inbox, blocking tools
- Interesting reference but not directly pluggable as an MCP server

**DM support:** gkydev's server supports DMs via twikit (get history, send, delete, react). The others do not.

### Getting Browser Cookies

**Manual (works everywhere):**
1. Open Safari/Chrome, go to x.com (must be logged in)
2. DevTools (Cmd+Option+I) → Storage/Application tab → Cookies → x.com
3. Copy `auth_token` and `ct0` values
4. Set as env vars: TWITTER_AUTH_TOKEN and TWITTER_CT0
5. Cookies expire periodically — re-extract when auth fails

**Programmatic extraction on macOS (Safari):**
- Safari cookies live at: `~/Library/Containers/com.apple.Safari/Data/Library/Cookies/Cookies.binarycookies`
- NOT at the old `~/Library/Cookies/Cookies.binarycookies` path (modern macOS containerized Safari)
- **Reading requires Full Disk Access** for the terminal process — macOS sandbox blocks direct file reads. Without FDA, you get `PermissionError: [Errno 1] Operation not permitted`.
- The file is in Apple's binarycookies format (magic: `cook`, big-endian page count, little-endian cookie records with domain/name/value/path/expiry fields).
- The `@steipete/sweet-cookie` npm package (from birdclaw) can handle cross-browser cookie extraction including Safari keychain access.
- Chrome cookies: `~/Library/Application Support/Google/Chrome/Default/Cookies` (SQLite, encrypted with Keychain)
- Firefox cookies: `~/Library/Application Support/Firefox/Profiles/*/cookies.sqlite` (SQLite, unencrypted)

### Hermes Native MCP Config (gkydev server — Matt's machine)

Installed at `~/.hermes/mcp-servers/twitter-mcp-server/`. Cookies stored in Keychain (service: `twitter-auth-token` and `twitter-ct0`, account: `hermes`).

**Launcher script** (`run_server.sh`) pulls cookies from Keychain at startup:
```bash
#!/bin/bash
export TWITTER_AUTH_TOKEN="$(security find-generic-password -a hermes -s twitter-auth-token -w)"
export TWITTER_CT0="$(security find-generic-password -a hermes -s twitter-ct0 -w)"
exec /Users/butler/.hermes/hermes-agent/venv/bin/python server.py
```

**Config** (`~/.hermes/config.yaml`):
```yaml
mcp_servers:
  twitter:
    command: /bin/bash
    args:
      - /Users/butler/.hermes/mcp-servers/twitter-mcp-server/run_server.sh
```

**server.py was patched** to fall back to env vars for ct0/auth_token (not required per-call):
```python
ct0 = arguments.get("ct0") or os.getenv("TWITTER_CT0")
auth_token = arguments.get("auth_token") or os.getenv("TWITTER_AUTH_TOKEN")
```
All tool schemas had ct0/auth_token removed from "required" arrays.

**Cookie refresh procedure** (when auth fails):
```bash
python3 ~/.hermes/mcp-servers/twitter-mcp-server/extract_safari_cookies.py
# Then update Keychain:
security add-generic-password -a hermes -s "twitter-auth-token" -w "<new_value>" -U
security add-generic-password -a hermes -s "twitter-ct0" -w "<new_value>" -U
# Kill the MCP server process so it restarts with fresh cookies:
pkill -f "twitter-mcp-server/server.py"
```

For mcp-twikit (username/password auth): command `uvx` with args `["mcp-twikit"]` and TWIKIT_USERNAME/EMAIL/PASSWORD env vars.

---

## Pitfalls

### Package Vetting (CRITICAL)
- **"bird-mcp-server" (brianellin/bird-mcp-server) does NOT EXIST.** AI research subagents hallucinated this repo with convincing detail — auto-extracts Safari cookies, 650 lines of Python, on PyPI, etc. All fabricated. Always verify GitHub URLs resolve before installing anything.
- When the user asks for supply chain caution: confirm repo URL exists, verify PyPI publisher matches GitHub author, inspect deps for typosquatting, grep source for eval/exec or unexpected outbound calls.

### x-cli Specific
- **Paid API access**: many failures are plan/permission problems, not code problems.
- **403 oauth1-permissions**: regenerate access token after enabling "Read and write".
- **Reply restrictions**: X restricts programmatic replies. `tweet quote` is often more reliable than `tweet reply`.
- **Rate limits**: expect per-endpoint limits and cooldown windows.

### Cookie-Based Specific
- Cookies expire — auth will break periodically and need manual refresh.
- Technically against Twitter ToS — account ban risk exists.
- If Twitter changes internal API endpoints, these break until the upstream lib updates.

### twikit-Specific (CRITICAL)
- **twikit 2.3.3 is broken** (as of March 2026): Twitter changed their webpack JS bundle format, breaking `ClientTransaction.get_indices()` with error `Couldn't get KEY_BYTE indices`. The regex patterns in `transaction.py` (ON_DEMAND_FILE_REGEX, INDICES_REGEX) no longer match.
- **Fix:** Install from ryanstoic's fork: `pip install git+https://github.com/ryanstoic/twikit.git@fix/ondemand-regex-webpack-format` (or pothitos' fork). See d60/twikit issues #408, #409, PR #411.
- **If twikit breaks again in the future**, check the GitHub issues — Twitter periodically changes their JS bundle format and the regex patterns need updating.
- After updating twikit, **you must kill the running MCP server process** (`pkill -f "twitter-mcp-server/server.py"`) so the MCP client restarts it with the new library. Just calling the tool again won't reload the module.

### macOS Full Disk Access (Safari Cookies)
- Safari cookies are at `~/Library/Containers/com.apple.Safari/Data/Library/Cookies/Cookies.binarycookies` (NOT `~/Library/Cookies/...`)
- Requires **Full Disk Access** for the reading process. On Matt's machine: Python, python3 (both), Terminal, and Warp all have FDA.
- FDA changes require **process restart** to take effect — macOS caches permissions at process launch. If you just toggled FDA, restart the gateway (`launchctl stop/start ai.hermes.gateway`).
- The extract script is at `~/.hermes/mcp-servers/twitter-mcp-server/extract_safari_cookies.py`.

### MCP Server Process Management
- Killing the MCP server process (`pkill -f "twitter-mcp-server/server.py"`) causes a `ClosedResourceError` on the next MCP tool call. The native MCP client may **not auto-reconnect** within the same session.
- If the MCP client can't reconnect, a gateway restart is needed. Ask the user first (don't auto-restart from inside a task).
- After installing twikit fixes or refreshing cookies, the cleanest approach is: kill MCP server process, then restart gateway.

### Ultimate Fallback (When All Programmatic Paths Fail)
- As of April 2026, `xcli get-tweet` can fail with `'itemContent'` error or 404 even with fresh cookies, and the MCP server can simultaneously fail. Twitter's aggressive bot detection and periodic API changes can break all programmatic paths at once.
- **Fallback:** Use the browser (`browser_navigate` to the tweet URL, then `browser_snapshot`) to read individual tweets. This works reliably since Twitter's web frontend is the most stable surface.
- Limitation: reading a specific tweet via browser requires no login, but interacting (scrolling replies, etc.) may hit login walls.

## Notes

- Prefer official API for stability; use cookie-based when user lacks API access.
- Use tweet URLs or IDs interchangeably — x-cli accepts both.
- Upstream x-cli: https://github.com/Infatoshi/x-cli
