# Zero-Cost Ticket Inventory Feasibility

Date: 2026-07-30

## Question

Can Tix run as a background, non-interactive ticket-deal monitor at zero cost, using only free official APIs or zero-cost collection paths, without paid proxy/anti-bot access or paid third-party inventory APIs?

The required value is exact Listing-level data:

- section
- row
- seat or seat group when exposed
- quantity available
- split quantities when exposed
- per-ticket price
- all-in price or enough fee fields to compute it
- stable listing/buy URL or source listing ID

## Blunt Conclusion

Not proven for exact listing-level inventory across SeatGeek, Ticketmaster, StubHub, Ticketmaster/AXS venues such as Hollywood Bowl, Greek Theatre, Crypto.com Arena, and Intuit Dome based on the official surfaces verified here.

If exact by-section/by-seat Listing data is a hard requirement, Tix should stop implementation until one zero-cost source passes the proof at the bottom of this document. Aggregate price range/min-price monitoring does not satisfy the product requirement.

## Provider Findings

### SeatGeek

Official support says SeatGeek has an API for events, performers, venues, and recommendations:

- Source: https://support.seatgeek.com/hc/en-us/articles/4409765051283-Can-I-Use-SeatGeek-Data-or-an-API

SeatGeek's platform page describes a developer platform for event data and partner monetization:

- Source: https://seatgeek.com/build

SeatGeek's API terms limit use to authorized API functionality and state that technical limitations may apply and must not be circumvented:

- Source: https://seatgeek.com/api-terms

Observed current system state from Argus/Tix handoff:

- Argus `/api/fetch-raw` works and fails truthfully.
- Real SeatGeek event fetches return upstream `403` due to DataDome on the available no-cost path.
- The missing item is not Argus engineering; it is a non-empty authorized SeatGeek inventory body.

Feasibility:

- Free/background event discovery: yes.
- Free/background aggregate event price stats: likely yes where exposed by the public API.
- Free/background exact listing rows with section, row, quantity, splits, fees: not verified.
- Free/background scraping through Argus: currently blocked by upstream `403`.

### Ticketmaster

Ticketmaster Discovery API supports event, attraction, and venue search with an API key. It has a default quota of 5,000 calls/day and 5 requests/second:

- Source: https://developer.ticketmaster.com/products-and-docs/apis/discovery-api/v2/

Discovery event details include event URL, price ranges, and seatmap static URL, but not listing-level rows/offers/splits:

- Source: https://developer.ticketmaster.com/products-and-docs/apis/discovery-api/v2/

Ticketmaster Inventory Status API provides near-real-time primary inventory status, but access is for authorized clients only and requires contacting Ticketmaster:

- Source: https://developer.ticketmaster.com/products-and-docs/apis/inventory-status/

Ticketmaster Partner Availability API is explicitly for Channel Partners only and specifically enabled accounts. It provides allocated/remaining inventory and unsold seat inventory, but is not self-serve free public access:

- Source: https://developer.ticketmaster.com/products-and-docs/apis/partner/availability/

Feasibility:

- Free/background event discovery: yes, with developer account/API key.
- Free/background price range/event URL monitoring: yes.
- Free/background exact inventory/listings: no evidence from public/free Discovery API.
- Channel-partner inventory: technically the right class of API, but it is not open and is restricted to official distribution relationships or specifically enabled accounts.
- Top Picks API: seat recommendations based on availability exist, but this is under Ticketmaster Partner API documentation, not an open free Discovery API surface.

### StubHub

StubHub official API uses OAuth2 and says application-only auth is used for public data like categories, events, and listings:

- Source: https://developer.stubhub.com/docs/authentication/basic-steps/

StubHub catalog API supports event and venue catalog sync/search and includes event fields such as min ticket price:

- Source: https://developer.stubhub.com/api-reference/catalog/

StubHub Inventory API is SellerListings: "List tickets, update your listings and search your inventory." Its listed endpoints are seller-listing endpoints for the authenticated user's own inventory:

- Source: https://developer.stubhub.com/api-reference/inventory/

StubHub's own migration note says API access requires contacting them; buyer-focused apps should email affiliates@stubhub.com, seller tools should email api.support@stubhub.com:

- Source: https://developer.stubhub.com/blog/2022/05/31/migrating-to-new-api/

Feasibility:

- Free/background event catalog/min-price monitoring: possible if API access is granted.
- Free/background exact public marketplace listing rows: plausible enough to test only if StubHub grants application access that includes public buyer listings. It is not proven from the public API reference alone.
- Seller inventory automation: documented, but that is for your own listings, not finding deals to buy.
- Access may be free, but it is not clearly self-serve or guaranteed.

### AXS

AXS matters because the named venues/events route through AXS in practice:

- Greek Theatre says online/phone purchases go through AXS.com or Ticketmaster.com.
- Crypto.com Arena has AXS event pages and AXS mobile ticketing.
- Hollywood Bowl has AXS venue/event pages.

Sources:

- https://www.lagreektheatre.com/venue-info/box-office/
- https://www.axs.com/venues/101242/crypto-com-arena-los-angeles-tickets
- https://www.axs.com/venues/101545/hollywood-bowl-hollywood-tickets

AXS public consumer pages expose events and interactive purchase flows, but a self-serve free official API for buyer-side exact listing inventory was not verified. AXS official business pages discuss APIs/integrations for venues and partners, not an open developer inventory API:

- Source: https://solutions.axs.com/us/venue-experience/
- Source: https://solutions.axs.com/us/partnerships-integrations/

Feasibility:

- Free/background event discovery from public pages: maybe, but not enough.
- Free/background exact listing rows with section/row/seat group/price: not verified.
- Official access path appears partner/venue/integration oriented, not self-serve free.

## What Zero-Cost Tix Cannot Honestly Promise Yet

It cannot honestly promise unattended exact listing alerts like:

- "Field 1 row A, 2 seats, all-in under $150"
- "Split of exactly 2 is available"
- "Fees included and confidence high"
- "Direct listing URL for this specific seat group"

Those require listing-level inventory rows. None of the verified no-cost public/self-serve APIs clearly provide that across the target marketplaces and named venues.

## Developer Account Actions

SeatGeek:

- Sign up for a developer client ID if we keep SeatGeek event discovery.
- Expect event/venue/performer/recommendation data, not guaranteed listing rows.

Ticketmaster:

- Sign up for a developer account/API key for Discovery API.
- Do not assume Inventory Status, Top Picks, or Partner Availability access. Those require separate authorization and are the only Ticketmaster surfaces found here that look close to exact availability.

StubHub:

- Request API access through StubHub.
- Ask specifically whether the application-only flow can access public marketplace listings for an event, including section, row, quantity, price, fees, and listing URL.
- If they only grant catalog/min-price access or seller-listing access, it does not satisfy this product.

AXS:

- Do not assume a free developer account exists.
- The necessary question is whether they offer no-cost personal/developer access to buyer-side exact inventory for AXS event URLs. The public material found here does not prove that they do.

## Recommended No-Cost Decision

Do not build more automation until one zero-cost source proves listing-level data.

If the product requirement remains exact Listing-level background monitoring, the project is paused until proof exists. A Provider capability matrix is still useful as a research artifact, but not as product substitute.

Gate exact-listing work behind a proof:

```text
For one real event, a zero-cost provider returns at least:
- source_event_id or event_url
- source_listing_id
- section
- row, if exposed
- quantity_available
- available split quantities, if exposed
- unit price listed
- all-in price or fee fields
- listing URL or buy URL
```

If no zero-cost provider can pass that proof, then the useful product is aggregate monitoring plus manual capture, not autonomous listing sniping.

Given the stated requirement, if no provider passes that proof, Tix should be stopped rather than rebuilt around aggregate monitoring.
