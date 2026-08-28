# Billing & Plans

> Fetched: 2026-08-28

## Current plan tiers (2026)

Squarespace moved, in early 2026, to a **four-plan model — Basic, Core, Plus, Advanced** — replacing the older Personal / Business / Commerce (Basic/Advanced) naming. The live `squarespace.com/pricing` page itself would not render its pricing table through automated fetch (JS-rendered table, content did not resolve in the fetched DOM), so exact prices below are triangulated across multiple third-party trackers current as of August 2026 and should be treated as **`[unverified]`** pending a direct confirm on the pricing page in a real browser.

| Plan | Annual billing (per mo) | Monthly billing (per mo) |
|---|---|---|
| Basic | ~$16 `[unverified]` | ~$25 `[unverified]` |
| Core | ~$23 `[unverified]` | ~$33 `[unverified]` |
| Plus | ~$39 `[unverified]` | ~$56 `[unverified]` |
| Advanced | ~$99 `[unverified]` | ~$139 `[unverified]` |

- Paying annually saves **up to 36%** vs. monthly billing (confirmed language on pricing page).
- Free trial: **14 days** (confirmed language on pricing page: "Free for 14 days").
- Annual plans include free custom-domain registration for the first year `[unverified — pricing page referenced "free custom domain" broadly, exact year-one-free framing not independently confirmed this pass]`.

## What each tier unlocks

From the partial pricing-page fetch plus Help Center cross-checks:

- **Code block (basic)** and **CSS Editor / Embed block** are available on lower tiers.
- **Code injection**, **advanced code block**, and premium integrations are gated to higher tiers.
- Directly confirmed via the code-injection Help Center article: **Code Injection is available on Core, Plus, Advanced** (and some legacy billing plans) — **not** on Basic. Treat "Basic = no code injection" as the reliable boundary; the old-plan-name mapping in third-party trackers is noisier than this Help Center statement.
- **Custom CSS** (CSS Editor) generally tracks with Code Injection availability — present from Core upward; `[unverified]` whether Basic also gets CSS Editor without injection.
- **Developer Platform / API access**: the Developer Platform (template-level HTML/LESS/JSON-T access via Git) and Squarespace's REST APIs are separate, higher-tier/advanced-commerce capabilities historically gated above the entry tier; exact current-tier gating under the new Basic/Core/Plus/Advanced names is `[unverified]` — needs a direct Developer Platform FAQ fetch.
- **Transaction fees** — VERIFIED 2026-08-28 from https://support.squarespace.com/hc/en-us/articles/29215717722637-Selling-on-the-Basic-Core-Plus-and-Advanced-plans :

| Plan | Commerce transaction fee | Squarespace Payments (domestic card) | Digital product fee |
|---|---|---|---|
| Basic | 2% | 2.9% + $0.30 | 7% |
| Core | 0% | 2.9% + $0.30 | 5% |
| Plus | 0% | 2.7% + $0.30 | 1% |
| Advanced | 0% | 2.5% + $0.30 | 0% |

All four plans bill monthly or annually; annual billing lowers the effective monthly cost and includes a free custom domain for one year (same source).
- **Member areas / online courses / gated content**: available as features on the higher tiers (Plus/Advanced-equivalent); paid membership/subscription commerce ties to the same fee schedule above. `[unverified]` exact tier cutoff.

## Trial, billing, cancellation, refunds

- Trial length: **14 days**, VERIFIED 2026-08-28 — "We offer a 14-day free website trial so you can try Squarespace and get to know our features before subscribing" and "We don't require credit card information to sign up for a trial." A one-time **7-day extension** can be requested. Source: https://support.squarespace.com/hc/en-us/articles/206536827-Starting-a-Squarespace-trial-site , https://support.squarespace.com/hc/en-us/articles/205809808-Extend-your-website-trial
- Cancellation and refund policy specifics (e.g. exact refund window, prorate behavior) were **not fetched** this pass — flag as a follow-up before quoting a refund window to a client. `[unverified]`.

## Conflicts with prior belief

The plan names **Personal / Business / Commerce (Basic) / Commerce (Advanced)**, which were Squarespace's naming for years, are **no longer current** — Squarespace replaced them with **Basic / Core / Plus / Advanced** in early 2026. Any prior notes or muscle-memory referencing "Business plan" or "Commerce Advanced" pricing/features are stale and should be re-mapped to the new tier names before reuse.

## Sources

- https://www.squarespace.com/pricing (partial render only — pricing table did not resolve in automated fetch; flagged, not silently trusted)
- https://support.squarespace.com/hc/en-us/articles/205815908-Using-code-injection (confirmed: Code Injection on Core, Plus, Advanced, and select legacy plans)
- Third-party trackers cross-referenced for tier names/prices (not primary sources, used only to triangulate since the primary pricing page did not fully render): tech.co/website-builders/squarespace-pricing, costbench.com/software/cms/squarespace, jaksdigital.com/blog/squarespace-website-pricing, litextension.com/blog/squarespace-pricing

## Action needed

The pricing page's actual dollar figures and exact tier→feature/fee mapping could not be confirmed with a primary-source render in this pass. Before quoting prices or fee percentages to a client, fetch `https://www.squarespace.com/pricing` in a JS-capable browser (or ask team-lead to re-run the fetch) and correct the `[unverified]` rows above.
