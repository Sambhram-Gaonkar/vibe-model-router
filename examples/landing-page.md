# Example: Landing Page + Blog

**Input:** "Build a landing page for my SaaS with a hero section, features grid, pricing table, FAQ, and a blog powered by MDX."

---

### 🗂️ Project: SaaS Landing Page + MDX Blog
**Stack detected:** Next.js, Tailwind CSS, MDX, Vercel
**Total subtasks:** 10

| # | Subtask | Tier | Model | Reason |
|---|---------|------|-------|--------|
| 1 | Design page structure and content hierarchy | 🟡 Tier 2 | Claude Sonnet 4.6 | UX decisions affect conversion; needs thoughtful structure |
| 2 | Build hero section with CTA | 🟡 Tier 2 | Claude Sonnet 4.6 | Layout + animation logic |
| 3 | Build features grid component | 🟢 Tier 3 | Claude Haiku 4.5 | Highly repetitive layout pattern |
| 4 | Build pricing table with toggle (monthly/annual) | 🟡 Tier 2 | Claude Sonnet 4.6 | State logic for pricing toggle |
| 5 | Build FAQ accordion component | 🟢 Tier 3 | Claude Haiku 4.5 | Standard UI pattern |
| 6 | Set up MDX blog with dynamic routing | 🟡 Tier 2 | Claude Sonnet 4.6 | Next.js MDX setup has quirks |
| 7 | Write 3 sample blog posts | 🟢 Tier 3 | Claude Haiku 4.5 | Content generation |
| 8 | Write all landing page copy (hero, features, FAQ, pricing) | 🟢 Tier 3 | Claude Haiku 4.5 | Content generation |
| 9 | Add SEO metadata, OG images, sitemap | 🟢 Tier 3 | Claude Haiku 4.5 | Standard SEO boilerplate |
| 10 | Configure Vercel deployment + domain | 🟢 Tier 3 | Claude Haiku 4.5 | Standard deployment config |

### 💰 Estimated Cost
| Tier | # Tasks | Est. Tokens | Est. Cost |
|------|---------|-------------|-----------|
| 🟡 Tier 2 | 4 | ~40k | ~$0.60 |
| 🟢 Tier 3 | 6 | ~35k | ~$0.11 |
| **Total** | **10** | **~75k** | **~$0.71** |

vs. using Tier 1 for everything: ~$5.63 → **you save ~87%**

### ⚡ Model Switching Tips
- A landing page rarely needs Tier 1 — it's well-trodden territory.
- Run Tasks 3, 5, 7, 8, 9, 10 all with Haiku — you can queue them.
- If your copy feels generic from Haiku, give Sonnet a one-shot pass to add brand voice, then freeze it.
