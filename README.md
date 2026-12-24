<div align="center">

# PRIVIX

**Personal Data Exposure Monitoring & Deletion Tracking Prototype**

*Know where your data lives. Demand it back.*

[![Solution Challenge](https://img.shields.io/badge/Project-Solution%20Challenge%20Prototype-0F172A?style=flat-square)](https://github.com/Blessymolcharls/privix)
[![React](https://img.shields.io/badge/React-19-20232A?style=flat-square&logo=react&logoColor=61DAFB)](https://react.dev/)
[![Vite](https://img.shields.io/badge/Vite-8-1E1B4B?style=flat-square&logo=vite&logoColor=646CFF)](https://vite.dev/)
[![Node.js](https://img.shields.io/badge/Node.js-18%2B-052E16?style=flat-square&logo=nodedotjs&logoColor=339933)](https://nodejs.org/)
[![Express](https://img.shields.io/badge/Express-4.18-18181B?style=flat-square&logo=express&logoColor=FFFFFF)](https://expressjs.com/)
[![Tailwind CSS](https://img.shields.io/badge/Tailwind%20CSS-4-0F172A?style=flat-square&logo=tailwindcss&logoColor=38BDF8)](https://tailwindcss.com/)
[![HIBP k-Anonymity](https://img.shields.io/badge/HIBP-k--Anonymity%20API-1E293B?style=flat-square)](https://haveibeenpwned.com/API/v3)

[Overview](#project-overview) • [Architecture](#system-architecture) • [How It Works](#how-privix-works) • [Setup](#installation-and-setup) • [Limitations](#current-limitations) • [Contributors](#contributors)

</div>

---

## Project Overview

**Privix** is a full-stack cybersecurity and digital privacy **prototype** developed for the **Solution Challenge**. It demonstrates how individuals can audit their personal data exposure across breach datasets and simulated data broker sources, evaluate exposure severity through confidence-based identity matching, and track data deletion workflows from a centralized console.

> **Prototype Notice:** Privix is an academic and hackathon prototype. Password breach lookups use the live Have I Been Pwned (HIBP) Pwned Passwords k-Anonymity API, while data broker scraping, search discovery, and deletion dispatch are simulated locally using deterministic modules and an in-memory suppression store. Privix does not guarantee complete privacy, regulatory compliance, or real-world data removal from third-party platforms.

---

## Problem Statement

Personal Identifiable Information (PII)—including names, email addresses, phone numbers, home addresses, and leaked credentials—is routinely aggregated by data brokers and exposed in public data breaches without meaningful visibility for everyday users.

| Challenge | Impact |
| :--- | :--- |
| **Fragmented Exposure** | Personal records are scattered across people-search brokers, paste sites, and historical breach dumps. |
| **Noisy False Positives** | Name-only searches frequently conflate unrelated individuals with matching names. |
| **Opaque Removal Workflows** | Tracking which platforms hold your data and following up on opt-out or deletion requests is manual and error-prone. |

---

## Proposed Solution

Privix models an end-to-end **Discovery → Verification → Action → Monitoring** pipeline:

1. **Multi-Identifier Ingestion:** Accepts combinations of name, email, phone number, username, and password to establish an identity profile.
2. **Parallel Scanner Dispatch:** Queries modular scanner units concurrently, combining a live HIBP k-Anonymity password check with deterministic broker and search simulators seeded from HIBP's public breach catalog.
3. **Confidence-Based Verification:** Scores each candidate record against weighted matching rules and combination bonuses, discarding matches below a `0.65` confidence threshold.
4. **Risk Scoring & Visualization:** Computes an aggregated `0–99` exposure risk score and surfaces severity breakdowns, exposed data classes, and radar/gauge analytics.
5. **Deletion Request Tracking:** Enables one-click deletion requests per finding, queuing background state transitions (`active` → `action_pending` → `resolved`) and suppressing resolved records in subsequent simulated scans.

---

## Key Features

### Implemented in Current Prototype

- **Multi-Field Exposure Scan (`/scan`):** Validates and normalizes `name`, `email`, `phone`, `username`, and `password` inputs, with animated per-module progress tracking and stale-timer cancellation between runs.
- **Live Password Breach Check (`HaveIBeenPwned`):** Queries the HIBP Pwned Passwords range API (`api.pwnedpasswords.com/range/{prefix}`) using SHA-1 k-Anonymity so only the first 5 hash characters leave the server.
- **Breach Catalog Enrichment:** Fetches HIBP's public `/api/v3/breaches` dictionary to populate realistic breach titles, descriptions, logos, and exposed data classes during simulations.
- **Weighted Identity Matcher (`matcher-engine`):** Evaluates direct field weights and multi-field combo bonuses (`name+email`, `email+password`, etc.), assigning `critical`, `high`, `medium`, or `low` risk levels.
- **Cinematic Breach Reveal Overlay:** Plays a skippable multi-phase reveal (`init → scanning → alert → stats`) summarizing detected breaches, severity bars, and exposed data categories before displaying results.
- **Interactive Results & Filtering (`/results`):** Supports client-side filtering by risk level and status, expandable finding details, and composite `source::id` deduplication across scans.
- **Risk Analytics Dashboard (`/dashboard`):** Displays active exposures, high-risk counts, resolved items, total scans, a Recharts risk gauge, and an exposure vector radar chart.
- **Background Action & Alert Workers (`scheduler`):** Processes pending deletion requests via an in-memory suppression list (`actionJob.js`), generates unread exposure alerts (`alertJob.js`), and supports periodic re-scan checks (`recheckJob.js`).

### Simulated / Prototype Boundaries

- **Data Broker & Web Search Scanners:** `DataBrokerX`, `PeopleFinderY`, and `GoogleSearch` return deterministic synthetic results derived from input MD5 hashes rather than scraping live third-party websites.
- **Deletion Dispatch:** Requesting deletion updates internal state and suppresses future mock findings locally; it does not generate legal documents or transmit requests to external data brokers.
- **Settings Console (`/settings`):** Provides UI controls for re-scan intervals, notifications, and encryption toggles stored in local React state only (not yet persisted to the backend).

---

## How Privix Works

```text
User Input (ScanSetup)
   │  Validates & normalizes PII tokens
   ▼
Express API (POST /api/scans)
   │  Dispatches Promise.all across 4 scanner modules
   ▼
Scanner Engine (DataBrokerX, PeopleFinderY, GoogleSearch, HaveIBeenPwned)
   │  Filters suppressed records; collects raw candidate matches
   ▼
Matcher Engine (rules.js + scoring.js)
   │  Computes confidence (0.0–1.0), filters < 0.65, calculates 0–99 risk score
   ▼
In-Memory Store + Alert Job
   │  Deduplicates by source & user, generates unread alerts
   ▼
Frontend Console (BreachReveal → Results & Dashboard)
      Displays findings, risk charts, and deletion status tracking
```

### REST API Endpoints

| Method | Endpoint | Description |
| :--- | :--- | :--- |
| `GET` | `/api/health` | API service health check and uptime |
| `POST` | `/api/scans` | Execute a full scan across all scanner modules |
| `GET` | `/api/scans/:scanId` | Retrieve status and finding count for a scan |
| `GET` | `/api/results/dashboard/:userId` | Fetch aggregated stats, recent findings, and alerts |
| `GET` | `/api/results/findings/:userId` | Query findings filtered by `status`, `risk`, or `source` |
| `GET` | `/api/results/stats/:userId` | Retrieve exposure counts grouped by risk and status |
| `GET` | `/api/results/alerts/:userId` | List generated alerts for a user |
| `POST` | `/api/results/action` | Queue a deletion request for a specific finding |
| `POST` | `/api/results/alerts/read` | Mark one or all user alerts as read |

---

## System Architecture

```mermaid
flowchart TB
    subgraph Client["Frontend SPA (React 19 + Vite 8)"]
        LP["Landing Page (/)"]
        SS["Scan Setup (/scan)"]
        BR["BreachReveal Overlay"]
        RS["Results View (/results)"]
        DB["Dashboard & Charts (/dashboard)"]
    end

    subgraph API["Backend API (Node.js + Express)"]
        SR["Scan & Result Routes (/api/*)"]
        SV["Scan & Aggregation Services"]
    end

    subgraph Core["Processing Engines"]
        SE["Scanner Engine (4 Modules)"]
        ME["Matcher Engine (Validator & Scorer)"]
        SL["Suppression List (In-Memory)"]
    end

    subgraph External["External APIs (HIBP)"]
        HIBP_PW["Pwned Passwords Range API (k-Anonymity)"]
        HIBP_BR["HIBP Public Breaches Dictionary"]
    end

    subgraph Workers["Background Scheduler & Store"]
        MEM["In-Memory Store (database/store.js)"]
        AJ["Action Job (15s Interval)"]
        RJ["Recheck & Alert Jobs"]
    end

    LP --> SS
    SS -->|"POST /api/scans"| SR
    SR --> SV
    SV --> SE
    SE -->|"SHA-1 Prefix"| HIBP_PW
    SE -->|"Catalog Seed"| HIBP_BR
    SE --> SL
    SE -->|"Raw Results"| ME
    ME -->|"Confidence >= 0.65"| MEM
    SV -->|"Scan Payload"| BR
    BR --> RS
    RS -->|"POST /api/results/action"| SR
    DB -->|"GET /api/results/dashboard/:userId"| SR
    AJ -->|"Poll Pending Actions"| MEM
    AJ -->|"Suppress & Resolve"| SL
    RJ --> MEM
```

---

## Technology Stack

Verified directly against `package.json`, `backend/package.json`, and `frontend/package.json`:

| Layer | Technologies |
| :--- | :--- |
| **Frontend** | React 19 (`^19.2.5`), React Router DOM 7 (`^7.14.0`), Vite 8 (`^8.0.4`), Tailwind CSS 4 (`^4.2.2`), Recharts 3 (`^3.8.1`), Lucide React (`^1.8.0`) |
| **Backend** | Node.js, Express (`^4.18.2`), CORS (`^2.8.5`), Node `crypto` & native `fetch` |
| **Scanner & Matcher** | Modular Node.js scanner orchestrator, Have I Been Pwned k-Anonymity & public breaches APIs, rule-based confidence scoring |
| **Storage & Jobs** | In-memory JavaScript data store (`database/store.js`), `setInterval`-based background jobs (`scheduler/jobs/`) |
| **Dev Tooling** | `concurrently` (`^8.2.2`), PostCSS (`^8.5.9`), Autoprefixer (`^10.4.27`) |

---

## Project Structure

```text
privix/
├── backend/
│   ├── package.json
│   └── src/
│       ├── server.js                      # Express app entry point (port 3001)
│       ├── controllers/
│       │   ├── scanController.js          # POST /api/scans, GET /api/scans/:scanId
│       │   └── resultController.js        # Dashboard, findings, actions, alerts handlers
│       ├── routes/
│       │   ├── scanRoutes.js
│       │   └── resultRoutes.js
│       └── services/
│           ├── scanService.js             # Scan lifecycle orchestration
│           └── aggregationService.js      # Dashboard aggregation & filtering
├── database/
│   └── store.js                           # In-memory store (users, tokens, scans, findings, actions)
├── matcher-engine/
│   ├── rules.js                           # Field weights, combo bonuses, confidence thresholds
│   ├── scoring.js                         # Match scoring & global 0–99 risk calculation
│   └── validator.js                       # Token validation & normalization
├── scanner-engine/
│   ├── index.js                           # Parallel scanner orchestrator
│   ├── suppressionList.js                 # In-memory suppression list for resolved findings
│   ├── brokers/
│   │   ├── brokerA.js                     # DataBrokerX simulator
│   │   └── brokerB.js                     # PeopleFinderY simulator + false-positive test case
│   ├── search/
│   │   ├── googleSearch.js                # Public web/paste/code leak simulator
│   │   └── hibp.js                        # Live HIBP k-Anonymity password check & breach catalog
│   └── utils/
│       └── mockGenerator.js               # Deterministic MD5-seeded data & HIBP mapper
├── scheduler/
│   └── jobs/
│       ├── actionJob.js                   # Polls pending deletion actions (15s interval)
│       ├── alertJob.js                    # Generates and tracks in-memory exposure alerts
│       └── recheckJob.js                  # Periodic user re-scan job
├── frontend/
│   ├── package.json
│   ├── vite.config.js
│   └── src/
│       ├── App.jsx                        # Router & session scan-state management
│       ├── components/                    # Navbar, MatrixBackground, BreachReveal, ExposureCard, FilterPanel, RiskBadge, RiskChart
│       ├── pages/                         # Landing, Dashboard, ScanSetup, Results, Settings
│       └── services/
│           └── api.js                     # Fetch client targeting http://localhost:3001/api
└── package.json                           # Root scripts (concurrently dev runner)
```

---

## Screenshots and Demonstration

> No rendered application screenshots are currently committed to this repository. Once running locally, the interface can be explored across five routes:

| Route | View | Purpose |
| :--- | :--- | :--- |
| `/` | **Landing Console** | Matrix canvas background, terminal typing preview, live activity feed, and pipeline overview |
| `/scan` | **New Scan** | Multi-field PII intake form, module progress bars, and `BreachReveal` full-screen overlay |
| `/results` | **Scan Results** | Filterable exposure cards with confidence percentages, risk badges, and deletion triggers |
| `/dashboard` | **Exposure Dashboard** | Recharts risk gauge, radar exposure chart, metric cards, and unread alert banner |
| `/settings` | **Settings** | UI prototype for re-scan interval, notification, and security preferences |

### Quick Walkthrough

1. Start the application and open `http://localhost:5173`.
2. Click **Launch Console** or **Get Started**, then navigate to **New Scan** (`/scan`).
3. Enter a name and email (e.g., `John Doe` / `test@example.com`), plus an optional password to test live HIBP k-Anonymity checking, then click **Start Scan**.
4. View the `BreachReveal` overlay (click anywhere to skip) and inspect the scored cards on **Results** (`/results`).
5. Click **Request Deletion** on any active finding and observe its transition from `Pending` to `Resolved` as `actionJob.js` processes the queue.

---

## Installation and Setup

### Prerequisites

- **Node.js v18+** (required for native `fetch` in `scanner-engine/search/hibp.js`)
- **npm** (bundled with Node.js)
- **Git**

### Local Development Setup

```bash
# 1. Clone the repository
git clone https://github.com/Blessymolcharls/privix.git
cd privix

# 2. Install root, backend, and frontend dependencies
npm run install:all

# 3. Start both backend and frontend concurrently
npm run dev
```

Once started:
- **Frontend UI:** `http://localhost:5173`
- **Backend API:** `http://localhost:3001` (health check: `GET http://localhost:3001/api/health`)

> **Development Note:** Running with `NODE_ENV=development` on the backend enables the 5-minute recheck interval in `scheduler/jobs/recheckJob.js`. Without `NODE_ENV=development`, the default 30-day interval (`2592000000` ms) exceeds Node.js's 32-bit signed `setInterval` limit and causes the recheck loop to fire every `1` ms.

---

## Solution Challenge Participation

Privix was created by **Blessymol Charls** and **Samerath Kumar** as a **Solution Challenge** prototype addressing personal data exposure and digital privacy management. The project focuses on translating complex data-exposure concepts—identity matching, confidence scoring, breach verification, and opt-out tracking—into an accessible web interface.

---

## Sustainable Development Goal Alignment

Privix aligns with **UN Sustainable Development Goal 16: Peace, Justice, and Strong Institutions**:

- **Target 16.10 (Public Access to Information & Protection of Fundamental Freedoms):** Aims to increase transparency around where personal data appears and lower technical barriers for individuals monitoring their digital footprint.
- **Accountability & Digital Rights Awareness:** Demonstrates structured workflows that help users understand exposure severity and organize data removal requests, while recognizing that legal enforcement depends on external regulatory mechanisms.

---

## Current Limitations

- **Ephemeral In-Memory Storage:** All users, tokens, scans, findings, alerts, and suppression records reside in memory (`database/store.js`, `alertJob.js`, `suppressionList.js`) and reset when the backend restarts.
- **Simulated Broker & Search Modules:** `DataBrokerX`, `PeopleFinderY`, and `GoogleSearch` produce deterministic mock findings rather than querying live third-party data brokers or search engines.
- **No Real External Deletion Dispatch:** Clicking **Request Deletion** updates internal status and adds an entry to the local suppression list; it does not send emails, web forms, or GDPR/CCPA notices to real organizations.
- **Plaintext Input Handling in Prototype Memory:** Submitted `tokens` (including `password` values) are held in plaintext inside the in-memory store and returned in finding `rawData` payloads; only the HIBP password lookup hashes via SHA-1 k-Anonymity.
- **No Authentication or Authorization:** Backend routes are open without user login, session tokens, or rate limiting, and `frontend/src/services/api.js` hardcodes `http://localhost:3001/api`.
- **Scheduler Timer Overflow:** `recheckJob.js` defaults to `2592000000` ms when `NODE_ENV !== 'development'`, triggering a Node.js `TimeoutOverflowWarning` and running continuously at `1` ms.
- **Unwired Settings UI:** Toggles in `Settings.jsx` are local component state and do not persist to or control backend behavior.

---

## Future Scope

- **Persistent Encrypted Storage:** Replace the in-memory store with a database (e.g., PostgreSQL or MongoDB) and encrypt sensitive PII at rest.
- **Authenticated User Accounts:** Add authentication, per-user authorization on `/api/results/*`, and hashed/redacted handling of password inputs.
- **Live Broker & Search Connectors:** Integrate authorized people-search APIs, search providers, and authenticated HIBP email breach endpoints.
- **Jurisdiction-Aware Legal Dispatch:** Implement verifiable GDPR, CCPA, and DPDP deletion request generation with email/webhook delivery and response tracking.
- **Reliable Job Scheduling:** Replace raw `setInterval` timers with a cron or queue worker that handles multi-day intervals safely.
- **Automated Test Suite & CI:** Add unit and integration tests for `matcher-engine`, `scanner-engine`, and REST endpoints.

---

## Contributors

Developed equally by:

- **Blessymol Charls** — [GitHub](https://github.com/Blessymolcharls)
- **Samerath Kumar** — [GitHub](https://github.com/estatic-coder)

---

## Changelog

### v2.1 — Scan System Hardening *(April 2026)*
- Extracted `DEFAULT_MODULES` and added `cancelActiveTimers()` in `ScanSetup.jsx` to clear lingering timers between scans.
- Held scan payloads in `pendingScanDataRef` until the `BreachReveal` animation completes before updating `App.jsx` state.
- Upgraded finding deduplication key to `${f.source}::${f.id}` and enforced `hasScanned` gating on `/results` and `/dashboard`.

### v2.0 — UI & Visualization Overhaul *(April 2026)*
- Added the `BreachReveal` overlay, `Landing.jsx` matrix/terminal showcase, `RiskChart.jsx` (`RiskGauge` & `DashboardRiskChart`), `FilterPanel.jsx`, and React Router navigation.

### v1.0 — Initial Prototype *(April 2026)*
- Built the Express API, modular `scanner-engine`, `matcher-engine` confidence scorer, in-memory store, and background scheduler jobs.

---

## License

This project is an open prototype developed for academic and Solution Challenge demonstration purposes. No formal open-source license file is currently included in the repository; please contact the contributors for licensing inquiries.
