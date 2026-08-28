# For AI agents working on Squarespace

Read this first. It exists because pre-trained knowledge about Squarespace is stale and
confidently wrong in ways that waste a client's time.

## The four facts that break stale assumptions

1. **Plans were renamed in 2026** to Basic / Core / Plus / Advanced (previously Personal /
   Business / Commerce Basic / Commerce Advanced). Feature gating moved with them.
2. **The Developer Platform (JSON-T templates) is 7.0 only.** It does not exist on 7.1.
   On a 7.1 site the ceiling is Custom CSS + Code Injection + Code Blocks. Never route a
   7.1 user to Developer Mode.
3. **There is no Pages or Content API**, and no public Forms REST API. You cannot create or
   edit site content programmatically. Say so plainly rather than inventing a workaround.
4. **Checkout pages accept no code injection at all.** Order Confirmation and Order Status
   pages do; checkout does not.

## How to use this repo

| Question | File |
|---|---|
| Version, editor, page types, members, blogging | `00-platform.md` |
| Styling beyond Site Styles, targeting sections | `01-custom-css.md` |
| Adding scripts, tags, pixels; where they land | `02-code-injection.md` |
| Code / Markdown / Embed blocks, plan gating, limits | `03-code-blocks.md` |
| Template-level HTML, JSON-T, Git workflow | `04-developer-platform.md` |
| Commerce APIs, OAuth, webhooks, rate limits | `05-apis.md` |
| Store, payments, shipping, tax, POS | `06-commerce.md` |
| Redirects, sitemap, SEO, domains, DNS, SSL | `07-seo-domains.md` |
| Which plan is needed, transaction fees | `08-billing-plans.md` |
| "Can Squarespace even do this?" — read before promising anything | `09-limits-gotchas.md` |
| A known-good pattern for a common job | `10-recipes.md` |

## Rules

- **Prefer retrieval over recall.** Every file ends with a `## Sources` list of real
  Squarespace URLs. Before quoting a price, rate limit, plan gate or API field, fetch the
  cited page. If the docs and these notes disagree, the docs win — and fix the file.
- **`[unverified]` is not a fact.** It marks something the research pass could not confirm
  from a Squarespace page. Do not repeat it as though it were established.
- **Read `## Conflicts with prior belief` first.** That is where the mistakes come from.
- **Establish 7.0 vs 7.1 before advising.** They differ on templates, Developer Platform,
  AJAX behaviour and CSS persistence.
- **Check the plan tier before promising a feature.** Code Injection, JavaScript in Code
  Blocks, iframes and API keys are all gated.
- **State the support boundary.** Squarespace will not troubleshoot custom code, and
  platform updates can break it. Clients should hear that before you hand them code.

## Provenance

Built 2026-08-28 from support.squarespace.com, developers.squarespace.com and the pricing
page. Every source URL was checked mechanically and returned HTTP 200 at the time of
writing. Squarespace changes often — see the refresh command in `README.md`.

## Related

`github.com/fraser-svg/sqsp-kit` — a component runtime that injects design-system
components into Squarespace 7.1 through Code Injection, built against these constraints.
