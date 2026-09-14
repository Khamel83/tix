# LLM-OVERVIEW — tix
> Current compressed briefing. Updated 2026-09-13. Agent behavior is defined in `AGENTS.md`. This derived file is not an independent authority.

## What this repo is
`tix` (internally packaged under `ticket_sniper`) is a self-hosted, local-first personal ticket deal monitor built for unattended homelab execution. It discovers live events via SeatGeek, records listing prices and venue/event aggregate statistics, evaluates event-level gate thresholds to trigger deep listing collection, evaluates multi-criteria listing rules, manages alert decisions with deduplication/outbox semantics, and dispatches notifications via Telegram while maintaining system health deadman checks.

## Machine & Host Ownership
No multi-host or remote infrastructure deployment details are defined in the repository configuration beyond a single-container local homelab Docker setup (`docker-compose.yml` binding host port `127.0.0.1:8000`).

## What is actually built
* **Core Runtime & Dependencies**: Python 3.11+ application using standard setuptools build backend (`pyproject.toml`, version 2.0.0). Depends on `fastapi`, `uvicorn`, `sqlalchemy` (v2), `alembic`, `httpx`, `pydantic-settings`, `apscheduler`, `jinja2`, `curl-cffi`, and `numpy`.
* **Database & Persistence (`ticket_sniper.db`)**:
  * SQLite database configured via `DATABASE_PATH` (defaults to `/data/tickets.sqlite3` in Docker). Managed with Alembic migrations (`alembic/`).
  * Models include `Venue`, `SourceEvent`, `EventPriceSnapshot`, `Listing`, `ListingPriceHistory`, `Rule`, `RuleSectionMatcher`, `AlertDecision`, `AlertOutbox`, and `ProfilePreference`.
* **Subsystems & Modules (`ticket_sniper/`)**:
  * **Discovery (`ticket_sniper.discovery`)**: `SeatGeekDiscovery` dynamically queries/upserts venue targets and scheduled events.
  * **Profiles (`ticket_sniper.profiles`)**: Configurable profile preferences (`ProfileSpec`, `VenuePreference`, `seed_profile`) supporting venue and team/sports preferences.
  * **Gates (`ticket_sniper.gates`)**: `evaluate_event_gate` checks aggregate snapshot statistics against event thresholds to determine whether to trigger deep listing collection.
  * **Rules Evaluator (`ticket_sniper.rules`)**: Evaluates section matchers, exact quantity splits, all-in unit prices, order total thresholds, fee model confidence, and rule fingerprints (`compute_rule_fingerprint`).
  * **Alerts & Outbox (`ticket_sniper.alerts`, `ticket_sniper.notifications`)**: Evaluates rule decisions, prevents duplicate alerts, handles re-alert logic, and writes durable `AlertOutbox` rows. `process_pending_outbox` processes pending outbox rows via Telegram API (gracefully handles/marks placeholder credentials).
  * **Health & Deadman (`ticket_sniper.health`)**: Deadman switch checks (`run_deadman_switch_check`) enqueue outbox rows upon missing or stale checks (`deadman:tier2`).
  * **Demo & Prototyping (`ticket_sniper.demo`)**: Local prototype features supporting mock fixtures (`seed_demo_data`) for Dodger Stadium and Hollywood Bowl.
  * **Web & Operator Dashboard (`ticket_sniper.web`)**: FastAPI web server (`app`) rendering Jinja2 templates displaying active events, listings, gate snapshots, poll runs, rule decisions, and manual poll triggers (`POST /events/{source}/{source_event_id}/poll`).
* **Containerization & Deployment**:
  * `Dockerfile` and `docker-compose.yml` defining `ticket-sniper` service with standard healthcheck endpoint (`GET /health`). Environment configuration via `.env` (`SEATGEEK_CLIENT_ID`, `TELEGRAM_BOT_TOKEN`, `TELEGRAM_CHAT_ID`, `ARGUS_BASE_URL`, `GATE_MARGIN`, `DEADMAN_HOURS`, `TIX_PROTOTYPE_MODE`).

## Canonical entry points
* **Web Dashboard & API**: `ticket_sniper.web.app:app` (FastAPI web server listening on port 8000). Health check at `GET /health`.
* **Database Session**: `ticket_sniper.db.session:SessionLocal` and `engine`.
* **Event Discovery**: `ticket_sniper.discovery.seatgeek.SeatGeekDiscovery`.
* **Outbox Drain Worker**: `ticket_sniper.notifications.worker.process_pending_outbox()`.
* **Deadman Check**: `ticket_sniper.health.deadman.run_deadman_switch_check()`.
* **Test Suite**: Run `pytest` against `tests/` covering alerts, deadman checks, event polling, gate evaluator, listing collection, notifications, profiles, rule evaluator, and dashboard routes.
