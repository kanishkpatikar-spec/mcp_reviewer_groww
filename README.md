# Feedback Pulse — Groww Mobile Review Intelligence (`mcp_reviewer_groww`)

An automated pipeline and web dashboard that collects public mobile app reviews for **Groww** from the Google Play Store and Apple App Store, strips PII, synthesizes actionable product insights using **Groq** LLMs (Map-Reduce), delivers reports to **Google Docs** and **Gmail** through the **Model Context Protocol (MCP)**, and exposes the latest pulse via an Express API and dark-themed dashboard.

## What It Does

1. **Ingests public reviews** from Google Play and the Apple App Store (last 12 weeks, filtered for quality, randomly sampled up to 150 reviews per run).
2. **Sanitizes & stratifies feedback** by stripping email addresses and 10-digit phone numbers, separating critical (1–3★) from positive (4–5★) reviews, and chunking into rate-limit-friendly batches.
3. **Runs Map-Reduce AI analysis** via Groq (`llama-3.1-8b-instant` for batch extraction, `llama-3.3-70b-versatile` for final JSON synthesis) to produce:
   - Top 3 critical issues
   - Top 3 feature requests
   - 3 verbatim user quotes
   - 3 actionable product ideas
   - A concise executive email summary (≤250 words)
4. **Delivers via MCP (no custom Google OAuth/REST code)** by connecting over SSE to an external Google Workspace MCP server to update a Google Doc and create a Gmail draft with the summary and Doc link.
5. **Schedules & serves insights** through a combined Express 5 server + `node-cron` scheduler + Vite/TypeScript dashboard, all packaged into a single Docker image for Railway deployment.

## Architecture

```mermaid
flowchart LR
    subgraph Sources["Public App Stores"]
        GP["Google Play Store"]
        AS["Apple App Store"]
    end

    subgraph Pipeline["Node.js / TypeScript Pipeline"]
        ING["Ingestion<br/>src/ingestion.ts"]
        SAN["Sanitization & Batching<br/>src/sanitization.ts"]
        LLM["Map-Reduce Analysis (Groq)<br/>src/analysis.ts"]
        DEL["MCP Delivery<br/>src/delivery.ts + src/mcp_client.ts"]
    end

    subgraph External["External Services"]
        GROQ["Groq API<br/>Llama 3.1 8B / 3.3 70B"]
        MCP["Google Workspace MCP Server<br/>(SSE / JSON-RPC)"]
        GDOCS["Google Docs"]
        GMAIL["Gmail Drafts"]
    end

    subgraph Hosting["Web Server & Scheduler (src/server.ts)"]
        CRON["node-cron Scheduler"]
        API["Express 5 API<br/>/api/report, /api/status,<br/>/api/trigger, /health"]
        UI["Dashboard UI<br/>frontend/dist"]
    end

    GP --> ING
    AS --> ING
    ING -->|"reviews.json"| SAN
    SAN -->|"processed_reviews.json"| LLM
    LLM <--> GROQ
    LLM -->|"final_report.json"| DEL
    DEL <--> MCP
    MCP --> GDOCS
    MCP --> GMAIL
    CRON --> ING
    DEL -->|"delivery_result.json"| API
    API --> UI
```

## Tech Stack

| Layer | Technology |
| :--- | :--- |
| **Runtime & Language** | Node.js 20, TypeScript (ESM, `nodenext`), `tsx` for dev/scripts |
| **Scraping** | `google-play-scraper`, `app-store-scraper` (public reviews only) |
| **AI / LLM** | `groq-sdk` (`llama-3.1-8b-instant` Map step, `llama-3.3-70b-versatile` Reduce step) |
| **Integrations** | Custom SSE + JSON-RPC 2.0 MCP client (`eventsource`*, `@modelcontextprotocol/sdk` installed) |
| **API & Scheduling** | Express 5, `cors`, `node-cron`, `dotenv` |
| **Frontend** | Vite 8, TypeScript, vanilla HTML/CSS (dark glass-style dashboard) |
| **Testing** | Vitest 4 |
| **Deployment** | Docker (`node:20-slim`), Railway (single service serving API, scheduler, and `frontend/dist`) |

*\*`eventsource` is currently imported directly in `src/mcp_client.ts` and resolved transitively via `@modelcontextprotocol/sdk` in `package-lock.json`.*

## Project Structure

```text
.
├── src/
│   ├── ingestion.ts         # Play Store & App Store fetchers, filters, random sampling (max 150)
│   ├── sanitization.ts      # Regex PII stripping, 1–3★ / 4–5★ stratification, batch chunking
│   ├── analysis.ts          # Groq Map-Reduce pipeline with TPM rate-limit delays & JSON synthesis
│   ├── mcp_client.ts        # Custom raw SSE JSON-RPC MCP client (protocol 2024-11-05)
│   ├── delivery.ts          # Google Docs update + Gmail draft creation via MCP tools
│   ├── orchestrator.ts      # Full end-to-end runner (Phases 2 → 5) writing JSON artifacts
│   ├── scheduler.ts         # Standalone weekly node-cron daemon (supports --run-now)
│   ├── server.ts            # Express 5 API + daily cron scheduler + static frontend host
│   ├── download.ts          # Standalone Phase 2 runner → reviews.json
│   ├── process_reviews.ts   # Standalone Phase 3 runner → processed_reviews.json
│   ├── run_analysis.ts      # Standalone Phase 4 runner → final_report.json
│   ├── run_delivery.ts      # Standalone Phase 5 runner → delivery_result.json
│   ├── check_url.ts         # Debug helper to inspect Apple RSS JSON feed
│   ├── debug_appstore.ts    # Debug helper to inspect app-store-scraper output
│   └── types.d.ts           # Module declarations for untyped scraper packages
├── frontend/
│   ├── index.html           # Dashboard shell
│   ├── package.json         # Frontend dependencies (Vite + TypeScript)
│   ├── tsconfig.json
│   ├── public/              # Static assets (favicon.svg, icons.svg)
│   └── src/
│       ├── main.ts          # Dashboard rendering, trigger button, 30s status polling
│       └── style.css        # Responsive dark-mode theme styles
├── tests/
│   ├── ingestion.test.ts        # Live tests verifying 12-week review window & source labels
│   ├── llm_constraints.test.ts  # Validates email_summary ≤250 words & verbatim quote matching
│   └── e2e.test.ts              # Live MCP Google Docs + Gmail draft delivery test
├── docs/
│   ├── problemstatement.md  # Original project brief & constraints (also problemstatement.txt)
│   ├── architecture.md      # System design & MCP-first rationale
│   ├── implementation-plan.md # Phase-by-phase build log (Phases 1–7)
│   ├── deployment-plan.md   # Initial Railway + Vercel split deployment plan
│   └── edge-case.md         # Failure modes & mitigation strategies
├── stitch_mobile_store_feedback_pulse/ # Design reference export (DESIGN.md, code.html, screen.png)
├── Dockerfile               # Builds frontend + backend, runs dist/server.js on port 3000
├── vercel.json              # Legacy frontend-only Vercel build config
├── tsconfig.json            # Backend TypeScript config (src/ → dist/)
└── package.json             # Root scripts and backend dependencies
```

## Pipeline Details

### 1. Data Ingestion (`src/ingestion.ts`)
- **Google Play:** Fetches up to `3000` newest reviews via `google-play-scraper` (`sort: NEWEST`).
- **Apple App Store:** Paginates pages `1–10` via `app-store-scraper` (`sort: RECENT`); automatically uses `id` for numeric IDs and `appId` for bundle IDs.
- **Time window:** Last **12 weeks**.
- **Filtering:** Excludes reviews with:
  - fewer than 8 combined words (`title` + `text`)
  - emoji characters (`\p{Extended_Pictographic}` / `\p{Emoji_Presentation}`)
  - Devanagari/Hindi script (`[\u0900-\u097F]`)
- **Sampling & resilience:** If one store fails, the other still proceeds. Merged reviews are Fisher-Yates shuffled, capped at **150 random reviews**, and sorted newest-first so repeated runs surface diverse samples.

### 2. Sanitization & Stratification (`src/sanitization.ts`)
- Replaces email addresses with `[EMAIL]` and 10-digit phone numbers with `[PHONE]`.
- Splits reviews into:
  - **Critical:** rating `<= 3` (bugs, complaints)
  - **Positive:** rating `>= 4` (feature requests)
- Chunks each group into batches (`BATCH_SIZE`, defaulting to `15` in `orchestrator.ts` and `process_reviews.ts`; `50` as function default).

### 3. AI Analysis (`src/analysis.ts`)
- Uses a lazy-initialized `Groq` client so importing the module does not fail if `GROQ_API_KEY` is absent at startup.
- **Map step (`llama-3.1-8b-instant`, `temperature: 0.1`):** Runs batches **sequentially** with a **20 s delay** between batches (and between critical and positive buckets) to stay within Groq rate limits. Extracts up to 3 themes + 1 verbatim quote per theme without review IDs or numbers.
- **Reduce step (`llama-3.3-70b-versatile`, `temperature: 0.2`, JSON mode):** Waits **30 s** to clear the TPM bucket, truncates each aggregated theme bucket to **1,500 chars** to respect a ~1K TPM limit, and returns:

```json
{
  "top_critical_issues": ["Issue 1", "Issue 2", "Issue 3"],
  "top_feature_requests": ["Feature 1", "Feature 2", "Feature 3"],
  "quotes": ["Exact Quote 1", "Exact Quote 2", "Exact Quote 3"],
  "actionable_ideas": ["Idea 1", "Idea 2", "Idea 3"],
  "email_summary": "Scannable summary strictly under 250 words."
}
```

### 4. MCP Delivery (`src/mcp_client.ts` & `src/delivery.ts`)
- Uses a custom raw **SSE (`EventSource`) + JSON-RPC 2.0** client speaking MCP `protocolVersion: "2024-11-05"` (`30s` connection and request timeouts).
  - *Why custom?* The target Google Workspace MCP server omits `type: "object"` on its tool `inputSchema` definitions, which fails strict validation in `@modelcontextprotocol/sdk`.
- Calls these tools on `${MCP_SERVER_URL}/sse`:
  1. `gdocs_clear_content({ document_id })` — optional; logs a warning and proceeds if the server does not support clearing.
  2. `gdocs_append_content({ document_id, content })` — appends the formatted report (Critical Issues, Feature Requests, Verbatim Quotes, Actionable Ideas). Docs errors do **not** block Gmail delivery.
  3. `gmail_create_draft({ to, subject, body })` — creates an HTML draft with `email_summary` and a link to the Google Doc (if updated). Supports comma-separated recipients in `STAKEHOLDER_EMAIL`.

### 5. Artifacts Written During a Run
Each full run writes JSON files to the project working directory (gitignored):
- `reviews.json` — filtered, sampled raw reviews
- `processed_reviews.json` — PII-stripped, stratified, batched reviews
- `final_report.json` — synthesized report JSON
- `delivery_result.json` — `{ docsSuccess, docsUrl, gmailDraftSuccess, gmailDraftId }`
- `pipeline_result.json` — full run metadata and per-phase status/errors

## API Endpoints & Dashboard

`src/server.ts` serves both the JSON API and the compiled frontend from `frontend/dist` (with SPA fallback):

| Method | Path | Auth | Description |
| :--- | :--- | :--- | :--- |
| `GET` | `/health` | None | Returns `{ status: "ok", uptime }` |
| `GET` | `/api/report` | None | Returns `{ report, delivery, generatedAt }` from `final_report.json` (and optional `delivery_result.json`); `404` if no report exists yet |
| `GET` | `/api/status` | None | Returns `{ schedulerRunning, pipelineRunning, totalRuns, lastRunAt, lastRunSuccess, cronSchedule, cronTimezone }` |
| `POST` | `/api/trigger` | Optional Bearer token* | Starts the pipeline asynchronously; returns `200` `{ message, runNumber }`, `401` on invalid secret, or `409` if already running |

*\*If `API_SECRET_KEY` is set, requests must include `Authorization: Bearer <API_SECRET_KEY>`. Leave it unset if triggering directly from the dashboard button (see Known Limitations below).*

The dashboard (`frontend/src/main.ts`) shows scheduler/pipeline status, a manual **Run Pipeline** button, Google Docs & Gmail delivery badges with a Doc link, summary stat cards, Critical Issues, Feature Requests, Executive Summary, Key User Quotes, Actionable Ideas, loading/empty/error states, and polls `/api/status` every 30 seconds while a run is active.

## Getting Started

### Prerequisites
- **Node.js 20+** and `npm`
- A **Groq API key** (`GROQ_API_KEY`)
- A running **Google Workspace MCP Server** exposing SSE at `/sse` with `gdocs_append_content`, `gmail_create_draft`, and optionally `gdocs_clear_content`
- At least one of: a target **Google Doc ID** (`GOOGLE_DOC_ID`) or **stakeholder email(s)** (`STAKEHOLDER_EMAIL`)

### 1. Install Dependencies

```bash
npm install
cd frontend && npm install && cd ..
```

### 2. Configure Environment Variables

Create a `.env` file in the repository root (already gitignored):

| Variable | Required | Default | Description |
| :--- | :---: | :--- | :--- |
| `GROQ_API_KEY` | Yes (Phase 4+) | — | Groq API key for Map-Reduce analysis |
| `MCP_SERVER_URL` | Yes (Phase 5+) | — | Base URL of the Google Workspace MCP server (without trailing `/sse`) |
| `GOOGLE_DOC_ID` | Optional | — | Pre-existing Google Doc ID to clear/append the full report |
| `STAKEHOLDER_EMAIL` | Optional | — | Recipient email(s), comma-separated, for the Gmail draft |
| `PLAY_STORE_ID` | Optional | `com.nextbillion.groww` | Google Play package ID (`orchestrator.ts`) |
| `APP_STORE_ID` | Optional | `1404877526` | Apple App Store numeric ID or bundle ID (`orchestrator.ts`) |
| `APP_COUNTRY` | Optional | `in` | Store country code (`orchestrator.ts`) |
| `BATCH_SIZE` | Optional | `15` | Reviews per Map batch (`orchestrator.ts`) |
| `CRON_SCHEDULE` | Optional | `0 9 * * *` (`server.ts`) / `0 9 * * 1` (`scheduler.ts`) | 5-field cron expression |
| `CRON_TIMEZONE` | Optional | `Asia/Kolkata` | IANA timezone for `node-cron` |
| `PORT` | Optional | `3000` | HTTP port for `src/server.ts` |
| `API_SECRET_KEY` | Optional | `""` (disabled) | Bearer token required by `POST /api/trigger` when set |
| `VITE_API_URL` | Optional (frontend) | `""` (same-origin) | Backend base URL when running the frontend separately |

### 3. Run Locally

**Build and start the full app (API + scheduler + built dashboard):**
```bash
cd frontend && npm run build && cd ..
npm run build
npm start
```
Open `http://localhost:3000`.

**Development mode (backend API/scheduler without rebuilding `dist/`):**
```bash
npm run dev
```
If developing the frontend separately with hot reload:
```bash
cd frontend && VITE_API_URL=http://localhost:3000 npm run dev
```

**Run the full pipeline once (no server/cron):**
```bash
npm run pipeline
```

**Run the standalone scheduler daemon:**
```bash
npm run scheduler        # Wait for next cron trigger (default: Mondays 9:00 AM IST)
npm run scheduler:now    # Run immediately, then continue on schedule
```

**Run individual phases step by step:**
```bash
npm run phase2   # src/download.ts         → reviews.json
npm run phase3   # src/process_reviews.ts  → processed_reviews.json
npm run phase4   # src/run_analysis.ts     → final_report.json
npm run phase5   # src/run_delivery.ts     → delivery_result.json
```

## Testing

Run the Vitest suite with:

```bash
npm test
```

| Test File | What It Verifies | Requirements / Behavior |
| :--- | :--- | :--- |
| `tests/ingestion.test.ts` | Play Store & App Store fetchers return arrays of reviews within 12 weeks with accurate `source` labels | Makes live network requests to app stores |
| `tests/llm_constraints.test.ts` | `email_summary` is `<= 250` words and every quote appears verbatim (normalized substring) in `reviews.json` | Reads local `final_report.json` and `reviews.json`; skips silently if absent |
| `tests/e2e.test.ts` | `deliverReport()` updates the target Google Doc and creates a Gmail draft via MCP | Requires `MCP_SERVER_URL`, `GOOGLE_DOC_ID`, and `STAKEHOLDER_EMAIL`; skips if unset |

## Deployment

The project is configured to deploy as a **single Docker service** (e.g., on **Railway**) rather than splitting backend and frontend across Railway + Vercel:

```bash
docker build -t feedback-pulse .
docker run --env-file .env -p 3000:3000 feedback-pulse
```

The `Dockerfile` uses `node:20-slim`, builds `frontend/` into `frontend/dist`, compiles `src/` into `dist/`, exposes port `3000`, and runs `node dist/server.js` (which hosts the dashboard, API, and daily cron scheduler together).

> Note: `vercel.json` remains in the repository from an earlier split-deployment plan documented in [docs/deployment-plan.md](docs/deployment-plan.md).

## Known Limitations & Implementation Notes

- **Schedule defaults differ:** `src/server.ts` defaults to **daily** at 9:00 AM IST (`0 9 * * *`), while the standalone `src/scheduler.ts` defaults to **weekly** on Mondays at 9:00 AM IST (`0 9 * * 1`). Set `CRON_SCHEDULE` explicitly to keep them aligned.
- **Dashboard trigger & `API_SECRET_KEY`:** The frontend **Run Pipeline** button posts to `/api/trigger` without an `Authorization` header. If `API_SECRET_KEY` is configured on the server, the UI button will receive `401 Unauthorized` (use `curl`/API client with `Bearer <API_SECRET_KEY>` instead).
- **Ephemeral file storage:** Reports and delivery metadata are saved to local JSON files (`final_report.json`, `delivery_result.json`, etc.) rather than a database, so container restarts reset stored reports until the next run. Also, `generatedAt` in `/api/report` tracks the in-memory `lastRunAt` timestamp (it is `null` after a restart even if `final_report.json` exists on disk).
- **No `create_document` tool:** The MCP server updates an existing document via `gdocs_clear_content` / `gdocs_append_content`, so `GOOGLE_DOC_ID` must point to a pre-existing Google Doc.
- **Runtime duration:** Because `src/analysis.ts` adds 20 s delays between batches and 30 s before synthesis to respect Groq TPM limits, a run with 150 reviews (~10 batches) takes several minutes to finish.
- **Static runner defaults:** `src/download.ts` hardcodes Groww IDs and `'in'`; `src/process_reviews.ts` hardcodes batch size `15`. Use `src/orchestrator.ts` for env-driven configuration.
- **Docs vs. code drift:** Several docs in `docs/` describe earlier iterations (such as the Vercel + Railway split or 1-week scraping log messages in `src/ingestion.ts`). The code in `src/` and `frontend/` is the source of truth.
- **Direct import of `eventsource`:** Consider adding `eventsource` directly to `package.json` dependencies if you upgrade `@modelcontextprotocol/sdk` and its transitive tree changes.

## Additional Documentation

- [docs/problemstatement.md](docs/problemstatement.md) — Project goals, deliverables, and constraints
- [docs/architecture.md](docs/architecture.md) — High-level architecture and MCP rationale
- [docs/implementation-plan.md](docs/implementation-plan.md) — Phase-by-phase implementation breakdown
- [docs/deployment-plan.md](docs/deployment-plan.md) — Original Railway + Vercel deployment notes
- [docs/edge-case.md](docs/edge-case.md) — Edge cases and failure-mode mitigations
- [stitch_mobile_store_feedback_pulse/DESIGN.md](stitch_mobile_store_feedback_pulse/DESIGN.md) — Design system reference
