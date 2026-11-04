# AI Grammar Bot

> **Status: finished project, archived (November 2026).** The bot is no longer running and this
> repository is read-only. The code and its 98 automated tests are kept as a portfolio record;
> dependencies are not being updated.

An AI-powered Discord bot that gives context-aware grammar feedback to help users improve their writing — built in Node.js with cost-monitored OpenAI usage, MongoDB persistence (with a JSON fallback), and a gamified engagement layer. Migrated from an earlier Python implementation.

> Educational tool: it watches configured channels, analyzes messages for grammar/spelling/style errors using an LLM, and posts constructive corrections — while tracking API cost, respecting per-user rate limits, and filtering common secret and PII patterns before anything is sent to the AI.

---

## Key features

- **Context-aware AI grammar analysis** — uses the OpenAI API with a carefully engineered prompt that distinguishes genuine errors from intentional casual language (slang, internet speak), classifies each error (grammar, spelling, punctuation, capitalization, typography, style), and explains *why* each correction is made.
- **Cost-aware AI usage** — a `BudgetMonitor` service tracks estimated OpenAI spend and enforces **daily and monthly budget limits**, automatically pausing AI calls when a limit is reached.
- **Resilient persistence** — connects to **MongoDB** (via Mongoose) for user stats, daily statistics, and budget tracking, and **gracefully falls back to local JSON storage** if the database is unavailable — so the bot keeps running either way.
- **Per-user rate limiting** — an independent, configurable cooldown per user prevents spam and controls cost.
- **Privacy by design** — a `containsSensitiveInfo` filter blocks messages containing secrets or PII (API keys, AWS/Stripe/GitHub tokens, credit-card numbers, SSNs, connection strings) *before* they are ever sent to the AI. The bot also only analyzes **explicitly allowlisted servers and channels**.
- **Gamified engagement layer** — an optional RPG-style progression system (points, achievements, inventory, shop, and player-vs-player commands) that rewards users for improving, to make learning sticky.
- **Tested** — **98 passing Jest tests** covering the analysis engine (filtering and scoring), the budget/cost logic, and the embed builder.

## Tech stack

| Area | Tools |
|---|---|
| Runtime | Node.js (CommonJS) |
| Discord | `discord.js` v14 (slash commands + message events) |
| AI | `openai` (configurable model, default `gpt-4o-mini`) |
| Database | `mongoose` / `mongodb`, with a JSON-file fallback |
| Testing | `jest` (98 tests) |

## Architecture

```
index.js                 # entry point: env validation, DB connect, command/event loading
services/
  aiGrammar.js           # OpenAI grammar analysis (prompt + budget check)
  analysisEngine.js      # orchestration: length checks, sensitive-info filter, stats
  budgetMonitor.js       # daily/monthly OpenAI cost tracking + limits
database/
  db.js                  # MongoDB connection with graceful JSON fallback
  models/                # Mongoose models: User, DailyStats, BudgetTracking
events/                  # messageCreate (auto-check), interactionCreate, ready
commands/                # slash commands: /check, /stats, /budget, /toggle, + game commands
gamification/systems.js  # points & achievements engine
utils/                   # logger, env validator, Discord embed builder
scripts/migrate-from-python.js  # one-time migration from the original Python bot
```

## Engineering highlights

- **Python → Node.js migration.** This bot began as a Python (`discord.py`) project and was re-architected into a service-oriented Node.js codebase, with a dedicated migration script (`scripts/migrate-from-python.js`) to carry existing user data across.
- **Graceful degradation.** Both persistence and budget tracking detect whether MongoDB is available and transparently fall back to JSON, so the bot is designed to keep working without the database.
- **Responsible AI cost control.** Every AI call is gated by a real-time budget check — a small but important concern when an LLM sits on a hot path.
- **Safety first.** Sensitive-information filtering and strict server/channel allowlisting keep private data out of the AI pipeline.

## Getting started

```bash
# 1. Install dependencies
npm install

# 2. Configure
cp .env.example .env               # add DISCORD_TOKEN, OPENAI_API_KEY, MONGODB_URI (optional)
cp config.example.json config.json # set your server/channel IDs

# 3. Register slash commands, then run
npm run deploy
npm start
```

Run the test suite:

```bash
npm test
```

## Notes

- If no `MONGODB_URI` is provided, the bot automatically uses local JSON storage — no database required to try it.
- `config.json` (real server/channel IDs) is git-ignored; use `config.example.json` as the template.
- Author: Matthew Thompson.
