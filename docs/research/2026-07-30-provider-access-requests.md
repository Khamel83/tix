# Provider Access Requests

Date: 2026-07-30

Use these only for zero-cost exact Listing-level feasibility. Do not ask for paid plans, anti-bot services, proxy plans, or commercial feeds.

## StubHub

Primary contact from public docs:

- `affiliates@stubhub.com` for buyer-facing apps / affiliate partner questions.
- `api.support@stubhub.com` is seller-tool oriented; use only if redirected.

Subject:

```text
Question about zero-cost API access for public event listings
```

Body:

```text
Hi StubHub team,

I am evaluating whether StubHub's current API can support a small personal, non-commercial ticket availability monitor.

I need to know whether a no-cost API access path can retrieve public buyer-side marketplace listings for a real event using application-only OAuth. This is not seller inventory management and not my own listings.

Required per-listing fields:

- event ID or event URL
- listing ID or stable listing URL
- section
- row or seat group when available
- quantity available
- allowed split quantities when available
- per-ticket listed price
- fee fields or all-in price fields available before checkout
- currency
- delivery type when available
- direct listing or buy URL

Questions:

1. Is buyer-side public marketplace listing search available through the current StubHub API?
2. If yes, which production endpoint searches listings by event ID?
3. Can that endpoint be called with application-only/client-credentials OAuth, or does it require user-login OAuth?
4. Which scopes are required?
5. Is this access available at zero cost for a small personal/prototype application?
6. What are the polling/rate-limit and caching requirements for unattended monitoring?
7. Is there a sandbox endpoint with realistic listing fixture data for testing?

If this is not available without paid/commercial access, that is fine; I just need a clear answer before building against the API.

Thanks.
```

## Ticketmaster

Use only to verify whether a normal free developer account can access exact availability. Based on docs, expect "no" unless partner-enabled.

Primary contacts from public docs:

- `devportalinquiry@ticketmaster.com` for Inventory Status.
- Partner/API contact forms for Partner API / Top Picks / Availability.

Subject:

```text
Question about free developer access to exact seat availability APIs
```

Body:

```text
Hi Ticketmaster Developer team,

I am evaluating whether a small personal, non-commercial ticket availability monitor can use a normal free Ticketmaster developer account for exact seat/listing availability.

Discovery API appears to provide event discovery, price ranges, event URLs, and venue data. I need to confirm whether any no-cost normal developer account can access exact available inventory for a real event.

Required fields:

- event ID or event URL
- offer/listing/ticket ID
- section
- row
- seat or seat group when exposed
- quantity available
- allowed quantities/splits when available
- per-ticket face value
- fees or all-in price fields
- reserve/buy URL or reserve path

Are Top Picks, Availability, Offers, or any equivalent exact-availability endpoint available to a normal no-cost developer account, or are those restricted to Partner API / channel partner / open inventory affiliate enablement?

If restricted, can you confirm that Discovery API alone cannot provide exact available seat/listing rows with price/fee fields?

Thanks.
```

## SeatGeek

Use only to verify whether the public developer API has any listing-level endpoint. Current evidence says event/venue/performer/recommendation access only, while the no-cost Argus path is blocked by upstream 403.

Contact:

- SeatGeek developer/support channel or seller-specific `sellers@seatgeek.com` only if listing-for-sale questions are relevant.

Subject:

```text
Question about public API access to exact event listings
```

Body:

```text
Hi SeatGeek team,

I am evaluating whether the SeatGeek developer API can support a small personal, non-commercial ticket availability monitor.

I need exact public buyer-side listings for a real event, not just event discovery or aggregate price statistics.

Required per-listing fields:

- event ID or event URL
- listing ID or stable listing URL
- section
- row or seat group when available
- quantity available
- allowed split quantities when available
- per-ticket listed price
- fee fields or all-in price fields available before checkout
- direct listing or buy URL

Does the current public/developer API expose this exact listing inventory at zero cost for a personal prototype? If so, which endpoint and access scope should I use?

If the public API only covers events, performers, venues, recommendations, and aggregate pricing, please confirm that exact listing inventory requires partner/commercial access or another authorized path.

Thanks.
```

## AXS

Use only if a contact route is found. Current public material points to venue/partner integrations, not self-serve buyer inventory.

Subject:

```text
Question about no-cost API access to AXS event inventory
```

Body:

```text
Hi AXS team,

I am evaluating whether AXS offers any no-cost developer access for a small personal, non-commercial ticket availability monitor.

I need buyer-side exact inventory for AXS event URLs, not venue/partner redemption or seller tooling.

Required per-listing fields:

- event ID or event URL
- listing ID or stable listing URL
- section
- row or seat group when available
- quantity available
- allowed split quantities when available
- per-ticket listed price
- fee fields or all-in price fields available before checkout
- direct listing or buy URL

Is there any self-serve or no-cost API access path for this use case? If not, is buyer-side exact inventory limited to official partner/venue/commercial integrations?

Thanks.
```
