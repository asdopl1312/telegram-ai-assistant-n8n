# Telegram AI Assistant (n8n)

A personal AI assistant that lives in Telegram. It answers text and voice messages, remembers the recent conversation and works with Google Calendar. Built in [n8n](https://n8n.io) with Google Gemini.

This is a simplified public version of an assistant I built for my own daily work. Private data and company-specific tools are removed.

## What it does

- **Text and voice:** voice messages are transcribed, then answered like text
- **Any language:** replies in the language you write in
- **Google Calendar:** reads your plans and creates events from a normal sentence
- **Conversation memory:** keeps the last 15 exchanges for each chat
- **Private access:** only responds to the Telegram user ID you set
- **Error handling:** tells you when a voice message could not be processed

## How it works

```mermaid
flowchart LR
    A[Telegram message] --> B{Voice?}
    B -- yes --> C[Transcribe with Gemini]
    B -- no --> D{"/start or no text?"}
    D -- yes --> W[Welcome message]
    D -- no --> E[AI Agent]
    C --> E
    M[Memory] -.-> E
    G[Google Calendar] -.-> E
    E --> F[Reply in Telegram]
```

## Setup

You need an n8n instance reachable over HTTPS, a Telegram bot token from [@BotFather](https://t.me/BotFather), a Google Gemini API key and Google Calendar OAuth credentials.

1. In n8n, choose **Import from File** and select `workflow.json`.
2. Add your credentials to the Telegram, Gemini and Google Calendar nodes.
3. In **Telegram Trigger**, replace `YOUR_TELEGRAM_USER_ID` with your numeric Telegram ID.
4. In both **Calendar** nodes, replace `YOUR_CALENDAR_ID` with your calendar ID (usually your Gmail address).
5. Set your time zone in the workflow settings.
6. Publish the workflow and send your bot a message.

No keys or credentials are stored in this repository.

## Need something similar?

I build custom AI agents, API integrations and automation for businesses.

- [LinkedIn](https://www.linkedin.com/in/andranik-karapetyan-a5670617b)
- [Upwork](https://www.upwork.com/freelancers/~015472c26c45b3070d)
