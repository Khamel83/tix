# SeatGeek Exact Listing Feasibility

Date: 2026-07-30

## Question

Can a free SeatGeek developer/API path return exact listing-level data for real events unattended, including section, row or seat group, quantity and splits, per-ticket price, fees or all-in price, and a listing/buy URL?

## Short Answer

No, not from the official public/free SeatGeek developer surface verified here.

SeatGeek's public support page says the API can return "events, performers, venues, and recommendations," and directs developers to the developer portal. It does not list public buyer-side listing inventory as an available free API capability. The current developer portal also requires an approved developer account, and the portal text says new unsolicited accounts require manual approval and should email SeatGeek explaining the documentation requested and why.

For Tix, that means SeatGeek can support event discovery and event-level URLs/stats where authorized, but it does not currently provide a proven zero-cost unattended path to exact marketplace listing rows.

## Direct Answers

### Can the free developer/API path return exact listing-level data unattended?

Not proven; treat as no for product planning.

Verified official/public evidence:

- SeatGeek's support article identifies API data categories as events, performers, venues, and recommendations, not listing inventory: <https://support.seatgeek.com/hc/en-us/articles/4409765051283-Can-I-Use-SeatGeek-Data-or-an-API>
- SeatGeek's platform overview describes a "canonical dataset of live events in America" and partner monetization, not exact listing inventory: <https://seatgeek.com/build>
- An unauthenticated request to the official events API on 2026-07-30 returned `403` with `Client is required - visit "https://seatgeek.com/account/develop"`: <https://api.seatgeek.com/2/events?per_page=1>
- An unauthenticated request to a plausible listings route on 2026-07-30 also returned the same client-required `403`, which proves only that a client credential is required; it does not prove public listing access exists after signup: <https://api.seatgeek.com/2/listings?per_page=1>

The exact fields Tix needs are listing-row fields: listing id, section, row, quantity, split quantities, listed price, fee/all-in price, and URL. No public official SeatGeek page found in this pass documents a free endpoint that returns those fields for buyer-side marketplace listings.

### What account/signup is needed?

At minimum, a SeatGeek developer account/app credential is needed.

Evidence:

- The official API terms define the Developer Portal as SeatGeek's public-facing developer portal at <https://developer.seatgeek.com/login>: <https://seatgeek.com/api-terms>
- The public API response for missing credentials says to visit <https://seatgeek.com/account/develop>.
- The current developer portal JavaScript text says new unsolicited developer accounts require manual approval and, if still pending, the applicant should email `tech-architecture@seatgeek.com` with the documentation requested and the reason.
- The portal UI text also describes app credentials, product registration, product-version registration, and "Request Access" flows. This indicates account creation alone is not necessarily enough; product/scope access may require approval.

For Tix, the request to SeatGeek should be explicit: "Can this account/product return buyer-side marketplace listings for real events with section, row or seat group, available quantity/splits, listed price, fees/all-in price, and listing/buy URL unattended?"

### Are listing inventory endpoints public or partner-only?

The public/free official material does not expose listing inventory endpoints. Treat listing inventory as non-public unless SeatGeek grants an approved product/scope or separate agreement.

Evidence:

- SeatGeek's API terms limit use to functionality SeatGeek makes available through documentation and the Developer Portal, and say use outside the granted rights is prohibited: <https://seatgeek.com/api-terms>
- The API terms say SeatGeek may require a separate written agreement or supplemental terms for additional rights, and specifically say professional seller sales-data API rights can depend on SeatGeek's Listing and Sales API Agreement, Seller Direct Handbook, or other applicable terms: <https://seatgeek.com/api-terms>
- The terms include a partner/vendor provision for access to SeatGeek's ticketing platform only for purposes agreed between SeatGeek and a business partner: <https://seatgeek.com/api-terms>
- The same terms prohibit automated scraping/data mining of SeatGeek site content and prohibit circumventing technical protection measures: <https://seatgeek.com/api-terms>

The official support article separately says questions about SeatGeek API use related to tickets you are listing for sale should go to `sellers@seatgeek.com`: <https://support.seatgeek.com/hc/en-us/articles/4409765051283-Can-I-Use-SeatGeek-Data-or-an-API>. That is seller-side, not buyer-side deal monitoring.

## Argus/Tix Evidence

### What Tix currently expects

Tix has an exact-listing parser shape, but it is fixture-shaped, not proven live SeatGeek API output:

- `ticket_sniper/sources/seatgeek.py` parses a JSON object with `listings[]` and fields `id`, `section`, `row`, `quantity`, `splits`, `price_with_fees.amount`, `price.amount`, and `url`.
- `ticket_sniper/listings/collector.py` uses demo fixtures for `demo-dodgers-001` and `demo-hollywoodbowl-001`; otherwise it calls Argus `fetch_raw` against `https://seatgeek.com/events/{source_event_id}` and requires an `ok` body.
- `ticket_sniper/discovery/seatgeek.py` uses `https://api.seatgeek.com/2/events`, `/events/{id}`, and `/venues` with `client_id` for event/venue discovery, not listing inventory.

This proves the Tix data model can ingest exact listings if such a body exists. It does not prove SeatGeek supplies that body via a free unattended official path.

### What Argus proved

Argus proved a bounded raw browser fetch path can be built and can prefer same-site JSON responses containing listing/inventory keys over rendered HTML:

- The fetch-raw worktree has `POST /api/fetch-raw` implemented in `argus/api/routes_fetch_raw.py`.
- `argus/raw_fetch.py` allowlists `seatgeek.com`, blocks cross-site browser traffic, uses a managed browser, captures same-site JSON responses, and returns `same_site_json` only when the JSON contains listing or inventory keys.
- `tests/test_fetch_raw_api.py` proves the intended behavior on fixtures: same-site inventory JSON is selected; non-empty rendered HTML can be returned as fallback; upstream non-2xx statuses are preserved.

### What Argus failed to prove

Argus did not prove a non-empty real SeatGeek inventory body.

The recorded prior production evidence in local memory says the production raw-fetch fix reached SHA `6c5bd0d16bdc041baecbb3bd13259f21174a98b6`; health was `200`, missing auth was `401`, and authenticated SeatGeek fetch returned `403 upstream_status:403`. It also records that DataDome blocked the available free residential browser path and that this should not be reported as inventory success.

Current checkout note: the local Argus main checkout available during this research did not contain that production SHA, so the SHA is cited as prior recorded evidence rather than reverified in the current checkout.

## Feasibility Decision

Do not build SeatGeek exact-listing automation as a free unattended path unless SeatGeek grants and documents an account/product/scope that returns listing inventory.

The acceptance proof should be one real event, using only authorized zero-cost SeatGeek access, returning at least:

- event id or event URL
- listing id or stable listing identity
- section
- row or seat group if exposed
- quantity available
- available split quantities if exposed
- per-ticket listed price
- fees or all-in per-ticket price
- listing URL or buy URL

Until that proof exists, the honest SeatGeek capability for Tix is event discovery/event URL monitoring plus prototype fixtures, not autonomous exact listing alerts.

## Sources

- SeatGeek support, "Can I Use SeatGeek Data or an API?": <https://support.seatgeek.com/hc/en-us/articles/4409765051283-Can-I-Use-SeatGeek-Data-or-an-API>
- SeatGeek platform overview: <https://seatgeek.com/build>
- SeatGeek API/SDK Terms: <https://seatgeek.com/api-terms>
- SeatGeek developer portal login: <https://developer.seatgeek.com/login>
- SeatGeek developer account path from API error: <https://seatgeek.com/account/develop>
- SeatGeek events API probe URL, no client: <https://api.seatgeek.com/2/events?per_page=1>
- SeatGeek listings API probe URL, no client: <https://api.seatgeek.com/2/listings?per_page=1>
- Tix parser evidence: `ticket_sniper/sources/seatgeek.py`
- Tix live collection evidence: `ticket_sniper/listings/collector.py`
- Tix discovery evidence: `ticket_sniper/discovery/seatgeek.py`
- Argus fetch-raw evidence: `/Volumes/2TB_SSD/GitHub/argus/.worktrees/fetch-raw-tix/argus/raw_fetch.py`
- Argus route evidence: `/Volumes/2TB_SSD/GitHub/argus/.worktrees/fetch-raw-tix/argus/api/routes_fetch_raw.py`
- Argus tests evidence: `/Volumes/2TB_SSD/GitHub/argus/.worktrees/fetch-raw-tix/tests/test_fetch_raw_api.py`
