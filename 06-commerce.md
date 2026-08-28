# Squarespace Commerce

> Fetched: 2026-08-28

## Plan tiers (2025 restructure)

Squarespace replaced legacy plans (Personal, Business, Commerce Basic, Commerce Advanced) with four new tiers: **Basic, Core, Plus, Advanced**. Rollout is in waves — some sites may still see legacy tier names. [unverified: exact cutover date/whether all accounts migrated]

Transaction fee (Squarespace's own cut, on top of payment processor fees):
- Basic: 2%
- Core: 0%
- Plus: 0%
- Advanced: 0%

Digital product fee: Basic 7%, Core 5%, Plus 1%, Advanced 0%.

Legacy tier fees (for reference): Commerce Basic 0%, Commerce Advanced 0%, Business 3%, Legacy Personal 3%, Legacy Business 2%. Accounts that signed up before Nov 3, 2015 and never moved to a current plan are exempt from the transaction fee.

Feature gating by tier:
- Basic/Core+: unlimited products, invoices/proposals, courses/memberships all included at Basic.
- Core and above: third-party integrations, custom code blocks with JavaScript, purchase funnel analytics, carrier-calculated shipping, automatic discounts, product waitlists.
- Plus and above: reduced payment processing rates.
- Advanced: lowest processing rates, no digital product fee, unlimited video storage.
- Square (payment processor for in-person POS) requires Basic, Core, Plus, Advanced, Commerce Basic, Commerce Advanced, or the most recent Legacy Commerce plan.

## Store setup

Setup flow: choose a selling model (products, services, content, classes, appointments) → connect a payment processor → configure inventory/shipping/taxes/discounts → market (social sync, email) → manage client relationships (invoices/proposals). You can create a store page and send invoices on any plan; higher tiers add features and lower transaction fees.

## Product types

- **Physical products** — merchandise; requires at least one shipping, local pickup, or local delivery method configured or customers can't check out. Set price, sale price, quantity/SKU, unlimited-quantity toggle, variants (color/size/design each with own image/SKU/price/inventory), weight/dimensions (for carrier-calculated shipping), categories/tags.
- **Download (digital) products** — ebooks, audio, other files. Customer gets a download link active 24 hours after first click (stays active even if order later canceled); expired link triggers a new one to the purchase email. Order auto-fulfills.
- **Service products** — appointment/service-based selling.
- **Gift cards** — sold as a unique digital code, not a physical card; delivered as printable PDF or emailed to recipient or self. Auto-fulfilled at checkout. Can be applied at POS by entering the code in the Squarespace iOS app to check balance and apply toward a sale.
- **Subscription products** — recurring/auto-renewing purchases; eligible plans can create, edit, and discontinue subscription products.
- Products can be set to $0.00 price (free product/free download) — checkout still runs but skips payment info.

## Checkout

Features: countdown timers and limited-release prep, skip-cart-page option, customizable checkout experience, custom checkout forms, reserved cart (hold items 5–20 minutes with a countdown timer, then auto-release back to inventory if the timer expires before purchase completes).

## Payment processors

- **Squarespace Payments** (native) — Visa, Mastercard, AMEX, Discover, JCB, Diners Club, UnionPay, Apple Pay, Afterpay/Clearpay, Klarna, ACH (US only), SEPA, iDEAL. Rolling out to more countries; check availability by region.
- **Stripe** (third-party) — Visa, Mastercard, AMEX, Discover (US only), Diners Club, JCB, Afterpay/Clearpay, Apple Pay, plus PayPal Business connection enables PayPal/Venmo.
- **PayPal** — connects for PayPal and Venmo payments via a PayPal Business account.
- **Square** — in-person Point of Sale processor only (not for online checkout); requires Basic/Core/Plus/Advanced/Commerce Basic/Commerce Advanced/recent Legacy Commerce plan.
- **Apple Pay** — enabled automatically (no extra fee) when Squarespace Payments or Stripe is the connected processor.
- Two separate cost layers apply per transaction: the payment processor's processing rate, and Squarespace's own commerce transaction fee (see plan table above). Processing fees are non-refundable, including on test orders.

## Point of sale (in person)

Sell in person via the Squarespace iOS/Android app: Tap to Pay (uses the phone's own NFC, needs Squarespace Payments/Stripe/Square as processor), Square Reader (US only, needs a Square account; supports magstripe/contactless/chip; does not support Square Register/Stand/Terminal; cannot accept Afterpay/Clearpay through POS), and Pay Links/QR codes (no hardware). Available in US and UK, features vary by region.

## Shipping

Rate types: **Flat Rate** (per-order fee + optional per-item fee, or $0 fees for free shipping), **Weight-based** (fee scales with total order weight), **Carrier-calculated** (live rates from carrier, requires product weight/dimensions; Core plan or above). **Shipping zones** let you restrict destinations or vary fees by location. Any store selling physical products must offer at least one shipping, local pickup, or local delivery option.

## Taxes

Two methods: **Automated tax rates** (paid feature; calculates Sales Tax/VAT/GST at checkout based on business address, customer address, and registered jurisdictions) and **Manual tax rates** (merchant sets rates per region). Also supports TaxJar integration, VAT/GST collection with tax-inclusive pricing, and receipt customization. Squarespace explicitly states this is not legal/accounting advice — consult a tax advisor.

## Discounts and promotions

Create via Add Discount: percentage off (whole number, doesn't apply to shipping) or flat amount off (doesn't apply to shipping or orders below the discount amount) — scoped to a product, order, or pricing plan. Delivery as a **promo code** (customer enters at checkout) or **automatic discount** (applies to eligible orders with no code, up to 100 automatic discounts can exist; automatic discounts require Core plan or above). Promote codes via announcement bar. Up to three AI-recommended discounts can be generated.

## Abandoned checkout recovery

Sends an automated reminder email ~24 hours after a customer abandons checkout, if: customer entered email or is logged into a customer account, added an in-stock item to cart, then left without completing purchase. Email subject/message/header/footer is customizable. Recovery and abandonment stats are tracked in Analytics. Available on Basic, Core, Plus, Advanced (or some Legacy plans).

## Inventory management

Managed from the Products panel (all products across the site) or per store page (just that page's products). Commerce-plan sites can bulk-edit products via CSV upload/re-import. Per-product: regular price, sale price, quantity, SKU, unlimited-quantity toggle.

## Order management

Order statuses: Pending, Fulfilled, Canceled. Digital products, gift cards, and subscriptions auto-fulfill at checkout; physical orders are marked Fulfilled manually, optionally with a carrier and tracking number (max 125 chars) — the app supports barcode scanning for tracking entry, and bulk-fulfill for multiple orders at once. A fulfilled order can be reverted to Pending, but the fulfillment notification email already sent cannot be recalled. No built-in way to delay a charge or partially/temporarily refund from order status alone — cancellations/refunds are handled through the order actions, with support contact needed for edge cases. [unverified: exact refund UI steps — page fetched did not detail the refund flow itself]

## Extensions / App Market

Squarespace Extensions are third-party tools that connect to a site for tasks like sales-tax compliance, drop shipping, SEO, and social marketing. Categories: Finances (bookkeeping, tax compliance, reports), Inventory & products (drop shipping, inventory management, print-on-demand, wholesale), Sales & marketing (PPC, SEO, SMS, social), Shipping & fulfillment (branded tracking, discounted rates, fulfillment). Extensions are built/managed by third parties and fall outside Squarespace's support scope beyond connecting/disconnecting them. Named integrations found: Printful (custom merch), Etsy, TaxJar.

## Sources

- https://support.squarespace.com/hc/en-us/categories/200290338-Commerce
- https://support.squarespace.com/hc/en-us/articles/206779077-Getting-started-with-Squarespace-Commerce
- https://support.squarespace.com/hc/en-us/articles/235161188-Connect-a-payment-processor
- https://support.squarespace.com/hc/en-us/articles/206541017-What-payment-methods-can-I-accept-with-Squarespace-Commerce
- https://support.squarespace.com/hc/en-us/articles/206540777-Physical-products
- https://support.squarespace.com/hc/en-us/articles/206540697-Fulfilling-orders
- https://support.squarespace.com/hc/en-us/articles/360035711431-Selling-in-person-with-Squarespace-point-of-sale
- https://support.squarespace.com/hc/en-us/articles/29215717722637-Selling-on-the-Basic-Core-Plus-and-Advanced-plans
- https://support.squarespace.com/hc/en-us/articles/27853679334157-Transaction-fees-and-payment-processing-rates
- https://support.squarespace.com/hc/en-us/articles/205811228-Managing-inventory (via search snippet)
- https://support.squarespace.com/hc/en-us/articles/205811178-Create-discounts (via search snippet)
- https://support.squarespace.com/hc/en-us/articles/207294117-Abandoned-checkout-recovery (via search snippet)
- https://support.squarespace.com/hc/en-us/articles/36378332727949-Collecting-taxes-for-your-online-transactions (via search snippet)
- https://support.squarespace.com/hc/en-us/articles/206540667-Set-up-shipping-rates (via search snippet)
- https://support.squarespace.com/hc/en-us/articles/206540787-Download-products (via search snippet)
- https://support.squarespace.com/hc/en-us/articles/115012234727-Selling-gift-cards (via search snippet)
- https://support.squarespace.com/hc/en-us/articles/360000975547-Squarespace-Extensions (via search snippet)

Note: several sources were confirmed via WebSearch result snippets rather than a full WebFetch render (the direct fetch returned unrelated cached page content for those specific URLs); facts from those are attributed to Squarespace's own search snippets, not paraphrase.

## Conflicts with prior belief

- Squarespace's plan naming has changed from the widely-known **Personal/Business/Commerce Basic/Commerce Advanced** structure to **Basic/Core/Plus/Advanced**, rolling out in waves as of this fetch (2026-08-28). Any pre-trained assumption of "Commerce Basic" / "Commerce Advanced" as current plan names is outdated — those are now legacy tier names, though still referenced for backward compatibility (e.g. Square eligibility copy).
- Automatic discounts and carrier-calculated shipping now require Core plan or higher, not just "any Commerce plan" as older docs implied.
