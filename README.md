# LINE Channel for Claude Code

LINE Messaging API channel plugin for Claude Code — send and receive messages via LINE DMs and group chats with built-in access control, observer mode, and auto-tunnel.

## Prerequisites

- [Claude Code](https://docs.anthropic.com/en/docs/claude-code) v2.1.80+, authenticated with claude.ai
- [Bun](https://bun.sh) runtime (`bun --version`)
- [cloudflared](https://developers.cloudflare.com/cloudflare-one/connections/connect-networks/downloads/) for auto-tunnel (install: `brew install cloudflared`)
- A LINE Messaging API channel ([LINE Developer Console](https://developers.line.biz/console/))

## Quick Setup

> Default pairing flow for a single-user DM bot. See [ACCESS.md](./ACCESS.md) for groups and multi-user setups.

**1. Create a LINE Messaging API channel**

Go to the [LINE Developer Console](https://developers.line.biz/console/) and create a new **Messaging API** channel.

Under **Messaging API** settings:
- Copy the **Channel secret**
- Issue a **Channel access token** (long-lived)
- Disable **Auto-reply messages** and **Greeting messages** (Claude handles these)

**2. Install the plugin**

```
/plugin install claude-code-channel-line@leepoweii
```

**3. Configure credentials**

```
/line:configure token
```

This writes `LINE_CHANNEL_SECRET` and `LINE_CHANNEL_ACCESS_TOKEN` to `~/.claude/channels/line/.env`.

**4. Start with channels enabled**

```bash
claude --dangerously-load-development-channels plugin:claude-code-channel-line@leepoweii
```

The plugin will:
1. Start a local HTTP server for LINE webhooks
2. Create a cloudflared tunnel automatically
3. Set the webhook URL on LINE
4. Begin receiving messages

> **Note:** The LINE channel is not yet on the Claude Code official approved channels allowlist. You must use the `--dangerously-load-development-channels` flag. This flag only bypasses the allowlist check and does not skip other security checks.

**5. Pair your account**

Message your bot on LINE. It replies with a pairing code. Approve it in Claude Code:

```
/line:access pair <code>
```

You're connected! Messages from LINE now flow into your Claude Code session.

## Tunnel Options

| Setup | Command |
|-------|---------|
| Auto-tunnel (zero config) | `claude --dangerously-load-development-channels plugin:claude-code-channel-line@leepoweii` |
| Named tunnel (own domain) | `LINE_TUNNEL_URL=https://bot.example.com claude ...` |
| No tunnel (port exposed) | `LINE_NO_TUNNEL=1 LINE_PORT=8000 claude ...` |

## Group Chats

Groups are opt-in. When the bot joins a group, it replies with the group ID. Enable it:

```
/line:access allow C<GROUP_ID>
```

### Group Modes

**Filtered (default)** — Only messages that @mention the bot (or match a trigger prefix) are forwarded. Everything else is silently dropped.

**Observer** — All messages are buffered in memory. When a trigger arrives (mention or prefix), Claude receives the full conversation context alongside the trigger in a single notification.

```
/line:access set C<GROUP_ID> mode observer
```

### Trigger Options

| Setting | Behavior |
|---------|----------|
| `requireMention: true` (default) | Only @mentions trigger the bot |
| `triggerPrefix: "CC"` | Only messages starting with `CC` trigger (prefix is stripped) |
| `requireMention: false` | All messages forwarded (observer mode = forward all) |

### Auto-Flush (Observer Mode)

When buffered messages expire (60-min TTL) or hit the 200-message cap:

| Setting | Behavior |
|---------|----------|
| `autoFlush: "forward"` (default) | Expired messages sent to Claude as background context |
| `autoFlush: "discard"` | Expired messages silently dropped |

## Commands

| Command | Description |
|---------|-------------|
| `/line:configure token` | Set up LINE credentials |
| `/line:access pair <CODE>` | Approve a pairing request |
| `/line:access allow <ID>` | Add user or group to allowlist |
| `/line:access deny <ID>` | Remove user or disable group |
| `/line:access set <GROUP_ID> <field> <value>` | Set group config (mode, autoFlush, triggerPrefix, requireMention) |
| `/line:access list` | Show current access state |

## Tools

| Tool | Description |
|------|-------------|
| `reply` | Reply to a LINE message (free via reply token, falls back to push) |
| `push_message` | Send a proactive message (costs quota) |
| `get_profile` | Get user's display name and picture URL |

## Environment Variables

| Variable | Description |
|----------|-------------|
| `LINE_CHANNEL_SECRET` | Channel secret from LINE Developer Console |
| `LINE_CHANNEL_ACCESS_TOKEN` | Long-lived channel access token |
| `LINE_PORT` | HTTP server port (default: 3000) |
| `LINE_TUNNEL_URL` | Use a named tunnel instead of auto-tunnel |
| `LINE_NO_TUNNEL` | Set to `1` to disable tunnel entirely |
| `LINE_BOT_USER_ID` | Bot's user ID (auto-detected, fallback for @mention detection) |

Environment variables override the `.env` file at `~/.claude/channels/line/.env`.

## Development

```bash
bun install
bun test           # 66 tests
bunx tsc --noEmit  # type check
```

## License

MIT
