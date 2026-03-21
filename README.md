# LINE Channel for Claude Code

LINE Messaging API channel plugin for Claude Code — send and receive messages via LINE DMs and group chats with built-in access control, observer mode, and auto-tunnel.

## Agent-Guided Setup

> **New to this?** Just paste this to your Claude Code session and let Claude guide you:
>
> ```
> Help me install the LINE channel plugin from https://github.com/leepoweii/claude-code-channel-line
> Read the README and walk me through each step.
>
> First, check if I have the prerequisites (Bun, cloudflared). Install anything missing.
>
> Then, help me create a LINE bot. If I don't have a LINE Developer account yet, walk me through these 3 guides (give me the links and open them for me):
> 1. Create LINE Official Account: https://app.tango.us/app/workflow/Create-LINE-Official-Account-bcb29bafb4394e529219413673e59061
> 2. Enable Messaging API: https://app.tango.us/app/workflow/Enable-Messaging-API-in-LINE-Official-Account-Manager-94cf2b025ff8475094caae548be28c54
> 3. Get tokens: https://app.tango.us/app/workflow/Get-LINE-Bot-credentials-ce7105c4ecb845b9b43b37e690c3e2ee
>
> Key LINE URLs I'll need:
> - LINE Official Account Manager: https://manager.line.biz/
> - LINE Developer Console: https://developers.line.biz/console/
>
> After I have my Channel Secret and Channel Access Token, help me:
> 1. Install the plugin (`/plugin marketplace add` + `/plugin install`)
> 2. Configure credentials (`/line:configure token`)
> 3. Tell me the exact command to restart Claude Code with the channel enabled
> 4. After restarting, help me pair my LINE account and lock down access with `/line:access policy allowlist`
> ```
>
> Claude will check your system, install missing tools, and walk you through the full setup interactively.

## Prerequisites

> **Supported platforms:** macOS and Linux (including WSL on Windows). Native Windows is not supported.

Install these before setting up the plugin:

```bash
# Claude Code (requires Node.js 18+)
npm i -g @anthropic-ai/claude-code

# Bun runtime
curl -fsSL https://bun.sh/install | bash

# cloudflared (for auto-tunnel)
# macOS:
brew install cloudflared
# Linux:
curl -fsSL https://github.com/cloudflare/cloudflared/releases/latest/download/cloudflared-linux-amd64 -o /usr/local/bin/cloudflared && chmod +x /usr/local/bin/cloudflared
```

You also need a **LINE Messaging API channel**. See step 1 below.

## Quick Setup

**1. Create a LINE bot and get tokens**

Follow these guides if you need help (screenshot walkthroughs):

1. [Create LINE Official Account](https://app.tango.us/app/workflow/Create-LINE-Official-Account-bcb29bafb4394e529219413673e59061)
2. [Enable Messaging API](https://app.tango.us/app/workflow/Enable-Messaging-API-in-LINE-Official-Account-Manager-94cf2b025ff8475094caae548be28c54)
3. [Get Channel Secret + Access Token](https://app.tango.us/app/workflow/Get-LINE-Bot-credentials-ce7105c4ecb845b9b43b37e690c3e2ee)

You need two values: **Channel Secret** and **Channel Access Token**.

**2. Install the plugin**

In Claude Code, run:

```
/plugin marketplace add leepoweii/leepoweii
/plugin install line@leepoweii
```

**3. Configure credentials**

In Claude Code, run:

```
/line:configure token
```

Claude will ask for your Channel Secret and Channel Access Token. Paste them in.

This saves credentials to `~/.claude/channels/line/.env`.

**4. Start with channels enabled**

Exit Claude Code and restart with the channel flag:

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

Open LINE and message your bot. It replies with a pairing code and your user ID.

Back in Claude Code, approve it:

```
/line:access pair <code>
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

## Known Limitations

- **Text messages only** — images, stickers, video, audio, and file attachments are received but forwarded as text descriptions (e.g., `(image)`, `(sticker)`). Claude cannot view or download media content.
- **No message history** — LINE's Bot API has no history/search endpoint. Claude only sees messages as they arrive while the session is open.
- **Single session** — one LINE bot connects to one Claude Code session. For multi-session setups, use separate LINE bots or a custom router.
- **macOS and Linux only** — native Windows is not supported. Use WSL on Windows.

## Development

```bash
bun install
bun test           # 67 tests
bunx tsc --noEmit  # type check
```

## License

MIT
