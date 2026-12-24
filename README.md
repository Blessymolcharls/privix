<div align="center">

# PRIVIX

### *Understand your digital footprint. Take control of your privacy.*

A full-stack personal data exposure monitoring and deletion-tracking prototype built for the **Solution Challenge**.

[![Solution Challenge](https://img.shields.io/badge/Solution_Challenge-Prototype-0F172A?style=flat-square)](https://github.com/Blessymolcharls/privix)
[![React](https://img.shields.io/badge/React-19-20232A?style=flat-square&logo=react&logoColor=61DAFB)](https://react.dev/)
[![Vite](https://img.shields.io/badge/Vite-8-1E1B4B?style=flat-square&logo=vite&logoColor=646CFF)](https://vite.dev/)
[![Node.js](https://img.shields.io/badge/Node.js-20.19%2B_%7C_22.12%2B-052E16?style=flat-square&logo=nodedotjs&logoColor=339933)](https://nodejs.org/)
[![Express](https://img.shields.io/badge/Express-4.18-18181B?style=flat-square&logo=express&logoColor=FFFFFF)](https://expressjs.com/)
[![Tailwind CSS](https://img.shields.io/badge/Tailwind_CSS-4-0F172A?style=flat-square&logo=tailwindcss&logoColor=38BDF8)](https://tailwindcss.com/)
[![HIBP k-Anonymity](https://img.shields.io/badge/HIBP-k--Anonymity_API-1E293B?style=flat-square)](https://haveibeenpwned.com/API/v3)

[Overview](#overview) · [Showcase](#interface-showcase) · [Architecture](#system-architecture) · [Quick Start](#quick-start) · [Limitations](#current-limitations) · [Roadmap](#future-roadmap) · [Contributors](#contributors)

</div>

---

![Privix Landing Page](assets/screenshots/landing-page.png)

> [!WARNING]
> **Prototype Safety Notice — Use Synthetic Data Only:** Do **not** enter real passwords, financial details, or sensitive personal information into this prototype. Submitted scan inputs are held in plaintext inside an unauthenticated, in-memory backend store and surfaced in finding detail payloads (only the Have I Been Pwned password lookup hashes values locally via SHA-1 k-Anonymity).

---

## Overview

**Privix** is a full-stack cybersecurity and digital privacy **prototype** created by **Blessy Mol Charls** and **Samerath Kumar** for the **Solution Challenge**. It demonstrates an end-to-end **Discovery → Verification → Action → Monitoring** workflow that helps users understand where their Personally Identifiable Information (PII) appears, assess exposure severity through confidence scoring, and track data deletion requests in a centralized console.

> [!NOTE]
> **Prototype Scope:** Password breach verification queries the live **Have I Been Pwned (HIBP) Pwned Passwords k-Anonymity API**, and breach metadata is enriched from HIBP's public breaches catalog. Data broker scraping, search discovery, and deletion dispatch are simulated locally using deterministic modules and an in-memory suppression store; Privix does not guarantee complete privacy, regulatory compliance, or real-world data removal.

---

## Problem & Solution

| Challenge | Why It Matters | Privix Prototype Approach |
| :--- | :--- | :--- |
| **Fragmented PII Exposure** | Names, emails, phone numbers, and leaked credentials appear across brokers, paste sites, and historical breaches. | Dispatches parallel scanner modules across multi-identifier inputs from a single scan workflow. |
| **False-Positive Noise** | Name-only searches frequently conflate unrelated individuals with identical names. | Applies weighted field matching, combination bonuses, and a `0.65` confidence threshold before surfacing findings. |
| **Opaque Removal Tracking** | Tracking where data is exposed and following up on opt-out requests is manual and error-prone. | Models a tracked `active → action_pending → resolved` lifecycle backed by a background worker and suppression list. |

---

## Core Capabilities

### Implemented Functionality

- **Multi-Field Exposure Scan (`/scan`):** Validates and normalizes `name`, `email`, `phone`, `username`, and `password` inputs with clean timer cancellation and state resets between runs.
- **Live Password Breach Check (`HaveIBeenPwned`):** Queries `api.pwnedpasswords.com/range/{prefix}` using SHA-1 k-Anonymity so only the first 5 hash characters are transmitted.
- **Breach Catalog Enrichment:** Pulls HIBP's public `/api/v3/breaches` catalog into memory to seed realistic breach titles, logos, descriptions, and exposed data classes.
- **Weighted Identity Matcher (`matcher-engine`):** Scores candidate matches using per-field weights (`email: 0.95`, `password: 0.95`, `phone: 0.90`, `username: 0.75`, `name: 0.40`, etc.) plus multi-field combo bonuses, computing a `0–99` global risk score.
- **Breach Reveal Overlay:** Displays a skippable multi-phase alert sequence (`init → scanning → alert → stats`) summarizing detected breaches, severity bars, and exposed data categories.
- **Filterable Results & Analytics Dashboard (`/results`, `/dashboard`):** Provides risk/status filtering, `source::id` deduplication, expandable finding metadata, Recharts gauge/radar visualizations, and unread exposure alerts.
- **Background Workers (`scheduler`):** Processes queued deletion actions every 15 seconds via an in-memory suppression list (`actionJob.js`), generates exposure alerts (`alertJob.js`), and supports periodic re-checks (`recheckJob.js`).

### Simulated Modules

- **Broker & Search Simulators:** `DataBrokerX`, `PeopleFinderY`, and `GoogleSearch` produce deterministic MD5-seeded synthetic records (including an intentional false positive in `PeopleFinderY` to verify matcher filtering) rather than scraping live websites.
- **Local Deletion Simulation:** Requesting deletion transitions internal status and adds the record to the local suppression list; it does not generate legal notices or submit external requests.
- **Settings View (`/settings`):** Renders UI controls for re-scan intervals, alerts, and encryption stored in local React state only.

---

## Interface Showcase

All screenshots below were captured from a local run using purely synthetic test inputs (`Alex Rivera` / `alex.rivera@example.test`).

| Scan Setup (`/scan`) | Breach Reveal Overlay |
| :---: | :---: |
| ![Privix Scan Setup](assets/screenshots/scan-interface.png) | ![Privix Breach Reveal Overlay](assets/screenshots/breach-reveal.jpg) |
| *Multi-field PII intake form with live validation* | *Skippable severity & data-class reveal sequence* |

| Exposure Results (`/results`) | Risk Dashboard (`/dashboard`) |
| :---: | :---: |
| ![Privix Results Page](assets/screenshots/results-page.png) | ![Privix Exposure Dashboard](assets/screenshots/dashboard.png) |
| *Confidence-scored findings with risk/status filters* | *Recharts risk gauge, radar chart, and alert summary* |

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

### Technology Stack

| Layer | Verified Dependencies |
| :--- | :--- |
| **Frontend** | React 19 (`^19.2.5`), React Router DOM 7 (`^7.14.0`), Vite 8 (`^8.0.4`), Tailwind CSS 4 (`^4.2.2`), Recharts 3 (`^3.8.1`), Lucide React (`^1.8.0`) |
| **Backend** | Node.js, Express (`^4.18.2`), CORS (`^2.8.5`), Node `crypto`, native `fetch` |
| **Engines & Workers** | Modular Node.js scanner orchestrator, rule-based matcher engine, `setInterval` background jobs |
| **Data Store** | Ephemeral in-memory JavaScript store (`database/store.js`) & suppression list (`scanner-engine/suppressionList.js`) |
| **Dev Tooling** | `concurrently` (`^8.2.2`), PostCSS (`^8.5.9`), Autoprefixer (`^10.4.27`) |

<details>
<summary><strong>REST API Endpoints</strong> — Click to expand backend API reference</summary>

| Method | Endpoint | Purpose |
| :--- | :--- | :--- |
| `GET` | `/api/health` | Service health check and uptime |
| `POST` | `/api/scans` | Validate tokens, execute all 4 scanner modules, score findings, and return scan payload |
| `GET` | `/api/scans/:scanId` | Retrieve status and finding count for a specific scan |
| `GET` | `/api/results/dashboard/:userId` | Fetch aggregated stats, recent findings, actions, and unread alerts |
| `GET` | `/api/results/findings/:userId` | Query findings filtered by `status`, `risk`, or `source` |
| `GET` | `/api/results/stats/:userId` | Retrieve exposure counts grouped by risk level and resolution status |
| `GET` | `/api/results/alerts/:userId` | List generated exposure alerts for a user |
| `POST` | `/api/results/action` | Queue a deletion request (`deletion_request`) for a finding |
| `POST` | `/api/results/alerts/read` | Mark a single alert or all user alerts as read |

</details>

<details>
<summary><strong>Repository Structure</strong> — Click to expand directory layout</summary>

```text
privix/
├── assets/
│   └── screenshots/                       # Prototype UI screenshots for documentation
├── backend/
│   ├── package.json
│   └── src/
│       ├── server.js                      # Express entry point (port 3001)
│       ├── controllers/
│       │   ├── scanController.js          # Scan endpoints
│       │   └── resultController.js        # Dashboard, findings, actions, alerts endpoints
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
│   ├── scoring.js                         # Match scoring & global 0–99 risk score calculation
│   └── validator.js                       # Token validation & normalization
├── scanner-engine/
│   ├── index.js                           # Parallel scanner orchestrator
│   ├── suppressionList.js                 # In-memory suppression list for resolved findings
│   ├── brokers/
│   │   ├── brokerA.js                     # DataBrokerX deterministic simulator
│   │   └── brokerB.js                     # PeopleFinderY deterministic simulator
│   ├── search/
│   │   ├── googleSearch.js                # Public web/paste/code leak simulator
│   │   └── hibp.js                        # Live HIBP k-Anonymity password check & breach catalog
│   └── utils/
│       └── mockGenerator.js               # MD5-seeded synthetic data & HIBP mapper
├── scheduler/
│   └── jobs/
│       ├── actionJob.js                   # Polls pending deletion actions (15s interval)
│       ├── alertJob.js                    # Generates and tracks in-memory alerts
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

</details>

---

## Quick Start

### Prerequisites

- **Node.js `v20.19+` or `v22.12+`** (required by Vite 8 in `frontend/node_modules/vite/package.json`)
- **npm** (bundled with Node.js)
- **Git**

### Installation & Local Run

```bash
# 1. Clone the repository
git clone https://github.com/Blessymolcharls/privix.git
cd privix

# 2. Install root, backend, and frontend dependencies
npm run install:all

# 3. Start backend and frontend concurrently
npm run dev
```

- **Frontend UI:** `http://localhost:5173`
- **Backend API:** `http://localhost:3001` (`GET /api/health`)

> [!NOTE]
> Set `NODE_ENV=development` when running the backend so `scheduler/jobs/recheckJob.js` uses its 5-minute interval; without it, the default 30-day interval (`2592000000` ms) overflows Node's 32-bit timer limit.

---

## Solution Challenge & SDG Alignment

Privix was developed for the **Solution Challenge** and aligns with **UN Sustainable Development Goal 16 (Peace, Justice, and Strong Institutions — Target 16.10)**. By turning opaque data-broker exposure concepts into a structured scan, scoring, and request-tracking workflow, the prototype aims to improve transparency around personal digital footprints and lower technical barriers to exercising data removal rights.

---

## Current Limitations

- **Ephemeral In-Memory Storage:** Users, tokens, scans, findings, alerts, and suppression records reside in memory and reset on server restart.
- **Simulated Data Brokers & Deletion Dispatch:** `DataBrokerX`, `PeopleFinderY`, and `GoogleSearch` return deterministic mock records; deletion requests update local state only without generating legal notices or contacting real platforms.
- **No Authentication or Secret Redaction:** API routes are open (`cors()` enabled) with no login, authorization checks, or rate limiting; `frontend/src/services/api.js` hardcodes `http://localhost:3001/api`; and `Settings.jsx` toggles are not persisted.
- **Scheduler Timer Overflow:** `recheckJob.js` defaults to `2592000000` ms when `NODE_ENV !== 'development'`, triggering Node's `TimeoutOverflowWarning` and firing at `1` ms intervals.
- **Frontend Progress & Copy Gaps:** `ScanSetup.jsx` animates 3 module labels while the backend runs 4 modules (`HaveIBeenPwned` is omitted from the progress list), and `ExposureCard.jsx` renders HIBP descriptions via `dangerouslySetInnerHTML`.

---

## Future Roadmap

- **Phase 1 — Security & Persistence:** Replace the in-memory store with encrypted persistent storage (PostgreSQL), add user authentication/authorization, redact/hash password inputs immediately, and sanitize rendered HTML.
- **Phase 2 — Live Integrations:** Connect authenticated HIBP email breach endpoints, authorized people-search APIs, and configurable API base URLs via environment variables.
- **Phase 3 — Verifiable Opt-Out Workflows:** Generate jurisdiction-specific GDPR, CCPA, and DPDP deletion requests with outbound delivery and compliance deadline tracking.
- **Phase 4 — Reliability & Testing:** Replace raw `setInterval` loops with safe cron/queue workers and add automated unit and integration tests for `matcher-engine`, `scanner-engine`, and API routes.

---

## Contributors

Developed equally by:

- **Blessy Mol Charls** — [GitHub](https://github.com/Blessymolcharls)
- **Samerath Kumar** — [GitHub](https://github.com/estatic-coder)

---

## License

This project is an academic and Solution Challenge prototype. No formal open-source license file is currently present in the repository; please contact the contributors for licensing inquiries.
