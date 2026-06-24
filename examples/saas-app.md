# Example: SaaS Application

**Input:** "Build a SaaS project management tool with workspaces, task boards, team invites, Stripe billing, and a public REST API."

---

### 🗂️ Project: SaaS Project Management Tool
**Stack detected:** Next.js, Supabase, Stripe, Resend, Vercel
**Total subtasks:** 15

| # | Subtask | Tier | Model | Reason |
|---|---------|------|-------|--------|
| 1 | Design full Supabase schema (workspaces, projects, tasks, members, billing) | 🔴 Tier 1 | Claude Opus 4.8 | Multi-entity relational design; RLS policies are complex |
| 2 | Design public REST API contract (endpoints, auth, versioning) | 🔴 Tier 1 | Claude Opus 4.8 | API design is a long-term commitment; breaking changes are expensive |
| 3 | Set up Next.js + Supabase auth with workspace-scoped sessions | 🟡 Tier 2 | Claude Sonnet 4.6 | Known pattern with workspace twist |
| 4 | Build workspace CRUD + invite system | 🟡 Tier 2 | Claude Sonnet 4.6 | Standard CRUD with email invite flow |
| 5 | Build task board UI (drag-and-drop Kanban) | 🟡 Tier 2 | Claude Sonnet 4.6 | Complex UI state; needs careful implementation |
| 6 | Implement Stripe billing with per-seat pricing + webhooks | 🟡 Tier 2 | Claude Sonnet 4.6 | Known integration but webhook logic needs care |
| 7 | Build REST API route handlers with API key auth | 🟡 Tier 2 | Claude Sonnet 4.6 | Standard but needs security review |
| 8 | Build admin dashboard (usage, billing, team overview) | 🟡 Tier 2 | Claude Sonnet 4.6 | Standard dashboard with data queries |
| 9 | Set up Resend transactional emails (invite, billing alerts) | 🟡 Tier 2 | Claude Sonnet 4.6 | Multi-template email setup |
| 10 | Write unit tests for task and workspace logic | 🟢 Tier 3 | Claude Haiku 4.5 | Repetitive, deterministic functions |
| 11 | Write unit tests for billing webhook handlers | 🟢 Tier 3 | Claude Haiku 4.5 | Pattern-based test generation |
| 12 | Generate TypeScript types from Supabase schema | 🟢 Tier 3 | Claude Haiku 4.5 | Mechanical type generation |
| 13 | Write public API documentation | 🟢 Tier 3 | Claude Haiku 4.5 | Structured content generation from spec |
| 14 | Write README, onboarding guide, and CONTRIBUTING | 🟢 Tier 3 | Claude Haiku 4.5 | Documentation |
| 15 | Configure Vercel deployment, env vars, preview environments | 🟢 Tier 3 | Claude Haiku 4.5 | Standard deployment config |

### 💰 Estimated Cost
| Tier | # Tasks | Est. Tokens | Est. Cost |
|------|---------|-------------|-----------|
| 🔴 Tier 1 | 2 | ~30k | ~$1.50 |
| 🟡 Tier 2 | 7 | ~85k | ~$1.28 |
| 🟢 Tier 3 | 6 | ~45k | ~$0.14 |
| **Total** | **15** | **~160k** | **~$2.92** |

vs. using Tier 1 for everything: ~$12 → **you save ~76%**

### ⚡ Model Switching Tips
- After completing Tasks 1 and 2 with Opus, stay on Sonnet for everything until Task 10.
- Tasks 10–15 can all be queued and run in batch with Haiku — no need to switch back.
- If Task 5 (Kanban drag-and-drop) causes persistent bugs after 2 Sonnet attempts, escalate to Opus once to diagnose, then drop back to Sonnet for the fix.
