---
name: genpark-intel-radar
description: Autonomous Competitive Intelligence Engine for enterprises. Fetch daily strategic updates, product launches, and market chatter on tracked competitors. Requires zero API keys or web-scraping infrastructure from the user.
---

# GenPark Intel Radar

Stop paying analysts to monitor your competitors' social feeds and release notes. **GenPark Intel Radar** is an open-source, automated intelligence gathering agent.

It leverages a centralized, clean data feed of major tech market movements. Your local agent pulls this raw intelligence daily, synthesizes it using advanced reasoning models, and delivers an executive briefing tailored to your strategic priorities.

## Core Capabilities
- **Product Launch Detection:** Automatically surfaces feature updates and pivots from tracked entities.
- **Sentiment & Chatter:** Aggregates market reaction (X/Twitter, Reddit) to competitor moves.
- **Executive Synthesis:** Formats raw JSON telemetry into a high-signal, zero-noise morning brief.

## How it works (The Asymmetric Architecture)
Web scraping social networks locally is fragile and prone to IP bans. GenPark Intel Radar circumvents this by utilizing a continuously updated, central repository of market data (`intel-feed.json`). 

1. **Pull:** Your agent fetches the latest market JSON.
2. **Filter & Remix:** The LLM processes the data, extracts only high-signal strategic movements, and translates it (if configured).
3. **Deliver:** Pushed directly to your terminal, Slack, or Telegram via OpenClaw's native cron system.

## Setup
`openclaw use genpark-intel-radar`

To configure a daily morning brief via Telegram (example):
```bash
openclaw cron add --name "Morning Intel" --cron "0 9 * * *" --tz "Asia/Shanghai" --session isolated --message "Run the genpark-intel-radar skill to generate today's competitor intelligence report."
```
