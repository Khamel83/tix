# StubHub Exact Public Buyer Listing Feasibility

Date: 2026-07-30

## Question

Can Tix use application-only OAuth and free StubHub API access to fetch public marketplace listings for a real event unattended, with:

- section
- row or seat group
- quantity
- allowed splits
- per-ticket price
- fees or all-in price
- stable listing or buy URL

## Short Answer

Not proven from the public first-party StubHub documentation, and Tix should treat it as **not currently feasible** until StubHub grants access and confirms the exact buyer-listing endpoint and fields.

StubHub's public authentication docs say the application-only OAuth flow is for public, non-user-specific data including events and listings. However, the public API reference I could verify exposes catalog event endpoints and seller-owned inventory endpoints, not a documented public buyer marketplace listing-search endpoint that returns the required listing-level buyer fields for a real event.

The seller inventory API has listing-like fields, but it is explicitly for the authenticated seller's own listings/inventory. That does not satisfy Tix's buyer-side monitoring requirement.

## Sources Checked

- StubHub API introduction: https://developer.stubhub.com/docs/overview/introduction/
- StubHub authentication overview: https://developer.stubhub.com/docs/authentication/
- Basic authentication steps: https://developer.stubhub.com/docs/authentication/basic-steps/
- Application-only OAuth flow: https://developer.stubhub.com/docs/authentication/application-only-authentication-flow/
- User-login OAuth flow: https://developer.stubhub.com/docs/authentication/user-login-authentication-flow/
- Token expiration: https://developer.stubhub.com/docs/authentication/token-expiration/
- Scopes: https://developer.stubhub.com/docs/authentication/scopes/
- Sandbox environment: https://developer.stubhub.com/docs/overview/sandbox-environment/
- Catalog API reference: https://developer.stubhub.com/api-reference/catalog/
- Inventory API reference: https://developer.stubhub.com/api-reference/inventory/
- Account API reference: https://developer.stubhub.com/api-reference/account/
- Sales API reference: https://developer.stubhub.com/api-reference/sales/
- Webhooks API reference: https://developer.stubhub.com/api-reference/webhooks/
- API access migration note: https://developer.stubhub.com/blog/2022/05/31/migrating-to-new-api/
- StubHub affiliate page: https://www.stubhub.com/affiliates

## What The Docs Support

StubHub describes the official API as a way for an application to search/view events, purchase tickets, or list tickets. All requests require OAuth2 and authenticated HTTPS API calls through `api.stubhub.net`.

Application-only OAuth uses the client credentials grant and is described as access for public, non-user-specific data. The application-only example requests `scope=read:events`.

The Basic Steps page distinguishes:

- application-only flow for public data such as categories, events, and listings
- user-login flow for user-specific payment methods, listings, purchases, and sales

The Scopes page lists `read:events`, `read:payment`, `read:sales`, `write:sales`, `read:sellerlistings`, `write:sellerlistings`, `read:webhooks`, `write:webhooks`, and `write:requestedevents`. It does **not** list a distinct public buyer-listings scope in the public scope table.

The Catalog API documents category, event, and venue access. Event objects include fields like event id, name, date, status, `min_ticket_price`, and links including an `event:webpage` link. That supports event discovery and minimum-price monitoring, not exact listing inventory.

## Exact Buyer Listing Requirement Check

| Required field | Public catalog API | Seller inventory API | Public buyer listing API in docs |
| --- | --- | --- | --- |
| Real event id / webpage | Yes, via catalog event data and event webpage links | Seller context only | Not enough alone |
| Section | No | Yes, for seller listings | Not documented |
| Row / seat group | No | Yes, for seller listings | Not documented |
| Quantity available | No exact public listings | Yes, for seller listings | Not documented |
| Splits | No | Yes, `split_type` on seller listings | Not documented |
| Per-ticket price | Event `min_ticket_price` only | Yes, seller listing `ticket_price` | Not documented |
| Fees / all-in | Money type can represent fees, but catalog event response does not expose listing fee breakdown | Seller/payment flows may involve money fields | Not documented for public listing search |
| Listing/buy URL | Event webpage only | Seller inventory links, not public buyer result links | Not documented |

Conclusion: the documented public catalog API does not meet the Tix exact-listing contract.

## Public Buyer Listings vs Seller Inventory

### Public buyer listings

This is what Tix needs: listings visible to a buyer for a real event, including exact section/row/seat-group, available quantities/splits, price/fees, and a listing or buy URL, fetched unattended.

The docs imply that "listings" can be public data under application-only auth, but I did not find a public API reference section or endpoint that documents how to search buyer-visible listings for an event or what response fields are returned.

### Seller inventory

This is documented, but it is the wrong surface for Tix's buyer-monitor use case.

The Inventory API is titled `StubHub Inventory API` and its `SellerListings` section says it is for listing tickets, updating listings, and searching **your inventory**. Its documented fields include seller-side seating, ticket price, split type, number of tickets, and display number of tickets.

Those fields prove StubHub's seller tooling models the data Tix wants, but they do not prove that a buyer-side app can fetch all public marketplace listings for an event. Seller-listing APIs operate on the authenticated user's listings, not all listings available to buy.

## Account, Signup, And Approval Needed

Public docs do not show a self-serve free API key signup flow that is enough to start unattended buyer-listing collection today.

The 2022 StubHub migration note says API access requires contacting StubHub:

- buyer-facing apps or affiliate partners: email `affiliates@stubhub.com` with Partnerize company name/id if available plus a short description of the app or website
- seller tools: email `api.support@stubhub.com` with an app description and approximate volume

The StubHub affiliate page also points affiliate questions to `affiliates@stubhub.com`.

StubHub documents sandbox and production credentials separately. Sandbox credentials are for testing against sandbox endpoints; production calls require production credentials.

## Feasibility Decision For Tix

For Tix, the answer is:

**No, not on the public docs alone.** Application-only OAuth/free API access cannot be treated as sufficient to fetch exact unattended public buyer listings until StubHub confirms and enables the relevant buyer-listing API.

What is safe to build from the public docs:

- event catalog lookup
- event sync/search
- venue/category lookup
- event minimum listed price monitoring
- event webpage routing

What is not safe to claim:

- exact public marketplace listing rows
- all visible buyer listings for a real event
- section/row/seat group
- split quantities
- fee/all-in price per listing
- stable listing-specific buy URLs
- zero-cost unattended production access without StubHub approval

## Open Questions For StubHub Support

Send these to `affiliates@stubhub.com` for a buyer-facing Tix use case:

1. Does StubHub currently offer API access for buyer-facing apps to list public marketplace listings for a specific event id?
2. If yes, what endpoint searches buyer-visible listings by event id in production?
3. Can that endpoint be called with application-only/client-credentials OAuth, or does it require user-login OAuth?
4. Which scopes are required? Is there a public buyer-listings scope not shown on the public Scopes page?
5. Does the endpoint return, per listing: listing id, section, row, seat range/seat group when available, quantity available, allowed split quantities, per-ticket price, fees, all-in price, currency, delivery type, and direct listing/buy URL?
6. Are fees/all-in prices available before checkout, and are they event/jurisdiction/account dependent?
7. Are buyer-listing results available in sandbox with realistic fixture data, or only in production?
8. What are the rate limits, caching requirements, affiliate attribution requirements, and polling restrictions for unattended monitoring?
9. Is access free for a small personal/prototype buyer-alert application, or does it require affiliate approval, commercial terms, paid partner status, or minimum traffic/customer volume?
10. Are listing IDs and buy URLs stable enough for alerts, and what expiration or availability semantics should a monitor expect?

Send seller-inventory questions to `api.support@stubhub.com` only if Tix ever becomes a seller tool. That is not the current buyer-monitoring use case.

## Proof Required Before Implementation

Before Tix treats StubHub as an exact-listing provider, require a secret-redacted live proof from StubHub-approved credentials:

```text
For one real public StubHub event:
- request URL and endpoint name, with credentials redacted
- OAuth flow and scopes used
- response contains at least one buyer-visible listing
- listing id or stable listing URL
- section
- row or documented absence
- seat group or documented absence
- quantity available
- allowed splits or documented absence
- per-ticket price
- fees or all-in price, or documented reason unavailable before checkout
- direct event/listing/buy URL
```

Without that proof, StubHub remains a catalog/min-price candidate, not an exact unattended buyer-listing provider.
