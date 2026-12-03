# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

Factory Inventory Management System Demo with GitHub integration - Full-stack application with Vue 3 frontend, Python FastAPI backend, and in-memory mock data (no database).

## Critical Tool Usage Rules

### Subagents

Use the Task tool with these specialized subagents for appropriate tasks:

- **vue-expert**: Use for Vue 3 frontend features, UI components, styling, and client-side functionality
  - Examples: Creating components, fixing reactivity issues, performance optimization, complex state management
  - **MANDATORY RULE: ANY time you need to create or significantly modify a .vue file, you MUST delegate to vue-expert**
- **code-reviewer**: Use after writing significant code to review quality and best practices
- **Explore**: Use for understanding codebase structure, searching for patterns, or answering questions about how components work
- **general-purpose**: Use for complex multi-step tasks or when other agents don't fit

### Skills

- **backend-api-test** skill: Use when writing or modifying tests in `tests/backend` directory with pytest and FastAPI TestClient

### MCP Tools

- **ALWAYS use GitHub MCP tools** (`mcp__github__*`) for ALL GitHub operations
  - Exception: Local branches only - use `git checkout -b` instead of `mcp__github__create_branch`
- **ALWAYS use Playwright MCP tools** (`mcp__playwright__*`) for browser testing
  - Test against: `http://localhost:3000` (frontend), `http://localhost:8001` (API)

## Stack

- **Frontend**: Vue 3 + Composition API + Vite (port 3000)
- **Backend**: Python FastAPI (port 8001)
- **Data**: JSON files in `server/data/` loaded via `server/mock_data.py`

## Commands

```bash
# Backend - from server/
uv venv && uv sync         # first-time setup
uv run python main.py      # run server (http://localhost:8001, docs at /docs)

# Frontend - from client/
npm install
npm run dev                # dev server (http://localhost:3000)
npm run build               # production build -> client/dist/

# Tests - from tests/
uv run pytest -v                                    # all backend tests
uv run pytest backend/test_orders.py -v             # one file
uv run pytest backend/test_orders.py::TestOrdersEndpoints::test_get_all_orders -v  # one test

# One-command startup/shutdown (macOS/Linux only, see scripts/)
./scripts/start.sh
./scripts/stop.sh
```

There is no lint/format tooling configured in this repo (no ESLint/Prettier/ruff config present).

## Architecture

**Frontend routing**: `client/src/main.js` wires `vue-router` with `createWebHashHistory()` (hash routing, so the app works behind a dynamic reverse-proxy prefix) and Vite's `base: "/dashboard/"` (`client/vite.config.js`). Views are registered there, not auto-discovered from `views/`.

**API base path**: `client/src/api.js` calls relative `/api/...` paths (not an absolute `localhost:8001` URL) so requests work both via the Vite dev proxy (`vite.config.js` proxies `/api` → `http://localhost:8001`) and behind a production reverse proxy. Keep new client API calls relative for the same reason.

**Backend is a single file**: all routes, Pydantic models, and filter helpers (`apply_filters`, `filter_by_month`) live in `server/main.py`. `server/mock_data.py` just loads `server/data/*.json` into module-level lists/dicts at import time — there's no persistence layer, so writes within a request only mutate in-memory state for that process lifetime.

**Filter system**: 4 shared filters (Time Period, Warehouse, Category, Order Status) are held in the singleton composable `client/src/composables/useFilters.js` (module-scope refs, not per-component state) and flow: Vue filter UI → `useFilters().getCurrentFilters()` → `client/src/api.js` query params → FastAPI `apply_filters`/`filter_by_month` → Pydantic response models → Vue computed properties. `month` accepts either `YYYY-MM` or a quarter key like `Q1-2025`; inventory endpoints don't accept `month` (inventory has no time dimension).

**i18n and auth are both mocked client-side, no backend involvement**: `client/src/composables/useI18n.js` holds translations (`client/src/locales/{en,ja,pt_BR}.js`) in a module-level ref, persisted to `localStorage['app-locale']`, with per-locale helpers for translating product/customer/warehouse names (used because the mock data itself is English-only). `client/src/composables/useAuth.js` returns a hardcoded, always-authenticated user — there is no real auth flow.

**Known client/server gap**: `client/src/api.js` has `getTasks`/`createTask`/`deleteTask`/`toggleTask` and purchase-order write methods, but `server/main.py` does not implement `/api/tasks` or a POST `/api/purchase-orders` endpoint — `TasksModal.vue`'s task list is currently backed by the mock data in `useAuth.js`, not a real API. Check `server/main.py` before assuming an endpoint exists.

## API Endpoints

- `GET /api/inventory` - Filters: warehouse, category
- `GET /api/inventory/{id}`
- `GET /api/orders` - Filters: warehouse, category, status, month (YYYY-MM or QN-YYYY)
- `GET /api/orders/{id}`
- `GET /api/dashboard/summary` - All filters
- `GET /api/demand`, `/api/backlog` - No filters
- `GET /api/spending/summary`, `/api/spending/monthly`, `/api/spending/categories`, `/api/spending/transactions`
- `GET /api/reports/quarterly`, `/api/reports/monthly-trends` - Derived from `orders`, computed on request (not cached)

## Common Issues

1. Use unique keys in v-for (not `index`) - use `sku`, `month`, etc.
2. Validate dates before `.getMonth()` calls
3. Update Pydantic models when changing JSON data structure
4. Inventory filters don't support month (no time dimension)
5. Revenue goals: $800K/month single, $9.6M YTD all months

## File Locations

- Views: `client/src/views/*.vue`
- Components: `client/src/components/*.vue`
- Composables: `client/src/composables/*.js`
- Locales: `client/src/locales/*.js`
- API Client: `client/src/api.js`
- Backend: `server/main.py`, `server/mock_data.py`
- Data: `server/data/*.json`
- Backend tests: `tests/backend/*.py` (run from `tests/`, not `server/`)
- Styles: `client/src/App.vue`

## Design System

- Colors: Slate/gray (#0f172a, #64748b, #e2e8f0)
- Status: green/blue/yellow/red
- Charts: Custom SVG, CSS Grid for layouts
- No emojis in UI
