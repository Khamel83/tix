# Ticketmaster Exact Listing Availability Feasibility

Date: 2026-07-30

## Question

Can a normal free Ticketmaster developer account/API key return exact seat/listing availability unattended for Tix, including:

- section
- row/seat
- quantity
- per-ticket price
- fees/all-in price
- buy URL

## Short Answer

No. A normal Ticketmaster developer account/API key is enough for Discovery API access, which can return event discovery data, an event Ticketmaster purchase URL, price ranges, and seatmap image data. It is not enough to return exact available seat/listing rows with section, row/seat, quantity, per-ticket price, fee/all-in details, and a listing-specific buy/reserve URL unattended.

The APIs that look capable of exact availability or offer-level pricing are not normal free/self-serve Discovery access:

- Partner API is not open and is restricted to companies with official Ticketmaster distribution relationships.
- Top Picks API requires Ticketmaster-provided API keys and is marked authorization-required in the Explore docs.
- Partner Availability API is under Partner API docs and exposes seat/ticket availability and offer/charge data, but is partner/authorized access, not public/free normal-developer access.
- Inventory Status API is authorized-client-only and returns event-level primary inventory status, not exact listing rows.
- "Offers" appear in current docs inside Partner/Top Picks/Availability flows, and an older `commerce/v1/events/{id}/offers` URI example appears in Getting Started, but I found no current public/self-serve Offers API doc proving exact free listing access for a normal key.

## Source URLs

- Ticketmaster Products & Docs: https://developer.ticketmaster.com/products-and-docs/
- Ticketmaster Getting Started: https://developer.ticketmaster.com/products-and-docs/apis/getting-started/
- Ticketmaster Explore: https://developer.ticketmaster.com/explore/
- Discovery API v2: https://developer.ticketmaster.com/products-and-docs/apis/discovery-api/v2/
- Discovery Feed 2.0: https://developer.ticketmaster.com/products-and-docs/apis/discovery-feed/
- Inventory Status API: https://developer.ticketmaster.com/products-and-docs/apis/inventory-status/
- Partner API: https://developer.ticketmaster.com/products-and-docs/apis/partner/
- Partner Availability API: https://developer.ticketmaster.com/products-and-docs/apis/partner/availability/
- Top Picks API: https://developer.ticketmaster.com/products-and-docs/apis/top-picks/
- Resale Listings / Fan Session: https://developer.ticketmaster.com/products-and-docs/apis/partner/resale-listings/
- Password Protected Offers: https://developer.ticketmaster.com/products-and-docs/apis/partner/password-protected-offers/
- Distribution Partners: https://developer.ticketmaster.com/partners/distribution-partners/
- Partners: https://developer.ticketmaster.com/partners/

## Capability Matrix

| API/surface | Public/free normal developer key? | Exact section/row/seat? | Quantity/splits? | Per-ticket price? | Fees/all-in? | Buy/reserve URL? | Tix conclusion |
| --- | --- | --- | --- | --- | --- | --- | --- |
| Discovery API v2 | Yes, after registration/API key | No exact available listing rows; event/venue/seatmap data only | No listing quantity/splits | Price ranges, not listing price | No listing fee breakdown | Event Ticketmaster purchase URL, not exact listing URL | Useful for event discovery only |
| Discovery Feed | Yes, with developer account/API key | No; sourced from Discovery API | No | Discovery-style event feed fields | No listing fee breakdown | Event URLs; affiliate URLs if enabled | Bulk discovery, not exact listing inventory |
| Inventory Status API | No; authorized clients only | No; event status for primary inventory | No listing rows | No listing prices | No fees/all-in | No | Availability signal only, gated |
| Partner API | No; official distribution relationship required | Can reserve/purchase/retrieve ticket and event information; exactness depends on related inventory APIs | Related reserve/cart flows | Offer-based transaction flows | Partner docs include fees/taxes/all-in notes | Cart/reserve/purchase flow, not normal free buy URL | Correct class for transaction, but partner-gated |
| Partner Availability API | No; under Partner API / partner access | Yes, sample response includes inventory section, row, and seats | Yes for available seats; ticket limits shown | Yes, offers include face value | Yes, charges and total-like all-in support appear in related partner docs | Supports inventory for reserve flow, not public listing URL | Technically close, but not public/free |
| Top Picks API | No; authorization-required/partner-gated | Yes in samples/references, including section, row, seats when available | Yes through picks/offers and pod seating sellable quantities | Yes, embedded offers include face value | Yes, embedded offers include charges and totalPrice, with caveats | Can feed Partner API reserve flow; not normal free listing URL | Technically close, but not public/free and returns recommendations, not complete exhaustive listings |
| Resale Listings / Fan Session | No; applies to partners allowed to transact on resale inventory | Yes when available via `listing_details`/seats in Top Picks resale flow | Related to Top Picks offers | Yes | Yes, Top Picks offer fields include totalPrice/charges | Reserve via Partner API with fan session | Partner-gated resale path |
| Password Protected Offers | No; partner flow | Unlocks offers by passcode via Availability or Top Picks | Flow dependent | Flow dependent | Flow dependent | Reserve through Partner API | Not a normal free listing source |
| Commerce/Offers URI example | Not proven current/open | Unknown | Unknown | "offers" implied by old example | Unknown | Unknown | Do not rely on this without Ticketmaster confirmation |

## API Findings

### Discovery API

Ticketmaster says Discovery API lets clients search events, attractions, and venues. The Discovery docs say a successful call needs an API key in the `apikey` query parameter, and Getting Started says that after registration and obtaining an API key, Discovery API access is instant.

Discovery API event search/details can return events and event details. The event-details description says the response includes venue/location/attractions and the Ticketmaster website URL for purchasing tickets. The Discovery overview also states a default quota of 5,000 calls/day and 5 requests/second.

Discovery is therefore useful for:

- event search
- venue/attraction metadata
- event-level Ticketmaster URL
- price ranges where present
- seatmap image where present
- event availability/search filters where present

Discovery is not proven useful for:

- exact available listing IDs
- exact section/row/seat inventory availability
- available split quantities
- per-listing price
- per-listing fee/all-in breakdown
- exact listing-specific buy/reserve URL

Sources:

- https://developer.ticketmaster.com/products-and-docs/apis/getting-started/
- https://developer.ticketmaster.com/products-and-docs/apis/discovery-api/v2/
- https://developer.ticketmaster.com/products-and-docs/

### Inventory Status API

Ticketmaster describes Inventory Status API as providing event status for primary Ticketmaster inventory, with near-real-time inventory updates. The page says access is provided to authorized clients only and instructs applicants to request access by contacting `devportalinquiry@ticketmaster.com`.

The documented endpoint retrieves availability status for a comma-separated list of universal event IDs. That is event-level status, not exact section/row/seat listing rows.

Tix conclusion: not sufficient for exact listing monitoring, and not available to a normal free account unless Ticketmaster separately authorizes the account.

Sources:

- https://developer.ticketmaster.com/products-and-docs/apis/inventory-status/
- https://developer.ticketmaster.com/explore/

### Partner API

Ticketmaster states that Partner API, unlike Discovery API, is not open and is restricted to companies with existing official distribution relationships. The same page says Partner API lets clients reserve, purchase, and retrieve ticket and event information.

Partner API is the transaction surface. It also references inventory-management APIs including Top Picks, Availability, and Inventory Status; purchase APIs including reserve tickets, shipping options, and payments; and notes for fees/taxes/all-in price.

Tix conclusion: Partner API is the right class of API for purchasing/reserving exact inventory, but it is not accessible with only a normal free developer key.

Sources:

- https://developer.ticketmaster.com/products-and-docs/apis/partner/
- https://developer.ticketmaster.com/partners/
- https://developer.ticketmaster.com/partners/distribution-partners/

### Partner Availability API

Ticketmaster says the Availability API lets clients find ticket and seat availability information. It is documented under Partner API.

The sample response includes fields that match much of Tix's exact listing need:

- `available`
- `total`
- `seating`
- `currentTicketLimit`
- `inventory[].section`
- `inventory[].row`
- `inventory[].seats`
- `inventory[].places`
- `offers[].ticketTypeId`
- `offers[].priceLevelId`
- `offers[].currency`
- `offers[].faceValue`
- `offers[].charges[].reason`
- `offers[].charges[].type`
- `offers[].charges[].amount`

This is technically close to exact availability, but it is not public/free normal-developer access. It also appears oriented to a partner reserve/checkout flow, not a stable public marketplace listing URL.

Tix conclusion: capable class of API, but partner-gated; cannot be used as a zero-cost unattended normal-key source.

Sources:

- https://developer.ticketmaster.com/products-and-docs/apis/partner/availability/
- https://developer.ticketmaster.com/products-and-docs/apis/partner/
- https://developer.ticketmaster.com/explore/

### Top Picks API

Ticketmaster says Top Picks provides seat recommendations based on current availability, sampling across areas of a venue and available price points. The docs say results are near real-time, and high-velocity events can sell out quickly.

The Explore page marks Top Picks with an asterisk and says starred APIs require authorization. The Top Picks page says clients are provided an API key by Ticketmaster.

The sample/response docs include:

- `picks[].section`
- `picks[].row`
- `picks[].seats`
- `picks[].offers`
- `_embedded.offer[].offerId`
- `_embedded.offer[].currency`
- `_embedded.offer[].faceValue`
- `_embedded.offer[].totalPrice`
- `_embedded.offer[].charges`
- pod seating sellable quantities where applicable

For resale inventory, Ticketmaster's resale docs say Top Picks can return fan session, listing details, listing notes, seller notes, and resale-related offer data for partners allowed to transact on resale inventory.

Tix conclusion: Top Picks is the closest Ticketmaster API to "show me buyable seats with prices and fees," but it is authorization/partner-gated and returns recommended picks/samples, not necessarily an exhaustive exact listing feed. It is not available from a normal free developer account/API key.

Sources:

- https://developer.ticketmaster.com/products-and-docs/apis/top-picks/
- https://developer.ticketmaster.com/explore/
- https://developer.ticketmaster.com/products-and-docs/apis/partner/resale-listings/

### Offers / Commerce

The current Getting Started page contains an example URI:

`https://app.ticketmaster.com/commerce/v1/events/434343434/offers.json?apikey=...`

However, the current Products & Docs page lists Discovery under Open APIs and lists Partner API, Top Picks, International Discovery, Season Ticketing, and Inventory Status under Partner APIs. I found no current official public Offers API page proving that a normal free developer account can call a Commerce Offers endpoint to receive exact listing availability, fees/all-in price, and buy URL unattended.

In current docs, "offers" are substantively documented in partner-gated surfaces:

- Partner Availability API sample responses include offers with price/charge fields.
- Top Picks API responses include embedded offers with faceValue, totalPrice, charges, and limits.
- Password Protected Offers explains partner workflows to unlock offers by passing a passcode to Availability or Top Picks, then sending it to Partner API Reserve.
- Resale docs explain Top Picks resale offer/listing details for partners allowed to transact on resale inventory.

Tix conclusion: do not build against an assumed free Commerce/Offers API. Treat offer-level access as partner-gated unless Ticketmaster directly confirms otherwise for a specific account/key.

Sources:

- https://developer.ticketmaster.com/products-and-docs/apis/getting-started/
- https://developer.ticketmaster.com/products-and-docs/
- https://developer.ticketmaster.com/products-and-docs/apis/partner/availability/
- https://developer.ticketmaster.com/products-and-docs/apis/top-picks/
- https://developer.ticketmaster.com/products-and-docs/apis/partner/password-protected-offers/
- https://developer.ticketmaster.com/products-and-docs/apis/partner/resale-listings/

## Account / Signup Needed

Normal Discovery use:

- Register on the Ticketmaster developer portal.
- A default application is created after registration.
- The application's `Consumer Key` is the API key.
- Discovery API access is available immediately after registration/API key.

Inventory Status:

- Separate authorization is required.
- Ticketmaster says to request access by contacting `devportalinquiry@ticketmaster.com`.

Partner API / Partner Availability / Top Picks / resale transaction flows:

- A normal developer account is not enough.
- Ticketmaster requires an official distribution relationship or specific authorization.
- The partner pages ask prospective partners to submit company/product/audience/integration details.
- Resale and third-party resale inventory require partner enablement; the resale docs say to contact `partnersupport@ticketmaster.com` for enabling 3rd-party resale inventory.

Sources:

- https://developer.ticketmaster.com/products-and-docs/tutorials/events-search/search_events_with_discovery_api.html
- https://developer.ticketmaster.com/products-and-docs/apis/getting-started/
- https://developer.ticketmaster.com/products-and-docs/apis/inventory-status/
- https://developer.ticketmaster.com/products-and-docs/apis/partner/
- https://developer.ticketmaster.com/products-and-docs/apis/partner/resale-listings/
- https://developer.ticketmaster.com/partners/

## Tix Decision

Ticketmaster does not satisfy Tix's zero-cost unattended exact-listing requirement with a normal free developer account/API key.

Tix can use normal Ticketmaster Discovery access only for event discovery and event-level routing. It should not promise autonomous exact listing alerts such as "Section 102 Row B, seats 3-4, all-in under $150, buy here" unless one of these happens:

- Ticketmaster grants Tix Partner API/Top Picks/Availability authorization under an official partner relationship.
- Ticketmaster explicitly confirms that a specific normal/free account key can access a current Offers/Commerce endpoint with exact listing fields and permits unattended monitoring under the terms.
- Tix changes product scope from exact listing monitoring to aggregate discovery/price-range monitoring plus manual purchase.

## Proof Gate Before Implementation

Before any Ticketmaster exact-listing implementation, require a secret-redacted proof from an authorized key for one real event showing:

- endpoint name and official doc URL
- event ID
- section
- row
- seat or seat group
- available quantity and split constraints, if any
- ticket/offer/listing ID
- per-ticket face value
- charges/fees/taxes
- all-in or total price semantics
- reserve/buy URL or reserve/cart path
- account access tier that Ticketmaster authorized

Without that proof, Ticketmaster should be marked `event_discovery_only` for Tix, not `exact_listing_provider`.
