# Model Tier Reference — Detailed

Last updated: June 2026. Models evolve quickly — open a PR if tiers need updating.

---

## Tier 1 — Frontier Models

| Model | Provider | Input Cost | Output Cost | Context | Best At |
|-------|----------|-----------|-------------|---------|---------|
| Claude Opus 4.8 | Anthropic | ~$15/M | ~$75/M | 200k | Deep reasoning, architecture, complex debugging |
| GPT-4.5 | OpenAI | ~$75/M | ~$150/M | 128k | Broad knowledge, nuanced reasoning |
| Gemini 2.5 Pro | Google | ~$3.5/M | ~$10.5/M | 1M | Long-context tasks, large codebase analysis |
| o3 | OpenAI | varies | varies | 200k | Pure reasoning, algorithm design, math |

**When to reach for Tier 1:**
- System/database architecture design
- Novel algorithm implementation (no open-source precedent)
- Multi-file refactors requiring codebase-wide context
- Critical security decisions
- Debugging non-deterministic or multi-system failures

---

## Tier 2 — Balanced Models

| Model | Provider | Input Cost | Output Cost | Context | Best At |
|-------|----------|-----------|-------------|---------|---------|
| Claude Sonnet 4.6 | Anthropic | ~$3/M | ~$15/M | 200k | All-around coding, strong instruction following |
| GPT-4o | OpenAI | ~$2.5/M | ~$10/M | 128k | Multimodal tasks, reliable code gen |
| Gemini 2.0 Flash Pro | Google | ~$0.15/M | ~$0.60/M | 1M | Speed + quality balance, long context |
| Mistral Large | Mistral | ~$2/M | ~$6/M | 128k | European data compliance needs |

**Recommended default:** Claude Sonnet 4.6 for most vibe coding sessions.

---

## Tier 3 — Fast & Cheap Models

| Model | Provider | Input Cost | Output Cost | Context | Best At |
|-------|----------|-----------|-------------|---------|---------|
| Claude Haiku 4.5 | Anthropic | ~$0.80/M | ~$4/M | 200k | Fastest Claude, great at structured output |
| GPT-4o mini | OpenAI | ~$0.15/M | ~$0.60/M | 128k | Very cheap, handles simple tasks well |
| Gemini Flash 1.5 | Google | ~$0.075/M | ~$0.30/M | 1M | Cheapest with long context window |
| Llama 3.1 8B (local) | Meta | Free | Free | 128k | Offline use, private codebases |

**Recommended default:** Claude Haiku 4.5 for batch tasks (tests, docs, boilerplate).

---

## Tier 0 — Specialized / Inline Tools

| Tool | Provider | Cost | Best At |
|------|----------|------|---------|
| GitHub Copilot | GitHub/OpenAI | $10/mo | IDE autocomplete, multi-line completion |
| Cursor Tab | Cursor | ~$20/mo | Context-aware autocomplete, diff predictions |
| Windsurf Autocomplete | Codeium | Free/Paid | Fast inline suggestions |
| Ollama (local) | Meta/Mistral/etc | Free | Private code, offline, low latency |

---

## Cost Comparison: Same Task, Different Models

**Task:** Generate 50 unit tests for a REST API (approx. 30k tokens total)

| Model | Tier | Estimated Cost |
|-------|------|----------------|
| Claude Opus 4.8 | 🔴 1 | ~$2.25 |
| Claude Sonnet 4.6 | 🟡 2 | ~$0.45 |
| Claude Haiku 4.5 | 🟢 3 | ~$0.024 |
| GPT-4o mini | 🟢 3 | ~$0.018 |

**Haiku vs Opus for tests: ~94% cheaper. Quality difference: negligible for deterministic unit tests.**

---

## Model Selection Decision Tree

```
Is this task the foundation everything else depends on?
├── YES → 🔴 Tier 1 (architecture, schema, core data model)
└── NO ↓
    Is this a well-known pattern covered by docs/tutorials?
    ├── NO → 🔴 Tier 1 (novel problem)
    └── YES ↓
        Will you do a variation of this task 5+ times?
        ├── YES → 🟢 Tier 3 (tests, boilerplate, content gen)
        └── NO → 🟡 Tier 2 (standard feature implementation)
```

---

## Escalation Protocol

If a Tier 2 or Tier 3 task fails after **2 attempts**, escalate one tier:
- Tier 3 fail × 2 → try Tier 2
- Tier 2 fail × 2 → try Tier 1
- After escalation fix, drop back to the original tier for next tasks
