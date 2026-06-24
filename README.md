# 🎯 Vibe Model Router

> Stop burning tokens on the wrong model. An open-source skill for vibe coders to pick the right AI model for every task.

[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](LICENSE)
[![PRs Welcome](https://img.shields.io/badge/PRs-welcome-brightgreen.svg)](CONTRIBUTING.md)

---

## The Problem

Most vibe coders use their top-tier model for *everything* — architecture design, unit tests, README writing, all of it. That's like using a Formula 1 engine to go to the grocery store. You're wasting money, burning context windows, and often getting slower results than a cheaper, snappier model would give you.

A $0.005 Haiku call writes your unit tests just as well as a $0.75 Opus call. For 150 test functions, that's the difference between $0.75 and $112.

## The Solution

**Vibe Model Router** is an open-source skill — a structured prompt you add to any AI coding agent. It:

1. Takes your project or task description as input
2. Breaks it into specific, actionable subtasks
3. Labels each subtask with the optimal AI model tier
4. Gives you a cost estimate and a copy-paste task plan

## Quick Start

### Option A: Use as a System Prompt in Claude Code / Cursor / Windsurf
Copy the full contents of `SKILL.md` into your agent's system prompt or `CLAUDE.md`.

### Option B: One-Shot in Any Chat Interface
Paste `SKILL.md` content followed by your project description into any AI chat.

### Option C: Add to Your CLAUDE.md
```bash
cat SKILL.md >> your-project/CLAUDE.md
```

---

## Model Tiers at a Glance

| Tier | Models | Best For | Cost |
|------|--------|----------|------|
| 🔴 Tier 1 — Frontier | Claude Opus 4.8, GPT-4.5, Gemini 2.5 Pro | Architecture, novel logic, critical decisions | ~$15–75/M tokens |
| 🟡 Tier 2 — Balanced | Claude Sonnet 4.6, GPT-4o, Gemini 2.0 Flash Pro | Features, APIs, components, integrations | ~$3–15/M tokens |
| 🟢 Tier 3 — Fast | Claude Haiku 4.5, GPT-4o mini, Gemini Flash 1.5 | Tests, docs, boilerplate, content | ~$0.10–3/M tokens |
| ⚡ Tier 0 — Specialized | Copilot, Cursor Tab, Ollama | Inline autocomplete, offline use | Subscription / free |

---

## Example Output

**Input:** *"Build a SaaS habit tracker with Next.js, Supabase, Stripe payments, and Resend email reminders"*

### 🗂️ Project: Habit Tracking SaaS
**Stack detected:** Next.js 14, Supabase, Stripe, Resend, Vercel
**Total subtasks:** 12

| # | Subtask | Tier | Model | Reason |
|---|---------|------|-------|--------|
| 1 | Design Supabase schema (users, habits, logs, subscriptions) | 🔴 Tier 1 | Claude Opus 4.8 | Schema mistakes compound across the entire app |
| 2 | Set up Next.js + Supabase auth | 🟡 Tier 2 | Claude Sonnet 4.6 | Well-known integration pattern |
| 3 | Build habit CRUD API routes | 🟡 Tier 2 | Claude Sonnet 4.6 | Standard REST pattern |
| 4 | Create dashboard UI with charts | 🟡 Tier 2 | Claude Sonnet 4.6 | Component logic + state management needed |
| 5 | Integrate Stripe subscriptions + webhooks | 🟡 Tier 2 | Claude Sonnet 4.6 | Known integration, moderate complexity |
| 6 | Set up Resend email reminders + Supabase cron | 🟡 Tier 2 | Claude Sonnet 4.6 | Multi-service wiring |
| 7 | Write unit tests for habit logic functions | 🟢 Tier 3 | Claude Haiku 4.5 | Repetitive, deterministic |
| 8 | Write unit tests for API route handlers | 🟢 Tier 3 | Claude Haiku 4.5 | Pattern-based test generation |
| 9 | Generate TypeScript types from Supabase schema | 🟢 Tier 3 | Claude Haiku 4.5 | Mechanical boilerplate |
| 10 | Write landing page copy | 🟢 Tier 3 | Claude Haiku 4.5 | Content generation |
| 11 | Write README and API docs | 🟢 Tier 3 | Claude Haiku 4.5 | Documentation |
| 12 | Configure Vercel deployment + env vars | 🟢 Tier 3 | Claude Haiku 4.5 | Standard deployment config |

### 💰 Estimated Cost
| Tier | # Tasks | Est. Tokens | Est. Cost |
|------|---------|-------------|-----------|
| 🔴 Tier 1 | 1 | ~15k | ~$0.75 |
| 🟡 Tier 2 | 5 | ~60k | ~$0.90 |
| 🟢 Tier 3 | 6 | ~40k | ~$0.12 |
| **Total** | **12** | **~115k** | **~$1.77** |

vs. using Tier 1 for everything: ~$8.65 → **you save ~80%**

---

## File Structure

```
vibe-model-router/
├── SKILL.md              ← The skill prompt — start here
├── README.md             ← This file
├── models/
│   └── model-tiers.md   ← Detailed model reference + comparison table
├── examples/
│   ├── saas-app.md       ← Full breakdown: SaaS app
│   ├── landing-page.md   ← Full breakdown: Landing page + blog
│   └── api-backend.md    ← Full breakdown: REST API backend
├── CONTRIBUTING.md       ← How to submit model updates
└── LICENSE               ← MIT
```

---

## Roadmap

- [ ] **v0.1** — Core skill + examples (current)
- [ ] **v0.2** — Tool-specific variants (Claude Code version, Cursor version)
- [ ] **v0.3** — Web UI: paste your project description, get a routing plan
- [ ] **v0.4** — VS Code extension with inline model-switch suggestions
- [ ] **v1.0** — Agent-native: auto-switches models mid-session based on task context

---

## Contributing

Models change fast. Help keep this skill accurate:

- **Model update** → Open an issue or PR to change a tier assignment
- **New example** → Add a task breakdown in `/examples/`
- **New model** → Use the [Model Suggestion issue template](.github/ISSUE_TEMPLATE/model-suggestion.md)

See [CONTRIBUTING.md](CONTRIBUTING.md) for full guidelines.

---

## License

MIT — use it freely, contribute back.
