# Tix

Tix is a personal ticket-deal monitor. It discovers events, watches market data, evaluates user rules, and alerts when a listing looks worth acting on.

## Language

**Tix**:
The project and product. Tix and Ticket Sniper refer to the same system.
_Avoid_: Separate app names for Tix and Ticket Sniper

**Ticket Sniper**:
The older package and UI name for Tix. Use it only where existing code, package names, or user-facing labels still require that wording.
_Avoid_: Treating Ticket Sniper as a separate subsystem

**Source**:
An external ticket marketplace or data provider that supplies event or listing data.
_Avoid_: Vendor, scraper target

**Venue**:
A physical place whose upcoming events may be monitored.
_Avoid_: Location, arena, stadium

**Source Event**:
An event as identified by a Source. It may later be connected to a canonical cross-source event, but the current system primarily operates on source-specific events.
_Avoid_: Event when source identity matters

**Listing**:
A purchasable ticket offer from a Source for a Source Event.
_Avoid_: Ticket, offer

**Rule**:
A user's definition of what counts as a worthwhile Listing, including event scope, section matching, quantity, and maximum all-in price.
_Avoid_: Filter, alert config

**Section Matcher**:
A rule condition that includes or excludes venue sections by raw or normalized section text.
_Avoid_: Section filter

**All-In Price**:
The estimated or observed per-ticket price after fees.
_Avoid_: Price when fees matter

**Fee Model**:
A source or venue-specific model for estimating All-In Price from listed price.
_Avoid_: Fee calculator

**Gate**:
A cheap decision point that decides whether aggregate event data is promising enough to justify deeper listing collection.
_Avoid_: Filter when referring to the staged polling decision

**Poll Run**:
A recorded attempt to collect market data for a Source Event.
_Avoid_: Scrape, job run

**Poll Tier**:
The intensity level for polling. Higher tiers are used for more urgent or promising events.
_Avoid_: Priority, schedule class

**Alert Decision**:
The recorded result of evaluating a Listing against a Rule and prior Alert State.
_Avoid_: Notification

**Alert State**:
The remembered qualification state for a Rule and Listing pair, used to avoid duplicate or noisy alerts.
_Avoid_: Alert cache

**Alert Outbox**:
A durable queue of alert messages waiting to be delivered.
_Avoid_: Telegram queue

**Deadman Check**:
A health check that warns when recent successful high-tier polling is missing.
_Avoid_: Health check when referring to stale polling specifically

**Argus**:
The external fetch broker intended to perform raw or rendered data collection for ticket sources.
_Avoid_: Browser, scraper
<!-- janitor:begin:branches -->
## Branch and Worktree Review
Base: refs/remotes/origin/main @ 6c0262b0909c6c52d0445bfc7ac2490db59223f9
Freshness: current

| Branch | Class | Sources | Merged | Ahead/behind | Worktree | Evidence |
| --- | --- | --- | --- | --- | --- | --- |
| auto-wip/20260912-210939 | abandoned_auto_wip | local | yes | +0/-5 | unattached | subject: Merge pull request #14 from Khamel83/codex/tix-profile-preferences |
| auto-wip/20260914-100623 | abandoned_auto_wip | local | yes | +0/-5 | unattached | subject: Merge pull request #14 from Khamel83/codex/tix-profile-preferences |
| codex/argus-live-integration | active | local, origin/codex/argus-live-integration | yes | +0/-3 | dirty | subject: Fix Tix Argus raw fetch contract |
| codex/tix-complete-product-loop | stale | local, origin/codex/tix-complete-product-loop | no | +1/-8 | unattached | subject: Complete local product loop prototype; paths: .env.example, .github/workflows/test.yml, README.md, docker-compose.yml, docs/AUDIT.md |
| codex/tix-repo-cleanup-20260729 | stale | origin/codex/tix-repo-cleanup-20260729 | no | +1/-12 | unattached | subject: chore: normalize tix repository root; paths: .env.example, .gitignore, CONTEXT.md, Dockerfile, GitHub/tix/.env.example |
| codex/maya-1559ea9e70f6 | stale | origin/codex/maya-1559ea9e70f6 | no | +2/-13 | unattached | subject: fix: bound scheduled SeatGeek pagination; paths: GitHub/tix/README.md, GitHub/tix/tests/test_seatgeek_discovery.py, GitHub/tix/ticket_sniper/config.py, GitHub/tix/ticket_sniper/discovery/seatgeek.py, GitHub/tix/ticket_sniper/scheduler/engine.py |
| janitor/docs-6da9e0d5b47f825141b1e8973f8e78ba325b8ecf | active | origin/janitor/docs-6da9e0d5b47f825141b1e8973f8e78ba325b8ecf | yes | +0/-1 | unattached | subject: docs: reconcile repository context and TODOs |
| main | stale | local, origin/main | yes | +0/-5 | clean | subject: Merge pull request #14 from Khamel83/codex/tix-profile-preferences |
<!-- janitor:end:branches -->
