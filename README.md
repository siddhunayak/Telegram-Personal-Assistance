

# 🤖 Telegram Personal Assistant

This project demonstrates how to build your own **AI-powered Telegram Personal Assistant** using **n8n**, **Telegram Bot API**, and **Google Gemini / OpenAI**.
It helps you automate everyday tasks, reply to messages, set reminders, and connect with tools like Notion, Google Sheets, and more — all through Telegram!

---

## 🚀 Features

* Smart Telegram Bot powered by AI
* Seamless integration with **n8n workflow automation**
* Real-time chat handling (send/receive messages)
* Contextual replies using **Google Gemini** or **OpenAI**
* Short-term memory for natural conversation flow
* Easy customization — no heavy coding required

---

## 🧩 Prerequisites

Before you begin, make sure you have:

* A **Telegram account**
* Access to **BotFather** (for creating your Telegram bot)
* An **n8n account** → [https://n8n.io](https://n8n.io)
* API Key for **Google Gemini** or **OpenAI**
* Basic understanding of n8n workflows

---

## ⚙️ Setup Instructions

To complete the full setup — including bot creation, n8n configuration, message routing, AI connection, and memory setup —
please follow the detailed step-by-step guide provided in the PDF below:

📘 **[Telegram_Personal_Assistance.pdf](./Telegram_Personal_Assistance.pdf)**

This guide covers:

* Creating your Telegram bot with **BotFather**
* Connecting your bot to **n8n** using the **Telegram Trigger** node
* Cleaning and organizing data with **Edit Fields**
* Adding AI-powered responses using **AI Agent (Gemini / OpenAI)**
* Enabling **Simple Memory** for conversational context
* Sending smart replies back to Telegram

---

## 🧠 Workflow Overview

1. **Telegram Trigger** → Listens for incoming user messages
2. **Edit Fields** → Extracts and cleans message data
3. **Switch Node** → Filters messages (e.g., text vs. voice)
4. **AI Agent Node** → Generates intelligent replies
5. **Simple Memory** → Maintains short-term context
6. **Send Message Node** → Sends AI responses back to Telegram

---

## 🪄 Example Conversation

```
User: Hey, what’s on my schedule today?
Bot: Good morning! You have a meeting at 11 AM and a reminder set for 5 PM. 😊
```

---

## ✅ Summary

You’ve successfully created your own **Telegram Personal Assistant** capable of:

* Understanding and responding to natural language
* Remembering recent chats
* Automating personal or professional tasks
* Integrating with various apps through **n8n**

---

