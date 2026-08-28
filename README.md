# Squarespace Knowledge Base

**AI agents: read [AGENTS.md](AGENTS.md) first.** It carries the four facts that most
stale assumptions get wrong, and the rules for using these notes safely.

> Built 2026-08-28 from Squarespace's own documentation (support.squarespace.com, developers.squarespace.com, squarespace.com/pricing).
> Every source URL in these files was mechanically checked and returns HTTP 200.

Squarespace docs change often and pre-trained knowledge about them is stale. Treat these files as a fast index, **not** as final truth: before quoting a price, a rate limit, a plan gate or an API field to a client, re-fetch the cited URL.

| File | Covers |
|---|---|
| `00-platform.md` | 7.0 vs 7.1, Fluid Engine vs Classic Editor, page/section/block model, page types, navigation, members, blogging, forms |
| `01-custom-css.md` | Custom CSS panel, site-wide scope, custom file uploads, 7.1 section/block targeting (community-sourced, flagged), support boundary |
| `02-code-injection.md` | Every injection point + plan gating, order-page dynamic tags, AJAX/CSS gotcha, checkout exclusion |
| `03-code-blocks.md` | Code / Markdown / Embed blocks, JS + iframe plan gating, 400KB limit, editor-vs-live rendering |
| `04-developer-platform.md` | Developer Mode: **7.0 only**, Git workflow, JSON-T, local dev server, irreversibility |
| `05-apis.md` | Commerce APIs, OAuth vs API key, webhooks + signature verification, rate limits, and what the APIs cannot do |
| `06-commerce.md` | Store setup, product types, payments, shipping, tax, discounts, POS, Extensions |
| `07-seo-domains.md` | SEO panel, URL mappings/redirects, sitemap, domains, DNS, SSL, Google Workspace |
| `08-billing-plans.md` | Basic / Core / Plus / Advanced tiers, verified transaction-fee table, feature gating |
| `09-limits-gotchas.md` | Hard platform limits, support boundary, export limitations, things custom code cannot do |
| `10-recipes.md` | Working patterns, each tied to the doc that sanctions it |

## Reading the annotations
- `[unverified]` — the writing agent could not confirm this from a fetched Squarespace page. Do not repeat it as fact.
- `## Conflicts with prior belief` — where the live docs contradict common/older assumptions. Read these first; they are where mistakes come from.
- Community sources (forum, agency blogs) are labelled as such. They are not primary.

## Known gaps to close
- **Plan prices**: `squarespace.com/pricing` renders its table in JS, so exact dollar figures could not be fetched. The transaction-fee table in `08` IS verified; the dollar prices are not.
- **7.1 CSS targeting**: no official Squarespace article enumerates the `data-section-id` / block-ID system. It works, but it is community-documented.
- **Refund/cancellation windows**: not fetched this pass.

## The /squarespace skill

`skill/SKILL.md` is a Claude Code skill that routes a task to the right file here. See
[skill/README.md](skill/README.md) to install it. Other tools need no install — point them
at `AGENTS.md`.

## Refreshing
Re-run the four research passes (platform+commerce, custom code, APIs, ops) against the Sources lists in each file, then re-check every URL:
```sh
grep -rhoE 'https?://[^ )">]+' ~/squarespace-kb/*.md | sed 's/[.,;`]*$//' | sort -u | \
  while read u; do printf '%s %s\n' "$(curl -sL -o /dev/null -w '%{http_code}' -A 'Mozilla/5.0' --max-time 20 "$u")" "$u"; done | sort
```
