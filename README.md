<div align="center">
  <h1>🎯 Vibe Model Router</h1>
  <p><strong>Stop burning tokens on the wrong model.</strong><br/>
  An open-source skill that routes every subtask to the right AI model — cutting API costs by up to 80%.</p>

  [![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](LICENSE)
  [![PRs Welcome](https://img.shields.io/badge/PRs-welcome-brightgreen.svg)](CONTRIBUTING.md)
  [![Stars](https://img.shields.io/github/stars/Sambhram-Gaonkar/vibe-model-router?style=social)](https://github.com/Sambhram-Gaonkar/vibe-model-router/stargazers)
</div>

---

## The Problem

Most vibe coders use their top-tier model for _everything._ Architecture, unit tests, README files — all routed to Opus or GPT-4.

```
150 unit tests with Claude Opus 4.8   →  ~$112.00
150 unit tests with Claude Haiku 4.5  →  ~$0.75

Same output quality. 99% cheaper.
```

The problem isn't picking the wrong model — it's not knowing there's a choice.

---

## What It Does

Drop [`SKILL.md`](SKILL.md) into any AI coding agent. Give it a project description. It returns a complete task breakdown — each subtask labeled with the right model tier and an estimated cost.

Works with **Claude Code · Cursor · Windsurf · Aider · any chat interface.**

---

## Quick Start

```bash
# Option 1 — append to an existing project
cat SKILL.md >> your-project/CLAUDE.md

# Option 2 — one-shot in any chat
# Paste SKILL.md content + your project description
```

Or copy [`SKILL.md`](SKILL.md) directly into your agent's system prompt.

---

## Model Tiers

| | Tier | Models | Best For | Cost |
|--|------|--------|----------|------|
| 🔴 | **Frontier** | Claude Opus 4.8, GPT-4.5, Gemini 2.5 Pro | Architecture, novel logic, critical decisions | ~$15–75 / M |
| 🟡 | **Balanced** | Claude Sonnet 4.6, GPT-4o, Gemini 2.0 Flash | Features, APIs, UI components, integrations | ~$3–15 / M |
| 🟢 | **Fast** | Claude Haiku 4.5, GPT-4o mini, Gemini Flash | Tests, docs, boilerplate, content | ~$0.10–3 / M |
| ⚡ | **Specialized** | Copilot, Cursor Tab, Ollama | Inline autocomplete, offline / private code | Free / sub |

> **Rule of thumb:** 🔴 for decisions expensive to undo. 🟢 for anything repeated 5+ times.

---

## Example Output

<details>
<summary><strong>Input:</strong> "Build a SaaS habit tracker — Next.js, Supabase, Stripe, Resend"</summary>

<br/>

**Stack detected:** Next.js 14, Supabase, Stripe, Resend, Vercel

| # | Subtask | Tier | Model |
|---|---------|------|-------|
| 1 | Design Supabase schema | 🔴 Tier 1 | Claude Opus 4.8 |
| 2 | Set up Next.js + Supabase auth | 🟡 Tier 2 | Claude Sonnet 4.6 |
| 3 | Build habit CRUD API routes | 🟡 Tier 2 | Claude Sonnet 4.6 |
| 4 | Create dashboard UI with charts | 🟡 Tier 2 | Claude Sonnet 4.6 |
| 5 | Integrate Stripe subscriptions + webhooks | 🟡 Tier 2 | Claude Sonnet 4.6 |
| 6 | Set up Resend email reminders + cron | 🟡 Tier 2 | Claude Sonnet 4.6 |
| 7 | Write unit tests for habit logic | 🟢 Tier 3 | Claude Haiku 4.5 |
| 8 | Write unit tests for API routes | 🟢 Tier 3 | Claude Haiku 4.5 |
| 9 | Generate TypeScript types from schema | 🟢 Tier 3 | Claude Haiku 4.5 |
| 10 | Write landing page copy | 🟢 Tier 3 | Claude Haiku 4.5 |
| 11 | Write README and API docs | 🟢 Tier 3 | Claude Haiku 4.5 |
| 12 | Configure Vercel deployment | 🟢 Tier 3 | Claude Haiku 4.5 |

**Estimated cost: ~$1.77** vs ~$8.65 with Tier 1 for everything → **80% savings**

</details>

---

## Routing Rules

The skill picks a tier using five rules applied in order:

1. **Stakes** — Mistake causes major rework? → 🔴 Tier 1
2. **Novelty** — Novel problem vs known pattern? Novel → 🔴, Pattern → 🟡
3. **Repetition** — Same task 5+ times? → 🟢 Tier 3
4. **Context** — Needs full codebase understanding? → 🔴 or 🟡
5. **Recovery** — Hard to fix if wrong? → Go higher

---

## Repository

```
vibe-model-router/
├── SKILL.md              ← Start here — the core skill prompt
├── models/
│   └── model-tiers.md   ← Full model reference, costs, decision tree
├── examples/
│   ├── saas-app.md
│   ├── landing-page.md
│   └── api-backend.md
└── CONTRIBUTING.md
```

---

## Roadmap

- [x] Core skill prompt + examples
- [ ] Tool-specific variants (Claude Code, Cursor, Windsurf)
- [ ] Web UI — paste a description, get a routing plan
- [ ] VS Code extension with inline model-switch suggestions
- [ ] Agent-native auto model switching mid-session

---

## Contributing

Models change fast — help keep this accurate.

- **Tier update** → PR to [`models/model-tiers.md`](models/model-tiers.md)
- **New example** → Add to [`/examples`](examples/)
- **New model** → Use the [issue template](.github/ISSUE_TEMPLATE/model-suggestion.md)

See [CONTRIBUTING.md](CONTRIBUTING.md) for guidelines.

---

## License

MIT — use freely, contribute back.

<div align="center">
<br/>
If this saved you money, a ⭐ helps others find it.
</div>
