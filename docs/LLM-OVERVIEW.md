<!-- janitor:begin:overview -->
<!-- janitor:fingerprint:overview sha256=a0e876caf53acc72f27deaa905e48e558fe753f13c58a7e90650918a36d4427d managed=3ffb474c35ebb96896b1a727351d6f528bed17c243d80f062a675f4fa4a74bce -->
# LLM-OVERVIEW — tix
> Current compressed briefing. Updated 2026-09-25. Agent behavior is defined in `AGENTS.md`. This derived file is not an independent authority.

## What this repo is

Tix (historically named Ticket Sniper; both refer to the same unified project) is a self-hosted, local-first personal ticket-deal monitor built for unattended homelab operation. It discovers upcoming events across configured venues, monitors market data from ticket sources (primarily SeatGeek), applies gate criteria to decide when deeper listing polling is justified, evaluates user rules against active listings, and enqueues alert decisions into a durable outbox for delivery via Telegram. The codebase currently operates as a verified local prototype with deterministic fixture-backed demo flows and prototype mode.

## Machine & Host Ownership

- **Repository Root & Checkout**: `/Volumes/2TB_SSD/GitHub/tix` (target git repository `Khamel83/tix`). Current runtime host environment is Linux (Ubuntu SMP, arm64).
- **Container Runtime**: Defined in `Dockerfile` and `docker-compose.yml` (`python:3.11-slim`), running service `ticket_sniper` bound to `127.0.0.1:8000:8000`. Starts via `alembic upgrade head && uvicorn ticket_sniper.web.app:app --host 0.0.0.0 --port 8000`.
- **Database & Persistence**: SQLite with WAL mode (`PRAGMA journal_mode=WAL; foreign_keys=ON; busy_timeout=5000;`). Container path defaults to `/data/tickets.sqlite3` on local volume `sniper_data`, configurable via `DATABASE_PATH`. Schema transitions are managed through Alembic.
- **External Integration Points**:
  - SeatGeek API for venue resolution and event catalog discovery.
  - Argus external fetch broker (`/api/fetch-raw`) for raw/rendered data collection.
  - Telegram Bot API for outbox alert notification delivery.

## What is actually built

- **Profiles & Discovery**:
  - Schema support for user profiles (`user_profiles`, `profile_sports`, `profile_venues`). Default profile seeds Los Angeles sports (Dodgers, Lakers, Clippers, Kings) and venues (Dodger Stadium, Crypto.com Arena, Intuit Dome, BMO Stadium, Hollywood Bowl).
  - SeatGeek venue resolution and scheduled event discovery with bounded pagination (`SeatGeekDiscovery`). Discovery dynamically checks profile-enabled venues before falling back to `TARGET_SPORTS_VENUES`.
- **Listing Collection & Ingestion**:
  - `ticket_sniper.listings.collector` and `SeatGeekAdapter` for parsing listing payloads into normalized fields (section, row, quantities, split options, listed price, all-in unit price, fee confidence, payload hash).
  - Prototype mode (`TIX_PROTOTYPE_MODE=1`) falling back to local fixture payloads for demo events (`demo-dodgers-001` -> `tests/fixtures/seatgeek_listings_dodgers.json`, `demo-hollywoodbowl-001` -> `tests/fixtures/seatgeek_listings_hollywood_bowl.json`).
  - Idempotent upserts into `listings_current` and historical price/quantity tracking in `listing_price_history`.
  - Live Argus transport client (`ticket_sniper.argus.client.ArgusClient`), which fails closed when unconfigured or without fixture fallback.
- **Gate Evaluation**:
  - `ticket_sniper.gates.evaluator.evaluate_event_gate` inspects aggregate `EventPriceSnapshot` data (such as lowest listed price against active rule criteria) to gate whether full listing collection should proceed (`pass`, `insufficient_data`, or `no_rules`).
- **Rule Engine & State Machine**:
  - `ticket_sniper.rules.evaluator` verifies listings against active rules: section inclusion/exclusion, exact quantity splits, maximum all-in unit price, maximum order total, and minimum fee confidence.
  - `ticket_sniper.rules.state_machine` implements a multi-branch state machine handling first-time qualifying alerts, duplicate alert suppression, material price drop re-alerts (percentage and absolute dollar thresholds), cooldown windows, and non-qualifying transitions.
  - `ticket_sniper.alerts.pipeline` coordinates evaluation across active listings and rules, logging audit rows into `alert_decisions`, updating `alert_state`, and enqueuing deduplicated alerts into `alert_outbox`.
- **Notifications & Health Monitoring**:
  - `ticket_sniper.notifications.worker.process_pending_outbox` drains `alert_outbox` via Telegram. Manages success, retry backoff on failures, and transitions placeholder credentials to `skipped_no_credentials`.
  - `ticket_sniper.health.deadman.run_deadman_switch_check` verifies recent Tier 2 polling activity and writes operator warnings to `alert_outbox`.
- **Scheduler**:
  - APScheduler-backed engine (`ticket_sniper.scheduler.engine`) managing dynamic event polling intervals (frequency scales up as event approaches: standard, approaching, near-term, final-day tiers), outbox draining, discovery reconciliation, and deadman checks.
- **Web UI & Operator Dashboard**:
  - FastAPI application (`ticket_sniper.web.app`) exposing `/health`, an operator dashboard rendering active profiles, events, listings, poll runs, gate snapshots, alert decisions, and outbox counts, plus a manual event poll endpoint (`POST /events/{source}/{source_event_id}/poll`).
- **Test Suite & CI**:
  - Pytest test suite with async fixtures verifying discovery, profile preference overrides, listing collection/upsert, gate evaluation, rule evaluation, state machine transitions, notification outbox, deadman checks, and web routes.
  - GitHub Actions workflow (`.github/workflows/test.yml`) running pytest on Python 3.11.

## Canonical entry points

- **Web Server & Dashboard**:
  - Production / Container: `docker-compose up -d --build` (runs Alembic upgrade then launches Uvicorn on port 8000).
  - Local prototype run: `TIX_PROTOTYPE_MODE=1 DATABASE_PATH=./tickets.sqlite3 uvicorn ticket_sniper.web.app:app --reload`.
  - Health check: `GET http://localhost:8000/health`.
  - Operator dashboard: `GET http://localhost:8000/`.
  - Manual event poll trigger: `POST http://localhost:8000/events/{source}/{source_event_id}/poll`.
- **Demo Seeding**:
  - Seed prototype venues, events, rules, and initial listings: `python -m ticket_sniper.demo.seed`.
- **Database Migrations**:
  - Run migrations: `alembic upgrade head`.
- **Test Suite**:
  - Run all tests: `python -m pytest`.
- **Configuration**:
  - Environment settings in `.env` (templated from `.env.example`). Primary flags include `SEATGEEK_CLIENT_ID`, `TELEGRAM_BOT_TOKEN`, `TELEGRAM_CHAT_ID`, `ARGUS_BASE_URL`, `DATABASE_PATH`, `TIX_PROTOTYPE_MODE`, `GATE_MARGIN`, and `DEADMAN_HOURS`.
<!-- janitor:end:overview -->
