# Exact Listing Zero-Cost Spike

Date: 2026-07-30

## Non-Negotiable Product Bar

Tix only has value if it can run in the background and find exact Listing-level availability:

- Source Event URL or ID
- Source Listing ID or stable purchase handle
- section
- row
- seat or seat group when exposed
- quantity available
- split quantities when exposed
- per-ticket price
- all-in price or fee fields
- listing/buy URL

Aggregate minimum price, price range, event status, and general availability do not satisfy the product.

## Current Kill/Build State

Pause product implementation.

No provider has yet been proven to satisfy the non-negotiable product bar at zero cost and unattended.

## Provider Status

### SeatGeek

Status: blocked for exact unattended inventory at zero cost.

Evidence:

- SeatGeek support says the API returns events, performers, venues, and recommendations.
- SeatGeek API terms say technical limits and access limitations may apply and must not be circumvented.
- Argus production fetch is healthy, but real SeatGeek requests return a truthful upstream `403` on the available no-cost path.

Sources:

- https://support.seatgeek.com/hc/en-us/articles/4409765051283-Can-I-Use-SeatGeek-Data-or-an-API
- https://seatgeek.com/api-terms

Required proof to reopen:

- A free developer/API path returns exact listing rows for a real event.

### Ticketmaster

Status: normal developer account is not enough for exact unattended inventory.

Evidence:

- Discovery API is accessible with an API key and covers event/venue search.
- Discovery API exposes `priceRanges`, not exact seat/listing rows.
- Availability API covers ticket and seat availability, but it is under Partner API.
- Partner FAQ says channel partners contract directly with venues, clients, and promoters and require specific agreements.
- Top Picks API exposes seat recommendations based on current availability, but it is also under Partner API/Open Inventory Affiliate Partner context, not a normal free Discovery API key.

Sources:

- https://developer.ticketmaster.com/products-and-docs/apis/discovery-api/v2/
- https://developer.ticketmaster.com/products-and-docs/apis/partner/availability/
- https://developer.ticketmaster.com/products-and-docs/apis/top-picks/
- https://developer.ticketmaster.com/support/partner-api-faq/

Required proof to reopen:

- A normal no-cost developer account can call Top Picks or Availability for a real event and receive section/row/seat/quantity/price fields.

Expected result:

- Unlikely without partner enablement.

### StubHub

Status: only plausible provider to test next, but not proven.

Evidence:

- StubHub auth docs say Application-Only Flow is for public data like categories, events, and listings.
- StubHub introduction says applications can search/view events, purchase tickets, or list tickets.
- StubHub Catalog API lists events and supports catalog sync.
- StubHub Inventory API docs are SellerListings: list tickets, update your listings, and search your inventory.

Sources:

- https://developer.stubhub.com/docs/authentication/basic-steps/
- https://developer.stubhub.com/docs/overview/introduction/
- https://developer.stubhub.com/api-reference/catalog/
- https://developer.stubhub.com/api-reference/inventory

Required proof:

- StubHub grants API access.
- Application-only OAuth can fetch public buyer-side event listings, not seller inventory.
- The response includes exact Listing-level fields from the product bar.

Support question to send:

```text
I am building a personal, non-commercial ticket availability monitor. I need to know whether a no-cost StubHub developer/API access path can retrieve public marketplace listings for a real event using application-only OAuth. Required fields: event ID or URL, listing ID, section, row or seat group when exposed, quantity available, split quantities when exposed, per-ticket listed price, fee/all-in price fields, and listing/buy URL. This is buyer-side public marketplace inventory, not my own seller inventory. Is this available through the current StubHub API, and if so, which endpoint and access scope?
```

### AXS / Named Venues

Status: no free self-serve exact inventory API proven.

Evidence:

- Greek Theatre says online/phone purchases go through AXS.com or Ticketmaster.com.
- Crypto.com Arena only accepts mobile tickets from approved AXS, venue, or team applications.
- Crypto.com Arena ticket purchases are available at AXS.
- Intuit Dome has Ticketmaster venue pages, AXS venue pages, and app/account requirements.
- AXS official solutions pages describe APIs/integrations for venue/partner workflows and ticket redemption, not a self-serve buyer-side exact inventory API.

Sources:

- https://www.lagreektheatre.com/venue-info/box-office/
- https://www.cryptoarena.com/events/box-office
- https://www.lalive.com/play/cryptocom-arena
- https://www.ticketmaster.com/intuit-dome-tickets-inglewood/venue/74834
- https://www.axs.com/venues/129532/intuit-dome-inglewood-tickets
- https://solutions.axs.com/us/venue-experience/
- https://solutions.axs.com/us/partnerships-integrations/

Required proof to reopen:

- AXS offers a no-cost self-serve or approved personal developer path for buyer-side exact inventory.

## What I Need From The User

Only if we proceed with access requests:

1. Permission to sign up for or use free developer accounts.
2. Email/account ownership for SeatGeek, Ticketmaster, StubHub, and possibly AXS inquiries.
3. Explicit approval before any paid plan, proxy, anti-bot service, or credential-sharing path.

No paid access is authorized under the current constraint.

## Next Research Actions

1. StubHub: submit or prepare the exact support/access question above.
2. Ticketmaster: verify whether a normal developer key can call Top Picks for any public event. If not, mark Ticketmaster exact listing as partner-gated.
3. SeatGeek: verify whether developer docs expose any public listing endpoint. If not, keep SeatGeek blocked.
4. AXS: verify whether any self-serve developer program exists. If not, keep AXS blocked.
5. Stop Tix product implementation unless one provider passes the exact proof.
