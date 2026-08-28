# Squarespace Developer APIs

> Fetched: 2026-08-28

## 1. What exists today

Squarespace's official developer platform (developers.squarespace.com) exposes a **Commerce API suite** plus a **Webhook Subscriptions API**, all REST/JSON over HTTPS. There is no public Content/Pages API and no public Forms REST API — see §8.

| API | Base path | Status | Auth |
|---|---|---|---|
| Orders | `/1.0/commerce/orders` | GA | API key or OAuth |
| Inventory | `/1.0/commerce/inventory` | GA | API key or OAuth |
| Products | `/v2/commerce/products` | GA (v2) | API key or OAuth |
| Transactions | `/1.0/commerce/transactions` | GA, read-only | API key or OAuth |
| Profiles | `/1.0/profiles` | GA, **maintenance mode** (superseded by Contacts) | API key or OAuth |
| Discounts | `/v1/commerce/discounts` | GA | API key or OAuth |
| Contacts | `/v1/contacts` | GA | OAuth (per FAQ, Contacts requires OAuth-level scopes; API key read/write also listed — see §2) |
| Analytics | `/v1/analytics/transaction-summaries` | GA | API key or OAuth |
| Webhook Subscriptions | `/1.0/webhook_subscriptions` | GA | **OAuth only — API keys not supported** |
| Reseller APIs | — | **Coming soon**, not yet available [unverified date] | — |
| Custom Code Spec (7.1) | `/custom-code` | GA, not a REST API — it's a contract for code injection/Fluid Engine | n/a |

Version strings: Orders/Inventory/Transactions/Profiles/Webhook Subscriptions use `1.0`; Products uses `v2`; Discounts/Contacts/Analytics use `v1`. No single global "API version" — each API versions independently, shown on its own overview page.

## 2. Authentication

Two mechanisms, both produce a bearer token used identically in requests:

### API keys
- Generated per-site in Squarespace admin: **Settings → Advanced → Developer API Keys → Generate Key** (support.squarespace.com/hc/en-us/articles/236297987).
- Requires the site be on **Commerce Advanced** for full custom-application access; individual APIs have their own minimum plan (see table below). Forms/Orders/Inventory/Transactions are available from **Core** plan up in the support article — this appears to update/loosen the "Commerce Advanced only" line from the developer docs, so plan requirements may vary by API; treat as **[unverified — conflicting sources]**.
- Shown once at creation; cannot be retrieved again, must be regenerated if lost.
- Do not expire while the site is active.
- Permissions are chosen at creation (per-API, Read Only or Read/Write) and **cannot be edited afterward** — must generate a new key to change scope.
- Scoped to a single site; one key per site needed for multi-site integrations.

Plan tiers per API (from support article, Developer Tools panel):
| API | Minimum plan |
|---|---|
| Forms (Zapier) | Core, Plus, Advanced, Business, Commerce Basic, Commerce Advanced |
| Orders | Core, Plus, Advanced, Commerce Advanced |
| Inventory | Core, Plus, Advanced, Commerce Advanced |
| Transactions | Core, Plus, Advanced, Commerce Advanced |

### OAuth 2.0
- Required for **Squarespace Extensions** (the app-marketplace model) and for the **Webhook Subscriptions API**, which does not accept API keys at all.
- Register an app to get `client_id`/`client_secret`.
- Authorize: `GET https://login.squarespace.com/api/1/login/oauth/provider/authorize`
- Token: `POST https://login.squarespace.com/api/1/login/oauth/provider/tokens`
- **Access tokens expire in 30 minutes.**
- Add `access_type=offline` to the authorize request to receive a **refresh token, valid 7 days**; each refresh issues a new one-time-use refresh token — the caller must persist the newest one or lose long-term access.
- Scopes are per-resource and split read-only/read-write, e.g. `website.orders`, `website.orders.read_only`, `website.inventory`, `website.products`, `website.contacts`, `website.discounts`.
- Available to customers on any plan (extension install, not tied to the site's own plan tier the way API keys are).

### Common
- `Authorization: Bearer <API_KEY_OR_OAUTH_TOKEN>` on every request.
- Permissions on an issued key/token are immutable — reissue rather than modify.
- CORS is not supported/not recommended: Squarespace explicitly discourages browser-side calls since the token would be exposed client-side — server-to-server only.
- An "Authorization" lookup endpoint exists to identify which website a given key/token belongs to [name/path unverified from fetched pages].

## 3. Base URL, headers, versioning

```
Base URL: https://api.squarespace.com/{api-version}/{resource-path}
```

Required headers:
- `Authorization: Bearer <token>`
- `User-Agent: <descriptive app identifier>` — required; using a generic/default User-Agent risks stricter rate limiting.
- `Content-Type: application/json` on any request with a body.
- HTTPS only; plain HTTP is rejected. `Accept` header optional — JSON is the only representation.

Versioning is per-API (embedded in the path, e.g. `1.0`, `v1`, `v2`), not a single global header. Breaking changes bump this path version; new fields can be added to existing versions without a version bump — clients must tolerate additive schema changes.

## 4. Commerce API endpoint tables

### Orders (`/1.0/commerce/orders`)
| Method | Path | Purpose |
|---|---|---|
| GET | `/1.0/commerce/orders` | List orders, filterable/paginated |
| POST | `/1.0/commerce/orders` | Create an order from a third-party sales channel |
| GET | `/1.0/commerce/orders/{id}` | Fetch one order |
| POST | `/1.0/commerce/orders/{id}/fulfillments` | Mark an order fulfilled, optionally with shipment/tracking |

List filters: `customerId`, `modifiedAfter`/`modifiedBefore` (ISO 8601 UTC, must be used together), `cursor`, `fulfillmentStatus` (PENDING/FULFILLED/CANCELED), `paymentStates` (comma-separated; default NOT_CHARGED,AUTHORIZED,PAID,REFUNDED). Cannot combine date filters with `cursor`. Up to 50 orders per page.

Create Order required fields: `channelName` (≤30 chars), `createdOn` (ISO 8601), `externalOrderReference` (≤200 chars), `lineItems[]` (non-empty), `fulfillments[]` (≤100), `grandTotal` (currency+value), `priceTaxInterpretation` (`EXCLUSIVE`|`INCLUSIVE`). Supports `inventoryBehavior` (`DEDUCT`|`SKIP`), `testmode` flag, internal notes. **Requires `Idempotency-Key` header.**

Order object fields (key ones): `id`, `orderNumber`, `customerId`, `customerEmail`, `channel`, `channelName`, `createdOn`, `modifiedOn`, `fulfillmentStatus`, `paymentState` (NOT_CHARGED/AUTHORIZED/PAID/REFUNDED/PENDING/FAILED/REFUND_PENDING/REFUND_FAILED/PARTIALLY_PAID), `lineItems[]`, `billingAddress`, `shippingAddress`, `discountLines`, `shippingLines`, `subtotal`, `taxTotal`, `shippingTotal`, `discountTotal`, `refundedTotal`, `grandTotal`.

Fulfillment POST body: `shipments[]`, `shouldSendNotification` (bool). Returns `204 No Content`.

Status codes: 200/201 success, 400 bad request, 404 not found, 409 conflict, 429 rate limited.

**Create Order has its own limit: 100 requests/hour/website when using an API key; this cap does not apply over OAuth.**

### Inventory (`/1.0/commerce/inventory`)
| Method | Path | Purpose |
|---|---|---|
| GET | `/1.0/commerce/inventory` | List stock for all variants (cursor pagination) |
| GET | `/1.0/commerce/inventory/{variantIdCsvs}` | Get stock for up to 50 specific variants |
| POST | `/1.0/commerce/inventory/adjustments` | Adjust stock (requires `Idempotency-Key`) |

```json
// GET /1.0/commerce/inventory response
{
  "inventory": [
    { "descriptor": "string", "isUnlimited": true, "quantity": 0, "sku": "string", "variantId": "string" }
  ],
  "pagination": { "hasNextPage": true, "nextPageCursor": "string", "nextPageUrl": "string" }
}
```

```json
// POST /1.0/commerce/inventory/adjustments request
{
  "decrementOperations": [{ "quantity": 0, "variantId": "string" }],
  "incrementOperations": [{ "quantity": 0, "variantId": "string" }],
  "setFiniteOperations": [{ "quantity": 0, "variantId": "string" }],
  "setUnlimitedOperations": ["string"]
}
```
Returns `204 No Content`.

### Products (`/v2/commerce/products`)
| Method | Path | Purpose |
|---|---|---|
| GET | `/v2/commerce/products` | List, filterable by date range and type |
| POST | `/v2/commerce/products` | Create (physical/service/gift card/digital) |
| GET | `/v2/commerce/products/{productIdCsvs}` | Get up to 50 products |
| POST | `/v2/commerce/products/{productId}` | Partial update |
| DELETE | `/v2/commerce/products/{productId}` | Delete |
| POST | `/v2/commerce/products/{productId}/images` | Upload image (async processing) |
| GET | `/v2/commerce/products/{productId}/images/{imageId}/status` | Poll image processing status |
| POST | `/v2/commerce/products/{productId}/images/{imageId}` | Update image alt text |
| DELETE | `/v2/commerce/products/{productId}/images/{imageId}` | Remove image |
| POST | `/v2/commerce/products/{productId}/images/{imageId}/order` | Reorder images |
| POST | `/v2/commerce/products/{productId}/variants` | Create variant |
| POST | `/v2/commerce/products/{productId}/variants/{variantId}` | Partial update variant |
| DELETE | `/v2/commerce/products/{productId}/variants/{variantId}` | Delete variant |
| POST | `/v2/commerce/products/{productId}/variants/{variantId}/image` | Associate image to variant |

Product fields: `id`, `name`, `description`, `type` (PHYSICAL/SERVICE/GIFT_CARD/DIGITAL), `isVisible`, `urlSlug`, `url`, `createdOn`, `modifiedOn`, `pricing`, `images[]`, `tags[]`, `storePageId`, `seoOptions`. Variant fields: `id`, `sku` (≤60 chars), `pricing` (required), `attributes` (PHYSICAL only), `gtin`, `mpn` (PHYSICAL only), `shippingMeasurements`, `stock` (PHYSICAL only), `image`.

```json
// POST /v2/commerce/products request
{
  "name": "Sample Product",
  "description": "Product description",
  "type": "PHYSICAL",
  "isVisible": true,
  "urlSlug": "sample-product",
  "storePageId": "page123",
  "tags": ["new"],
  "variants": [
    { "sku": "SKU-001", "pricing": { "basePrice": { "currency": "USD", "value": 49.99 } } }
  ]
}
```
```json
// 201 response
{
  "id": "prod-123",
  "createdOn": "2024-08-25T15:00:00Z",
  "modifiedOn": "2024-08-25T15:00:00Z",
  "name": "Sample Product",
  "type": "PHYSICAL",
  "isVisible": true,
  "url": "https://example.squarespace.com/product/sample-product",
  "urlSlug": "sample-product",
  "storePageId": "page123"
}
```

### Transactions (`/1.0/commerce/transactions`) — read-only
| Method | Path | Purpose |
|---|---|---|
| GET | `/1.0/commerce/transactions` | List, filters: `cursor`, `modifiedAfter`, `modifiedBefore`, `orderId`; up to 50/page |
| GET | `/1.0/commerce/transactions/{documentIds}` | Get specific documents, comma-separated |

TransactionDocument: id/createdOn/modifiedOn/customerEmail, payment amounts, card type, external transaction IDs, processing fees, refunds, sales/shipping line items with taxes, net payment total. Status: 200 success, 400 bad request, 404 (Get only).

### Profiles (`/1.0/profiles`) — **maintenance mode, prefer Contacts API**
| Method | Path | Purpose |
|---|---|---|
| GET | `/1.0/profiles` | List, filter/sort, up to 50/page, cursor pagination |
| GET | `/1.0/profiles/{profileIdCsvs}` | Get up to 50 by ID |

List filters: `sortDirection`, `sortField` (createdOn/id/email/lastName), `filter` (semicolon-separated: isCustomer, hasAccount, email), `email` (URL-encoded), `cursor`.

```json
{
  "profiles": [{
    "id": "id", "email": "email", "firstName": "firstName", "lastName": "lastName",
    "createdOn": "2024-08-25T15:00:00Z", "isCustomer": true, "hasAccount": true,
    "acceptsMarketing": true,
    "address": { "address1": "459 Broadway", "city": "New York", "countryCode": "US", "postalCode": "10003" },
    "transactionsSummary": { "orderCount": 0, "donationCount": 0, "totalOrderAmount": { "currency": "USD", "value": 49.99 } }
  }]
}
```

### Discounts (`/v1/commerce/discounts`)
| Method | Path | Purpose |
|---|---|---|
| GET | `/v1/commerce/discounts` | Paginated list, filter by status/criteria type/template/search |
| POST | `/v1/commerce/discounts` | Create — requires name, criteria, template, trigger, validFrom |
| GET | `/v1/commerce/discounts/{discountId}` | Get one |
| PUT | `/v1/commerce/discounts/{discountId}` | Replace |
| DELETE | `/v1/commerce/discounts/{discountId}` | Delete |
| GET | `/v1/fulfillments/fulfillment-options` | List fulfillment/carrier options usable in discount rules |

```json
{ "discount": { "id": "discount_123", "name": "Summer Sale", "status": "ACTIVE",
  "isLimitedUses": true, "maxUsesAllowed": 100, "numberOfUses": 45,
  "validFrom": "2024-08-25T15:00:00Z", "validTo": "2024-09-30T15:00:00Z" } }
```

### Contacts (`/v1/contacts`)
| Method | Path | Purpose |
|---|---|---|
| GET | `/v1/contacts` | Paginated list |
| POST | `/v1/contacts` | Create |
| POST | `/v1/contacts/query` | Filter/sort query |
| GET | `/v1/contacts/{contactId}` | Get one |
| PATCH | `/v1/contacts/{contactId}` | JSON merge patch update |
| DELETE | `/v1/contacts/{contactId}` | Delete |
| GET | `/v1/contacts/{contactId}/address-book` | List addresses |
| POST | `/v1/contacts/{contactId}/address-book` | Add address |
| GET/PUT/DELETE | `/v1/contacts/{contactId}/address-book/{entryId}` | Get/replace/remove one address |

```json
// Create request
{ "firstName": "john", "lastName": "doe", "locale": "en-US",
  "primaryEmail": { "acceptsMarketing": false, "email": "john@example.com" } }
```
```json
// Response
{ "contact": { "id": "64a7e3d2c8f1b95e30a14d2b", "firstName": "john", "lastName": "doe",
  "locale": "en-US", "createdOn": "2024-08-25T15:00:00Z",
  "primaryEmail": { "email": "john@example.com", "createdOn": "2024-08-25T15:00:00Z",
  "acceptsMarketing": { "acceptsMarketing": false } } } }
```

### Analytics (`/v1/analytics/transaction-summaries`)
| Method | Path | Purpose |
|---|---|---|
| POST | `/v1/analytics/transaction-summaries` | Query aggregated order/donation totals grouped by contact |

Request: `contactIds` (1–1000), `groupBy` (only value: `contactId`).
```json
{ "transactionsSummaryWrappers": [{
  "contactId": "a6e74e0c-2b4a-4b63-b4a3-9c5d1f3e8a7b",
  "transactionsSummary": {
    "donationCount": 0, "orderCount": 0,
    "totalOrderAmount": { "currency": "USD", "value": 49.99 },
    "totalDonationAmount": { "currency": "USD", "value": 49.99 },
    "totalRefundAmount": { "currency": "USD", "value": 49.99 },
    "firstOrderSubmittedOn": "2024-08-25T15:00:00Z",
    "lastOrderSubmittedOn": "2024-08-25T15:00:00Z"
  } }] }
```

## 5. Webhook Subscriptions API (`/1.0/webhook_subscriptions`) — OAuth only

| Method | Path | Purpose |
|---|---|---|
| GET | `/1.0/webhook_subscriptions` | List, up to 25 |
| POST | `/1.0/webhook_subscriptions` | Create |
| GET | `/1.0/webhook_subscriptions/{id}` | Get one |
| POST | `/1.0/webhook_subscriptions/{id}` | Update |
| DELETE | `/1.0/webhook_subscriptions/{id}` | Delete |
| POST | `/1.0/webhook_subscriptions/{id}/actions/rotateSecret` | Rotate signing secret |
| POST | `/1.0/webhook_subscriptions/{id}/actions/sendTestNotification` | Send test payload |

**Note the direct contradiction across pages**: the endpoint doc says "API keys are not supported" for Webhook Subscriptions (OAuth-only), while the authentication-and-permissions overview lists it as "Read/Write (OAuth only)" too — consistent, so treat webhooks as strictly OAuth.

Topics observed: `order.create`, `order.update`, `extension.uninstall`, `contact.create`, `contact.update`, `contact.delete`, `address.create`, `address.update`, `address.delete`. Scopes required align with topic (order topics need `website.orders`, contact topics need `website.contacts`).

Payload shape:
```json
{
  "id": "notification-id",
  "websiteId": "site-id",
  "subscriptionId": "subscription-id",
  "topic": "order.create",
  "createdOn": "2024-08-25T15:00:00Z",
  "data": { "...": "event-specific fields" }
}
```
Squarespace may add new fields to `data` without a version bump; only breaking changes get a version change. Subscriptions never expire on their own.

Signature verification:
- Header: `Squarespace-Signature`
- Algorithm: HMAC-SHA256, keyed with the **hex-decoded raw bytes** of the subscription secret, signing the **raw UTF-8 request body** (not re-serialized JSON).
- Secret is shown only at subscription creation or on secret rotation.
- Compare with constant-time comparison.
```javascript
const crypto = require('crypto');
const expectedSignature = crypto.createHmac('sha256', Buffer.from(secret, 'hex'))
  .update(payload) // raw request body string
  .digest('hex');
const isFromSquarespace = crypto.timingSafeEqual(
  Buffer.from(expectedSignature),
  Buffer.from(headerSignature)
);
```

Retry behaviour: a delivery attempt fails on any non-2xx response or a timeout. Squarespace **retries for up to 48 hours**; exact retry count/backoff schedule is **[unverified — not published]**. Persistent failure can cause Squarespace to **delete the subscription**.

## 6. Rate limits

- General: **300 requests/minute (5 req/sec)** per key/token. Over limit → `429 Too Many Requests`, ~1-minute cooldown.
- Create Order specifically: **100 requests/hour/website** when authenticated with an API key; **this cap is lifted when using OAuth**.
- Exact 429 response headers/body structure: **[unverified — not detailed in fetched docs]**.

## 7. Pagination and errors

- Cursor-based pagination throughout: response includes `pagination.hasNextPage`, `pagination.nextPageCursor`, `pagination.nextPageUrl`.
- Cursors are **dynamic**, not a fixed snapshot — the underlying collection can change between pages, so results may shift.
- Cannot combine date-range filters with `cursor` on Orders.
- Standard HTTP status codes used throughout (200/201/204 success; 400/404/409/429 error) but the **general error response body schema is not published** in the fetched pages — **[unverified]**.

## 8. What the APIs cannot do

- **No Pages/Content CRUD API.** There is no endpoint to read or write site pages, blog posts, layouts, or Fluid Engine content. The only content-adjacent surface is the **Custom Code Spec** for 7.1 sites, which is a contract for injecting code blocks/snippets — not a content API.
- **No public Forms submission REST API.** Form data access is only via the **Zapier integration** (Forms permission on an API key, used for the Zapier connector), not a documented direct REST endpoint for reading form submissions. Treat any "Forms API" reference as the Zapier-scoped permission, not a general-purpose endpoint — **[unverified beyond this]**.
- **No browser/CORS-based access** — server-to-server only by design; Squarespace explicitly advises against exposing tokens client-side.
- **Reseller APIs are "coming soon"** — not usable today [unverified ship date].
- **Permissions on an issued key/token cannot be edited** — only reissued.
- **Profiles API is in maintenance mode** — Squarespace is steering integrators to the Contacts API instead for customer data.
- No documented endpoints for: gift-card balance lookup beyond product type, coupon/discount usage analytics beyond the Analytics endpoint shown, refund creation (Transactions API is read-only), or subscription/recurring-order management beyond what's visible in Orders' `paymentState`.

## 9. Conflicts with prior belief

- None held prior to this research — this is a first pass on Squarespace's developer APIs for this knowledge base.
- Internally, two plan-tier statements conflict: the Commerce APIs overview says custom API-key applications require **Commerce Advanced**, while the support-center API-key article says Orders/Inventory/Transactions/Forms are available from **Core** plan up. Both are cited above; flagged as unresolved rather than silently picking one.

## Sources

- https://developers.squarespace.com/
- https://developers.squarespace.com/commerce-apis/overview
- https://developers.squarespace.com/commerce-apis/orders
- https://developers.squarespace.com/commerce-apis/inventory
- https://developers.squarespace.com/commerce-apis/products
- https://developers.squarespace.com/commerce-apis/transactions
- https://developers.squarespace.com/commerce-apis/profiles
- https://developers.squarespace.com/commerce-apis/discounts
- https://developers.squarespace.com/commerce-apis/analytics
- https://developers.squarespace.com/commerce-apis/contacts
- https://developers.squarespace.com/commerce-apis/webhooksubscriptions
- https://developers.squarespace.com/commerce-apis/authentication-and-permissions
- https://developers.squarespace.com/commerce-apis/oauth
- https://developers.squarespace.com/commerce-apis/rate-limits
- https://developers.squarespace.com/commerce-apis/making-requests
- https://developers.squarespace.com/commerce-apis/faq
- https://developers.squarespace.com/webhooks/overview
- https://developers.squarespace.com/webhooks/verifying-notifications
- https://developers.squarespace.com/webhooks/notification-delivery
- https://support.squarespace.com/hc/en-us/articles/236297987-Squarespace-API-keys
