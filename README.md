# ✦ Infinity Bot V4 — WhatsApp Edition

Multi-slot WhatsApp bot with NC, spam, react, group tools, and persistent pair reconnection.

---

## 🚀 Deploy to Render (Free)

### Step 1 — Push to GitHub

```bash
git init
git add .
git commit -m "Infinity Bot V4"
git remote add origin https://github.com/YOUR_USERNAME/infinity-bot.git
git push -u origin main
```

### Step 2 — Create Render Service

1. Go to [render.com](https://render.com) → **New → Web Service**
2. Connect your GitHub repo
3. Render auto-detects `render.yaml` — click **Deploy**

### Step 3 — Set Environment Variables in Render Dashboard

| Variable | Value | Description |
|---|---|---|
| `BOT_COUNT` | `1` | How many bot slots to start |
| `BOT1_PHONE` | `919876543210` | Phone number for Bot 1 (country code + number, no `+`) |
| `BOT2_PHONE` | `911234567890` | Phone for Bot 2 (if BOT_COUNT=2) |

> **Tip:** You can also leave `BOT1_PHONE` empty and use the `/pair` command from WhatsApp after first boot.

### Step 4 — Enter Pair Code

After deploy, check **Render logs**. You'll see:
```
╔══════════════════════════════╗
║   🔑 INFINITY BOT 1 PAIR CODE ║
╠══════════════════════════════╣
║         XXXX-XXXX            ║
╚══════════════════════════════╝
👉 WhatsApp → Linked Devices → Link with Phone Number
```

Enter the code in WhatsApp → Linked Devices → Link with Phone Number.

---

## ♾️ Persistent Pairs — How It Works

- When you `/pair 919876543210`, the number is saved to `data/pairs.json`
- On every restart, **all saved slots reconnect automatically** — no manual input needed
- If a slot logs out, it's removed from `pairs.json` automatically
- Use `/listpairs` to see all active slots
- Use `/removepair <slot>` to remove a slot

---

## 🛠️ Local Development

```bash
npm install
node infinity_bot.js
# Follow the interactive prompts
```

---

## 📋 Commands

| Command | Description |
|---|---|
| `/owner` | Claim ownership (first DM only) |
| `/pair <number>` | Add a new bot slot |
| `/listpairs` | Show all paired numbers |
| `/removepair <slot>` | Remove a paired slot |
| `/gcnc <text>` | RAID name changer |
| `/ncbaap <text>` | GOD LEVEL name changer |
| `/infinity <text>` | Infinity emoji NC |
| `/infinitygodspeed <text>` | Max speed NC |
| `/domainexpansiongcnc <text>` | Domain Expansion |
| `/spam <text>` | Start spam |
| `/autoreact` | Random react on all messages |
| `/heartreact on` | ❤️ react on all messages |
| `/welcome on` | Welcome new members |
| `/tagall` | Tag all group members |
| `/help` | Full command list |

---

## ⚠️ Notes

- **Free Render tier** spins down after 15 min inactivity — upgrade to Starter ($7/mo) to keep it always online
- Auth sessions are stored in `auth_bot_N/` folders — Render's disk keeps these persistent
- Never commit `auth_bot_*/` folders to GitHub (already in `.gitignore`)
