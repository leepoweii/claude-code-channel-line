# Step 3: Get Tokens

Get your Channel Secret and Channel Access Token from the LINE Developer Console.

**Interactive guide with screenshots:** [View on Tango](https://app.tango.us/app/workflow/Get-LINE-Bot-credentials-ce7105c4ecb845b9b43b37e690c3e2ee)

## Steps

1. Go to [LINE Developer Console](https://developers.line.biz/console/)
2. Click on your **Provider**
3. Click on your **Channel** (Messaging API)
4. On the **Basic settings** tab, scroll down to find **Channel secret** — copy it
5. Switch to the **Messaging API** tab
6. Scroll to **Channel access token** and click **Issue** — copy the generated token
7. (Optional) The **Webhook URL** section can be left empty — the plugin sets it automatically

> If you accidentally leak a token, you can reissue a new one from the same page.

## Configure Tokens

You have two options:

### Option A: Use Claude Code (recommended)

In Claude Code, run:

```
/line:configure token
```

Claude will ask you to paste the Channel Secret and Access Token. It saves them automatically.

### Option B: Edit the file directly

```bash
mkdir -p ~/.claude/channels/line
nano ~/.claude/channels/line/.env
```

Paste this content (replace with your actual values):

```
LINE_CHANNEL_SECRET=your_channel_secret_here
LINE_CHANNEL_ACCESS_TOKEN=your_access_token_here
```

Save and exit (`Ctrl+X` → `Y` → `Enter` in nano).

## Token Security

Tokens are stored in `~/.claude/channels/line/.env`:

- **Local only** — never uploaded or shared
- **Permission-locked** (chmod 600) — only your user account can read it
- **Never exposed by Claude** — the MCP instructions explicitly forbid revealing credentials

This is the same security model used by the official Discord and Telegram channel plugins.

> **Supported platforms:** macOS and Linux (including WSL). Native Windows is not supported.

## Next Step

Go back to the [README](../README.md#quick-setup) and continue from **Step 2: Install the plugin**.
