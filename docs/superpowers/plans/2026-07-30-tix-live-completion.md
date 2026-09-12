# Tix Live Completion Implementation Plan

> **For agentic workers:** REQUIRED SUB-SKILL: Use superpowers:subagent-driven-development (recommended) or superpowers:executing-plans to implement this plan task-by-task. Steps use checkbox (`- [ ]`) syntax for tracking.

**Goal:** Move Tix from a verified local prototype to a live, operator-editable homelab service, while keeping paid/session-gated SeatGeek inventory capture isolated until access is authorized.

**Architecture:** Complete all work that does not require paid anti-bot/proxy access or a working SeatGeek session first: profile/rule editing, source discovery visibility, fee-model calibration, operational hardening, and deployment verification. Keep listing capture behind `ticket_sniper/listings/collector.py` and `ticket_sniper/argus/client.py` so the final SeatGeek inventory cutover is a small contract test plus parser/access update.

**Tech Stack:** Python 3.11+, FastAPI, SQLAlchemy, SQLite, Alembic, APScheduler, Jinja2, pytest, pytest-asyncio, httpx, Docker Compose.

## Global Constraints

- Work from `/Volumes/2TB_SSD/GitHub/tix`.
- Start execution from `origin/main` in an isolated branch or worktree.
- Do not print secrets or real environment values.
- Stage explicit paths only; do not use `git add -A`.
- Preserve existing domain language: Tix and Ticket Sniper are one system.
- Use `.venv/bin/python -m pytest` for local validation.
- Keep `TIX_PROTOTYPE_MODE=1` fixture behavior working throughout.
- Treat live SeatGeek inventory capture as gated until paid anti-bot/proxy access or a working SeatGeek session credential is authorized.
- Before claiming completion, verify local tests, Alembic migration, Docker Compose config, dashboard smoke, and a live or stubbed Argus contract test.

---

## Current Status

Tix can already run the full local prototype loop with deterministic fixture data:

1. Seed profile preferences, venues, demo events, rules, and listings.
2. Poll fixture event stats.
3. Run the gate.
4. Collect fixture-backed listings.
5. Persist current listings and listing price history.
6. Evaluate rules.
7. Write alert decisions.
8. Queue durable outbox messages.
9. Show profile, event, listing, poll, decision, and outbox state in the dashboard.

The remaining work is not one big blocked item. Most of it can be done without live SeatGeek inventory access.

Argus is no longer the engineering blocker as of the reported production deployment:

- Production SHA: `6c5bd0d16bdc041baecbb3bd13259f21174a98b6`.
- Health returns `200`.
- Authenticated `/api/fetch-raw` is operational.
- Missing or invalid auth returns `401`.
- Real SeatGeek requests fail truthfully with upstream `403`, not fake success or internal `502`.
- Production and known-good Argus states match, and both Argus containers are healthy.
- All required Argus, Tix, and Homelab PRs are merged.

The remaining live-source blocker is a non-empty SeatGeek inventory body. SeatGeek DataDome protection blocks the currently available free residential browser path. This is a paid-spend/session-credential stop condition, not remaining Argus engineering work.

## Exact Live Inventory Readiness Contract

Tix will be up and running against live listing capture if Argus plus the authorized SeatGeek access path provides this:

### Required Endpoint

`POST {ARGUS_BASE_URL}/api/fetch-raw`

### Required Auth

Accept either:

```http
X-API-Key: <ARGUS_API_KEY>
```

or:

```http
Authorization: Bearer <ARGUS_API_KEY>
```

Tix currently sends `X-API-Key` only.

### Required Request Body

```json
{
  "url": "https://seatgeek.com/<real-event-path>",
  "render": "browser",
  "cache": false,
  "extractors": ["raw_html"],
  "impersonate": "chrome",
  "egress": "residential",
  "timeout_seconds": 25,
  "headers": {}
}
```

The exact values can be negotiated, but Argus must support a mode that returns the raw response body or rendered page body for the supplied URL.

### Required Success Response

```json
{
  "status": "ok",
  "http_status": 200,
  "final_url": "https://seatgeek.com/<final-event-path>",
  "headers": {},
  "body": "{\"listings\":[...]}",
  "body_sha256": "sha256-hex-or-null",
  "render_mode_used": "browser",
  "extractor_used": "raw_html",
  "egress_used": "residential",
  "elapsed_ms": 1234,
  "from_cache": false
}
```

Minimum viable fields for Tix:

- `status == "ok"`
- `body` is non-empty
- `body` contains listing data that `SeatGeekAdapter.parse_inventory(...)` can parse, or contains stable embedded SeatGeek inventory JSON that Tix can extract with a parser update
- `http_status` is `200` or another explicit source HTTP status

### Required Failure Response

```json
{
  "status": "error",
  "http_status": 403,
  "body": "",
  "elapsed_ms": 1200
}
```

Argus should not return HTTP 200 with an ambiguous empty success. If blocked, challenged, timed out, or unauthenticated, return `status: "error"` and preserve the source `http_status` when known.

### Required Operational Proof

Argus has already been reported healthy and operational. Before final cutover, prove these commands or equivalent checks pass with redacted output:

```bash
curl -fsS "$ARGUS_BASE_URL/health"
```

Expected: healthy response.

```bash
curl -fsS \
  -H "X-API-Key: $ARGUS_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"url":"https://seatgeek.com","render":"browser","cache":false,"extractors":["raw_html"],"impersonate":"chrome","egress":"residential","timeout_seconds":25,"headers":{}}' \
  "$ARGUS_BASE_URL/api/fetch-raw"
```

Expected for a generic non-SeatGeek page:

- HTTP transport succeeds.
- JSON has `status: "ok"`.
- JSON has non-empty `body`.
- JSON includes `elapsed_ms`.

Expected for a real SeatGeek event page after the access gate is resolved:

- HTTP transport succeeds.
- JSON has `status: "ok"`.
- JSON has non-empty `body`.
- `body` includes enough listing or page data for Tix to parse.

Current known SeatGeek result before the access gate is resolved:

- Argus returns a truthful upstream `403`.
- Tix must record this as a capture failure and must not claim live inventory success.

If Argus cannot expose `/api/fetch-raw`, then it must provide an equivalent endpoint and response shape. Tix will only need a small adapter update if the equivalent endpoint accepts `url`, returns raw/rendered body, preserves source status, and fails explicitly.

## File Structure

- Modify `ticket_sniper/argus/client.py`: add health check, richer metadata capture, and support for Bearer auth if needed.
- Modify `ticket_sniper/argus/models.py`: pin the request/response contract used by Tix.
- Modify `ticket_sniper/listings/collector.py`: fetch by stored `SourceEvent.event_url`, record Argus metadata on `PollRun`, and keep fixture fallback.
- Modify `ticket_sniper/sources/seatgeek.py`: parse live Argus/SeatGeek payloads once real body shape is known.
- Create `tests/test_argus_contract.py`: contract tests using a local stub server or monkeypatched `httpx`.
- Create or modify `ticket_sniper/web/forms.py`: simple validation helpers for dashboard profile/rule edits.
- Modify `ticket_sniper/web/app.py` and templates: add editable profile, venue, rule, and operational screens.
- Add Alembic migrations only when persisted columns/tables change.
- Update `README.md`, `docs/AUDIT.md`, and `.env.example`.

## Task 1: Argus Boundary Contract In Tix

**Files:**
- Modify: `ticket_sniper/argus/client.py`
- Modify: `ticket_sniper/argus/models.py`
- Test: `tests/test_argus_contract.py`

**Interfaces:**
- Produces: `async def ArgusClient.health() -> dict`
- Produces: `async def ArgusClient.fetch_raw(request: FetchRawRequest) -> FetchRawResponse`

- [ ] Write tests for `FetchRawRequest` serializing the exact body Tix expects.
- [ ] Write tests for successful `fetch_raw` parsing `status`, `http_status`, `body`, `body_sha256`, `render_mode_used`, `extractor_used`, `egress_used`, `elapsed_ms`, and `from_cache`.
- [ ] Write tests for explicit error responses and transport exceptions.
- [ ] Add optional Bearer auth support while preserving `X-API-Key`.
- [ ] Add a health method that calls `/health` or `/api/health`, depending on the verified Argus route.
- [ ] Run `tests/test_argus_contract.py`.
- [ ] Commit as `test: pin argus fetch raw contract`.

## Task 2: Live Listing URL Selection Without Argus

**Files:**
- Modify: `ticket_sniper/listings/collector.py`
- Test: `tests/test_listing_collection.py`

**Interfaces:**
- Consumes: `SourceEvent.event_url`
- Produces: `async def resolve_listing_capture_url(source: str, source_event_id: str) -> str`

- [ ] Write a failing test that a real `SourceEvent.event_url` is used for live Argus capture.
- [ ] Write a failing test that fixture demo IDs still use local JSON in prototype mode.
- [ ] Implement `resolve_listing_capture_url(...)` by loading `SourceEvent.event_url` from the database.
- [ ] Change `_fetch_live_argus_payload(...)` to accept a URL, not fabricate `https://seatgeek.com/events/{source_event_id}`.
- [ ] Run `tests/test_listing_collection.py`.
- [ ] Commit as `fix: capture listings from stored event urls`.

## Task 3: Operator Editable Profiles

**Files:**
- Modify: `ticket_sniper/profiles/preferences.py`
- Modify: `ticket_sniper/web/app.py`
- Modify: `ticket_sniper/web/templates/dashboard.html`
- Test: `tests/test_profiles.py`
- Test: `tests/test_web_dashboard.py`

**Interfaces:**
- Produces: `async def update_profile_preferences(slug: str, payload: dict) -> dict`
- Produces dashboard POST route for profile updates.

- [ ] Write tests for adding, disabling, and reordering profile venues.
- [ ] Write tests for adding, disabling, and reordering sports.
- [ ] Write dashboard tests for editing the default profile.
- [ ] Implement fail-closed validation: blank names rejected, unknown source rejected, preferred quantity must be positive.
- [ ] Use soft-disable for removed sports/venues instead of deleting rows.
- [ ] Show update result in the dashboard.
- [ ] Run profile and dashboard tests.
- [ ] Commit as `feat: edit profile preferences`.

## Task 4: Operator Editable Rules

**Files:**
- Modify: `ticket_sniper/rules/evaluator.py`
- Create: `ticket_sniper/rules/preferences.py`
- Modify: `ticket_sniper/web/app.py`
- Modify: `ticket_sniper/web/templates/dashboard.html`
- Test: `tests/test_rule_evaluator.py`
- Test: `tests/test_web_dashboard.py`

**Interfaces:**
- Produces: `async def upsert_rule(payload: dict) -> dict`
- Produces dashboard POST route for rule create/update.

- [ ] Write tests for creating venue-scoped rules from dashboard payloads.
- [ ] Write tests for rule matcher include/exclude edits.
- [ ] Write tests that rule fingerprint changes when price, quantity, or section matchers change.
- [ ] Implement rule form validation for quantity, max unit price, max order total, matcher action, and matcher type.
- [ ] Show active rules and matchers on the dashboard.
- [ ] Run rule and dashboard tests.
- [ ] Commit as `feat: edit deal rules`.

## Task 5: Fee Model Calibration Without Argus

**Files:**
- Create: `ticket_sniper/fee_model/calibration.py`
- Modify: `ticket_sniper/rules/evaluator.py`
- Modify: `ticket_sniper/web/app.py`
- Test: `tests/test_fee_model.py`

**Interfaces:**
- Produces: `async def record_fee_observation(payload: dict) -> dict`
- Produces: `def estimate_all_in_price(listed_price: float, fee_model: FeeModel, safety_margin_pct: float) -> tuple[float, str]`

- [ ] Write tests for recording manual listed-vs-all-in fee observations.
- [ ] Write tests for updating venue-specific fee model sample count and confidence.
- [ ] Write tests for estimating all-in price from listed price using safety margin.
- [ ] Wire evaluator to use fee estimate only when `unit_price_all_in` is missing.
- [ ] Keep direct all-in listing prices preferred over estimates.
- [ ] Add dashboard display for fee confidence and observations.
- [ ] Run fee, rule, and dashboard tests.
- [ ] Commit as `feat: calibrate fee estimates`.

## Task 6: Operational Deployment Hardening

**Files:**
- Modify: `ticket_sniper/notifications/worker.py`
- Modify: `ticket_sniper/health/deadman.py`
- Modify: `ticket_sniper/web/app.py`
- Modify: `docker-compose.yml`
- Modify: `README.md`
- Test: `tests/test_notifications.py`
- Test: `tests/test_deadman.py`

**Interfaces:**
- Produces status surfaces for outbox, deadman, scheduler jobs, and transport failures.

- [ ] Write tests for Telegram placeholder credentials producing skipped rows without retry spam.
- [ ] Write tests for real-send failure preserving `last_error` and `next_attempt_at`.
- [ ] Add dashboard section for scheduler and transport status.
- [ ] Verify Docker Compose starts with migration before app boot.
- [ ] Add README production runbook for local homelab deployment.
- [ ] Run notification, deadman, dashboard, and Compose checks.
- [ ] Commit as `chore: harden operations status`.

## Task 7: Final Argus Integration

**Files:**
- Modify: `ticket_sniper/argus/client.py`
- Modify: `ticket_sniper/listings/collector.py`
- Modify: `ticket_sniper/sources/seatgeek.py`
- Test: `tests/test_argus_contract.py`
- Test: `tests/test_listing_collection.py`

**Interfaces:**
- Consumes: verified Argus `/api/fetch-raw` or equivalent.
- Produces: live listing capture from real SeatGeek event URLs.

- [ ] Run the Argus readiness curl checks from this plan.
- [ ] Save a redacted sample Argus SeatGeek event response as `tests/fixtures/argus_seatgeek_event_live_sample.json`.
- [ ] Write parser tests against the redacted sample.
- [ ] Update `SeatGeekAdapter.parse_inventory(...)` to extract listings from the live body shape.
- [ ] Record Argus metadata onto `PollRun`: `argus_status`, `extractor_used`, `egress_used`, `http_status`, `capture_reference`.
- [ ] Keep failure behavior fail-closed: no fake success if Argus returns empty body or parse fails.
- [ ] Run listing collection against one real low-risk event in a local DB with alert sending disabled.
- [ ] Commit as `feat: collect live listings through argus`.

## Task 8: End-To-End Release Verification

**Files:**
- Modify: `docs/AUDIT.md`
- Modify: `README.md`

**Interfaces:**
- Produces: current source-backed completion report.

- [ ] Run `.venv/bin/python -m pytest`.
- [ ] Run `.venv/bin/python -m compileall ticket_sniper`.
- [ ] Run `DATABASE_PATH=/tmp/tix-live-release.sqlite3 .venv/bin/alembic upgrade head`.
- [ ] Run `SEATGEEK_CLIENT_ID= TELEGRAM_BOT_TOKEN= TELEGRAM_CHAT_ID= ARGUS_BASE_URL= ARGUS_API_KEY= docker compose config`.
- [ ] Run prototype seed and dashboard smoke with `TIX_PROTOTYPE_MODE=1`.
- [ ] Run Argus contract smoke with redacted output.
- [ ] Run one live listing capture with alert sending disabled.
- [ ] Update audit docs with exact verified SHA, commands, and remaining gaps.
- [ ] Open PR with verification evidence.

## Work We Can Do Before SeatGeek Inventory Access Is Authorized

- Argus request/response contract tests using stubs.
- Correct Tix live capture URL selection to use `SourceEvent.event_url`.
- Profile editor.
- Rule editor.
- Manual fee observation and fee-estimate fallback.
- Operational dashboard hardening.
- Docker/Alembic/startup polish.
- Telegram/outbox/deadman verification with placeholder and mocked credentials.
- Parser scaffolding once a redacted successful SeatGeek inventory body is available.

## Work That Should Wait For Paid/Session-Gated SeatGeek Access

- Real SeatGeek live inventory parser finalization.
- Anti-bot/proxy/session tuning for successful SeatGeek inventory retrieval.
- Production-like live capture smoke.
- Claims that Tix is live-source operational.

## Self-Review

- Spec coverage: plan separates Argus-independent work from final Argus integration and states the exact Argus contract needed.
- Placeholder scan: no task relies on undefined future behavior except the intentionally gated live Argus response sample.
- Type consistency: new interfaces are named in the tasks that produce and consume them.
