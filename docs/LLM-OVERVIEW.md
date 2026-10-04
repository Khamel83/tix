# LLM-OVERVIEW — tix
> Current compressed briefing. Updated 2026-09-27. Agent behavior is defined in `AGENTS.md`. This derived file is not an independent authority.

## What this repo is
`tix` (version 2.0.0, packaged under the legacy/runtime module name `ticket_sniper`) is a self-hosted, local-first personal ticket deal monitor engineered for unattended homelab operation. It discovers live events across target venues via SeatGeek, evaluates high-level aggregate pricing statistics through an initial gating layer, orchestrates deep listing collection via Argus, models all-in pricing with estimated fees, evaluates custom seat-level buy rules, queues alerts durably into a transactional outbox table, dispatches notifications to Telegram, and runs deadman health monitoring.

## Machine & Host Ownership
No multi-host information is available in the repository; the application is configured to run locally on a single host via Docker Compose exposing port `127.0.0.1:8000`.

## What is actually built
The repository contains an end-to-end local prototype and product loop implemented in Python 3.11+ using FastAPI, SQLAlchemy 2.0, Alembic, APScheduler, and SQLite.

### 1. Core Runtime & Infrastructure
- **Packaging & Dependencies (`pyproject.toml`)**: Setuptools packaging defining package `ticket_sniper*` under project name `tix` (v2.0.0). Dependencies include `fastapi>=0.110.0`, `uvicorn[standard]>=0.28.0`, `sqlalchemy>=2.0.28`, `alembic>=1.13.1`, `httpx>=0.27.0`, `pydantic-settings>=2.2.1`, `apscheduler>=3.10.4`, `jinja2>=3.1.3`, `curl-cffi>=0.6.2`, and `numpy>=1.26.4`. Testing relies on `pytest>=8.1.1` and `pytest-asyncio>=0.23.6`.
- **Containerization (`Dockerfile`, `docker-compose.yml`)**: Single-service Docker Compose deployment (`ticket-sniper`) binding `127.0.0.1:8000:8000`, persisting SQLite database to a named local volume `sniper_data` at `/data/tickets.sqlite3`. Includes an HTTP healthcheck against `http://localhost:8000/health`.
- **Configuration (`ticket_sniper.config`)**: Environment-driven settings supporting `SEATGEEK_CLIENT_ID`, `TELEGRAM_BOT_TOKEN`, `TELEGRAM_CHAT_ID`, `ARGUS_BASE_URL`, `ARGUS_API_KEY`, `TZ_DISPLAY` (default `America/Los_Angeles`), `TIER2_MAX_REQUESTS_PER_DAY` (default `600`), `GATE_MARGIN` (default `0.15`), `DEADMAN_HOURS` (default `6`), `TIX_PROTOTYPE_MODE` (flag for fixture-backed demo mode), and `DATABASE_PATH`.

### 2. Database Schema & Persistence (`ticket_sniper.db`, `alembic/`)
- Relational schema managed via SQLAlchemy declarative base and Alembic migrations (`alembic/versions`, `alembic.ini`).
- **Models (`ticket_sniper.db.models`)**:
  - `Venue`: Target venue identity and upstream mapping metadata.
  - `SourceEvent`: Event metadata discovered from sources (e.g., SeatGeek event IDs, venue associations, event timestamps).
  - `EventPriceSnapshot`: Aggregate statistics and price checkpoints (`source`, `source_event_id`, `lowest_price`, `gate_decision`).
  - `Rule` & `RuleSectionMatcher`: User-configured purchase rules, price ceilings, quantity split requirements, and section pattern filters.
  - `AlertOutbox`: Durable notification queue storing `payload_json`, unique `dedupe_key`, and processing status (`skipped_no_credentials`, sent, failed).

### 3. Subsystems & Pipeline Components
- **Discovery (`ticket_sniper.discovery.seatgeek`)**: `SeatGeekDiscovery` client that resolves and upserts target venues, searches upstream event schedules, and manages scheduled discovery sweeps.
- **Profiles & Preferences (`ticket_sniper.profiles.preferences`)**: Configuration objects (`ProfileSpec`, `VenuePreference`, `seed_profile`) defining targeted sports, teams, and venue tracking preferences.
- **Gating Layer (`ticket_sniper.gates.evaluator`)**: `evaluate_event_gate` assesses macro event price snapshots against rule baselines and `GATE_MARGIN`. Produces decisions (`pass`, `insufficient_data`) to prevent expensive Tier 2 deep scraping when minimum price barriers are not met.
- **Listing Collection & Argus Integration (`ticket_sniper.argus`)**: Collects granular listing data from upstream sources via the Argus API client when gate conditions pass.
- **Rule Evaluator (`ticket_sniper.rules.evaluator`)**: Computes rule fingerprints (`compute_rule_fingerprint`) and evaluates parsed listings against criteria: target section matchers, exact quantity split matching, all-in unit price, and total order cost limits.
- **Fee Model (`ticket_sniper.fee_model`)**: Calculates all-in prices from face values using estimated fee structures and confidence metrics.
- **Notification Pipeline (`ticket_sniper.notifications.worker`)**: `process_pending_outbox` periodically drains unhandled rows from `AlertOutbox`. Verifies credentials, dispatches messages to Telegram, manages failure logging, and handles de-duplication and re-alert suppression.
- **Health & Deadman Monitoring (`ticket_sniper.health.deadman`)**: `run_deadman_switch_check` verifies that polling cycles have completed within `DEADMAN_HOURS`. If stalled, generates an operator warning payload directly into `AlertOutbox` under a `deadman:tier2*` de-dupe key.
- **Demo & Fixtures (`ticket_sniper.demo.seed`)**: `seed_demo_data` provides fixture-backed events and rules for Dodger Stadium and Hollywood Bowl for offline prototype testing.

### 4. Operator Web Interface (`ticket_sniper.web.app`)
- FastAPI web service serving an operator dashboard using Jinja2 templates.
- Renders tracked events, current active listings, gate evaluation snapshots, polling runs, rule decisions, and outbox metrics.
- Implements manual trigger routes for executing immediate event polls directly from the browser.

## Canonical entry points
- **Web Application & API**: `ticket_sniper.web.app:app` launched via `uvicorn ticket_sniper.web.app:app --host 0.0.0.0 --port 8000`.
  - `GET /`: Operator dashboard displaying active events, listings, gate snapshots, poll runs, rule decisions, and outbox statistics.
  - `GET /health`: HTTP service health check probe returning service status.
  - `POST /events/{source}/{source_event_id}/poll`: Manual trigger endpoint initiating an immediate polling, gating, and rule evaluation pass for a specific event.
- **Background Scheduler**: APScheduler jobs configured within the application runtime executing recurring discovery sweeps, event polling, deadman health checks (`run_deadman_switch_check`), and outbox draining (`process_pending_outbox`).
- **Database Migrations**: `alembic upgrade head` executed from repository root against target SQLite database.
- **Container Service**: `docker compose up -d` starting the `ticket-sniper` containerized environment.
- **Test Suite**: `pytest` utilizing `tests/conftest.py` with automatic in-memory or temporary SQLite database isolation and prototype environment flags.
