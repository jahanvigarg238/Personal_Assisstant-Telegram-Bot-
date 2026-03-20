# 🤖 Personal Assistant Using Telegram

An intelligent personal assistant built on **n8n** that connects to Telegram, understands both text and voice messages, manages your Google Tasks, and handles Google Calendar events — all through a simple chat interface.

---

## 📋 Table of Contents

- [Overview](#overview)
- [Features](#features)
- [Architecture](#architecture)
- [Prerequisites](#prerequisites)
- [Setup & Installation](#setup--installation)
- [Workflow Nodes](#workflow-nodes)
- [Usage Examples](#usage-examples)
- [Configuration](#configuration)
- [Tech Stack](#tech-stack)

---

## Overview

This n8n workflow turns Telegram into a powerful personal assistant interface. Send a text or voice message, and the AI agent intelligently routes your request — fetching tasks, querying your calendar, or simply answering questions — then replies directly back to you in Telegram.

---

## ✨ Features

- 💬 **Text message support** — Chat naturally with your assistant via Telegram
- 🎙️ **Voice message support** — Send voice notes; they are auto-transcribed via OpenAI Whisper
- 🧠 **AI-powered responses** — Powered by GPT-4.1-mini for smart, context-aware replies
- 🗂️ **Google Tasks integration** — Ask about your to-do list and get a clean summary
- 📅 **Google Calendar integration** — Create and retrieve calendar events via a dedicated sub-workflow
- 🧵 **Conversation memory** — Retains the last 7 messages per user for context-aware conversations
- ⚡ **Real-time awareness** — The agent always knows the current date and time

---

## 🏗️ Architecture

```
Telegram Message
      │
      ▼
   Switch Node
   ┌──────────────┬──────────────┐
   │ Text         │ Voice        │
   ▼              ▼              
Edit Fields    Get File (Telegram)
   │              │
   │           Transcribe (Whisper)
   │              │
   │           Edit Fields1
   │              │
   └──────┬───────┘
          ▼
       AI Agent  ◄── GPT-4.1-mini
          │      ◄── Simple Memory (last 7 turns)
          │      ◄── Google Tasks Tool
          │      ◄── Calendar Sub-Workflow Tool
          ▼
   Send Reply (Telegram)
```

---

## ✅ Prerequisites

Before importing this workflow, ensure you have:

- An active **n8n** instance (self-hosted or cloud)
- A **Telegram Bot** (created via [@BotFather](https://t.me/BotFather))
- An **OpenAI API key** (for GPT-4.1-mini and Whisper transcription)
- A **Google account** with Tasks and Calendar access
- OAuth2 credentials configured for Google Tasks in n8n
- A separate n8n workflow for Google Calendar (sub-workflow, ID: `XepWv6T4oy7ns6st`)

---

## 🚀 Setup & Installation

### 1. Clone / Import the Workflow

Import the `Personal_Assistant_Using_Telegram.json` file into your n8n instance:

- Go to **n8n → Workflows → Import from File**
- Select the JSON file

### 2. Configure Credentials

Set up the following credentials in n8n:

| Credential | Used By |
|---|---|
| Telegram API | Telegram Trigger, Send Message, Get File |
| OpenAI API | GPT-4.1-mini Chat Model, Whisper Transcription |
| Google Tasks OAuth2 | Google Tasks Tool |

### 3. Set Up the Calendar Sub-Workflow

This workflow calls a separate n8n workflow for calendar operations. Make sure:
- The calendar sub-workflow is imported and active
- Its workflow ID matches `XepWv6T4oy7ns6st` (or update the `Call n8n Workflow Tool` node with your actual ID)

### 4. Configure Your Google Task List

In the `get_many_google_task_tool` node, update the `task` field with your Google Task List ID:

```
task: "YOUR_GOOGLE_TASK_LIST_ID"
```

### 5. Activate the Workflow

Toggle the workflow to **Active**. Your Telegram bot is now live!

---

## 🔧 Workflow Nodes

| Node | Type | Purpose |
|---|---|---|
| **Telegram Trigger** | Trigger | Listens for incoming Telegram messages |
| **Switch** | Router | Routes text vs. voice messages |
| **Edit Fields** | Set | Extracts text and session ID from text messages |
| **Get a file** | Telegram | Downloads voice message file from Telegram |
| **Transcribe a recording** | OpenAI | Converts voice note to text using Whisper |
| **Edit Fields1** | Set | Formats transcribed text for the AI agent |
| **AI Agent** | LangChain Agent | Core intelligence — processes requests and calls tools |
| **OpenAI Chat Model** | LLM | GPT-4.1-mini as the AI brain |
| **Simple Memory** | Memory | Keeps last 7 messages for conversation context |
| **get_many_google_task_tool** | Google Tasks | Fetches tasks from Google Tasks |
| **Call n8n Workflow Tool** | Sub-Workflow | Delegates calendar tasks to a dedicated workflow |
| **Send a text message** | Telegram | Sends the AI response back to the user |

---

## 💡 Usage Examples

Once your bot is running, try these messages in Telegram:

**Tasks:**
> "What tasks do I have today?"
> "Show me my pending to-dos including completed ones"

**Calendar:**
> "Schedule a meeting with John tomorrow at 3 PM"
> "What's on my calendar this week?"
> "Create an event called 'Team Standup' every weekday at 9 AM"

**General Assistant:**
> "What's the weather like?" *(if extended tools are added)*
> "Remind me why I set up this workflow" 😄

**Voice:**
> 🎙️ Just send a voice note — it's automatically transcribed and processed!

---

## ⚙️ Configuration

### Memory Window

The assistant remembers the last **7 messages** per conversation. To change this, edit the `Simple Memory` node:

```
contextWindowLength: 7  →  change to your preferred value
```

### System Prompt

The AI agent's behavior is controlled by the system prompt in the `AI Agent` node. You can customize it to change the assistant's tone, add new instructions, or restrict its capabilities.

### Model

Currently uses `gpt-4.1-mini`. To switch models, update the `OpenAI Chat Model` node with any supported model identifier.

---

## 🛠️ Tech Stack

- **[n8n](https://n8n.io/)** — Workflow automation platform
- **[Telegram Bot API](https://core.telegram.org/bots/api)** — Messaging interface
- **[OpenAI GPT-4.1-mini](https://openai.com/)** — Language model
- **[OpenAI Whisper](https://openai.com/research/whisper)** — Voice-to-text transcription
- **[Google Tasks API](https://developers.google.com/tasks)** — Task management
- **[Google Calendar API](https://developers.google.com/calendar)** — Calendar management (via sub-workflow)

---

## 📄 License

This project is open for personal use. Feel free to fork and extend it with additional tools and integrations!

---

> Built with ❤️ using n8n — the fair-code workflow automation platform.
