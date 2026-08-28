# SEO & Domains

> Fetched: 2026-08-28

## SEO panel and per-page SEO settings

- Page-level SEO lives in **page settings > SEO tab** (hover page title > gear icon > SEO tab).
- **SEO title**: shows in browser tabs, search engine results, and social shares. Not available on homepages — homepage uses the site-wide SEO title/description instead.
- **SEO description**: Squarespace calls it a "page meta description" — "the text that may appear below a page title/link in search engine results." Recommended length 50–300 characters. Not available on homepages.
- **URL slug**: editable per page; forms the page's path, e.g. slug `/about` → `https://yourdomain.com/about`.
- **Search preview**: page settings shows a live preview of how the page may render in search results.
- **Hide from search**: a per-page toggle to exclude an individual page (or a whole collection — blog, store, events — including its items) from search engines while it stays publicly visitable.
- Squarespace auto-generates structured data/metadata and clean, indexable HTML (adds `<h1>`/`<h2>` automatically to headings) — described generally as "How does Squarespace optimize my site for search results" but no user-editable schema/JSON-LD control was found in the fetched pages. `[unverified]` whether users can add custom structured data beyond code injection.
- No dedicated canonical-tag setting or AMP support surfaced in fetched docs — Squarespace does not offer AMP. `[unverified — could not confirm via a dedicated "canonical" or "AMP" support article]`.
- New: "Optimize your site for AI-powered search engines" and "Request that AI models exclude your site" articles exist (titles only, not fetched in full) — Squarespace now documents AI-crawler behavior as of 2026.

## URL Mappings (301/302 redirects) — verbatim syntax

Location: **Settings > Developer tools > URL mappings** panel (also referenced as Advanced settings in some versions).

Format, one rule per line:
```
/old-url -> /new-url 301
```
- Arrow is `->` (dash + greater-than), no spaces variant issues; both sides given as paths.
- Redirect type is `301` (permanent, passes SEO rank) or `302` (temporary, rank stays with original).
- Wildcard variable `[name]` redirects an entire collection at once:
```
/blog/[name] -> /posts/[name] 301
/store/p/[name] -> /buy/p/[name] 301
```
- External-domain target must include the scheme:
```
/old-page -> https://external-domain.com/path 301
```
- RSS special case — strip query params from the *old* side only:
```
/old-url -> /new-url?format=rss 301
```

**Rules:**
- Redirects are evaluated top to bottom; a more general rule placed above a specific one will shadow it — order matters.
- The **old URL must not exist** (page deleted or disabled) and the **new URL must exist**.
- Cannot redirect the homepage (`/`).
- Avoid `?`, `&`, `#` in the mapping lines (they break parsing).
- Cannot redirect static asset/image/file URLs (served from CDN).
- Field capacity: **400 KB**, roughly 2,500 redirect lines.
- Only single-domain redirects permitted (can't bulk-map across arbitrary domains).

**Errors:**
| Error | Cause |
|---|---|
| "Not enough parts" | Missing `->` or missing redirect type |
| "Too many parts" | Duplicate/extra elements on the line |
| "Expected to find 301 or 302" | Invalid redirect-type token |

**Troubleshooting 404s:** triggering the same redirect twice within 2 minutes can show a 404 (anti-loop precaution); a redirect pointing at a disabled/deleted target also 404s; on 7.0 sites with AJAX loading enabled, redirects can misbehave/404.

## Sitemap.xml

- Squarespace auto-generates and links `sitemap.xml` for every site — lists every URL plus image metadata "with proper priority for perfect indexing."
- Fully automatic — not user-editable. Updates when you add/remove content, typically visible within an hour, up to 24 hours in some cases.
- View at Settings (or Marketing) > **SEO** panel ("View your site map" support article) or by requesting `/sitemap.xml` directly.

## robots.txt

- All Squarespace sites share one system-generated `robots.txt`; **users cannot access or edit it.**
- Squarespace blocks crawling of internal-use/duplicate-content paths, e.g. `/config/` (admin login) and `/api/` (blocks the Analytics tracking cookie endpoint).
- No per-site custom robots.txt directives are possible.

## Canonical tags / structured data / AMP

- Structured data/metadata generation is automatic and not directly editable by end users beyond what code injection can add manually. `[unverified]` — no article found describing a canonical-URL override control.
- AMP: no Squarespace support article found offering or describing AMP; treat as **not supported**. `[unverified as an explicit "not supported" statement — inferred from absence in docs]`.

## Google Search Console verification

- Documented via "Verifying your site with Google Search Console" (title only fetched) — standard flow is adding an HTML tag via code injection or a DNS TXT record; exact current method not fetched in full text this pass. `[needs follow-up fetch to quote exact steps]`.

## Site visibility / password protection

- **Site-wide password**: Settings > **Site Availability** panel > set to *Password Protected*, then set the password visitors must enter.
  - Important limitation: **checkout cannot be completed while a site-wide password is enabled** — must disable it if selling.
- **Individual page password**: page settings > **Password** field (scroll down), set a password, Save. Keeps one page private while the rest of the site stays public.
- **Private** visibility (vs. password): hides the site from search engines but doesn't require a password for direct visitors in some configurations — distinct control from Password Protected.
- **Single sign-on** for site access is available on Premium/Enterprise-tier plans.
- Lock-screen page (shown above the password field) is customizable and accepts code injection ("Lock page" injection field).

## Domains

### Buying via Squarespace
- Domains can be purchased directly inside a Squarespace site's Domains panel; annual billing plans include one year of free domain registration `[from pricing page overview — verify exact wording/inclusion per current plan]`.

### Connecting a third-party domain
- Support article: "Connect a third-party domain to your Squarespace site."
- Two connection methods:
  - **Nameserver connect** — domain's DNS records are stored/managed at Squarespace; once on nameserver connect you may only add **A, AAAA, CNAME, MX, SRV, and TXT** records yourself.
  - **DNS connect** — DNS settings stay with the third-party registrar/provider; you edit records there instead of in Squarespace, following Squarespace's required-record list.
- Connecting requires adding specific verification records at the third-party provider: typically **2 CNAME records** (a verification CNAME + a second CNAME) plus (for DNS connect) **4 A records** pointing at Squarespace.
- Subdomains: a separate flow, "Connecting a third-party subdomain to your Squarespace site," lets a subdomain (e.g. `shop.example.com`) point at a Squarespace site distinct from the root domain.

### DNS records panel
- Domains purchased at or transferred into Squarespace, or connected via Nameserver connect, expose an editable DNS panel supporting A, AAAA, CNAME, MX, SRV, TXT record types.
- If connected via DNS connect instead, DNS is edited at the third-party provider, not in Squarespace.

### SSL
- All domains correctly pointed at a Squarespace site get a **free SSL certificate automatically** — no manual cert purchase/upload needed.
- Troubleshooting article exists for SSL provisioning delays/errors ("Troubleshooting SSL").

### Email (Google Workspace)
- Squarespace resells/integrates **Google Workspace**: business Gmail on your domain plus Calendar, Drive, etc.
- Requires the site (or a parking page) to have at least one custom domain attached (Squarespace domain or connected third-party domain) before signup.
- For Squarespace-managed domains, Squarespace **automatically adds Google's MX records** for you.
- Multiple domains/brands can share one Google Workspace account (secondary domains under one primary).
- Domain's "primary" Google Workspace domain can be changed later.

### Domain transfer in
- "Transferring a domain to a Squarespace site" — moves registration/management of an existing domain into Squarespace.

### Domain transfer out
- Domains dashboard > select domain > toggle **Domain Lock** off.
- Click **Request transfer code** > re-authenticate (password or 2FA) > authorization code emailed to the domain's contact, typically within 24 hours.
- Squarespace sends a confirmation email from `customercare@squarespace.com`; if you take no action, Squarespace auto-approves the transfer after a **5-day grace period**.
- If Google Workspace is attached, update MX records at the new provider post-transfer to avoid email interruption — Workspace billing keeps running through Squarespace unless separately canceled.
- A transfer in progress can be canceled ("Canceling a domain transfer").

## Sources

- https://support.squarespace.com/hc/en-us/articles/205815308-URL-mappings
- https://support.squarespace.com/hc/en-us/articles/206543657-Page-settings
- https://support.squarespace.com/hc/en-us/articles/206744067-How-does-Squarespace-optimize-my-site-for-search-results (via search snippet)
- https://support.squarespace.com/hc/en-us/articles/205815528-Site-wide-passwords (via search snippet)
- https://support.squarespace.com/hc/en-us/articles/205814618-Page-passwords (via search snippet)
- https://support.squarespace.com/hc/en-us/articles/206543547-View-your-site-map (via search snippet)
- https://support.squarespace.com/hc/en-us/articles/205812378-Connect-a-third-party-domain-to-your-Squarespace-site (via search snippet)
- https://support.squarespace.com/hc/en-us/articles/206542017-Connecting-a-third-party-subdomain-to-your-Squarespace-site (via search snippet)
- https://support.squarespace.com/hc/en-us/articles/360002101888-Adding-custom-DNS-records-to-your-Squarespace-domain (via search snippet)
- https://support.squarespace.com/hc/en-us/articles/360035485391-DNS-records-for-connecting-third-party-domains (via search snippet)
- https://support.squarespace.com/hc/en-us/articles/205815898-Understanding-SSL-certificates (via search snippet)
- https://support.squarespace.com/hc/en-us/articles/206542057-Using-Google-Workspace-with-Squarespace (via search snippet)
- https://support.squarespace.com/hc/en-us/articles/31120985010957-DNS-records-for-email (via search snippet)
- https://support.squarespace.com/hc/en-us/articles/47174121133453-Use-multiple-domains-with-one-Google-Workspace-account (via search snippet)
- https://support.squarespace.com/hc/en-us/articles/205812338-Transferring-a-domain-away-from-Squarespace (via search snippet)
- https://support.squarespace.com/hc/en-us/articles/206542037-Transferring-a-domain-to-a-Squarespace-site (via search snippet)
- https://support.squarespace.com/hc/en-us/articles/38299115788813-Optimize-your-site-for-AI-powered-search-engines (title only)
- https://support.squarespace.com/hc/en-us/articles/21829426828045-Hiding-your-site-from-search-results (title only)

## Conflicts with prior belief

None identified against this KB's own prior entries (no earlier Squarespace SEO/domains file existed to compare against). Flag for the user: several sub-claims above are marked `[unverified]` because the Help Center's live search snippets did not surface a full article text on canonical tags, AMP, or the exact current Search Console verification steps — worth a direct follow-up fetch before treating those specific lines as settled.
