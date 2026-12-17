<div align="center">

<img src="logo.png" alt="TalentOS-AI Logo" width="132" />

# TalentOS-AI (TalentOS Hiring Suite)

**Full-Stack AI-Powered Talent Acquisition, Assessment, and Workforce Readiness Platform**

[![Case Study](https://img.shields.io/badge/Portfolio-Case%20Study-10B981?style=for-the-badge&logo=githubpages&logoColor=white)](https://nirajd071.github.io/projects/talentos-ai/)
[![Node.js](https://img.shields.io/badge/Node.js-20%2B-339933?style=for-the-badge&logo=nodedotjs&logoColor=white)](https://nodejs.org/)
[![React](https://img.shields.io/badge/React-19-61DAFB?style=for-the-badge&logo=react&logoColor=0B1220)](https://react.dev/)
[![TypeScript](https://img.shields.io/badge/TypeScript-5.6-3178C6?style=for-the-badge&logo=typescript&logoColor=white)](https://www.typescriptlang.org/)
[![MongoDB](https://img.shields.io/badge/MongoDB-7.0-47A248?style=for-the-badge&logo=mongodb&logoColor=white)](https://www.mongodb.com/)
[![Docker](https://img.shields.io/badge/Docker-Compose-2496ED?style=for-the-badge&logo=docker&logoColor=white)](docker-compose.yml)
[![License](https://img.shields.io/badge/License-MIT-F59E0B?style=for-the-badge)](package.json)

<p>
  <a href="#highlights">Highlights</a> •
  <a href="#architecture">Architecture</a> •
  <a href="#quick-start">Quick Start</a> •
  <a href="#hiring-pipeline-and-api">Pipeline &amp; API</a> •
  <a href="#deep-dive">Deep Dive</a> •
  <a href="#repository-structure">Structure</a>
</p>

</div>

> [!IMPORTANT]
> **Unified Express + Vite Monolith:** Both development (`npm run dev`) and production (`npm start` / Docker) serve the **React 19 SPA** and **20+ Express API route groups** together on port `5000`. AI workflows combine **NVIDIA NIM** multi-model routing (`server/services/ai.ts`), **Google Gemini** (`@google/generative-ai`), **Python `pypdf`**, and **Playwright** profile discovery, with automatic PII stripping before LLM calls.

<a id="highlights"></a>

## ✨ Platform Highlights

<table>
  <tr>
    <td width="25%" align="center" valign="top">
      <br />
      <b>🔍 Phase 1: Discovery</b>
      <br /><br />
      AI job description generation, multi-platform talent scraping (GitHub, Behance, Stack Overflow, Dev.to), <code>pypdf</code> resume parsing, and skill-ontology extraction.
      <br /><br />
    </td>
    <td width="25%" align="center" valign="top">
      <br />
      <b>🎯 Phase 2: Evaluation</b>
      <br /><br />
      Weighted candidate scoring (50/20/15/10/5%), proctored coding &amp; MCQ tests with one-time access codes, 3-strike integrity scoring, and Google Calendar interviews.
      <br /><br />
    </td>
    <td width="25%" align="center" valign="top">
      <br />
      <b>🚀 Phase 3: Readiness</b>
      <br /><br />
      Digital offer approvals and tokenized signing links, onboarding checklists, IT asset provisioning templates, LMS training modules, and attrition risk prediction.
      <br /><br />
    </td>
    <td width="25%" align="center" valign="top">
      <br />
      <b>🤖 Agentic &amp; Secure</b>
      <br /><br />
      13 specialized NVIDIA NIM model profiles + Gemini scoring, PII masking middleware (email, phone, SSN, Aadhaar), SSE alerts, HRIS webhooks, and Slack/Teams bots.
      <br /><br />
    </td>
  </tr>
</table>

<a id="architecture"></a>

## 🏗️ System Architecture

```mermaid
flowchart TB
    subgraph Client ["Client Layer (React 19 + Vite 7 + Tailwind v4 + shadcn/ui)"]
        REC["Recruiter Console (Dashboard, Pipeline, Agent Command Center)"]
        CAND["Candidate Portal (Jobs, Applications, Assessments, Offer Signing)"]
    end

    subgraph Server ["Unified Express + TypeScript Gateway (:5000)"]
        API["REST API Router (/api/* across 20 mounted route modules)"]
        AUTH["JWT + bcrypt + Google OAuth 2.0 (Passport)"]
        PII["PII Masking and Audit Middleware"]
        BUS["TalentEventEmitter Event Bus and SSE Notifications"]
    end

    subgraph AI ["AI and Python Processing Layer"]
        NIM["NVIDIA NIM Router (Mistral Large, Llama 3.1, DeepSeek, Qwen3, Devstral, Nemotron)"]
        GEM["Google Gemini (@google/generative-ai)"]
        PY["Python Resume Parser (pypdf) and Playwright Scraper"]
        PROC["Proctoring Engine and Jaccard 3-Gram Plagiarism Check"]
    end

    subgraph Data ["Data and External Integrations"]
        MONGO[("MongoDB 7.0 + Mongoose (34 core models)")]
        EXT["Gmail SMTP / Resend, Google Calendar, HRIS, Slack and Teams"]
    end

    REC --> API
    CAND --> API
    API --> AUTH
    API --> PII
    API --> BUS
    API --> NIM
    API --> GEM
    API --> PY
    API --> PROC
    API --> MONGO
    BUS --> EXT
```

<a id="quick-start"></a>

## ⚡ Quick Start

### Option A — Local Development

**Prerequisites:** Node.js `20+`, MongoDB `6+` / `7.0` (or MongoDB Atlas), Python `3.9+` with `pypdf` (plus `playwright` if running profile discovery scraping).

```bash
# 1. Clone the repository
git clone https://github.com/Nirajd071/TalentOS-AI.git
cd TalentOS-AI

# 2. Install Node.js dependencies
npm install

# 3. Install Python dependencies for PDF resume parsing (and optional Playwright scraper)
pip install pypdf
# Optional for profile scraping: pip install playwright && playwright install chromium

# 4. Configure environment variables
cp .env.example .env
# Edit .env with MONGODB_URI, JWT_SECRET, API keys, and email/OAuth credentials

# 5. Start the Express + Vite full-stack dev server on http://localhost:5000
npm run dev
```

<details>
<summary><b>📦 Available npm Scripts &amp; Production Build Commands</b></summary>

| Script | Command | Purpose |
| :--- | :--- | :--- |
| `dev` | `NODE_ENV=development tsx server/index.ts` | Starts Express API + Vite dev server on `:5000` |
| `dev:client` | `vite dev --port 5000` | Runs standalone Vite frontend dev server on `:5000` |
| `check` | `tsc` | Runs TypeScript type checking across client, server, and shared code |
| `build` | `tsx script/build.ts` | Builds client (`dist/public`) with Vite and bundles server (`dist/index.cjs`) with esbuild |
| `start` | `NODE_ENV=production node dist/index.cjs` | Serves production Express API and static frontend bundle on `:5000` |
| `db:push` | `drizzle-kit push` | Pushes Drizzle PostgreSQL schema (`shared/schema.ts`) when `DATABASE_URL` is configured |

</details>

### Option B — Docker Compose

The included [`docker-compose.yml`](docker-compose.yml) builds the multi-stage [`Dockerfile`](Dockerfile) (`node:20-alpine` with `tini` and non-root `hiresphere` user) alongside `mongo:7.0`.

```bash
# 1. Prepare environment file
cp .env.example .env

# 2. Start app (:5000) and MongoDB (:27017)
docker compose up -d --build

# 3. Optional: also launch Mongo Express web UI (:8081)
docker compose --profile debug up -d

# 4. Verify container health
curl http://localhost:5000/api/health
```

> [!TIP]
> Inside [`docker-compose.yml`](docker-compose.yml), the `app` service persists uploaded resumes in a named `uploads` volume (`/app/uploads`) and waits for `mongo` to pass its `mongosh` ping healthcheck before booting. If MongoDB is unreachable in local dev, `connectDB()` in `server/db.ts` logs a warning instead of crashing.

<a id="hiring-pipeline-and-api"></a>

## 🔄 Hiring Pipeline & API Surface

### End-to-End 3-Phase Workflow

1. **Discovery & Resume Ingestion:** Recruiters create requisitions or generate job descriptions via `/api/ai/generate-job`, source candidates across GitHub/Behance/Stack Overflow/Dev.to (`server/services/profile_scraper.py`), and upload PDF/DOC/DOCX resumes (max 5 MB via Multer) parsed by `server/utils/parse_resume_full.py` and `server/services/skill-matching.ts`.
2. **Scoring, Assessments & Interviews:** Applications are scored via deterministic ontology weights (**50% Skills**, **20% Experience**, **15% Education/Department**, **10% Projects**, **5% Cultural Fit**) and LLM evaluation (`/api/ai/score-candidate`). Shortlisted applicants receive `XXXX-XXXX` one-time access codes for proctored coding/MCQ assessments with tab-switch, focus-loss, paste, copy, right-click, and DevTools penalties (`server/services/proctoring.ts`, auto-flag threshold `< 60`) plus Jaccard 3-gram similarity plagiarism checks (`> 0.85`). Interviews sync with Google Calendar + Meet links.
3. **Offers, Onboarding & Post-Hire Readiness:** Offers support approval workflows, AI compensation suggestions (`/api/ai/suggest-offer`), tokenized digital signing (`/offer-signing/:token`), automated onboarding task initialization, IT asset provisioning templates (`/api/provisioning/*`), LMS learning modules (`/api/training/*`), and employee attrition risk analysis (`/api/attrition/*`).

### Core API Mount Points (`server/routes.ts`)

| Mount Prefix | Module | Primary Capabilities |
| :--- | :--- | :--- |
| `/api` | `server/routes/api.ts` | Healthcheck, auth/OTP, jobs, candidates, applications, upload/parsing, questions, access codes, training, provisioning, attrition |
| `/api/ai` | `server/routes/ai-automation.ts` | Resume parsing, skill extraction, bulk scoring, ranking, JD/email generation, talent pool matching, smart search |
| `/api/assessments` | `server/routes/assessments.ts` | Assessment authoring, AI question generation, candidate assignments, submissions |
| `/api/interviews` | `server/routes/interviews.ts` | Interview CRUD, rescheduling, completion, interview kits, feedback |
| `/api/offers` | `server/routes/offers.ts` | Offer lifecycle, approvals, sending, acceptance/decline, negotiation, analytics |
| `/api/onboarding` | `server/routes/onboarding.ts` | Onboarding tasks, document verification, engagement logs, new-hire alerts |
| `/api/analytics` | `server/routes/analytics.ts` | Hiring funnel, time-to-hire, source attribution, weekly trends, top jobs |
| `/api/notifications` | `server/routes/notifications.ts` | Real-time SSE stream (`/stream`), unread counts, read state |
| `/api/emails` | `server/routes/emails.ts` | Email templates, outreach campaigns, delivery stats |
| `/api/referrals` | `server/routes/referrals.ts` | Employee referral submissions, status tracking, summary analytics |
| `/api/collaboration` | `server/routes/collaboration.ts` | Candidate/job comments, pinning, team activity feeds |
| `/api/bulk` | `server/routes/bulk-operations.ts` | CSV preview, bulk candidate import, candidate/job/referral export |
| `/api/calendar` | `server/routes/calendar.ts` | Interviewer availability, team scheduling, blocked slots, time suggestions |
| `/api/job-boards` | `server/routes/job-boards.ts` | Multi-board job syndication and posting metrics |
| `/api/comparison` | `server/routes/comparison.ts` | Side-by-side candidate comparisons, AI analysis, exports |
| `/api/hris` | `server/routes/hris.ts` | HRIS provider connections, employee sync, webhooks |
| `/api/bots` | `server/routes/bot-integration.ts` | Slack and Microsoft Teams webhook configuration and notifications |
| `/api/branding` | `server/routes/branding.ts` | White-label logos, custom CSS, domain verification |
| `/api/automation` | `server/routes/automation.ts` | Candidate tags, interview templates, event-triggered workflows |
| `/api/reports` | `server/routes/reports.ts` | Saved custom reports, ad-hoc queries, CSV/JSON export |

<a id="deep-dive"></a>

## 🔬 Technical Deep Dive & Configuration

<details>
<summary><b>🤖 AI Agent Routing &amp; PII Protection (server/services/ai.ts)</b></summary>

`server/services/ai.ts` routes tasks to 13 dedicated `AI_CONFIGS` profiles using the OpenAI SDK pointed at NVIDIA NIM (`https://integrate.api.nvidia.com/v1`), logs token/latency metrics to `AIInteractionLog`, and applies `stripPIIForAI()` from `server/middleware/pii-mask.ts` (redacting emails, phone numbers, SSNs, and Aadhaar numbers) on sensitive prompts:

| Config Key | Model ID | Role in Platform |
| :--- | :--- | :--- |
| `orchestrator` | `mistralai/mistral-large-3-675b-instruct-2512` | Interview transcript summaries and 30-day hiring insights |
| `chatbot` | `mistralai/mistral-large-3-675b-instruct-2512` | RAG assistant queries |
| `extraction` | `meta/llama-3.1-405b-instruct` | Structured JSON resume extraction |
| `skills` | `meta/llama-3.1-405b-instruct` | Technical/soft/tool/certification skill extraction (PII-stripped) |
| `ocr` | `meta/llama-3.1-405b-instruct` | OCR and document parsing |
| `offerSuggestion` | `meta/llama-3.1-405b-instruct` | Role and compensation package recommendations |
| `rag` | `deepseek-ai/deepseek-v3.1-terminus` | Knowledge base retrieval |
| `candidateAnalysis` | `qwen/qwen3-235b-a22b` | Candidate-to-job match analysis and red flags (PII-stripped) |
| `constraint` | `openai/gpt-oss-120b` | Constraint verification |
| `ranker` | `qwen/qwen3-coder-480b-a35b-instruct` | Candidate ranking and coding submission rubric evaluation |
| `email` | `qwen/qwen3-coder-480b-a35b-instruct` | Personalized HR outreach, invite, offer, and rejection emails |
| `exploration` | `mistralai/devstral-2-123b-instruct-2512` | Job description generation and skill suggestions |
| `kitGeneration` | `nvidia/nemotron-3-nano-30b-a3b` | Fast structured interview kit generation |

Additionally, `server/services/candidate-scoring.ts` and `server/routes/api.ts` integrate `@google/generative-ai` (`gemini-1.5-flash` / `gemini-2.0-flash`) when `GEMINI_API_KEY` is supplied.

</details>

<details>
<summary><b>⚙️ Environment Variables Reference (.env.example &amp; Server Config)</b></summary>

| Variable | Default / Example | Required | Purpose |
| :--- | :--- | :--- | :--- |
| `MONGODB_URI` | `mongodb://localhost:27017/hiresphere` | Recommended | MongoDB connection URI (`server/db.ts` defaults to `mongodb://127.0.0.1:27017/talentos`) |
| `PORT` | `5000` | Optional | HTTP port for both Express API and React SPA |
| `NODE_ENV` | `development` | Optional | Runtime mode (`development` enables Vite middleware; `production` serves `dist/public`) |
| `APP_URL` | `http://localhost:5000` | Optional | Base URL used in offer links and email invitations |
| `JWT_SECRET` | — | Yes (Prod) | Signing secret for 24h JWT authentication tokens |
| `SESSION_SECRET` | — | Yes (Prod) | Express session secret used by Passport |
| `NVIDIA_NIM_API_KEY` | — | Optional | NVIDIA NIM API key declared in `.env.example` / `docker-compose.yml` |
| `GEMINI_API_KEY` | — | Optional | Google Gemini API key for `candidate-scoring.ts` and `/api/assessments/evaluate-code` |
| `GOOGLE_CLIENT_ID` | — | Optional | Google OAuth 2.0 client ID for social sign-in |
| `GOOGLE_CLIENT_SECRET` | — | Optional | Google OAuth 2.0 client secret |
| `GOOGLE_CALLBACK_URL` | `http://localhost:5000/api/auth/google/callback` | Optional | OAuth callback URL (`GOOGLE_REDIRECT_URI` in `docker-compose.yml`) |
| `GOOGLE_CALENDAR_CLIENT_ID` | — | Optional | Google Calendar OAuth client ID for interview Meet links |
| `GOOGLE_CALENDAR_CLIENT_SECRET` | — | Optional | Google Calendar OAuth client secret |
| `GOOGLE_CALENDAR_REDIRECT_URI` | `http://localhost:5000/api/auth/google/calendar/callback` | Optional | Calendar OAuth callback URI |
| `GMAIL_USER` | — | Optional | Gmail account used by Nodemailer (`server/services/email.ts`, `gmail.ts`) |
| `GMAIL_APP_PASSWORD` | — | Optional | Gmail App Password for SMTP delivery |
| `RESEND_API_KEY` | — | Optional | Resend API key declared in `.env.example` / `docker-compose.yml` |
| `RESEND_FROM_EMAIL` | `onboarding@resend.dev` | Optional | Sender address when using Resend |
| `DATABASE_URL` | — | Optional | PostgreSQL connection string for Drizzle (`server/storage.ts` / `drizzle.config.ts`) |

</details>

<details>
<summary><b>📚 Additional Project Documentation</b></summary>

- [`ARCHITECTURE.md`](ARCHITECTURE.md) — Detailed system diagrams, 3-phase hiring pipeline breakdown, and deployment topology.
- [`PROJECT_REPORT.md`](PROJECT_REPORT.md) — Engineering report covering data schemas, scoring weights, proctoring rules, and team contributions.
- [`mermaid-diagrams.md`](mermaid-diagrams.md) — Standalone Mermaid diagrams for system architecture, sequence flows, and security layers.

</details>

<a id="repository-structure"></a>

## 📁 Repository Structure

<details>
<summary><b>🗂️ Expand Full Directory Tree</b></summary>

```text
TalentOS-AI/
├── .env.example                 # Environment variable template
├── ARCHITECTURE.md              # Architecture overview and Mermaid diagrams
├── Dockerfile                   # Multi-stage Node 20 Alpine production image
├── PROJECT_REPORT.md            # Academic & engineering project report
├── Procfile                     # Process start command (web: npm start)
├── docker-compose.yml           # App (:5000), MongoDB (:27017), optional Mongo Express (:8081)
├── drizzle.config.ts            # Drizzle Kit PostgreSQL configuration
├── logo.png                     # Brand logo (2048x2048 PNG)
├── mermaid-diagrams.md          # Standalone Mermaid diagram library
├── package.json                 # Dependencies and build/dev scripts
├── render.yaml                  # Render web service manifest
├── tsconfig.json                # TypeScript compiler configuration
├── vite.config.ts               # Vite 7 + React + Tailwind v4 configuration
├── vite-plugin-meta-images.ts   # Meta image plugin for Vite
├── script/
│   └── build.ts                 # Vite client + esbuild server production bundler
├── shared/
│   └── schema.ts                # Drizzle PostgreSQL schema definitions
├── client/
│   ├── index.html               # SPA HTML entry point
│   ├── public/                  # Static icons, opengraph image, logos
│   └── src/
│       ├── App.tsx              # Wouter router & role-guarded routes
│       ├── main.tsx             # React 19 entry point
│       ├── hooks/               # useProctoring, useReactiveState, use-toast, use-mobile
│       ├── lib/                 # React Query client & helpers
│       ├── pages/               # 35 route pages (dashboard, agents, pipeline, assessments, etc.)
│       └── components/          # Layout, modals, proctoring report, 55 ui/ primitives
├── server/
│   ├── index.ts                 # Express server, middleware setup, port 5000 listener
│   ├── routes.ts                # Registers 20 API route modules + MongoDB connect
│   ├── db.ts                    # Mongoose connection & 34 core data models
│   ├── storage.ts               # Optional Drizzle/PostgreSQL storage layer
│   ├── static.ts                # Production static asset serving
│   ├── vite.ts                  # Development Vite middleware integration
│   ├── middleware/              # audit.ts, auth.ts, google-auth.ts, pii-mask.ts
│   ├── routes/                  # 23 Express route modules (api, ai-automation, assessments, etc.)
│   ├── services/                # 15 TS services + profile_scraper.py
│   └── utils/                   # extract_pdf.py, parse_resume_full.py
└── uploads/
    └── resumes/                 # Sample uploaded resume PDFs
```

</details>

---

<div align="center">

Built by **Niraj Das**, **Pankaj Baduwal**, and **Piyush Kumar** • Licensed under [MIT](package.json)

</div>
