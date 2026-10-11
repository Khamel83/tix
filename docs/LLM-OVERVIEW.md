# LLM-OVERVIEW — tix
> Current compressed briefing. Updated 2026-10-04. Agent behavior is defined in `AGENTS.md`. This derived file is not an independent authority.

## What this repo is

**tix** (v2.0.0) is a self-hosted, local-first personal ticket deal monitor built for unattended homelab operation. It discovers events from SeatGeek, evaluates them against configurable rules and price gates, and sends Telegram alerts when deals match. The older package name **Ticket Sniper** refers to the same project — they are not separate systems. The Python package namespace remains `ticket_sniper`.

The system is a local prototype of the full ticket-deal monitoring loop, currently backed by fixture/demo data for Dodger Stadium and Hollywood Bowl events.

## Machine & Host Ownership

No multi-host information is available. The system runs as a single Docker Compose service (`ticket-sniper`) on one host, bound to `127.0.0.1:8000`, with SQLite persistence at `/data/tickets.sqlite3` via a named volume.

## What is actually built

### Core Stack
- **Language**: Python ≥3.11
- **Web framework**: FastAPI + uvicorn
- **ORM**: SQLAlchemy 2.x with Alembic migrations
- **Scheduler**: APScheduler
- **HTTP clients**: httpx, curl-cffi
- **Config**: pydantic-settings (env-driven)
- **Templating**: Jinja2 (dashboard)
- **Numeric**: numpy

### Package Layout (`ticket_sniper/`)

| Module | Purpose |
|---|---|
| `config.py` | Centralized settings via env vars |
| `db/models.py` | SQLAlchemy ORM models |
| `db/session.py` | `SessionLocal`, `engine` |
| `discovery/seatgeek.py` | `SeatGeekDiscovery` — venue resolution, event upsert, dynamic polling |
| `gates/evaluator.py` | `evaluate_event_gate` — gate decisions from aggregate event stats |
| `rules/evaluator.py` | `compute_rule_fingerprint` — rule matching (section matchers, quantity splits, all-in unit price, order total, fee confidence) |
| `profiles/preferences.py` | `ProfileSpec`, `VenuePreference`, `seed_profile` — configurable sports/venue preferences |
| `fee_model/` | Fee confidence estimation |
| `alerts/` | Alert decisions, duplicate suppression, re-alert handling |
| `notifications/worker.py` | `process_pending_outbox` — Telegram outbox draining |
| `health/deadman.py` | `run_deadman_switch_check` — deadman switch enqueues outbox rows |
| `web/app.py` | FastAPI app — operator dashboard |
| `demo/seed.py` | `seed_demo_data` — fixture events for Dodger Stadium & Hollywood Bowl |
| `argus/` | Argus external API integration |

### Database Models (observed in test imports)
- `Base` — SQLAlchemy declarative base
- `Venue` — target venues
- `SourceEvent` — events from discovery sources
- `Rule` — user-defined deal rules
- `RuleSectionMatcher` — section-level matchers attached to rules
- `EventPriceSnapshot` — price snapshots with gate decisions
- `AlertOutbox` — durable outbox rows (payload_json, dedupe_key, status)

### API Routes (observed in tests)
- `GET /` — operator dashboard (active events, listings, gate snapshots, poll runs, decisions, outbox counts)
- `POST /events/{source}/{event_id}/poll` — manual event polling trigger
- `GET /health` — health check endpoint

### Scheduler Jobs
- Event discovery (SeatGeek venue resolution + event upsert)
- Outbox draining (Telegram notification processing)
- Deadman checks (enqueues alert if Tier-2 polling stalls)
- Dynamic event polling (SeatGeek event polling)

### Configuration (env vars)
| Variable | Default | Purpose |
|---|---|---|
| `SEATGEEK_CLIENT_ID` | — | SeatGeek API client ID |
| `TELEGRAM_BOT_TOKEN` | — | Telegram bot token |
| `TELEGRAM_CHAT_ID` | — | Telegram chat ID |
| `ARGUS_BASE_URL` | — | Argus API base URL |
| `ARGUS_API_KEY` | — | Argus API key |
| `TZ_DISPLAY` | `America/Los_Angeles` | Display timezone |
| `TIER2_MAX_REQUESTS_PER_DAY` | `600` | Rate limit for Tier-2 polling |
| `GATE_MARGIN` | `0.15` | Gate evaluation margin |
| `DEADMAN_HOURS` | `6` | Deadman switch threshold |
| `TIX_PROTOTYPE_MODE` | `0` | Enable fixture-backed prototype mode |
| `DATABASE_PATH` | `/data/tickets.sqlite3` | SQLite file path |

### Docker Compose
Single service `ticket-sniper`, built from local Dockerfile, `restart: unless-stopped`, healthcheck on `/health` (30s interval, 10s timeout, 3 retries, 10s start period), named volume `sniper_data` mounted at `/data`.

### Test Suite
- `test_alert_pipeline.py` — alert decision flow
- `test_deadman.py` — deadman switch enqueues outbox rows
- `test_event_polling.py` — dynamic SeatGeek polling
- `test_gate_evaluator.py` — gate pass/insufficient_data decisions
- `test_listing_collection.py` — listing parsing and persistence
- `test_notifications.py` — outbox processing, credential handling, failure recording
- `test_profiles.py` — profile preference configuration
- `test_rule_evaluator.py` — rule fingerprint computation
- `test_seatgeek_discovery.py` — venue/event upsert
- `test_web_dashboard.py` — dashboard rendering, manual poll route

### Documentation
- `docs/AUDIT.md` — current build audit
- `docs/CONTEXT_AND_PRD.md` — domain language and PRD
- `docs/DATA_DICTIONARY.md` — data model documentation
- `docs/EXTERNAL_RESOURCES.md` — external API references
- `CONTEXT.md` — domain language

## Canonical entry points

- **Web dashboard**: `ticket_sniper/web/app.py` → `app` (FastAPI)
- **Discovery**: `ticket_sniper/discovery/seatgeek.py` → `SeatGeekDiscovery`
- **Gate evaluation**: `ticket_sniper/gates/evaluator.py` → `evaluate_event_gate`
- **Rule evaluation**: `ticket_sniper/rules/evaluator.py` → `compute_rule_fingerprint`
- **Notifications**: `ticket_sniper/notifications/worker.py` → `process_pending_outbox`
- **Deadman**: `ticket_sniper/health/deadman.py` → `run_deadman_switch_check`
- **Demo seed**: `ticket_sniper/demo/seed.py` → `seed_demo_data`
- **Profiles**: `ticket_sniper/profiles/preferences.py` → `ProfileSpec`, `VenuePreference`, `seed_profile`
- **DB session**: `ticket_sniper/db/session.py` → `SessionLocal`, `engine`
- **DB models**: `ticket_sniper/db/models.py` → `Base`, `Venue`, `SourceEvent`, `Rule`, `RuleSectionMatcher`, `EventPriceSnapshot`, `AlertOutbox`
- **Migrations**: `alembic/env.py` + `alembic/versions/`
- **Container**: `docker-compose.yml` → `ticket-sniper` service

<!-- janitor:brief-provenance
{"body_sha256": "eba771f226c3366b0a70727cf15139cce1eb35744cc2ea17cf64d397eb6615d4", "default_branch": "main", "generated_at": "2026-10-04T13:17:53+00:00", "input_dirty": false, "input_hashes": {"README.md": "7e9aa283f24fb74ca4beae36179150ba701b12587bb070d076a04c3f0ce5841b", "docker-compose.yml": "4172bf0cfb7566d313dd8435de4821b296bd00d8e9d64cef595098e62f9b7d8b", "pyproject.toml": "b2fb4d3dae8a68a227049e944395a6ae439f487f0d0a05e5972ccfc87d5124bf", "tests/conftest.py": "c555d96f1ca3956e0bbfb2d67a876bd0cb04085e9a158d4fecec6b181b046a57", "tests/test_deadman.py": "5e80ab747a8fbad5d25b28292bafdac67d8e8761c02334d4898518cf69fb8c5d", "tests/test_gate_evaluator.py": "c5a19143ba09cc05f8461fb4b1e106ad1e937fe12e79347748481e8f309ada7d", "tests/test_notifications.py": "ca62cda5d0a702b05f02974543b21af2068251a05b303bff766161bb352c8b7c", "tests/test_seatgeek_discovery.py": "9473ce7461b9b088da870ea3897937a9d9ad35025f46d5b4c3d1560c9f6b0f30", "tests/test_web_dashboard.py": "50e91be14e8a8815f069169194364281c0f765831fafc75cf00890020c43d076"}, "lifecycle": "live_nonfork", "observed_default_branch_sha": "40c0b61b9e39b6b626e3917d903269fcb81d4d24", "origin_repository": "Khamel83/tix", "prompt_sha256": "c9cb1bf36f8a5889f14d2b45c027e8a532f60655c52765531f5163ec5bb1453a", "repository": "Khamel83/tix", "repository_id": "R_kgDOTlWRqg", "schema": "janitor.brief/v1", "source_observed_at": "2026-10-04T13:17:01+00:00", "source_sha": "9f7cc150e0c8058a8db8a18f3c91eb6c50a60f2b", "source_status": "local_commit", "visibility": "public"}
-->
