---
name: configure
description: Configure LINE channel plugin — set tokens, tunnel URL
user-invocable: true
allowed-tools: Read, Write, Bash(mkdir *), Bash(chmod *), Bash(cat *)
---

## Commands

### `/line:configure token`

Set LINE channel credentials.

**Steps:**
1. Ask the user for their **Channel Secret** (from LINE Developer Console → Basic settings)
2. Ask the user for their **Channel Access Token** (from LINE Developer Console → Messaging API)
3. Create the directory if it doesn't exist:
   ```bash
   mkdir -p ~/.claude/channels/line
   ```
4. Write the `.env` file with exact format (one KEY=VALUE per line, no spaces around `=`):
   ```bash
   cat > ~/.claude/channels/line/.env << 'EOF'
   LINE_CHANNEL_SECRET=<secret>
   LINE_CHANNEL_ACCESS_TOKEN=<token>
   EOF
   ```
5. Lock file permissions:
   ```bash
   chmod 600 ~/.claude/channels/line/.env
   ```
6. Confirm to the user that credentials are saved

### `/line:configure tunnel <URL>`

Set a custom tunnel URL instead of the auto-generated cloudflared tunnel.

**Steps:**
1. Read `~/.claude/channels/line/.env`
2. Add or update `LINE_TUNNEL_URL=<URL>` in the file
3. Write the file back with `chmod 600`
4. Confirm the tunnel URL is set
