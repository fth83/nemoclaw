# NemoClaw Setup Guide
## Fresh Install with Telegram Integration
**Platform:** Ubuntu 22.04+ | **Tested:** March 2026

---

## Prerequisites

Before you start, make sure you have:
- Ubuntu 22.04 LTS or later
- Docker installed and running
- A Telegram bot token (see Step 6)
- An NVIDIA API key from [build.nvidia.com](https://build.nvidia.com/settings/api-keys)

---

## Step 1 — Install NVM and Node.js

```bash
curl -o- https://raw.githubusercontent.com/nvm-sh/nvm/v0.39.7/install.sh | bash
source ~/.bashrc
nvm install 25
nvm use 25
```

---

## Step 2 — Install OpenShell

```bash
curl -fsSL https://get.openshell.ai | bash
source ~/.bashrc
which openshell
```

---

## Step 3 — Install NemoClaw

```bash
npm install -g nemoclaw
which nemoclaw
```

---

## Step 4 — Run the Onboarding Wizard

```bash
nemoclaw onboard
```

Follow the prompts:
- **Sandbox name:** choose a name e.g. `my-assistant`
- **Model:** press Enter to select default (Nemotron 3 Super 120B)
- **NVIDIA API Key:** paste your key starting with `nvapi-`
- **Apply suggested presets (pypi, npm)?** press `Y`

When complete you should see:
```
Sandbox      my-assistant (Landlock + seccomp + netns)
Model        nvidia/nemotron-3-super-120b-a12b (NVIDIA Cloud API)
=== Installation complete ===
```

---

## Step 5 — Fix Network Policy (Allow PyPI and Web Access)

Get the current policy:
```bash
openshell policy get my-assistant --full > ~/policy.yaml
```

Then open `~/policy.yaml` and add these entries under `network_policies:`, or
run the following to append them directly:

```bash
cat >> ~/policy.yaml << 'EOF'
  web:
    name: web
    endpoints:
    - host: "*.google.com"
      port: 443
      access: full
    - host: "*.youtube.com"
      port: 443
      access: full
    - host: "*.wikipedia.org"
      port: 443
      access: full
  whatsapp:
    name: whatsapp
    endpoints:
    - host: "*.whatsapp.net"
      port: 443
      access: full
    - host: "*.whatsapp.com"
      port: 443
      access: full
    - host: web.whatsapp.com
      port: 443
      access: full
EOF
```

Apply the updated policy:
```bash
openshell policy set my-assistant --policy ~/policy.yaml
```

---

## Step 6 — Create a Telegram Bot

1. Open Telegram and search for **@BotFather**
2. Send `/newbot`
3. Enter a display name (e.g. `My Assistant`)
4. Enter a username ending in `bot` (e.g. `myassistant_nemo_bot`)
5. Copy the token BotFather gives you — it looks like:
   `7123456789:AAFxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxx`

---

## Step 7 — Start the Telegram Bridge

```bash
export TELEGRAM_BOT_TOKEN="YOUR_BOT_TOKEN_HERE"
nemoclaw start
```

You should see:
```
[services] telegram-bridge started (PID xxxxxx)
Telegram:    bridge running
```

---

## Step 8 — Auto-Start on Every Terminal Open

```bash
echo 'export TELEGRAM_BOT_TOKEN="YOUR_BOT_TOKEN_HERE"' >> ~/.bashrc
echo 'pgrep -f telegram-bridge > /dev/null || nemoclaw start' >> ~/.bashrc
```

---

## Step 9 — Test Everything

**Test the agent via CLI:**
```bash
nemoclaw my-assistant connect
```

Inside the sandbox:
```bash
openclaw agent --agent main --local -m "hello, are you working?" --session-id s1
```

**Test via Telegram:**
Open your bot in Telegram and send it a message. It should respond.

**Test the interactive TUI:**
```bash
# Inside the sandbox
openclaw tui
```

---

## Daily Use Commands

### From your host terminal:
```bash
# Start services (Telegram bridge)
nemoclaw start

# Stop services
nemoclaw stop

# Check sandbox health
nemoclaw my-assistant status

# Enter the sandbox
nemoclaw my-assistant connect

# View sandbox logs
nemoclaw my-assistant logs
```

### From inside the sandbox:
```bash
# Single message to agent
openclaw agent --agent main --local -m "your message" --session-id s1

# Continue a conversation (same session = same context)
openclaw agent --agent main --local -m "follow up" --session-id s1

# Interactive TUI chat
openclaw tui

# Check OpenClaw health
openclaw doctor
```

---

## Troubleshooting

| Problem | Fix |
|---|---|
| `sandbox not found` | Run `nemoclaw onboard` again |
| `port 8080 already in use` | Run `docker stop openshell-cluster-openshell && docker rm openshell-cluster-openshell` then retry |
| Telegram not responding | Check `nemoclaw status` and re-run `nemoclaw start` |
| Policy blocking pip/npm | Re-apply `~/policy.yaml` with `openshell policy set my-assistant --policy ~/policy.yaml` |
| Need a clean reset | Run `nemoclaw my-assistant destroy`, delete `~/.nemoclaw` and `~/.config/openshell`, then re-run `nemoclaw onboard` |

---

## Notes

- NemoClaw 0.1.0 is **early alpha** — expect rough edges
- WhatsApp channel is **not yet functional** in this version — use Telegram
- Browser-based UI at `http://127.0.0.1:18789` is **not accessible** from host browser in this version
- The `openclaw channels` command for WhatsApp/Telegram is **not implemented** — use `nemoclaw start` for Telegram instead
- PyPI and npm installs inside the sandbox may still be restricted depending on policy version
