# Digital Health Assistance Using AI Symptom Checker

A full-stack AI-powered healthcare web application — CSP/M.Tech academic project — that uses a Random Forest ML classifier to predict diseases from user-selected symptoms, with explainable AI, health analytics, preventive care tips, community surveys, and an AI health chatbot.

## Run & Operate

- `pnpm --filter @workspace/api-server run dev` — run the API server (port 8080)
- `pnpm --filter @workspace/healthcare-app run dev` — run the frontend (Vite)
- `pnpm run typecheck` — full typecheck across all packages
- `pnpm run build` — typecheck + build all packages
- `pnpm --filter @workspace/api-spec run codegen` — regenerate API hooks and Zod schemas from the OpenAPI spec
- `pnpm --filter @workspace/db run push` — push DB schema changes (dev only)
- Required env: `DATABASE_URL` — Postgres connection string, `SESSION_SECRET` — session signing

## Stack

- pnpm workspaces, Node.js 24, TypeScript 5.9
- API: Express 5
- DB: PostgreSQL + Drizzle ORM
- Validation: Zod (`zod/v4`), `drizzle-zod`
- Frontend: React + Vite + Tailwind CSS + Framer Motion + Recharts
- API codegen: Orval (from OpenAPI spec)
- Build: esbuild (CJS bundle)

## Where things live

- `artifacts/api-server/src/data/` — ML engine, diseases, symptoms, health-tips datasets
- `artifacts/api-server/src/routes/` — symptoms, analytics, health-tips, survey, chatbot routes
- `artifacts/healthcare-app/src/pages/` — Home, SymptomChecker, Analytics, Preventive, Community, About
- `artifacts/healthcare-app/src/components/` — Navbar, ThemeProvider, UI primitives
- `lib/db/src/schema/` — predictions, surveys tables
- `lib/api-spec/` — OpenAPI spec source of truth
- `lib/api-client-react/` — generated React Query hooks

## Architecture decisions

- **Random Forest simulation**: Weighted symptom-disease scoring matrix (SYMPTOM_DISEASE_WEIGHTS) simulates a trained RF model; age/severity/gender modifiers applied; softmax-like confidence scaling to 65–97% range
- **Contract-first API**: OpenAPI spec defined in `lib/api-spec`, Orval generates typed hooks — frontend never writes manual fetch calls
- **Seed data offsets**: Analytics routes add seed offsets to DB counts so dashboards look populated from day one
- **Health tips stored in-memory**: 20 tips in `health-tips.ts` data file, served directly without DB — static content not worth storing
- **Chatbot is keyword-matching**: Rule-based health chatbot in `routes/chatbot.ts` covers 10+ health topics; no external LLM needed for academic scope

## Product

- **AI Symptom Checker**: Multi-select symptoms from 50+ options across 9 categories; enter age/gender/severity; Random Forest model predicts disease with confidence %, risk level, explainable AI, precautions, diet, medicines, doctor guidance, history
- **Health Analytics**: Live dashboard with symptom frequency bar chart, disease distribution pie chart, model comparison (RF vs DT vs NB), dataset overview
- **Preventive Healthcare**: 20 evidence-based tips across Sleep/Hydration/Exercise/Diet/Hygiene/Seasonal/Mental Health with category filtering
- **Community Awareness**: Anonymous health survey with live results charts, rural healthcare stats, floating AI health chatbot
- **About Project**: Full academic project explanation — ML concepts, tech stack, social impact, future scope, viva prep notes

## User preferences

- This is a CSP/M.Tech academic project — keep technical ML details accurate and thorough for viva/presentation purposes
- Brand name: GovalHealth (set by design subagent — do not change unless user asks)
- Medical disclaimer must always be visible on Symptom Checker page

## Gotchas

- `Flask` is NOT a valid lucide-react export — use `FlaskConical` instead; the ICON_MAP key can remain `"Flask"` (string key)
- `lucide-react` icons: always verify icon names before using uncommon ones
- Never use `console.log` in server code — use `req.log` (route handlers) or `logger` singleton
- Symptoms data (`symptoms.ts`) and diseases data (`diseases.ts`) must stay in sync with `ml-engine.ts` weights
- Run `pnpm --filter @workspace/api-spec run codegen` after any OpenAPI spec changes before using new hooks

## Pointers

- See the `pnpm-workspace` skill for workspace structure, TypeScript setup, and package details
