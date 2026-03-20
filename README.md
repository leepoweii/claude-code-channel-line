# LINE Channel for Claude Code

LINE Messaging API channel plugin for Claude Code — send and receive messages via LINE DMs and group chats with built-in access control, observer mode, and auto-tunnel.

## Prerequisites

- [Claude Code](https://docs.anthropic.com/en/docs/claude-code) v2.1.80+, authenticated with claude.ai
- [Bun](https://bun.sh) runtime (`bun --version`)
- [cloudflared](https://developers.cloudflare.com/cloudflare-one/connections/connect-networks/downloads/) for auto-tunnel (install: `brew install cloudflared`)
- A LINE Messaging API channel ([LINE Developer Console](https://developers.line.biz/console/))

## Quick Setup

**1. Create a LINE Messaging API channel**

Go to the [LINE Developer Console](https://developers.line.biz/console/) and create a new **Messaging API** channel.

Under **Messaging API** settings:
- Copy the **Channel secret**
- Issue a **Channel access token** (long-lived)
- Disable **Auto-reply messages** and **Greeting messages** (Claude handles these)

**2. Install the plugin**

```
/plugin marketplace add leepoweii/leepoweii
/plugin install line@leepoweii
```

**3. Configure credentials**

```
/line:configure token
```

This writes `LINE_CHANNEL_SECRET` and `LINE_CHANNEL_ACCESS_TOKEN` to `~/.claude/channels/line/.env`.

**4. Start with channels enabled**

```bash
claude --dangerously-load-development-channels plugin:line@leepoweii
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

Then lock down access so only your account can send messages:

```
/line:access list
```

You're connected! Messages from LINE now flow into your Claude Code session.

## Access Control

The plugin uses a sender allowlist to prevent unauthorized access and prompt injection. Only users you've explicitly approved can interact with Claude.

### How the Allowlist Works

| Context | Who can trigger Claude | How to add |
|---------|----------------------|------------|
| **DMs** | Users in `dms.allowlist` | Pairing or `/line:access allow U...` |
| **Groups** | Only DM-allowlisted users | Same — add the user to DM allowlist |
| **Groups (non-allowed)** | Cannot trigger | Their messages are buffered as context in observer mode, but never trigger a response |

### Managing the Allowlist

**Add a user via pairing (recommended for first-time setup):**

1. The user messages your bot on LINE
2. Bot replies with a 6-character pairing code and their user ID
3. In Claude Code, run:
   ```
   /line:access pair <code>
   ```

**Add a user directly (if you have their user ID):**

```
/line:access allow U1234abcd...
```

**Remove a user:**

```
/line:access deny U1234abcd...
```

**See current access state:**

```
/line:access list
```

This shows all allowlisted users, enabled groups, their settings, and pending pairing codes.

### Configuration File

Access state is stored in `~/.claude/channels/line/access.json`:

```json
{
  "dms": {
    "policy": "pairing",
    "allowlist": ["U1234abcd...", "U5678efgh..."],
    "pairing": {}
  },
  "groups": {
    "C9876efgh...": {
      "enabled": true,
      "requireMention": true,
      "mode": "observer",
      "autoFlush": "forward"
    }
  }
}
```

You can edit this file directly if needed. Changes are picked up on the next message.

## Group Chats

Groups are opt-in. When the bot is added to a group it hasn't been enabled for, it replies with the group ID and instructions.

**Enable a group:**

```
/line:access allow C<GROUP_ID>
```

**Disable a group:**

```
/line:access deny C<GROUP_ID>
```

### Security: Sender Gating in Groups

In groups, only users in the DM allowlist can trigger Claude. Other group members' messages are visible as conversation context (in observer mode) but can never trigger a response. This prevents prompt injection from unknown group members.

### Group Modes

**Filtered (default)** — Only messages that @mention the bot (or match a trigger prefix) are forwarded. Everything else is silently dropped.

**Observer** — All messages are buffered in memory. When an allowed user triggers (mention or prefix), Claude receives the full conversation context alongside the trigger in a single notification.

```
/line:access set C<GROUP_ID> mode observer
```

### Trigger Options

| Setting | Behavior |
|---------|----------|
| `requireMention: true` (default) | Only @mentions trigger the bot |
| `triggerPrefix: "CC"` | Only messages starting with `CC` trigger (prefix is stripped) |
| `requireMention: false` | All messages forwarded (observer mode = forward all) |

Set trigger options:

```
/line:access set C<GROUP_ID> triggerPrefix CC
/line:access set C<GROUP_ID> requireMention false
```

### Auto-Flush (Observer Mode)

When buffered messages expire (60-min TTL) or hit the 200-message cap:

| Setting | Behavior |
|---------|----------|
| `autoFlush: "forward"` (default) | Expired messages sent to Claude as background context |
| `autoFlush: "discard"` | Expired messages silently dropped |

```
/line:access set C<GROUP_ID> autoFlush discard
```

## Tunnel Options

| Setup | Command |
|-------|---------|
| Auto-tunnel (zero config) | `claude --dangerously-load-development-channels plugin:line@leepoweii` |
| Named tunnel (own domain) | `LINE_TUNNEL_URL=https://bot.example.com claude ...` |
| No tunnel (port exposed) | `LINE_NO_TUNNEL=1 LINE_PORT=8000 claude ...` |

## Commands

| Command | Description |
|---------|-------------|
| `/line:configure token` | Set up LINE credentials |
| `/line:access pair <CODE>` | Approve a pairing request |
| `/line:access allow <ID>` | Add user (`U...`) or group (`C...`) |
| `/line:access deny <ID>` | Remove user or disable group |
| `/line:access set <GROUP_ID> <field> <value>` | Set group config field |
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
bun test           # 67 tests
bunx tsc --noEmit  # type check
```

## License

MIT
