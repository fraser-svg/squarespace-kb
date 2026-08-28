---
name: squarespace
description: Working on a Squarespace site — Custom CSS, Code Injection, Code Blocks, Developer Platform/JSON-T, Commerce APIs and webhooks, plus platform, commerce, SEO, domains, plans and hard limits. Use for any Squarespace question or build, especially custom code. Routes to a local knowledge base at ~/squarespace-kb and biases towards fetching Squarespace's live docs over pre-trained knowledge.
---

# Squarespace

Your pre-trained knowledge of Squarespace is stale and partly wrong (plan names changed in 2026; 7.0 and 7.1 diverge sharply; the Developer Platform is 7.0-only). **Prefer retrieval over recall.**

Knowledge base: `~/squarespace-kb/` — built 2026-08-28 from primary docs, every source URL HTTP-200 checked. Read `~/squarespace-kb/README.md` first if unsure which file applies.

## Retrieval sources

| Source | Use for |
|---|---|
| https://support.squarespace.com/hc/en-us | Platform behaviour, custom code articles, plan gating, limits |
| https://developers.squarespace.com/ | Commerce APIs, webhooks, OAuth, Developer Platform / JSON-T |
| https://www.squarespace.com/pricing | Plan prices (JS-rendered — needs a browser, not a plain fetch) |

When the KB and the live docs disagree, **trust the docs** and correct the KB file. Never quote a price, rate limit, plan gate or API field without a fetched page behind it. Claims marked `[unverified]` in the KB are not facts.

## Route the task

```
Change how it looks
├─ Achievable in Site Styles? → do it there (supported path)
└─ Not achievable → Custom CSS panel /design/custom-css → 01-custom-css.md
   └─ One section only → data-section-id selector (community-documented) → 01-custom-css.md

Add a script / tag / pixel
├─ Whole site → Settings > Advanced > Code Injection (Core+) → 02-code-injection.md
├─ One page → page settings > Advanced → 02-code-injection.md
├─ After purchase → Order Confirmation / Order Status injection → 02-code-injection.md §dynamic tags
└─ Checkout page → NOT POSSIBLE. No injection on checkout.

Put content/widget in one spot on the page
└─ Code Block (JS + iframes need Core+; 400KB cap) or Embed Block (oEmbed) → 03-code-blocks.md

Read or write store data from outside
└─ Commerce APIs, API key or OAuth → 05-apis.md
   └─ Want to create/edit PAGES or CONTENT via API → does not exist. Say so.

Control the template's HTML
└─ Developer Platform — 7.0 ONLY, irreversible, no 7.1 support → 04-developer-platform.md
   └─ Site is 7.1 → the ceiling is CSS + injection + blocks. Do not route here.

Redirects / SEO / DNS / SSL / email → 07-seo-domains.md
Store setup, payments, shipping, tax, POS → 06-commerce.md
Which plan is needed / fees → 08-billing-plans.md (fee table verified; dollar prices are not)
"Can Squarespace even do this?" → 09-limits-gotchas.md FIRST
Known-good pattern for a common job → 10-recipes.md
Version, editor, page types, members, blogging → 00-platform.md
```

## Rules that prevent wrong answers

1. **Establish 7.0 vs 7.1 before advising.** They differ on templates, Developer Platform, AJAX behaviour and CSS persistence.
2. **Check the plan tier before promising a feature.** JavaScript in Code Blocks, iframes, Code Injection and API keys are all plan-gated.
3. **No server-side code exists on Squarespace** — no PHP/Ruby/SQL, and no CORS support for browser calls to third-party APIs. Route those through your own host.
4. **CSS goes in the CSS Editor, not Code Injection** — Squarespace documents that AJAX loading breaks injected CSS.
5. **"It doesn't work" is often the editor, not the code.** Scripts don't run while logged in; check Preview in Safe Mode first.
6. **State the support boundary** when handing over custom code: Squarespace support will not troubleshoot it, and platform updates can break it.
7. **Say "no" plainly** when the platform can't do it (content API, checkout injection, server code) rather than inventing a workaround.
