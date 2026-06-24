<div align="center">
🎯 Vibe Model Router

Stop burning tokens on the wrong model.

An open-source skill for vibe coders to route every task to the right AI model — and cut API costs by up to 80%.

<br />
Show Image
Show Image
Show Image

</div>

The Problem

Most vibe coders use their top-tier model for everything — architecture design, unit tests, README writing, boilerplate. That's like renting a Formula 1 car for grocery runs.

Writing 150 unit tests with Claude Opus 4.8  →  ~$112
Writing 150 unit tests with Claude Haiku 4.5 →  ~$0.75

Same output quality. 99% cheaper.

The problem isn't that vibe coders pick the wrong model — it's that no one told them there was a choice.


The Solution

Vibe Model Router is a structured prompt (a skill) you drop into any AI coding agent. Give it your project description and it returns a complete task breakdown — each subtask labeled with the most cost-efficient model to use.

Works with Claude Code · Cursor · Windsurf · Aider · any chat interface.


Quick Start

Option A — System prompt (recommended)
Copy the full contents of SKILL.md into your agent's system prompt or CLAUDE.md.

Option B — One-shot
Paste SKILL.md followed by your project description into any AI chat.

Option C — Append to an existing project

bashcat SKILL.md >> your-project/CLAUDE.md


Model Tiers

TierModelsBest ForCost🔴 Tier 1 — FrontierClaude Opus 4.8, GPT-4.5, Gemini 2.5 ProArchitecture, novel logic, critical decisions~$15–75 / M tokens🟡 Tier 2 — BalancedClaude Sonnet 4.6, GPT-4o, Gemini 2.0 Flash ProFeatures, APIs, UI components, integrations~$3–15 / M tokens🟢 Tier 3 — FastClaude Haiku 4.5, GPT-4o mini, Gemini Flash 1.5Tests, docs, boilerplate, content gen~$0.10–3 / M tokens⚡ Tier 0 — SpecializedCopilot, Cursor Tab, OllamaInline autocomplete, offline / private codeSubscription / free


Rule of thumb: Tier 1 for decisions that are expensive to undo. Tier 3 for anything you'd repeat 5+ times.




Example Output

Input prompt:


"Build a SaaS habit tracker with Next.js, Supabase, Stripe payments, and Resend email reminders"




🗂️ Project: Habit Tracking SaaS

Stack detected: Next.js 14, Supabase, Stripe, Resend, Vercel

Total subtasks: 12

#SubtaskTierModelReason1Design Supabase schema (users, habits, logs, subscriptions)🔴 Tier 1Claude Opus 4.8Schema mistakes compound across the entire app2Set up Next.js + Supabase auth🟡 Tier 2Claude Sonnet 4.6Well-known integration pattern3Build habit CRUD API routes🟡 Tier 2Claude Sonnet 4.6Standard REST pattern4Create dashboard UI with charts🟡 Tier 2Claude Sonnet 4.6Component logic + state management needed5Integrate Stripe subscriptions + webhooks🟡 Tier 2Claude Sonnet 4.6Known integration, moderate complexity6Set up Resend email reminders + Supabase cron🟡 Tier 2Claude Sonnet 4.6Multi-service wiring7Write unit tests for habit logic functions🟢 Tier 3Claude Haiku 4.5Repetitive, deterministic8Write unit tests for API route handlers🟢 Tier 3Claude Haiku 4.5Pattern-based test generation9Generate TypeScript types from Supabase schema🟢 Tier 3Claude Haiku 4.5Mechanical boilerplate10Write landing page copy🟢 Tier 3Claude Haiku 4.5Content generation11Write README and API docs🟢 Tier 3Claude Haiku 4.5Documentation12Configure Vercel deployment + env vars🟢 Tier 3Claude Haiku 4.5Standard deployment config

💰 Estimated Cost

TierTasksEst. TokensEst. Cost🔴 Tier 11~15k~$0.75🟡 Tier 25~60k~$0.90🟢 Tier 36~40k~$0.12Total12~115k~$1.77


Using Tier 1 for everything: ~$8.65 → you save ~80%




How It Works

The skill applies five routing rules to every subtask:

RuleLogicStakesWill a mistake here cause significant rework? → Tier 1NoveltyIs this a genuinely novel problem, or a known pattern? Novel → Tier 1, Pattern → Tier 2RepetitionWill you do a variation of this 5+ times? → Tier 3ContextDoes this require understanding the whole codebase? → Tier 1 or 2RecoveryHow hard is it to fix if the output is wrong? Hard → higher tier


Repository Structure

vibe-model-router/
├── SKILL.md              ← The skill prompt — start here
├── README.md             ← This file
├── models/
│   └── model-tiers.md   ← Full model reference, costs, decision tree
├── examples/
│   ├── saas-app.md       ← Full breakdown: SaaS application
│   ├── landing-page.md   ← Full breakdown: Landing page + MDX blog
│   └── api-backend.md    ← Full breakdown: REST API backend
├── CONTRIBUTING.md       ← How to submit model updates and examples
└── LICENSE               ← MIT


Roadmap


 Core skill prompt + examples
 Tool-specific variants (Claude Code, Cursor, Windsurf)
 Web UI — paste your project description, get a routing plan instantly
 VS Code extension with inline model-switch suggestions
 Agent-native auto model switching mid-session



Contributing

Models change fast. Help keep this skill accurate:


Model tier changed? → Open a PR updating models/model-tiers.md
New example? → Add a breakdown in /examples
New model? → Use the Model Suggestion issue template


See CONTRIBUTING.md for full guidelines.


License

MIT — use it freely, contribute back.


<div align="center">
If this saved you money or time, consider giving it a ⭐ — it helps others find it.

</div>
