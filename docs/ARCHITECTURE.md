# SkillGraph — System Architecture

> A live intelligence platform that scrapes remote and Pakistan-local job postings, extracts structured skill/requirement entities using a custom NLP pipeline, builds a queryable skill graph, and provides explainable resume-to-market matching.

This document is the source of truth for system design decisions. When implementing any part of this system (via AI pair-programming or otherwise), follow the conventions, schemas, and boundaries defined here rather than improvising new ones. If a decision here needs to change, update this file first, then the code.

---

## 1. Problem Statement

Job seekers (specifically: CS grads in Pakistan evaluating remote vs. local opportunities) have no structured way to see:

- Which skills are actually in demand across remote vs. local postings
- How their own resume compares against real, current market requirements
- Which skill gaps are worth closing first, based on frequency of demand

This system solves that by treating job postings as unstructured text to mine, not just a list to browse — applying the same entity/relation extraction approach used in CTI (Cyber Threat Intelligence) extraction to a different domain.

---

## 2. High-Level Architecture

```
                     ┌─────────────────────┐
                     │  GitHub Actions      │
                     │  (scheduled cron)    │
                     └──────────┬───────────┘
                                │ triggers daily
                                ▼
                     ┌─────────────────────┐
                     │  Scraper Service      │  Python (httpx + Playwright)
                     │                       │
                     └──────────┬───────────┘
                                │ raw postings
                                ▼
                     ┌─────────────────────┐
                     │  MongoDB Atlas        │  raw_postings
                     │                       │
                     └──────────┬───────────┘
                                │
                                ▼
                     ┌─────────────────────┐
                     │  NLP Extraction       │  Python (FastAPI + spaCy /
                     │  Service              │  fine-tuned transformer via ONNX)
                     └──────────┬───────────┘
                                │ structured entities
                                ▼
                     ┌─────────────────────┐
                     │  MongoDB Atlas        │  parsed_postings
                     └──────────┬───────────┘
                                │
                                ▼
                     ┌─────────────────────┐
                     │  Graph Builder Job    │  Python (nightly, GitHub Actions)
                     └──────────┬───────────┘
                     ┌──────────┴───────────┐
                     ▼                       ▼
          ┌──────────────────┐   ┌──────────────────────┐
          │  Neo4j AuraDB     │   │  Redis (Upstash)      │
          │  skill graph      │   │  precomputed stats    │
          └────────┬──────────┘   └──────────┬────────────┘
                    │                          │
                    └──────────┬───────────────┘
                                ▼
                     ┌─────────────────────┐
                     │  Express API          │  Node.js
                     │  (backend service)    │
                     └──────────┬───────────┘
                                │ REST/JSON
                                ▼
                     ┌─────────────────────┐
                     │  Next.js Frontend     │  React, App Router, Tailwind
                     │  (Vercel)             │
                     └─────────────────────┘
```

**Core principle: each service does one job and is independently deployable.** No service reaches into another service's database directly — all cross-service communication happens over REST/JSON.

---

## 3. Services & Repositories

Use a **monorepo** with clearly separated packages (simplest to develop solo, still enforces service boundaries):

```
skillgraph/
├── apps/
│   ├── web/              # Next.js frontend
│   ├── api/               # Express backend
│   ├── nlp-service/       # Python FastAPI extraction service
│   └── scraper/           # Python scraping + pipeline jobs
├── packages/
│   └── shared-types/      # Shared TypeScript types for API contracts (frontend + api)
├── .github/
│   └── workflows/
│       ├── scrape-daily.yml
│       ├── build-graph-nightly.yml
│       └── deploy.yml
├── docs/
│   └── ARCHITECTURE.md    # this file
└── README.md
```

Each `apps/*` directory is independently deployable and has its own `Dockerfile` (for `api` and `nlp-service`) or platform-native config (Vercel for `web`).

---

## 4. Tech Stack Reference Table

| Layer               | Technology                                                     | Justification (see §5 for full reasoning)                                           |
| ------------------- | -------------------------------------------------------------- | ----------------------------------------------------------------------------------- |
| Scraping            | Python, `httpx`, Playwright                                    | Mature text-parsing ecosystem; Playwright is current industry default over Selenium |
| NLP extraction      | Python, FastAPI, spaCy → fine-tuned transformer (ONNX Runtime) | Async serving, auto docs, CPU-efficient inference via ONNX                          |
| Primary datastore   | MongoDB Atlas (M0 free tier)                                   | Flexible schema fits heterogeneous posting data                                     |
| Graph datastore     | Neo4j AuraDB (free tier)                                       | Native graph traversal (Cypher) for skill co-occurrence queries                     |
| Cache               | Redis via Upstash (serverless)                                 | Precomputed stats, serverless pricing fits free-tier constraints                    |
| Backend API         | Node.js, Express                                               | I/O-bound orchestration layer; no serverless time limits                            |
| Frontend            | Next.js (App Router), React, Tailwind CSS                      | SSR/ISR for SEO + performance, familiar stack                                       |
| Graph visualization | `react-force-graph`                                            | Fast to ship, three.js/d3 under the hood                                            |
| Charts              | Recharts                                                       | Standard for React dashboards                                                       |
| Scheduling          | GitHub Actions (cron workflows)                                | Free, version-controlled, appropriate for pipeline's current scale                  |
| Frontend hosting    | Vercel                                                         | Zero-config Next.js deployment                                                      |
| Backend hosting     | Render (Docker)                                                | Predictable free tier, native Docker support                                        |
| NLP service hosting | Render (Docker)                                                | Isolated ML dependency environment                                                  |
| Error tracking      | Sentry (free tier)                                             | Production-awareness signal, 10-minute setup                                        |
| Logging             | `pino` (Node), `structlog` (Python)                            | Structured JSON logs over `console.log`/`print`                                     |
| Uptime monitoring   | UptimeRobot (free)                                             | Keeps free-tier dynos warm-ish, alerts on downtime                                  |

---

## 5. Layer-by-Layer Design Rationale

### 5.1 Scraping (`apps/scraper`)

- **Language: Python.** Ingestion and NLP extraction stay in one language to avoid an unnecessary serialization hop, and Python's text-parsing ecosystem (`httpx`, `lxml`, `parsel`) is more mature here than Node's.
- **Playwright over Selenium**: async-native, auto-waits for elements, current industry default since ~2021.
- **Sources (v1)**: start with RemoteOK (has a clean public JSON endpoint — easiest to integrate first and get the pipeline working end-to-end). Add WeWorkRemotely and Rozee.pk once the pipeline is proven.
- **Output**: raw HTML/JSON per posting, written directly to MongoDB `raw_postings`, deduped by source URL.

### 5.2 NLP Extraction Service (`apps/nlp-service`)

- **FastAPI over Flask**: async request handling matters because this service is called synchronously by the Express API; Pydantic gives request validation for free; automatic OpenAPI schema is useful documentation with zero extra work.
- **v1: spaCy** (`EntityRuler` + statistical NER) — genuinely production-grade, not a toy, and gets a working pipeline shipped in days.
- **v2: fine-tuned transformer**, reusing the NER approach from the AutoSTIX pipeline, retrained on job-posting text, served via **ONNX Runtime** (2-4x faster CPU inference, no GPU dependency, smaller memory footprint — standard practice for how models actually get deployed).
- **Do not call an external LLM API for extraction.** The extraction model is the differentiator; wrapping GPT would undermine the point of the project.
- **Entities extracted**: `SKILL`, `TOOL_FRAMEWORK`, `SENIORITY`, `LOCATION_TYPE` (remote/onsite/hybrid), `SALARY_RANGE`, `COMPANY`.

### 5.3 Storage — Polyglot Persistence

Three different stores, each matched to its access pattern — this is a deliberate design decision, not fragmentation:

- **MongoDB**: raw and parsed postings. Document shape varies by source site; a rigid SQL schema would fight the data.
- **Neo4j**: the skill graph itself. Because the graph is the headline feature, use the database built for graph traversal — "skills within 2 hops of Next.js in remote postings" is a one-line Cypher query, not a painful Mongo aggregation.
- **Redis**: precomputed nightly aggregates (trend stats, top skills). Avoids recomputing on every page load.

### 5.4 Graph Builder (`apps/scraper/graph_builder.py` or separate script)

- Runs nightly via GitHub Actions, after the day's scrape + extraction cycle completes.
- Reads `parsed_postings` from MongoDB, computes co-occurrence edges, writes/updates nodes and edges in Neo4j.
- Also recomputes trend aggregates and writes them to Redis (`stats:top-skills`, `stats:remote-vs-local`, etc.) with a TTL matching the next scheduled run.

### 5.5 Backend API (`apps/api`)

- **Node.js/Express**, deployed as a standalone service — not fused into Next.js API routes, because Vercel serverless functions have execution time limits (10s free tier) and graph/NLP orchestration calls can exceed that. A standalone Express service also deploys/scales/restarts independently of the frontend.
- **Service-to-service calls** (Express → NLP service): plain REST/JSON. gRPC would be the "more correct" answer at real scale but is unjustified complexity for two services talking a few times a minute.
- Owns the resume-matching orchestration: receives resume text, forwards to the NLP service for entity extraction, queries Neo4j for the relevant subgraph, computes an explainable match result, returns it.

### 5.6 Frontend (`apps/web`)

- **Next.js App Router**, SSR/ISR for the stats/landing pages (regenerate every few hours rather than client-fetch every load) — both faster and better for SEO, which matters for a portfolio project that should be discoverable.
- **`react-force-graph`** for the interactive skill graph; custom d3.js only where the library's defaults don't cover a needed interaction.
- **Recharts** for trend/comparison charts.
- **Tailwind CSS** for styling.

### 5.7 Scheduling

- **GitHub Actions cron**, not Airflow. Airflow (despite prior experience with it) needs an always-on scheduler/webserver — disproportionate for a handful of sequential daily jobs. GitHub Actions is free, version-controlled, and appropriate at this pipeline's current complexity. Document this trade-off explicitly in the repo README: it signals reasoning, not just tool familiarity.

### 5.8 Deployment

- **Docker specifically for `nlp-service`**: ML dependencies (torch/onnxruntime/spaCy model versions) are environment-sensitive; containerizing avoids "works on my machine."
- `api` also containerized for consistency and Render compatibility.
- `web` deployed natively to Vercel (no Docker needed — Vercel handles the Next.js build).

### 5.9 Observability

- **Sentry** (frontend + backend) for error tracking.
- **Structured logging**: `pino` (Node), `structlog` (Python) — JSON logs, not raw `console.log`/`print`.
- **UptimeRobot** pinging the live demo so it isn't asleep when a recruiter clicks the link.

---

## 6. Data Schemas

### 6.1 MongoDB — `raw_postings`

```json
{
  "_id": "ObjectId",
  "source": "remoteok | weworkremotely | rozee",
  "source_url": "string (unique, used for dedup)",
  "title": "string",
  "company": "string",
  "raw_html_or_text": "string",
  "scraped_at": "ISODate",
  "processed": "boolean"
}
```

### 6.2 MongoDB — `parsed_postings`

```json
{
  "_id": "ObjectId",
  "raw_posting_id": "ObjectId (ref)",
  "title": "string",
  "company": "string",
  "location_type": "remote | onsite | hybrid",
  "seniority": "junior | mid | senior | unspecified",
  "salary_range": {
    "min": "number|null",
    "max": "number|null",
    "currency": "string|null"
  },
  "skills": ["string"],
  "tools_frameworks": ["string"],
  "extraction_version": "v1_rules | v2_finetuned",
  "extracted_at": "ISODate"
}
```

### 6.3 Neo4j — Graph Model

```
(:Skill {name})
(:JobTitle {name})
(:Company {name})
(:LocationType {name})

(:Skill)-[:CO_OCCURS_WITH {weight: int}]->(:Skill)
(:Skill)-[:REQUIRED_BY {count: int}]->(:JobTitle)
(:JobTitle)-[:POSTED_BY]->(:Company)
(:JobTitle)-[:HAS_LOCATION_TYPE]->(:LocationType)
```

### 6.4 Redis — Cache Keys

```
stats:top-skills:remote        → JSON array, TTL 24h
stats:top-skills:local         → JSON array, TTL 24h
stats:remote-vs-local-salary   → JSON object, TTL 24h
stats:posting-count            → integer, TTL 6h
```

---

## 7. API Contract (Express — `apps/api`)

```
GET  /api/graph?filter=remote&skill=nextjs
     → returns subgraph: { nodes: [...], edges: [...] }

POST /api/match
     body: { resumeText: string }
     → { matchedSkills: [...], missingSkills: [...],
         missingSkillFrequency: { skillName: count }, matchScore: number }

GET  /api/trends
     → { topSkillsRemote: [...], topSkillsLocal: [...],
         salaryComparison: {...}, postingCount: number }

GET  /api/postings?skill=nextjs&locationType=remote&page=1
     → paginated list of parsed_postings
```

Frontend and backend share request/response TypeScript types from `packages/shared-types` to keep the contract enforced at compile time.

---

## 8. Build Order

Build in this order so there is always something demoable:

1. **Scraper + raw storage** — one source (RemoteOK) end-to-end into `raw_postings`
2. **v1 extraction (rule-based/spaCy)** — completes the raw → parsed pipeline
3. **Basic Next.js dashboard** showing raw stats from `parsed_postings` — _demoable milestone_
4. **Graph builder + Neo4j** — populate the graph, verify with Cypher queries directly
5. **Graph visualization** in the frontend
6. **Resume matching endpoint** — the explainable match feature
7. **v2 extraction (fine-tuned transformer + ONNX)** — write up the v1→v2 comparison in the README as an evaluation section
8. **Observability + polish** — Sentry, structured logging, UptimeRobot

---

## 9. Explicit Non-Goals (v1)

To keep scope realistic for a solo portfolio build:

- No user accounts/auth in v1 (resume matching is stateless, upload-and-get-result)
- No LinkedIn private API integration (ToS risk — public search results only, or skip LinkedIn initially)
- No multi-region deployment or horizontal scaling — single instance per service is fine at this data volume
- No Airflow/Kubernetes — explicitly out of scope until the free-tier/GitHub Actions setup actually becomes a bottleneck

---

## 10. Environment Variables (per service)

**`apps/scraper` / `apps/nlp-service`**

```
MONGODB_URI=
NLP_SERVICE_PORT=8000
MODEL_PATH=            # path to ONNX model for v2
```

**`apps/api`**

```
PORT=4000
MONGODB_URI=
NEO4J_URI=
NEO4J_USER=
NEO4J_PASSWORD=
REDIS_URL=
NLP_SERVICE_URL=
SENTRY_DSN=
```

**`apps/web`**

```
NEXT_PUBLIC_API_URL=
SENTRY_DSN=
```

---

## 11. Notes for AI-Assisted Development

When generating code for this project:

- Respect the service boundaries in §3 — do not have the frontend call MongoDB/Neo4j/Redis directly; everything routes through `apps/api`.
- Match the schemas in §6 exactly when writing database access code.
- Match the API contract in §7 exactly when writing endpoints or frontend fetch calls.
- Follow the build order in §8 — don't scaffold v2 extraction or auth before the v1 pipeline in steps 1-3 works end-to-end.
- Use structured logging (`pino`/`structlog`) instead of `console.log`/`print` from the start.
- Keep the v1 (rule-based) and v2 (fine-tuned) extraction paths clearly separated in code (e.g. `extraction_version` field is already in the schema) so the comparison write-up in step 7 is straightforward.
