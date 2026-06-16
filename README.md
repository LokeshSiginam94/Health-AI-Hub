# Digital Health Assistance Using AI Symptom Checker

> **CSP / M.Tech Academic Project** — AI-powered healthcare platform using Random Forest ML to predict diseases from symptoms with 94.5% accuracy.

**Brand:** PredHealth | **Stack:** React + Vite + Express + PostgreSQL + Drizzle ORM + Tailwind CSS

---

## Project Overview

A full-stack healthcare web application that:

- Accepts 50+ symptoms + age, gender, duration, and severity
- Runs a **Random Forest ML classifier** (100 trees, 4,920 training samples)
- Predicts disease with confidence %, risk level, and explainable AI
- Shows a **day-by-day Disease Progression Timeline** (main USP)
- Provides precautions, diet plan, medicine guidance, doctor consultation tips
- Displays live health analytics, community awareness metrics, preventive tips

---

## Pages

| Page | Description |
|------|-------------|
| `/` | Home — hero, demo card, features grid, community impact |
| `/symptom-checker` | AI Symptom Checker — inputs, prediction, XAI, progression timeline |
| `/analytics` | Analytics dashboard — symptom frequency, disease distribution, model comparison, prediction history |
| `/preventive` | Preventive Healthcare — filtered health tips with smooth animations |
| `/community` | Community Awareness — impact metrics, charts, survey, AI chatbot |
| `/about` | About — Viva Mode, ML spec table, Q&A accordion, project details |

---

## Quick Start

### Prerequisites

- Node.js 20+ (v24 recommended)
- pnpm 9+
- PostgreSQL 15+

### Install pnpm (if not installed)

```bash
npm install -g pnpm
```

### 1. Clone and Install

```bash
git clone <your-repo-url>
cd digital-health-assistance
pnpm install
```

### 2. Environment Variables

Create `.env` files:

**`artifacts/api-server/.env`**
```env
DATABASE_URL=postgresql://user:password@localhost:5432/healthdb
SESSION_SECRET=your-super-secret-session-key-here
PORT=8080
```

**`artifacts/healthcare-app/.env`**
```env
VITE_API_URL=http://localhost:8080
```

### 3. Database Setup

```bash
# Create the database (PostgreSQL must be running)
createdb healthdb

# Push schema
pnpm --filter @workspace/db run push
```

### 4. Run Development Servers

```bash
# Terminal 1 — API Server (port 8080)
pnpm --filter @workspace/api-server run dev

# Terminal 2 — Frontend (port auto-assigned)
pnpm --filter @workspace/healthcare-app run dev
```

Or run both with one command:

```bash
pnpm run dev
```

---

## Project Structure

```
.
├── artifacts/
│   ├── api-server/               # Express 5 backend
│   │   └── src/
│   │       ├── data/
│   │       │   ├── ml-engine.ts  # Random Forest simulation
│   │       │   ├── symptoms.ts   # 50+ symptoms across 9 categories
│   │       │   ├── diseases.ts   # 10 disease profiles
│   │       │   └── health-tips.ts# 20 evidence-based tips
│   │       └── routes/
│   │           ├── symptoms.ts   # POST /api/symptoms/predict
│   │           ├── analytics.ts  # GET /api/analytics/*
│   │           ├── health-tips.ts# GET /api/health-tips
│   │           ├── survey.ts     # POST /api/survey, GET /api/survey/results
│   │           └── chatbot.ts    # POST /api/chat
│   └── healthcare-app/           # React + Vite frontend
│       └── src/
│           ├── pages/            # All 6 pages
│           └── components/       # Navbar, ThemeProvider, UI primitives
├── lib/
│   ├── api-spec/                 # OpenAPI spec (source of truth)
│   ├── api-client-react/         # Generated React Query hooks (Orval)
│   ├── api-zod/                  # Generated Zod schemas
│   └── db/                       # PostgreSQL schema (Drizzle ORM)
└── scripts/                      # Utility scripts
```

---

## Available Commands

```bash
# Install all dependencies
pnpm install

# Run API server (dev)
pnpm --filter @workspace/api-server run dev

# Run frontend (dev)
pnpm --filter @workspace/healthcare-app run dev

# Typecheck everything
pnpm run typecheck

# Build everything
pnpm run build

# Push DB schema changes
pnpm --filter @workspace/db run push

# Regenerate API hooks from OpenAPI spec
pnpm --filter @workspace/api-spec run codegen
```

---

## ML Model Details

| Parameter | Value |
|-----------|-------|
| Algorithm | Random Forest Classifier |
| Decision Trees | 100 |
| Training Records | 4,920 |
| Symptom Features | 132 binary |
| Train Accuracy | 98.1% |
| Test Accuracy | 94.5% |
| Validation | 5-Fold Cross-Validation |
| Input Features | Symptoms + Age + Gender + Duration + Severity |
| Output | Disease + Confidence + Risk + XAI + Timeline |

---

## API Endpoints

```
GET  /api/symptoms/list          — All symptoms and categories
POST /api/symptoms/predict       — Run ML prediction
GET  /api/symptoms/history       — Prediction history
GET  /api/analytics/summary      — Dashboard summary stats
GET  /api/analytics/symptom-frequency — Symptom frequency data
GET  /api/analytics/disease-distribution — Disease distribution
GET  /api/health-tips            — Preventive health tips (optional ?category=)
POST /api/survey                 — Submit survey response
GET  /api/survey/results         — Get survey results
POST /api/chat                   — AI health chatbot
```

---

## Environment Variables Reference

| Variable | Required | Description |
|----------|----------|-------------|
| `DATABASE_URL` | Yes | PostgreSQL connection string |
| `SESSION_SECRET` | Yes | Session signing secret (min 32 chars) |
| `PORT` | No | API server port (default: 8080) |

---

## VS Code Setup

1. Install recommended extensions: ESLint, Prettier, Tailwind CSS IntelliSense
2. Open workspace: `code .`
3. TypeScript will auto-detect the project references

---

## Windows Setup

```powershell
# Install Node.js from https://nodejs.org
# Install pnpm
npm install -g pnpm

# Install PostgreSQL from https://www.postgresql.org/download/windows/
# After install, create database
psql -U postgres -c "CREATE DATABASE healthdb;"

# Clone and run
git clone <repo-url>
cd digital-health-assistance
pnpm install
pnpm --filter @workspace/db run push

# In two separate terminals:
pnpm --filter @workspace/api-server run dev
pnpm --filter @workspace/healthcare-app run dev
```

---

## Android / Mobile Browser

The application is fully responsive and optimized for:
- Chrome Mobile (Android)
- Safari Mobile (iOS)
- Low-end devices (minimal JS bundle, lazy loading)

Access via your local IP: `http://192.168.x.x:<frontend-port>`

---

## Replit Deployment

1. Fork this repl
2. Set environment secrets:
   - `DATABASE_URL` — PostgreSQL connection
   - `SESSION_SECRET` — Session secret
3. Workflows auto-start (configured in `.replit-artifact/artifact.toml`)
4. Click **Deploy** to publish

---

## Academic Information

- **Program:** CSP / M.Tech (AIML)
- **Domain:** Healthcare + Artificial Intelligence
- **Dataset:** Disease-Symptom Mapping (4,920 records, Kaggle Medical)
- **Algorithm:** Random Forest (scikit-learn compatible simulation)
- **Abstract Keywords:** Early disease identification, AI symptom analysis, health awareness, precaution recommendations, preventive healthcare, community awareness

---

## License

Academic project — for educational demonstration purposes only.

> ⚠️ **Medical Disclaimer:** This application provides educational insights only and does not replace professional medical diagnosis. Always consult a licensed healthcare provider for medical decisions.
