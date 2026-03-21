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

**Recommended: Use the plugin skill (all platforms)**

In Claude Code, run:
```
/line:configure token
```
Claude will ask for your Channel Secret and Access Token interactively and save them automatically.

**Manual setup (if the skill doesn't work)**

Create the config file with your tokens:

macOS / Linux:
```bash
mkdir -p ~/.claude/channels/line
cat > ~/.claude/channels/line/.env << 'EOF'
LINE_CHANNEL_SECRET=your_channel_secret_here
LINE_CHANNEL_ACCESS_TOKEN=your_access_token_here
EOF
chmod 600 ~/.claude/channels/line/.env
```

Windows (PowerShell):
```powershell
New-Item -ItemType Directory -Force -Path "$env:USERPROFILE\.claude\channels\line"
@"
LINE_CHANNEL_SECRET=your_channel_secret_here
LINE_CHANNEL_ACCESS_TOKEN=your_access_token_here
"@ | Set-Content "$env:USERPROFILE\.claude\channels\line\.env"
```

Replace `your_channel_secret_here` and `your_access_token_here` with the values you copied.

## Token Security

Tokens are stored in `~/.claude/channels/line/.env`. This file is:
- **Local only** — never uploaded or shared
- **Permission-locked** (chmod 600 on macOS/Linux) — only your user account can read it
- **Never exposed by Claude** — the MCP instructions explicitly forbid revealing credentials

If you accidentally leak a token, reissue a new one from the [LINE Developer Console](https://developers.line.biz/console/).

This is the same security model used by the official Discord and Telegram channel plugins.

## Next Step

Go back to the [README](../README.md#quick-setup) and continue from **Step 2: Install the plugin**.
