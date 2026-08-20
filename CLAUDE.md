# CLAUDE.md

Guidance for Claude Code (and any AI assistant) working in this repository.

## Project Purpose

CafeBOT is a simple AI chatbot for a cafe. It answers customer questions about the menu, prices, and hours, and can help with basic order-taking. The goal is a small, cheap-to-run assistant — not a full POS or ordering system.

## Architecture (Simple)

```
prompts/    System prompt(s) that define CafeBOT's behavior and tone
data/       Menu, FAQs, and other reference data the bot reads from
backend/    Server that receives chat messages, loads data/prompts, calls the AI API, returns a reply
frontend/   Minimal chat UI that sends user messages to the backend and displays replies
.env        API keys and config (never committed — see .env.example)
```

Flow: `frontend` → `backend` → AI provider (using `prompts/` + `data/`) → reply → `frontend`.

Keep this flow linear. Avoid adding extra services, databases, or infrastructure unless the task actually requires it.

## Coding Rules

- Keep it beginner-friendly: simple, readable code over clever abstractions.
- No premature architecture — don't add layers, frameworks, or config for hypothetical future needs.
- Prefer editing existing files over creating new ones.
- Don't add features, error handling, or validation beyond what the current task needs.
- Keep the folder structure above intact; put new code in the folder it belongs to.

## Security Rules

- Never commit `.env` or any real API keys/secrets — only `.env.example` with placeholder values belongs in the repo.
- Never hardcode API keys or credentials in source files.
- Validate and sanitize any user input before it reaches the AI prompt or any data file.
- Don't log sensitive data (API keys, tokens, customer personal info).
- Keep the AI's capabilities scoped to cafe Q&A/ordering — don't wire up actions (payments, external APIs, file/system access) without explicit instruction.

## Token-Saving Rules

- Keep the system prompt in `prompts/` concise — only what CafeBOT needs to behave correctly.
- Don't send the full menu/data file to the AI on every turn if only a subset is relevant.
- Avoid unnecessary AI calls — only call the model when a user actually sends a message.
- Prefer a small/cheap model for simple menu Q&A; reserve larger models only if a task clearly needs them.
- Cache or reuse data (e.g. menu contents) instead of re-reading/re-sending it repeatedly.

## Scope Discipline

- Only modify the files needed for the current task. Do not touch unrelated files, folders, or configuration.
- If a task seems to require changes outside its obvious scope, stop and ask rather than expanding the change.
