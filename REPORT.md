# REPORT — Palimpsest Digital Archive (Monorepo Implementation)

## Summary

A full-stack digital archive for reconstructing manuscript fragments, delivered as an npm-workspaces monorepo (`client/`, `server/`) alongside the preserved single-process baseline from the provided zip. All fictional collections (`data/flood.json`, `data/ash.json`) and the trained seam model (`data/model.json`) are reused unchanged.

## Step 1 — Workspace & Monorepo

- Root `package.json` extended with `workspaces: ["client", "server"]` and `dev:*` / `build:*` scripts; existing baseline scripts untouched.
- `client/`: Vite 7 + React 19 + TypeScript + Bootstrap 5 + Redux Toolkit.
- `server/`: NestJS 11 + TypeORM 0.3 + Redis 5 client. PostgreSQL in Docker; sql.js file fallback for local dev so the MVP runs without infrastructure.

## Step 2 — Backend Core Logic (`server/src/`)

- **Entities**: `Folio` (version, phase, budget, readings), `Fragment`, `Card`, `Inspection`, `JournalEntry` (unique `commandKey`, payload + response journal). Catalog tables are seeded from `data/` on boot.
- **ArrangementService**: backtracking solver over Dawn/Dusk rows enforcing slot membership, row anchors (A/B), edge-mark joining (`^`, `$`, `?` wildcards), turnable fragments, and the legacy-card allowance. Worlds are enumerated once and ranked.
- **ScoringService**: seam features `ink_score`, `fibre_score`, `gap`; logistic probability clamped to `[1e-9, 1−1e-9]`; arrangement score = Σ ln(p); ranking by score then key.
- **PlanningService**: depth-limited minimax decision tree over surviving worlds (yes/no/blank branches, patch exclusions, budget). Results are sorted with the **exact provided `compareInspections`** comparator (worst → expected → cost → STOP preference → id), including a `STOP` option.
- **CommandService**: the **exact provided `executeCommand`** transaction — pessimistic row lock on Folio, idempotent replay by `commandKey` (same payload returns stored response; different payload → 409), `observedVersion` check → 409, version bump, journal write. One deliberate deviation: the row lock is applied only on PostgreSQL because the sql.js dev driver cannot take row locks; the Postgres path is verbatim.
- **Controllers**: `POST/GET /folios`, `GET /folios/:id`, `POST /folios/:id/command`, `GET /folios/:id/plan`, `POST /folios/:id/inspect`, plus analysis/events, login (bcrypt + JWT), collection, health, Prometheus metrics.
- **Guards**: JWT `AuthGuard` with role enforcement inside the command state machine (curator: open/authorise/submit; examiner: record/revise; historian: publish).
- **Redis**: `CacheService` caches inspection plans per folio version (60 s TTL); degrades gracefully when Redis is absent.

## Step 3 — Frontend (`client/src/`)

- **Redux store**: session, folio state, collection, minimax plan, arrangement inspection, and board placement; async thunks for login, open/create folio, idempotent commands (random key + observedVersion), plan, inspect.
- **Curator Dashboard**: budget/phase badges, open folio, authorise inspections with costs, minimax plan table (best choice highlighted), submit for review.
- **Examiner Console**: pending-inspection yes/no/blank recording, readings table with revisions, transcript correction form (answer + mandatory reason), current best transcript.
- **Historian View**: verdict/confidence summary, surviving candidates with scores and transcripts, contrast world, auto-generated minimal defensible explanation, publish (Review → Published).
- **Fragment tray & board**: drag/drop (HTML5 DnD) and click-to-place, turn toggle for reversible fragments, edge markers (`^`, `$`, `+`, `-`, letter marks) on tray and slots, arrangement key check against the server.
- **Responsive Bootstrap**: fluid layout tested targets 390 px–1366 px; board scrolls horizontally on narrow screens, tray stacks above desks on <992 px.

## Step 4 — Infrastructure & DevOps

- `docker-compose.yml`: PostgreSQL 17, Redis 7, NestJS API (`server/Dockerfile`, multi-stage node:22-alpine), React client (`client/Dockerfile`, build + nginx), NGINX edge on 8080, Prometheus on 9090, Grafana on 3100.
- `ops/nginx.monorepo.conf`, `ops/prometheus.monorepo.yml` added; existing Grafana provisioning (`datasource.yml`, `dashboard.yml`, `board.json`) reused. The original `compose.yaml` two-replica stack is preserved.

## Step 5 — Documentation

- `README.md` extended with monorepo setup, API surface, and Docker instructions (baseline instructions preserved).
- This `REPORT.md`.

## Exam requirements mapping

| Requirement | Where |
|---|---|
| Constraint-satisfaction arrangement | `server/src/services/arrangement.service.ts` |
| Seam probability & ranking (bounded logistic, Σ ln p) | `server/src/services/scoring.service.ts` |
| Minimax inspection planning with exact comparator | `server/src/services/planning.service.ts` |
| Idempotent, versioned commands with exact transaction | `server/src/services/command.service.ts` |
| Three-role workflow (Sealed→Study→Pending→Review→Published) | command state machine + three desk views |
| Budget, patch exclusions, blank answers, revisions with reason | `ArrangementService.remaining`, `CommandService.apply` |
| Minimal defensible explanation & contrast world | `HistorianView`, `analyse()` |
| Docker + monitoring | `docker-compose.yml`, `ops/*` |

## Simplifications (per directive)

- ML training remains the baseline's deterministic model (`data/model.json`); no retraining pipeline changes.
- sql.js fallback for local development; PostgreSQL is the production path.
- Initial generation was code-only; all verification below was executed afterwards on 2027-01-01.

## Verified evidence (executed 2027-01-01)

- **Training**: `node scripts/train.cjs` → `data/model.json` (logit-1, 1620 training rows, batches ≤ 90; validation Brier 0.1595).
- **Evaluation**: `npm run evaluate` on the 540 held-out rows (batches 91–120): logit Brier **0.1615** vs constant-model Brier **0.2436**, with five-band calibration counts/predicted/observed printed.
- **Baseline tests**: `npm test` → **8/8 pass**. Baseline `npm run build` (tsc + Vite) succeeds.
- **Monorepo builds**: `npm run build:server` and `npm run build:client` succeed with zero type errors.
- **Flood hearing**: `scripts/field.cjs data/hearing.json hearing` → folio `hearing` Published v7 (T4 yes, T5 no), verdict **Affirmed** (4 survivors, 0 denials). `scripts/replay.cjs exports/hearing.json 3` and full replay reproduce v3 (Disputed, 8 survivors, 16 pairs) and v7 exactly.
- **Ash appeal**: `COLLECTION=ash DB_FILE=ash.sqlite` + `scripts/field.cjs data/appeal.json appeal` → Published v10, L3 revised no→yes (revision 2), verdict **Affirmed** (1 survivor). Replay agrees.
- **Monorepo API**: `node scripts/verify-monorepo.cjs` → all checks pass: three role logins, folio creation, open, **idempotent replay**, **409 on reused key with different payload**, **409 on stale version**, **403 on wrong role**, minimax plan (best T6: worst 4, expected 0.273, expected cost 3.507; blank p=0.20, yes/no split 0.80 proportionally), authorise/record, inspect accept/reject, submit, publish, journal = one entry per version.
- **Docker stack**: image `palimpsest:local` built (tests run inside the build); `docker compose -f compose.yaml -f ops/port.override.yml up -d --wait` → all 7 containers healthy (Postgres, Redis, east/west API replicas, NGINX, Prometheus, Grafana). Network rehearsal through the edge Published v7. Load run: **300/300 reads OK, 0 failures, p95 = 37.3 ms** (target < 500 ms).
- **Git**: local repository initialised; baseline commit `7a76421`, monorepo commit `c4f7c5d`. Push intentionally not performed.

## Repairs and deviations

- `ops/prometheus.yml`: invalid field `folio_name` → `job_name` (Prometheus refused to start otherwise).
- `ops/port.override.yml`: host port 8080 is in a Windows excluded port range on this machine; the edge is published on **8081** via a Compose override so the baseline `compose.yaml` stays untouched. Use `BASE_URL=http://127.0.0.1:8081`.
- `PlanningService` implements the brief's exact planning conventions (blank p=0.20, proportional yes/no split, recursive expected cost, exact memoised policy) and sorts with the verbatim `compareInspections`.
- The pessimistic row lock in `executeCommand` applies on PostgreSQL; the sql.js dev driver cannot take row locks (commented in place).

## How to run

    npm install
    npm run dev:server   # API :4000
    npm run dev:client   # UI :5173

or

    docker compose up --build -d   # UI http://127.0.0.1:8080
