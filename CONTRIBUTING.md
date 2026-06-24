# Contributing to Vibe Model Router

Thanks for helping keep this skill current. Models change fast, and community input is how we stay accurate.

---

## What to Contribute

### 1. Model Tier Updates
If a model has improved, degraded, or been deprecated — open a PR updating `models/model-tiers.md` and optionally `SKILL.md`.

Include in your PR:
- The model name and new/old tier
- Benchmark or evidence (link, personal testing notes, or provider announcement)
- Date of change

### 2. New Examples
Add task breakdowns in `/examples/` for project types not yet covered. Use the existing files as templates.

Good candidates: mobile apps, CLI tools, browser extensions, data pipelines, Discord bots, AI agents.

### 3. Model Selection Rule Improvements
If you find edge cases where the skill's rules produce poor recommendations, open an issue describing:
- The project type
- What the skill recommended
- What the right recommendation should have been
- Why

### 4. Tool-Specific Variants
If you use a specific agent tool (Claude Code, Cursor, Windsurf, Aider) and have found a version of SKILL.md that works better for that tool, open a PR adding it as `SKILL-[toolname].md`.

---

## PR Guidelines

- Keep PRs focused: one change per PR
- Update the "Last updated" date in any file you modify
- Test the skill prompt with your changes before submitting
- No model promotion — additions should be based on capability evidence, not marketing

---

## Issue Templates

Use the issue templates in `.github/ISSUE_TEMPLATE/` for:
- Model tier suggestions
- New example requests
- Bug reports (wrong tier recommendations)

---

## Code of Conduct

Be direct, be evidence-based, no tribalism over AI providers. The goal is accurate routing, not allegiance.
