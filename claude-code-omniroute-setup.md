# 🚀 Claude Code + OmniRoute — Free Tokens Setup Guide

> Route Claude Code through free-tier AI providers (OpenRouter, Kiro, AntiGravity, NVIDIA NIM, and more) using **OmniRoute** as a local gateway — no Anthropic billing required.

![Platform](https://img.shields.io/badge/platform-Windows%20%7C%20macOS%20%7C%20Linux-blue)
![Cost](https://img.shields.io/badge/cost-%240-brightgreen)
![Status](https://img.shields.io/badge/status-personal%20projects%20only-orange)

Based on the setup process from **Amidia AI & Tech**.

---

## ⚠️ Read This First

> [!WARNING]
> This routes your prompts and code through third-party servers you don't control (OmniRoute, plus whichever upstream provider — OpenRouter, Kiro, AntiGravity, NVIDIA — happens to serve a given request).
>
> - ✅ Safe for: personal projects, learning, portfolio work, experimentation
> - ❌ Avoid for: client work, NDA'd code, anything containing credentials, proprietary infrastructure configs, or sensitive business data

> [!NOTE]
> This is a separate, isolated Claude Code profile (`.claude-omniroute`). It will **not** interfere with your normal Claude Code config or your local Ollama setup — they can coexist.

---

## 📋 Table of Contents

1. [Prerequisites](#-step-1-install-prerequisites)
2. [Install & Launch OmniRoute](#-step-2-install-and-launch-omniroute)
3. [Connect Free AI Providers](#-step-3-connect-free-ai-providers-to-omniroute)
4. [Create a Model Combo](#-step-4-create-a-model-combo-in-omniroute)
5. [Generate Your API Key](#-step-5-generate-your-local-api-key)
6. [Install Claude Code](#-step-6-install-claude-code)
7. [Configure Claude Code](#️-step-7-configure-claude-code-to-use-omniroute)
8. [Verification](#-verification)
9. [Troubleshooting](#-troubleshooting)

---

## 🛠️ Step 1: Install Prerequisites

| Tool | Purpose | Link |
|---|---|---|
| **VS Code** | Code editor + integrated terminal | [code.visualstudio.com](https://code.visualstudio.com/) |
| **Node.js** | JavaScript runtime (required for OmniRoute) | [nodejs.org](https://nodejs.org/) |

Install both like any standard application for your OS.

---

## 🔌 Step 2: Install and Launch OmniRoute

OmniRoute is a **local gateway** — it runs on your machine and pretends to be Anthropic's API, but actually forwards your requests to whichever free providers you connect.

```bash
npm install -g omniroute
```
> Safe to ignore any warnings that appear during install.

Start the server:
```bash
omniroute
```

Open the dashboard URL it prints (usually `http://localhost:20128/dashboard`) in your browser.

**Default login password:** `CHANGEME` (all caps) — change this in settings afterward.

---

## 🔗 Step 3: Connect Free AI Providers to OmniRoute

Go to **OmniProxy → Providers** in the dashboard and add:

<details>
<summary><strong>Provider 1 — OpenRouter</strong></summary>

1. Search **OpenRouter** → **Add Connection** → name it (e.g. `amidia`)
2. Sign up at OpenRouter → **Get API Key** → **New Key** → set name/expiration → **Create**
3. Paste the key into OmniRoute → **Check**
4. Toggle **"Import only free models"** ON → **Save**
</details>

<details>
<summary><strong>Provider 2 — OpenCode Free</strong></summary>

No authentication needed. Click it and it immediately adds free models (DeepSeek, Mixtral, etc.)
</details>

<details>
<summary><strong>Provider 3 — Kiro AI</strong></summary>

**Add Connection** → **Continue with Google** → authorize. Unlocks Claude Sonnet 4.5 / Haiku access.
</details>

<details>
<summary><strong>Provider 4 — AntiGravity</strong></summary>

**Add Connection** → **I Understand** → authorize with Gmail. Unlocks Claude Opus 4.6 Thinking, Sonnet 4.6, Gemini 3.6 Flash.
</details>

<details>
<summary><strong>Provider 5 — NVIDIA NIM</strong></summary>

**Add Connection** → sign up at NVIDIA NIM developer site → find a model (e.g. GLM 5.2) → **Get API Key** → **Generate Key**
Paste into OmniRoute → toggle **"Import only free models"** → **Save**
</details>

> 💡 **Tip:** Use **Test Model** next to each entry to confirm it works. A few errors are normal — OmniRoute auto-skips incompatible models.

---

## 🔀 Step 4: Create a Model Combo in OmniRoute

A **Combo** is a prioritized fallback stack — if one model fails or runs out of free credits, OmniRoute instantly tries the next.

1. **Combos** → **Create your first combo** → select **Free Stack ($0)** template
2. Name it (e.g. `amidia-ai`) — **remember this name**, you'll need it later
3. Select a provider (e.g. AntiGravity) → add models
4. Reorder with ▲▼ arrows — put your best pick (e.g. Claude Sonnet 4.5 / Opus 4.6) at the top
5. **Select Model** to pull in more models from other connected providers
6. **Next** → change **Routing Strategy** from `Priority` to **`Round Robin`** for smoother rerouting
7. **Create Combo**

---

## 🔑 Step 5: Generate Your Local API Key

1. **API Keys** (left menu) → **Create API Key**
2. Name it (e.g. `AI`) → **Create API Key**
3. **Copy it immediately** — it will not be shown again. Save it somewhere safe.

---

## 📦 Step 6: Install Claude Code

Official Anthropic installer:

| OS | Command |
|---|---|
| **Windows (PowerShell)** | `irm https://claude.ai/install.ps1 \| iex` |
| **macOS / Linux** | `curl -fsSL https://claude.ai/install.sh \| bash` |

Run in a **new** terminal — keep the OmniRoute server running in your first one. Takes 5–10 minutes.

---

## ⚙️ Step 7: Configure Claude Code to Use OmniRoute

> [!IMPORTANT]
> Run each line separately (press Enter after each), or join with `;` — do **not** paste them as one unbroken line, PowerShell will error.

Make sure OmniRoute is still running in its own terminal, then in a **new** terminal:

```powershell
$env:CLAUDE_CONFIG_DIR = "$HOME\.claude-omniroute"
$env:ANTHROPIC_BASE_URL = "http://localhost:20128/v1"
$env:ANTHROPIC_AUTH_TOKEN = "YOUR_OMNIROUTE_API_KEY"
$env:ANTHROPIC_API_KEY = "YOUR_OMNIROUTE_API_KEY"
$env:ANTHROPIC_MODEL = "YOUR_COMBO_NAME"
```

Replace:
- `YOUR_OMNIROUTE_API_KEY` → the key from **Step 5**
- `YOUR_COMBO_NAME` → the exact combo name from **Step 4** (no spaces)

Then launch:
```bash
claude
```
Press Enter through setup → choose recommended settings → confirm folder trust.

---

## ✅ Verification

Inside the Claude Code session, type:
```
What model are you using?
```
It should reply with your combo name (e.g. `amidia-ai`).

Check the OmniRoute dashboard's **Combo Control Center** — you should see live requests routing through your connected providers.

---

## 🩺 Troubleshooting

<details>
<summary><strong>Windows: <code>claude</code> command not recognized</strong></summary>

1. File Explorer → `C:\Users\YOUR_USERNAME\.local\bin` → confirm `claude` exists there
2. Windows Search → **"Edit environment variables for your account"**
3. **Advanced** tab → **Environment Variables**
4. Under **User variables** → select **Path** → **Edit** → **New**
5. Paste the folder path above → **OK**
6. Close and reopen your terminal → try `claude` again
</details>

<details>
<summary><strong>PowerShell: "Unexpected token" errors when pasting env vars</strong></summary>

You pasted multiple lines as one. Either paste each `$env:...` line separately and press Enter after each, or join them with semicolons on a single line.
</details>

<details>
<summary><strong><code>curl http://localhost:20128</code> fails to connect</strong></summary>

OmniRoute isn't running. Go back to **Step 2** and make sure `omniroute` is active in its own terminal window before setting env vars or launching `claude`.
</details>

---

## 📎 Quick Reference

```powershell
# Terminal 1 — keep running
omniroute

# Terminal 2 — Claude Code via OmniRoute
$env:CLAUDE_CONFIG_DIR = "$HOME\.claude-omniroute"
$env:ANTHROPIC_BASE_URL = "http://localhost:20128/v1"
$env:ANTHROPIC_AUTH_TOKEN = "YOUR_OMNIROUTE_API_KEY"
$env:ANTHROPIC_API_KEY = "YOUR_OMNIROUTE_API_KEY"
$env:ANTHROPIC_MODEL = "YOUR_COMBO_NAME"
claude
```

---

*Personal setup notes — last updated: August 2026*
