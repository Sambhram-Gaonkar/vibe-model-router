# Example: REST API Backend

**Input:** "Build a production-grade REST API for a food delivery app: restaurant listings, menu management, orders, real-time delivery tracking, and push notifications."

---

### 🗂️ Project: Food Delivery REST API
**Stack detected:** Node.js / FastAPI, PostgreSQL, Redis, WebSockets, Vercel / Railway
**Total subtasks:** 14

| # | Subtask | Tier | Model | Reason |
|---|---------|------|-------|--------|
| 1 | Design PostgreSQL schema (restaurants, menus, orders, tracking, notifications) | 🔴 Tier 1 | Claude Opus 4.8 | Relational domain is complex; schema mistakes are hard to migrate |
| 2 | Design real-time delivery tracking architecture (WebSocket vs SSE vs polling) | 🔴 Tier 1 | Claude Opus 4.8 | Architecture decision with major infra consequences |
| 3 | Set up project structure, routing, middleware, error handling | 🟡 Tier 2 | Claude Sonnet 4.6 | Standard scaffolding with some design decisions |
| 4 | Build restaurant CRUD endpoints + search/filter | 🟡 Tier 2 | Claude Sonnet 4.6 | Standard REST with Postgres full-text search |
| 5 | Build menu management endpoints (categories, items, variants) | 🟡 Tier 2 | Claude Sonnet 4.6 | Nested resource management |
| 6 | Build order lifecycle endpoints (create, confirm, cancel, complete) | 🟡 Tier 2 | Claude Sonnet 4.6 | State machine logic for order status |
| 7 | Implement real-time delivery tracking | 🟡 Tier 2 | Claude Sonnet 4.6 | Architecture decided in Task 2; implementation is standard |
| 8 | Integrate push notifications (Expo / FCM) | 🟡 Tier 2 | Claude Sonnet 4.6 | Known third-party integration |
| 9 | Implement Redis caching for restaurant listings | 🟡 Tier 2 | Claude Sonnet 4.6 | Standard cache-aside pattern |
| 10 | Add rate limiting and API key auth | 🟡 Tier 2 | Claude Sonnet 4.6 | Known middleware patterns |
| 11 | Write unit tests for order state machine | 🟢 Tier 3 | Claude Haiku 4.5 | Deterministic state tests |
| 12 | Write integration tests for all endpoints | 🟢 Tier 3 | Claude Haiku 4.5 | Pattern-based test generation |
| 13 | Generate OpenAPI/Swagger documentation | 🟢 Tier 3 | Claude Haiku 4.5 | Mechanical doc generation from routes |
| 14 | Write deployment config (Docker, Railway/Render, env vars) | 🟢 Tier 3 | Claude Haiku 4.5 | Standard deployment boilerplate |

### 💰 Estimated Cost
| Tier | # Tasks | Est. Tokens | Est. Cost |
|------|---------|-------------|-----------|
| 🔴 Tier 1 | 2 | ~25k | ~$1.25 |
| 🟡 Tier 2 | 8 | ~95k | ~$1.43 |
| 🟢 Tier 3 | 4 | ~35k | ~$0.11 |
| **Total** | **14** | **~155k** | **~$2.79** |

vs. using Tier 1 for everything: ~$11.63 → **you save ~76%**

### ⚡ Model Switching Tips
- Tasks 1 and 2 are the only Tier 1 tasks — once architecture is locked, never return to Opus unless debugging a non-deterministic multi-system issue.
- Tasks 11–14 are a clean Haiku batch; run all four back to back before reviewing.
- If Task 6 (order state machine) produces subtle logic bugs, escalate to Opus once — state machine logic has high cost if wrong.
