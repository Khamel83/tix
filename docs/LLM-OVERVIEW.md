# LLM-OVERVIEW — tix
> Current compressed briefing. Updated 2026-09-19. Agent behavior is defined in `AGENTS.md`. This derived file is not an independent authority.

## What this repo is
Tix is a self-hosted, local-first personal ticket deal monitor built for unattended homelab operation (project `tix` v2.0.0, Python package `ticket_sniper`). `ticket_sniper` is the internal package and legacy UI name for the project; Tix and Ticket Sniper designate the same system. The system automates secondary ticket market deal hunting through scheduled event discovery (SeatGeek), aggregate statistical price gate evaluation, deep listing collection, rule-based deal evaluation (section matching, quantity splits, all-in fee modeling), deduplicated alert outbox queuing, Telegram alert dispatch, and operator dashboard inspection. It currently functions as an operational local prototype of the complete product loop.

## Machine & Host Ownership
There is no multi-host information available; the service is configured for single-host local homelab deployment via Docker Compose.

## What is actually built
- **Core Runtime & Packaging (`pyproject.toml`, `docker-compose.yml`, `Dockerfile`)**:
  - Python >=3.11 package `ticket_sniper` built with `setuptools>=61.0`.
  - Core dependencies: `fastapi>=0.110.0`, `uvicorn[standard]>=0.28.0`, `sqlalchemy>=2.0.28`, `alembic>=1.13.1`, `httpx>=0.27.0`, `pydantic-settings>=2.2.1`, `apscheduler>=3.10.4`, `jinja2>=3.1.3`, `curl-cffi>=0.6.2`, and `numpy>=1.26.4`.
  - Testing suite dependencies: `pytest>=8.1.1`, `pytest-asyncio>=0.23.6`.
  - Containerization via `docker-compose.yml` defining the `ticket-sniper` service (container `ticket_sniper`), publishing `127.0.0.1:8000:8000`, mounting named volume `sniper_data:/data`, and executing automated healthchecks via `curl -f http://localhost:8000/health`.

- **Configuration Layer (`ticket_sniper/config.py`)**:
  - Environment-backed Pydantic settings:
    - `SEATGEEK_CLIENT_ID`: Client ID for SeatGeek event and venue discovery.
    - `TELEGRAM_BOT_TOKEN` & `TELEGRAM_CHAT_ID`: Credentials for dispatching deal alerts.
    - `ARGUS_BASE_URL` & `ARGUS_API_KEY`: Endpoint and authentication for the Argus listing collector.
    - `TZ_DISPLAY`: Display timezone (default: `America/Los_Angeles`).
    - `TIER2_MAX_REQUESTS_PER_DAY`: Daily quota budget for deep listing retrieval (default: 600).
    - `GATE_MARGIN`: Statistical price threshold margin for passing the preliminary gate (default: 0.15).
    - `DEADMAN_HOURS`: Staleness threshold for deadman switch warnings (default: 6).
    - `TIX_PROTOTYPE_MODE`: Toggle for offline/seeded prototype mode (default: 0).
    - `DATABASE_PATH`: SQLite database file path (default: `/data/tickets.sqlite3`).

- **Database Models & Persistence (`ticket_sniper/db/`, `alembic/`)**:
  - SQLite persistence layer managed with SQLAlchemy 2 declarative models and Alembic versioning (`alembic.ini`, `alembic/env.py`).
  - `Venue`: Target venue metadata, aliases, and source IDs.
  - `SourceEvent`: Monitored event records keyed by provider (`source`) and external event ID (`source_event_id`).
  - `EventPriceSnapshot`: Aggregate pricing records capturing `lowest_price`, timestamp, and `gate_decision`.
  - `Rule` & `RuleSectionMatcher`: User deal criteria, section matchers, budget constraints, and rule fingerprinting (`compute_rule_fingerprint`).
  - `AlertOutbox`: Durable transactional alert queue storing `payload_json`, `dedupe_key`, delivery status (`pending`, `sent`, `failed`, `skipped_no_credentials`), retry counts, error messages, and timestamps.
  - Active listing state tracking and historical price tracking records.

- **Profile Preferences & Venue Targeting (`ticket_sniper/profiles/preferences.py`)**:
  - Configurable profile definitions (`ProfileSpec`, `VenuePreference`, `seed_profile`) specifying monitored sports, teams, and targeted venues (e.g., Dodger Stadium, Hollywood Bowl).

- **Event Discovery Subsystem (`ticket_sniper/discovery/seatgeek.py`)**:
  - `SeatGeekDiscovery`: Interacts with SeatGeek's API to upsert monitored target venues (`_upsert_target_venues`) and poll upcoming scheduled events into `SourceEvent`.
  - Dynamic event polling scheduler monitoring upcoming event schedules.

- **Statistical Gate Evaluation (`ticket_sniper/gates/evaluator.py`)**:
  - `evaluate_event_gate(source, source_event_id, snapshot)`: Evaluates aggregate event price metrics against `GATE_MARGIN` to decide if detailed listing collection should execute (`should_collect_listings`), emitting decisions such as `pass` or `insufficient_data`.

- **Deep Listing Collection & Argus Integration (`ticket_sniper/argus/`)**:
  - Tier-2 deep listing retrieval client using HTTPX and `curl-cffi` against `ARGUS_BASE_URL` subject to daily rate limits (`TIER2_MAX_REQUESTS_PER_DAY`).
  - Listing parser normalizing section, row, quantity, price, and split availability.

- **Fee Modeling & Rule Evaluation (`ticket_sniper/fee_model/`, `ticket_sniper/rules/evaluator.py`)**:
  - `fee_model`: Calculates all-in unit prices and order totals with platform fee structures and fee confidence estimates.
  - `evaluator.py`: Matches parsed listings against active `RuleSectionMatcher` configurations, validates exact quantity split rules, verifies total order cost against budget limits, and enforces rule fingerprints.

- **Alerting & Notification Outbox Worker (`ticket_sniper/notifications/worker.py`, `ticket_sniper/alerts/`)**:
  - Transactional alert enqueueing with deterministic `dedupe_key` generation to prevent duplicate notifications and handle re-alerts.
  - `process_pending_outbox()`: Asynchronous worker that drains `AlertOutbox` rows, dispatches alerts via Telegram, records errors and retry metadata, and sets status to `skipped_no_credentials` when credentials are unset or placeholder values.

- **Health & Deadman Monitoring (`ticket_sniper/health/deadman.py`)**:
  - `run_deadman_switch_check()`: Verifies pipeline run freshness against `DEADMAN_HOURS`. Stalls enqueue an `AlertOutbox` row with dedupe key `deadman:tier2*` and text "Ticket-Sniper Operator Alert" instead of sending un-queued notifications directly.

- **Operator Web Dashboard (`ticket_sniper/web/app.py`)**:
  - FastAPI web server utilizing Jinja2 templates.
  - Routes:
    - `GET /`: Operator dashboard showing active monitored events, listings, gate snapshots, poll runs, deal decisions, outbox status, and profile preferences.
    - `GET /health`: Healthcheck endpoint for container orchestration.
    - `POST /events/{source}/{source_event_id}/poll`: Manual trigger executing the full prototype loop (gate check, listing collection, rule evaluation, outbox queuing).

- **Scheduler & Prototype Fixtures (`ticket_sniper/demo/seed.py`)**:
  - APScheduler managing recurrent tasks: discovery polling, dynamic event polling, outbox processing, and deadman checks.
  - Offline fixture support (`TIX_PROTOTYPE_MODE=1`) seeding test events (`demo-dodgers-001`, `demo-hollywoodbowl-001`) via `seed_demo_data` for self-contained testing.

## Canonical entry points
- **Web Dashboard & API Server**: `uvicorn ticket_sniper.web.app:app --host 0.0.0.0 --port 8000` (FastAPI app in `ticket_sniper/web/app.py`).
- **Container Deployment**: `docker-compose up` using `docker-compose.yml`.
- **Database Migrations**: `alembic upgrade head` managed via `alembic.ini` and `alembic/`.
- **Notification Outbox Worker**: `ticket_sniper.notifications.worker:process_pending_outbox`.
- **Deadman Health Check**: `ticket_sniper.health.deadman:run_deadman_switch_check`.
- **Discovery Polling**: `ticket_sniper.discovery.seatgeek.SeatGeekDiscovery`.
- **Test Suite**: `pytest` executing tests under `tests/` configured with `pytest-asyncio` via `pyproject.toml`.
