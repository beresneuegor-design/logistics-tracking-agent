# 🚚 Logistics Tracking Agent — n8n

> Driver sends one Telegram message → AI structures the data → logs to Google Sheets → client gets instant delivery notification. Zero manual work.

![n8n](https://img.shields.io/badge/n8n-workflow-FF6B6B?style=flat-square)
![Groq](https://img.shields.io/badge/Groq-LLaMA%203.3%2070B-F55036?style=flat-square)
![Telegram](https://img.shields.io/badge/Telegram-Bot%20API-26A5E4?style=flat-square&logo=telegram)
![Google Sheets](https://img.shields.io/badge/Google%20Sheets-logging-34A853?style=flat-square&logo=google-sheets)
![License](https://img.shields.io/badge/license-MIT-green?style=flat-square)

---

## 🎯 What it does

A driver texts the Telegram bot in natural language:

> *"Доставил груз Иванову, Варшава ул. Маршалковска 12, всё ок"*

The agent automatically:
1. **Parses** the message with Groq AI — extracts driver, cargo, client, location, status
2. **Cross-references** Google Sheets to find which cargo was assigned to this driver
3. **Logs** the delivery with timestamp, location, and status
4. **Notifies the client** via Telegram that their cargo has arrived

---

## 🏗️ Architecture

```
Driver
  │
  │  "Доставил груз Иванову, ул. Маршалковска 12"
  ▼
┌─────────────────┐
│ Telegram Trigger │  ◄── driver sends message
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│    Groq AI       │  ◄── LLaMA 3.3 70B extracts:
│  (LLaMA 3.3 70B) │       driver_name, cargo_id,
└────────┬────────┘       client_name, location, status
         │
         ▼
┌─────────────────┐
│ Code (JS)        │  ◄── matches driver → cargo → client
│                  │       from Google Sheets lookup
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│ Google Sheets    │  ◄── appends delivery record:
│                  │       timestamp, driver, cargo,
└────────┬────────┘       client, location, status
         │
         ▼
┌─────────────────┐
│ Telegram Notify  │  ◄── sends to client:
│                  │       "Ваш груз доставлен ✅"
└─────────────────┘
```

---

## ⚡ Flow — Step by Step

| Step | Node | Action |
|------|------|--------|
| 1 | **Telegram Trigger** | Receives driver message via webhook |
| 2 | **Groq AI** | Extracts structured data from free-form text |
| 3 | **Code (JavaScript)** | Parses AI response, maps driver → cargo → client |
| 4 | **Save to Sheets** | Appends delivery row with full details |
| 5 | **Notify Client** | Sends Telegram confirmation to end client |

---

## 📋 Google Sheets Structure

**Sheet 1 — Active Orders** (input, read by agent):

| order_id | cargo | driver_name | client_name | client_tg_id | status |
|----------|-------|-------------|-------------|--------------|--------|
| ORD-001 | Furniture | Иван Петров | ООО Ромашка | 123456789 | in_transit |

**Sheet 2 — Delivery Log** (output, written by agent):

| timestamp | order_id | driver | cargo | client | location | status |
|-----------|----------|--------|-------|--------|----------|--------|
| 2025-06-03 14:32 | ORD-001 | Иван Петров | Furniture | ООО Ромашка | Warszawa, Marszałkowska 12 | delivered ✅ |

---

## 🚀 Setup

### 1. Import workflow
- Open n8n
- Click **+** → **Import from file**
- Select `workflow.json`

### 2. Configure credentials
- **Telegram Bot** — add bot token in Telegram node credentials
- **Groq API** — add API key in HTTP Request node header
- **Google Sheets** — connect Google OAuth in Sheets node

### 3. Set your Sheet ID
In the Google Sheets nodes, replace:
```
YOUR_SHEET_ID
```
with your actual Google Sheets document ID (from the URL).

### 4. Activate
- Toggle workflow to **Active**
- Set Telegram webhook via BotFather

---

## 🔒 Security

- No secrets in workflow JSON — all via n8n credentials manager
- Groq key stored as n8n credential, never in plain text
- Google Sheets via OAuth 2.0 — no passwords

---

## 🛠️ Tech Stack

| Component | Technology |
|-----------|-----------|
| Automation | n8n (self-hosted or cloud) |
| AI Model | Groq — LLaMA 3.3 70B Versatile |
| Messaging | Telegram Bot API |
| Storage | Google Sheets |
| Logic | JavaScript (n8n Code node) |

---

## 💡 Example Interaction

**Driver writes:**
```
Доставил мебель клиенту Ковальски, адрес Варшава Новы Свят 15, подпись получена
```

**Client receives:**
```
✅ Ваш груз доставлен!

📦 Товар: Мебель
🚚 Водитель: Иван Петров
📍 Адрес: Варшава, Новы Свят 15
🕐 Время: 03.06.2025 14:32
📋 Статус: Доставлено, подпись получена
```

---

*Built by [VinteliVision](https://vintelivision.com) — AI automation for Polish logistics & SMBs.*
