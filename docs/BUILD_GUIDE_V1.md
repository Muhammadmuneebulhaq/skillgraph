# SkillGraph v1 — Build Guide

This guide walks through building v1 of SkillGraph (everything from ARCHITECTURE.md except the fine-tuned transformer — v1 extraction uses spaCy rule-based NER). Each step includes _what_ to build, _how_ to build it the way a real engineering team would, and _why_, so you're learning patterns you can reuse, not just producing working code.

Reference `docs/ARCHITECTURE.md` for schemas and API contracts while following this — this guide tells you how to build what's specified there.

---

## Step 1: Repo & tooling setup

**What to do:**

1. Create the monorepo structure from ARCHITECTURE.md §3 by hand (don't scaffold with a template — you should know why each folder exists).
2. Use **pnpm workspaces** for the JS side (`apps/web`, `apps/api`, `packages/shared-types`). Not npm/yarn — pnpm is the current industry default for monorepos because of its content-addressable storage (saves disk, faster installs) and strict dependency resolution (catches "phantom dependencies" — code accidentally working because a package was hoisted, not because you actually declared it).
3. Root `pnpm-workspace.yaml`:
   ```yaml
   packages:
     - "apps/web"
     - "apps/api"
     - "packages/*"
   ```
4. For Python (`apps/scraper`, `apps/nlp-service`), use **`uv`** (not plain pip/venv, not Poetry). `uv` is what's replacing both in most new Python projects in 2025-2026 — it's a Rust-based resolver, 10-100x faster installs, and it locks dependencies (`uv.lock`) the way `package-lock.json` does for Node. Each Python app gets its own `pyproject.toml`.
5. Set up **pre-commit hooks** (`pre-commit` package): run `ruff` (Python linter+formatter, replaces flake8+black+isort — again, current standard, Rust-based, fast) on Python files, `eslint` + `prettier` on JS/TS files, before every commit.
6. Root `.editorconfig` and `.gitignore` (node_modules, `.venv`, `.env`, `__pycache__`, `.next`).
7. `README.md` with a one-paragraph project description and a link to `docs/ARCHITECTURE.md`.

**Why this matters / what you're learning:** Real engineering teams don't let formatting/linting be a personal choice — pre-commit hooks are how a team enforces consistency without code review nagging. This is the first thing a recruiter checking your repo notices, even before reading code: is this maintained like a real project or a school assignment?

**Git workflow to practice:** Even solo, use feature branches + PRs into `main` (`feat/scraper-remoteok`, `feat/nlp-extraction-v1`, etc.), write real commit messages (conventional commits format: `feat:`, `fix:`, `chore:`), and squash-merge. This is muscle memory you need before your first job, and your commit history is something interviewers sometimes actually look at.

---

## Step 2: MongoDB Atlas setup + connection layer

**What to do:**

1. Create a free M0 cluster on MongoDB Atlas. Create a database user with a strong password (not your account password), restrict network access initially to your current IP, then to "allow from anywhere" (0.0.0.0/0) only once you deploy — and only because free-tier deployment IPs aren't static. In a paid/real system you'd use VPC peering instead; note this trade-off in a code comment.
2. Create two collections: `raw_postings`, `parsed_postings`, matching the schemas in ARCHITECTURE.md §6.1-6.2.
3. Add indexes deliberately, don't skip this:
   ```js
   db.raw_postings.createIndex({ source_url: 1 }, { unique: true });
   db.raw_postings.createIndex({ processed: 1 });
   db.parsed_postings.createIndex({ raw_posting_id: 1 });
   db.parsed_postings.createIndex({ skills: 1 });
   db.parsed_postings.createIndex({ location_type: 1 });
   ```
   **Learning point:** the unique index on `source_url` is what makes your scraper's upserts idempotent (re-running the scraper never creates duplicates). The other indexes exist because you already know your query patterns from the API contract (§7) — index for the queries you'll actually run, not preemptively for everything.
4. Python side: use `pymongo` directly (not an ODM like `mongoengine`) for the scraper/NLP services — these services do simple writes/reads, an ODM adds abstraction you don't need yet.
5. Node side: use **Mongoose** in the Express API — you'll benefit from schema validation and middleware hooks there since the API layer is where more complex query logic lives.
6. Store the connection string in `.env` (never commit it — add `.env.example` with blank values so the pattern is visible in the repo).

**Why this matters:** Knowing _when_ to use an ODM vs a raw driver (based on which layer needs the abstraction) is a real design decision, not a default. Be ready to explain this choice in an interview.

---

## Step 3: Scraper service (`apps/scraper`)

**What to do:**

1. Start with **RemoteOK only** — it has a public JSON endpoint (`https://remoteok.com/api`), no scraping-detection fight, lets you build the full pipeline before dealing with harder sources.
2. Structure:
   ```
   apps/scraper/
   ├── src/
   │   ├── sources/
   │   │   └── remoteok.py       # source-specific fetch + normalize logic
   │   ├── db.py                  # pymongo client, connection singleton
   │   ├── models.py              # dataclasses/pydantic models for raw postings
   │   └── main.py                 # entrypoint: fetch → normalize → upsert
   ├── tests/
   │   └── test_remoteok.py
   ├── pyproject.toml
   └── Dockerfile
   ```
3. **Design pattern to learn: the adapter pattern.** Each source (`remoteok.py`, later `weworkremotely.py`, `rozee.py`) implements the same interface — a `fetch() -> list[RawPosting]` function — so `main.py` doesn't care which source it's calling. This is exactly the pattern you'll need when you add sources 2 and 3 later without rewriting anything.
4. Use `httpx` with explicit timeouts (`timeout=10.0`) and a **retry with exponential backoff** (the `tenacity` library — don't hand-roll this, it's a solved problem and using a known library is what real code does):
   ```python
   from tenacity import retry, stop_after_attempt, wait_exponential

   @retry(stop=stop_after_attempt(3), wait=wait_exponential(multiplier=1, min=2, max=10))
   def fetch_remoteok():
       ...
   ```
5. Upsert into MongoDB using `source_url` as the dedup key:
   ```python
   collection.update_one(
       {"source_url": posting["source_url"]},
       {"$setOnInsert": posting},
       upsert=True
   )
   ```
   **Learning point:** `$setOnInsert` means re-running the scraper never overwrites existing data, only inserts new postings. This is the idempotency property that makes it safe to run on a cron without thinking about duplicate side effects — a core property of good pipeline design.
6. Use `structlog` from the start (not `print`), emitting structured events: `logger.info("posting_ingested", source="remoteok", count=42)`. This is what lets you eventually pipe logs into a real log aggregator, and it's a genuinely different mental model from print-debugging — worth building the habit now.
7. Write **at least 3 real tests** with `pytest`: one for the normalize function (given raw API JSON, does it produce the correct `RawPosting` shape), one for the retry behavior (mock a failing request, assert it retries), one for the upsert idempotency (call it twice, assert only one document exists). Use `pytest-mock` and `mongomock` for this so tests don't hit real network/DB.

**Why this matters:** This step teaches you retry logic, idempotency, structured logging, and the adapter pattern — four things that show up in almost every real backend job, regardless of domain.

---

## Step 4: NLP extraction service v1 (`apps/nlp-service`)

**What to do:**

1. Structure:
   ```
   apps/nlp-service/
   ├── src/
   │   ├── main.py                 # FastAPI app
   │   ├── extraction/
   │   │   ├── gazetteer.py        # curated skill/tool lists
   │   │   ├── rules.py             # spaCy EntityRuler pattern construction
   │   │   └── extractor.py         # orchestrates extraction, returns structured result
   │   ├── schemas.py               # Pydantic request/response models
   │   └── config.py
   ├── tests/
   ├── pyproject.toml
   └── Dockerfile
   ```
2. **Build the gazetteer deliberately, don't skip it.** Create `gazetteer.py` with curated lists: `SKILLS = ["python", "javascript", "react", "next.js", ...]`, `TOOLS = [...]`, `SENIORITY_TERMS = {"junior": ["junior", "entry-level", "graduate"], "senior": ["senior", "lead", "staff"], ...}`. Source this list from ~50 real job postings you read manually first — this manual step is exactly the "understand your data before modeling it" discipline that separates careful ML engineers from people who jump straight to code.
3. Build the spaCy `EntityRuler` from the gazetteer:
   ```python
   import spacy
   from spacy.pipeline import EntityRuler

   nlp = spacy.load("en_core_web_sm")
   ruler = nlp.add_pipe("entity_ruler", before="ner")
   patterns = [{"label": "SKILL", "pattern": skill} for skill in SKILLS]
   ruler.add_patterns(patterns)
   ```
   **Learning point:** `EntityRuler` runs _before_ spaCy's statistical NER (`before="ner"`) so your rule-based matches take priority over the general-purpose model's guesses — this ordering is a real spaCy pipeline design decision you should be able to explain, not something to copy blindly.
4. Add regex-based extraction for salary ranges (`re` module, patterns like `\$?\d{2,3}[kK]\s*-\s*\$?\d{2,3}[kK]`) — a genuinely different technique from NER, and worth knowing when regex beats a model (structured, low-variance patterns like salary or years-of-experience almost always beat ML for extraction).
5. Wrap it in FastAPI:
   ```python
   from fastapi import FastAPI
   from .schemas import ExtractionRequest, ExtractionResponse
   from .extraction.extractor import extract_entities

   app = FastAPI()

   @app.post("/extract", response_model=ExtractionResponse)
   def extract(req: ExtractionRequest):
       return extract_entities(req.text)
   ```
6. Write tests with **known input/output pairs** — take 10 real postings, manually determine the correct extraction, assert your pipeline produces it. This is your evaluation set; keep it, you'll reuse it to measure the v2 transformer's improvement later.
7. Add a `/health` endpoint (`return {"status": "ok"}`) — every service you deploy should have one; Render and uptime monitors depend on it.

**Why this matters:** This step is where you practice the actual skill you're marketing — structured information extraction from text — using a deliberately simple, explainable method first. Understanding _why_ rule-based extraction works well for some entity types (salary, seniority) and poorly for others (skill synonyms, ambiguous phrasing) is exactly the intuition that makes your later transformer work (v2) meaningful instead of cargo-culted.

---

## Step 5: Graph builder + Neo4j

**What to do:**

1. Create a free Neo4j AuraDB instance, note the connection URI/credentials.
2. Use the official `neo4j` Python driver (not an ORM — Cypher is expressive enough on its own for this scale, and learning raw Cypher is the actual valuable skill here).
3. Write `apps/scraper/src/graph_builder.py`:
   - Read all `parsed_postings` from MongoDB since the last graph build.
   - For each posting, `MERGE` nodes and relationships (MERGE, not CREATE — idempotent, won't duplicate nodes on re-run):
     ```python
     def upsert_posting_to_graph(tx, posting):
         tx.run("""
             MERGE (jt:JobTitle {name: $title})
             MERGE (c:Company {name: $company})
             MERGE (jt)-[:POSTED_BY]->(c)
             MERGE (lt:LocationType {name: $location_type})
             MERGE (jt)-[:HAS_LOCATION_TYPE]->(lt)
             WITH jt
             UNWIND $skills AS skill_name
             MERGE (s:Skill {name: skill_name})
             MERGE (s)-[:REQUIRED_BY]->(jt)
         """, title=posting["title"], company=posting["company"],
              location_type=posting["location_type"], skills=posting["skills"])
     ```
   - Then a second pass to compute skill co-occurrence weights:
     ```cypher
     MATCH (s1:Skill)-[:REQUIRED_BY]->(jt:JobTitle)<-[:REQUIRED_BY]-(s2:Skill)
     WHERE s1.name < s2.name
     MERGE (s1)-[r:CO_OCCURS_WITH]-(s2)
     ON CREATE SET r.weight = 1
     ON MATCH SET r.weight = r.weight + 1
     ```
   **Learning point:** the `s1.name < s2.name` guard prevents counting each co-occurrence twice (since Neo4j relationships between the same two nodes would otherwise be created in both directions) — a classic graph-modeling gotcha worth understanding, not memorizing.
4. Use `UNWIND` for batch operations rather than looping one-row-at-a-time queries in Python — this is the difference between a graph build that takes seconds vs minutes at scale, and it's a real Cypher performance pattern.
5. Write a script you can run manually first (`python -m src.graph_builder`) and verify results directly in the Neo4j Browser with Cypher queries before wiring it into automation — always verify a data pipeline's output by hand before automating it.

**Why this matters:** This is likely your first real exposure to graph databases and Cypher — a genuinely different query paradigm from SQL/MongoDB. Understanding `MERGE` semantics and relationship direction is the core skill; get comfortable in the Neo4j Browser before writing more code.

---

## Step 6: Redis caching layer (Upstash)

**What to do:**

1. Create a free Upstash Redis database (serverless — pay-per-request, no idle cost).
2. Extend the graph builder script (or a separate `stats_builder.py`) to compute and cache aggregates after each graph rebuild:
   ```python
   import redis
   r = redis.from_url(UPSTASH_REDIS_URL)

   top_skills_remote = compute_top_skills(location_type="remote")
   r.set("stats:top-skills:remote", json.dumps(top_skills_remote), ex=86400)  # 24h TTL
   ```
3. **Learning point on TTL design**: set the TTL slightly longer than your rebuild cadence (24h cache for a daily rebuild) so there's never a gap where the cache expires before the new value is written — a subtle but real production consideration (cache stampede avoidance, in miniature).
4. In the Express API, always check Redis first, fall back to computing from Mongo/Neo4j directly if the cache is cold (first run, or Redis hiccup) — never let a cache layer become a single point of failure:
   ```js
   async function getTopSkills(locationType) {
     const cached = await redis.get(`stats:top-skills:${locationType}`);
     if (cached) return JSON.parse(cached);
     const fresh = await computeFromNeo4j(locationType); // fallback
     await redis.set(
       `stats:top-skills:${locationType}`,
       JSON.stringify(fresh),
       { EX: 86400 },
     );
     return fresh;
   }
   ```

**Why this matters:** Cache-aside pattern with graceful fallback is one of the most commonly asked system-design concepts in interviews — you'll have actually implemented it, not just read about it.

---

## Step 7: Express API (`apps/api`)

**What to do:**

1. Structure using a layered architecture (routes → controllers → services), not everything in one file:
   ```
   apps/api/
   ├── src/
   │   ├── routes/
   │   │   ├── graph.routes.ts
   │   │   ├── match.routes.ts
   │   │   └── trends.routes.ts
   │   ├── controllers/         # parse request, call service, shape response
   │   ├── services/             # business logic: talks to Mongo/Neo4j/Redis/NLP service
   │   ├── db/                    # connection clients (mongoose, neo4j-driver, redis)
   │   ├── middleware/
   │   │   ├── errorHandler.ts
   │   │   └── validateRequest.ts
   │   ├── schemas/               # zod schemas for request validation
   │   └── app.ts
   ├── tests/
   └── Dockerfile
   ```
2. Use **TypeScript**, not plain JS — you already listed Node/Express as a skill; using TS here is what turns "I know Express" into "I write production-grade Node." Set up `tsconfig.json` with `strict: true`.
3. Use **zod** for request validation, not manual `if` checks:
   ```ts
   const matchRequestSchema = z.object({ resumeText: z.string().min(50) });
   ```
   Reject invalid requests at the edge (middleware) before they reach business logic — this is a real production pattern (fail fast, validate at the boundary).
4. Centralized error handling middleware — don't `try/catch` scattered everywhere with inconsistent responses:
   ```ts
   app.use((err, req, res, next) => {
     logger.error({ err, path: req.path }, "request_failed");
     res
       .status(err.statusCode || 500)
       .json({ error: err.message || "Internal error" });
   });
   ```
   Controllers `next(err)` instead of handling errors inline — one place defines what an API error response looks like.
5. Implement the three endpoints from ARCHITECTURE.md §7 one at a time, each fully tested before moving to the next:
   - `/api/trends` first (simplest — reads from Redis/Mongo, no orchestration)
   - `/api/graph` second (queries Neo4j, shapes into `{nodes, edges}` for the frontend)
   - `/api/match` last (the most complex — calls the NLP service, then Neo4j, then computes the explainable diff)
6. Write integration tests with **supertest** hitting a real test MongoDB (use `mongodb-memory-server` for an in-process instance, not mocks — integration tests should exercise real query behavior).
7. Use `pino` for logging, matching the scraper's `structlog` — same structured-logging discipline across languages.

**Why this matters:** This is the layer most similar to what an actual full-stack job will ask you to build day-to-day. Doing it with proper layering, validation, and error handling — not just "make the endpoint work" — is what your interview code sample should look like.

---

## Step 8: Next.js frontend (`apps/web`)

**What to do:**

1. Use the **App Router** (not Pages Router — App Router is the current standard as of Next.js 13+, and using the older pattern would itself be a signal of outdated knowledge).
2. Structure:
   ```
   apps/web/
   ├── app/
   │   ├── page.tsx                 # landing/stats (ISR)
   │   ├── graph/page.tsx            # interactive skill graph
   │   ├── match/page.tsx             # resume upload + results
   │   ├── layout.tsx
   │   └── api/                       # NOT used for business logic — see note below
   ├── components/
   │   ├── SkillGraph.tsx
   │   ├── TrendChart.tsx
   │   └── MatchResults.tsx
   ├── lib/
   │   └── api-client.ts              # typed fetch wrapper using shared-types
   └── package.json
   ```
   **Note:** don't put real backend logic in `app/api/*` routes — per ARCHITECTURE.md, that's Express's job. Next.js API routes here should be avoided entirely, or used only for trivial things like a health check, so you don't accidentally end up with logic duplicated or split across two backends.
3. Use ISR for the stats page:
   ```tsx
   export const revalidate = 3600; // regenerate hourly

   export default async function Page() {
     const trends = await fetch(`${process.env.API_URL}/api/trends`).then((r) =>
       r.json(),
     );
     return <TrendDashboard data={trends} />;
   }
   ```
   **Learning point:** this runs on the server at build/revalidation time, not in the browser — inspect the page source (view-source, not devtools) to confirm the data is already in the initial HTML. Understanding the difference between this and client-side `useEffect` fetching is a real Next.js interview topic.
4. Graph page: `"use client"` component using `react-force-graph`, fetching from `/api/graph`. This is inherently interactive/client-side — contrast it with the stats page to internalize _when_ to reach for server vs client components, which is the core mental model Next.js App Router is built around.
5. Match page: a controlled form (`useState` for resume text/file), `POST` to `/api/match`, render `MatchResults` showing matched vs missing skills with the frequency data — make the "explainable" part visually obvious (e.g., a simple bar showing how many postings require each missing skill), since that's the feature's actual value proposition.
6. Use the `shared-types` package for the `Trends`, `GraphResponse`, `MatchResponse` types — write them once in `packages/shared-types`, import in both `apps/api` and `apps/web`. This is what makes a monorepo worth the setup cost: a single source of truth for the contract between frontend and backend, with TypeScript catching drift at compile time instead of at runtime.
7. Tailwind for styling; keep components small and composable rather than one giant page file.

**Why this matters:** Server components, ISR, and the client/server boundary are the concepts every Next.js job posting is implicitly testing for. Building this deliberately (not defaulting everything to `"use client"`) is what shows real App Router fluency.

---

## Step 9: Automation — GitHub Actions

**What to do:**

1. `.github/workflows/scrape-daily.yml`:
   ```yaml
   name: Daily Scrape
   on:
     schedule:
       - cron: "0 3 * * *" # 3am UTC daily
     workflow_dispatch: # allows manual trigger too — useful for debugging
   jobs:
     scrape:
       runs-on: ubuntu-latest
       steps:
         - uses: actions/checkout@v4
         - uses: astral-sh/setup-uv@v3
         - run: cd apps/scraper && uv sync
         - run: cd apps/scraper && uv run python -m src.main
           env:
             MONGODB_URI: ${{ secrets.MONGODB_URI }}
   ```
2. A second workflow for the nightly graph build, running a few hours after the scrape to guarantee ordering (or better: chain them with `workflow_run` triggers rather than relying on timing — the more correct pattern, worth using here so you practice it).
3. Store all secrets (`MONGODB_URI`, `NEO4J_URI`, etc.) in **GitHub repo secrets**, never in code or committed `.env` files.
4. Add a **CI workflow** separate from the scheduled ones — runs on every PR: lint, type-check, run tests, for both the JS and Python sides. This is the actual point of a monorepo CI setup, and it's what "industry standard" concretely means here: nothing merges without passing checks.

**Why this matters:** `workflow_run` chaining instead of "just offset the cron times" is the difference between understanding pipeline dependencies and hoping timing works out — a distinction worth being able to articulate.

---

## Step 10: Deployment

**What to do, in order:**

1. Deploy `apps/nlp-service` to Render first (Docker), since the API depends on it. Verify `/health` responds.
2. Deploy `apps/api` to Render (Docker), with `NLP_SERVICE_URL` pointing at step 1's live URL. Verify each endpoint manually with `curl` or Postman before moving on.
3. Deploy `apps/web` to Vercel, `NEXT_PUBLIC_API_URL` pointing at step 2's live URL.
4. Set up UptimeRobot pinging both the frontend and the API `/health` endpoint every 5 minutes.
5. Buy and connect a custom domain in Vercel once everything is verified working — don't do this first, verify the app works before spending on a domain.

**Why this matters:** Deploying dependency-first (data services → API → frontend) rather than all-at-once is how you actually debug deployment issues without three moving parts changing simultaneously — a genuinely useful debugging discipline.

---

## Step 11: Observability

**What to do:**

1. Add Sentry to `apps/api` and `apps/web` (both have official, near-zero-config SDKs) — wrap the Express error handler to also report to Sentry, and add Sentry's Next.js plugin.
2. Confirm it works by deliberately throwing a test error and watching it appear in the Sentry dashboard — don't just install it and assume it works.
3. Verify structured logs are readable — pull logs from Render's dashboard and confirm your `pino`/`structlog` JSON output is actually useful (not a wall of unstructured text).

**Why this matters:** This is a small time investment (an afternoon) that materially changes how "production-ready" the project looks to anyone who digs in, and it's genuinely useful to you the first time something breaks silently in production.

---

## What you'll be able to say you did, after v1

By the end of this guide, without any transformer fine-tuning, you will have built and deployed: an idempotent scraping pipeline, a rule-based NLP extraction service with a real evaluation set, a graph database with a hand-designed schema, a caching layer with a documented invalidation strategy, a properly layered and validated REST API, and a Next.js frontend using SSR/ISR and server/client component boundaries correctly — deployed across four different platforms, wired together with scheduled automation and CI, with error tracking and structured logging.

That is a legitimate answer to "walk me through a project you built" in any full-stack or AI-adjacent interview — each piece above is something you should be able to explain the trade-offs of, not just that it works.
