# telegram-bingo

**Production-hardened Telegram bridge for Claude Code** — everything the stock telegram plugin does, plus interactive button decisions, crash forensics, and storm protection. Battle-tested on a real multi-agent fleet since May 2026.

The MCP server logs into Telegram as a bot. Message the bot and it lands in your Claude Code session; Claude replies, reacts, edits, sends files — and can ask you **button-tap questions** you answer from your phone.

## Why this over the stock telegram plugin?

Every addition below was born from a real incident running multiple always-on agents:

| Capability | Stock plugin | telegram-bingo |
| --- | --- | --- |
| reply / react / edit_message / download_attachment | ✅ | ✅ |
| **`ask_decision`** — send a question with inline buttons; the human taps, the answer flows back into the session | — | ✅ |
| **`list_pending_decisions`** — see what's still waiting on a human | — | ✅ |
| Poller crash forensics — stderr + exit code captured to `poller.log`, 409 conflict detection | dies silently | ✅ |
| EPIPE self-devour guard — an orphaned poller once flooded logs at ~30 GB/min; now it detects the broken pipe and exits cleanly | infinite loop | ✅ |
| Message-storm circuit breaker + decision rate limiting | — | ✅ |
| Per-group `requireMention` / allowlist, hot-reloaded per message (no restart) | global only | ✅ |
| Forward/reply attribution + `text_link` URL surfacing in the `<channel>` notification | partial | ✅ |

## Prerequisites

- [Bun](https://bun.sh) — the MCP server runs on Bun. `curl -fsSL https://bun.sh/install | bash`

## Quick Setup

> Default pairing flow for a single-user DM bot. See [ACCESS.md](./ACCESS.md) for groups and multi-user setups.

**1. Create a bot with [@BotFather](https://t.me/BotFather)** — send `/newbot`, pick a display name and a unique username ending in `bot`. Copy the token (`123456789:AAHfiq...`, including the leading number and colon).

**2. Install the plugin** (inside a `claude` session):

```
/plugin marketplace add fateLiang/telegram-bingo
/plugin install telegram-bingo@telegram-bingo
/reload-plugins
```

**3. Give the server the token:**

```
/telegram-bingo:configure 123456789:AAHfiq...
```

Writes `TELEGRAM_BOT_TOKEN=...` to `~/.claude/channels/telegram/.env`. A shell env var of the same name takes precedence. To run multiple bots on one machine, point `TELEGRAM_STATE_DIR` at a different directory per instance.

**4. Relaunch with the channel flag** — the server won't connect without it:

```sh
claude --dangerously-load-development-channels plugin:telegram-bingo@telegram-bingo
```

> Plain `--channels` only loads channel plugins on the approved-channels allowlist. To use it, add this plugin to `allowedChannelPlugins` in managed/policy settings first:
> ```json
> { "allowedChannelPlugins": [ { "plugin": "telegram-bingo", "marketplace": "telegram-bingo" } ] }
> ```

**5. Pair.** DM your bot — it replies with a 6-character code. In your session:

```
/telegram-bingo:access pair <code>
```

**6. Lock it down.** Pairing is for capturing IDs. Once you're in, switch to allowlist so strangers don't get pairing-code replies: `/telegram-bingo:access policy allowlist`.

## Tools exposed to the assistant

| Tool | Purpose |
| --- | --- |
| `reply` | Send text and/or files to a chat. `reply_to` for native threading; auto-chunks long text; images send as photos, other files as documents (≤50 MB). Returns sent message ID(s). |
| `react` | Emoji reaction on a message (Telegram's fixed whitelist only: 👍 👎 ❤ 🔥 👀 …). |
| `edit_message` | Edit the bot's own earlier message — ideal for "working…" → result updates. |
| `download_attachment` | Fetch a document/audio/video by `file_id` to a local path the assistant can `Read`. |
| `ask_decision` | Post a question with inline buttons. The human taps one; the choice is surfaced back into the session as a notification. Rate-limited. |
| `list_pending_decisions` | List decisions still awaiting a human tap. |

Inbound messages trigger a typing indicator automatically. Inbound photos are downloaded to `~/.claude/channels/telegram/inbox/` and the local path is included in the `<channel>` notification.

## Access control

See **[ACCESS.md](./ACCESS.md)** for DM policies, group allowlists, per-group mention gating, delivery config, and the `access.json` schema. `access.json` is re-read on every message — changes apply without a restart.

## Operational notes

- **Crash forensics**: the poller tees its stderr and exit code into `$TELEGRAM_STATE_DIR/poller.log`. A silent death always leaves evidence (409 conflict, polling error, abrupt kill).
- **409 = two sessions, one token**: Telegram allows exactly one poller per bot token. If two Claude sessions load the same bot, the newer one wins and the log shows 409s. Run extra agents with a different token or without the channel.
- **No history or search**: Telegram's Bot API exposes neither. The bot only sees messages as they arrive.

## License

Apache-2.0. Derived from the `telegram` plugin in [anthropics/claude-plugins-official](https://github.com/anthropics/claude-plugins-official) — see [NOTICE](./NOTICE) for attribution. All hardening and new capabilities © 2026 [fateLiang](https://github.com/fateLiang).
