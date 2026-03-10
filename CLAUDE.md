# CLAUDE.md — badly-designed-systems

## Purpose

This repository is a **deliberate showcase of poorly-designed distributed systems**. The code is intentionally fragile, demonstrating common anti-patterns and design failures in production systems. When working in this codebase, **preserve anti-patterns that are pedagogically intentional** — they are the point, not bugs to fix.

---

## Repository Structure

```
badly-designed-systems/
├── CLAUDE.md                   # This file
├── README.md                   # Project overview
├── .gitignore
├── badNewsfeed/                # Incomplete SQLite-backed newsfeed utility
│   ├── package.json
│   ├── tsconfig.json
│   └── src/
│       ├── db.ts               # SQLite wrapper (better-sqlite3)
│       └── metrics.ts          # Request-scoped metrics via AsyncLocalStorage
└── messenger/                  # Polling-based chat system (intentionally inefficient)
    ├── docker-compose.yml      # PostgreSQL + API stack
    ├── storm.js                # Load/chaos testing tool
    ├── api/
    │   ├── package.json
    │   ├── package-lock.json
    │   ├── tsconfig.json
    │   ├── Dockerfile
    │   └── src/
    │       ├── server.ts       # Express REST API (130 lines)
    │       └── poller.ts       # Client polling script
    └── db/
        └── init.sql            # PostgreSQL schema with intentional anti-patterns
```

---

## Sub-projects

### `badNewsfeed/`

A partial TypeScript utility library backed by **SQLite** (`better-sqlite3`). The module is **incomplete** — it only has database and metrics utilities, with no actual server implementation.

- **`src/db.ts`** — Synchronous SQLite wrapper exposing `db.all()`, `db.get()`, `db.run()` over `better-sqlite3`.
- **`src/metrics.ts`** — Uses `AsyncLocalStorage` to track per-request metrics (start time, counts). Setup is present but not fully instrumented throughout.

**Known incomplete parts:**
- No `server.ts` — the `npm run start` script references a build artifact that does not exist yet.
- `npm run seed` is defined in `package.json` but has no implementation.

### `messenger/`

A TypeScript/Express chat application backed by **PostgreSQL**, demonstrating the polling anti-pattern for real-time messaging.

- **`api/src/server.ts`** — Express REST API with three routes:
  - `POST /rooms` — Create a room (returns UUID)
  - `POST /rooms/:roomId/messages` — Publish a message to a room
  - `GET /rooms/:roomId/messages?after=<seq>` — Poll for messages since a sequence number
  - `GET /health` — Health check
- **`api/src/poller.ts`** — Client-side script that polls a room at ~1100–1200 ms intervals with jitter.
- **`storm.js`** — Sophisticated load testing tool with Zipfian distribution, token bucket rate limiter, burst patterns, and latency histogram (p50/p95/p99).
- **`db/init.sql`** — PostgreSQL schema. The `message` table uses a **global sequence number** (not per-room) — this is an explicit, intentional anti-pattern noted in the schema comments.

---

## Tech Stack

| Layer | Technology |
|---|---|
| Language | TypeScript 5.5 (strict mode) |
| Runtime | Node.js 20 |
| Web framework | Express 4 |
| DB (newsfeed) | SQLite via `better-sqlite3` |
| DB (messenger) | PostgreSQL 16 via `pg` |
| Validation | Zod 3 |
| HTTP client | `node-fetch` 3 |
| Containerization | Docker, Docker Compose |
| Module system | ES modules (`"type": "module"`) |

---

## Development Workflows

### `badNewsfeed`

```bash
cd badNewsfeed
npm install

npm run dev     # ts-node-dev with hot reload
npm run build   # tsc → dist/
npm run start   # node dist/ (requires build first)
```

### `messenger` (local, no Docker)

```bash
cd messenger/api
npm install

npm run dev     # ts-node direct execution (requires DB)
npm run build   # tsc → dist/
npm run start   # node dist/server.js (requires build)
npm run poller  # run the polling client script
```

### `messenger` (Docker Compose — recommended)

```bash
cd messenger
docker-compose up        # starts PostgreSQL 16 + API on :8080
docker-compose down      # tear down
```

The `db/init.sql` is automatically applied when the PostgreSQL container first starts.

### Load Testing

```bash
cd messenger
node storm.js --help

# Example: 5 rooms, 100 users, 30s run, bursting 3x every 10s
node storm.js --rooms=5 --users=100 --duration=30 --burstEvery=10 --burstFactor=3
```

**Key storm.js flags:**

| Flag | Default | Description |
|---|---|---|
| `--rooms=N` | 3 | Number of chat rooms |
| `--users=N` | 200 | Number of simulated users |
| `--publishers=N` | 50 | Concurrent publisher threads |
| `--rate=N` | 200 | Messages/sec target |
| `--duration=N` | 60 | Test duration (seconds) |
| `--burstEvery=N` | 0 | Burst interval (0 = steady state) |
| `--burstFactor=N` | 3 | Burst rate multiplier |
| `--hotSkew=N` | 1.2 | Zipf skew — higher = hotter hot room |
| `--bodyBytes=N` | 60 | Message payload size (bytes) |

---

## Code Conventions

### Naming

- **Variables/functions/parameters**: `camelCase`
- **Constants / environment variables**: `SCREAMING_SNAKE_CASE`
- **Database tables/columns**: `snake_case`
- **Entity IDs**: UUIDs (v4 via PostgreSQL `uuid_generate_v4()`)
- **Database indexes**: prefixed `idx_<table>_<columns>` (e.g., `idx_message_room_seq`)

### TypeScript

- Strict mode is enabled in both `tsconfig.json` files.
- ES2022 target; `NodeNext` module resolution in `messenger/api`, `bundler` resolution in `badNewsfeed`.
- Both projects use `"type": "module"` — use `.js` extensions in import paths when writing ESM-compatible TypeScript.
- Zod schemas are the source of truth for request validation in the messenger API.

### Logging

Structured JSON logging is used in `server.ts`:
```json
{ "ts": "2024-...", "event": "message_sent", "roomId": "...", "seq": 42 }
```
Follow this pattern for any new log lines: `timestamp`, `event`, then relevant metadata fields.

### Error Handling

Express error middleware is minimal — unhandled errors bubble to Express's default handler. This is intentional fragility; do not add robust error recovery unless explicitly asked.

---

## Intentional Anti-patterns (Do Not "Fix")

These are the pedagogical core of the repository:

1. **Global message sequence number** (`db/init.sql`) — The `seq` column in the `message` table is a single global sequence, not partitioned per room. This causes full-table range scans at scale. Documented with an inline comment.

2. **Polling instead of subscriptions** — `messenger` uses HTTP polling at ~1 Hz rather than WebSockets or Server-Sent Events. `poller.ts` demonstrates the naive client-side pattern.

3. **Synchronous SQLite in `badNewsfeed`** — `better-sqlite3` is synchronous. All database calls block the Node.js event loop.

4. **No graceful shutdown** — Neither service handles `SIGTERM`/`SIGINT` to drain connections before exit.

5. **Incomplete metrics instrumentation** — `AsyncLocalStorage` context is set up but metrics are not propagated through all code paths.

6. **No automated tests** — The only form of testing is the manual load tool (`storm.js`).

---

## Infrastructure Notes

### Docker

`messenger/api/Dockerfile` is a well-structured multi-stage build:
- **Stage 1 (build)**: Full Node 20 image, installs all deps, runs `tsc`.
- **Stage 2 (runtime)**: Node 20-slim, copies only compiled output and production deps, uses `tini` as PID 1 for proper signal handling.

### PostgreSQL

- Version: 16
- Schema is applied automatically via the `db/init.sql` init volume mount in `docker-compose.yml`.
- Connection is configured via `DATABASE_URL` environment variable.
- The API uses `pg.Pool` for connection pooling.

---

## Environment Variables

| Variable | Used by | Description |
|---|---|---|
| `DATABASE_URL` | `messenger/api` | PostgreSQL connection string |
| `PORT` | `messenger/api` | HTTP port (default: 8080) |
| `NODE_ENV` | `messenger/api` | `production` / `development` |

---

## What Is and Isn't Complete

| Component | Status |
|---|---|
| `messenger` API server | Complete (intentionally flawed) |
| `messenger` poller client | Complete |
| `messenger` Docker setup | Complete |
| `storm.js` load tester | Complete |
| `badNewsfeed` db/metrics utils | Partial (no server) |
| `badNewsfeed` seed script | Not implemented |
| CI/CD pipeline | None |
| Automated tests | None |
