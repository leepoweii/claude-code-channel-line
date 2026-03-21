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

## Where Are Tokens Stored?

When you run `/line:configure token` in Claude Code, the tokens are saved to:

```
~/.claude/channels/line/.env
```

This file is:
- **Local only** — never uploaded or shared
- **Permission-locked** (chmod 600) — only your user account can read it
- **Never exposed by Claude** — the MCP instructions explicitly forbid revealing credentials

This is the same security model used by the official Discord and Telegram channel plugins.

## Next Step

Go back to the [README](../README.md#quick-setup) and continue from **Step 2: Install the plugin**.
