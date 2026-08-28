# Recipes — working patterns

> Compiled 2026-08-28. Every recipe cites the KB file and the Squarespace-published page that sanctions the mechanism it uses.
> Anything Squarespace does not document is marked **UNOFFICIAL** — it works in practice but is outside their support scope and can break on a platform update.

## Support boundary applies to all of this
> "Custom code modifications fall outside the scope of our support. This means that we're unable to help further with setup or troubleshooting."
> — https://support.squarespace.com/hc/en-us/articles/205815908-Using-code-injection

---

## 1. Change fonts/colours/backgrounds beyond Site Styles
**Mechanism:** Custom CSS panel at `/design/custom-css`. Available on all plans, applies site-wide.
Squarespace's own scoping: *"CSS should only be used to change fonts, colors, and backgrounds, as other CSS changes could potentially harm your site."*
**Do not** put CSS in Code Injection — Squarespace documents that AJAX loading can stop injected CSS applying correctly.
→ `01-custom-css.md` · https://support.squarespace.com/hc/en-us/articles/206545567-Using-the-CSS-Editor

## 2. Self-hosted custom font
**Mechanism:** upload `.ttf`, `.otf`, `.woff` in the Custom CSS panel's Custom Files area, click the file to paste its hosted URL, reference it in an `@font-face` rule. Use the `https` URL when SSL is on.
→ `01-custom-css.md` · same source as above

## 3. Style one specific section only
**Mechanism (UNOFFICIAL):** target the section's `data-section-id` hash, found via browser inspector:
```css
[data-section-id="5f1572067b47154ceaf1f6a5"] h1 { color: #b03; }
```
No Squarespace Help Center article documents the 7.1 section/block ID system — this is community-documented only. There is no per-page CSS panel, so selector targeting is the only route.
→ `01-custom-css.md` (targeting section, flagged unverified)

## 4. Add a script to the whole site
**Mechanism:** Settings → Advanced → Code Injection. Header lands in `<head>` on every page; Footer lands before `</body>`. JS must be wrapped in `<script></script>`. Requires Core/Plus/Advanced (not the entry tier).
→ `02-code-injection.md` · https://support.squarespace.com/hc/en-us/articles/205815908-Using-code-injection

## 5. Add a script to ONE page
**Mechanism:** that page's settings → Advanced → Page Header Code Injection. Injects into `<head>` for that page only.
Documented quirk: HTML added here won't display if the site header's transparency setting is disabled.
**Not possible on checkout pages** — they support no code injection at all.
→ `02-code-injection.md`

## 6. Conversion tracking that fires once, on the real order
**Mechanism:** Order Confirmation Page (gift cards, memberships, subscriptions) or Order Status Page (physical, digital, service) injection, wrapped so it fires on first view only:
```html
{.if firstPageView}
<script>/* conversion pixel */</script>
{.end}
```
Available order placeholders: `{orderId}`, `{orderSubtotal}`, `{orderSubtotalCents}`, `{orderGrandTotal}`, `{orderGrandTotalCents}`, `{customerEmailAddress}`.
→ `02-code-injection.md`

## 7. Analytics / ads scripts with cookie consent
**Mechanism:** inject the script, then use Squarespace's native cookie banner in **"Opt in & out"** mode to gate it. Squarespace's own framing: code injection "may drop cookies on visitors' browsers."
Squarespace publishes no step-by-step GTM or Pixel walkthrough — third-party snippets for those are UNOFFICIAL.
→ `02-code-injection.md`

## 8. Drop an embed or widget into one spot on a page
**Mechanism:** Code Block (Type: HTML). JavaScript and iframes only execute on Core/Plus/Advanced — on lower tiers the same content renders as inert text. Ceiling: *"Code blocks have a 400 KB limit, which is around 300,000 characters."*
For oEmbed-supporting services (YouTube, Vimeo, Wistia, X, Facebook) prefer an **Embed Block** instead.
→ `03-code-blocks.md` · https://support.squarespace.com/hc/en-us/articles/206543167-Code-blocks

## 9. "My script isn't running" — check this before debugging
Scripts commonly do **not** execute while you are logged in and editing; they do execute for visitors. Verify with **Preview in Safe Mode**, and use **Disable Scripts in Preview** if injected code is breaking the editor.
→ `02-code-injection.md`, `03-code-blocks.md`

## 10. Calling an external API from injected JS
Squarespace states: *"All requests must originate from a server side application. We don't support CORS requests."* There is no server-side execution on the platform (no PHP/Ruby/SQL), so route third-party calls through your own host, not the browser.
→ `02-code-injection.md`, `09-limits-gotchas.md`

## 11. Redirect an old URL
**Mechanism:** Settings → Developer Tools → URL Mappings, one rule per line, source → destination plus status code.
→ `07-seo-domains.md` · https://support.squarespace.com/hc/en-us/articles/205815308-URL-mappings

## 12. Read orders / stock from outside the site
**Mechanism:** Commerce APIs with an API key (per-site, plan-gated) or OAuth (required for webhooks and extensions). General limit 300 req/min.
Hard ceiling: **there is no Pages/Content CRUD API and no public Forms REST API** — you cannot create or edit site content programmatically.
→ `05-apis.md` · https://developers.squarespace.com/commerce-apis/overview

## 13. Template-level HTML control
**Mechanism:** Developer Platform (JSON-T templates over Git). It is **7.0 only** and enabling it is irreversible in effect — a 7.1 site cannot use it. On 7.1 the ceiling is Custom CSS + Code Injection + Code Blocks.
→ `04-developer-platform.md` · https://support.squarespace.com/hc/en-us/articles/206545717-Squarespace-Developer-Platform-FAQ
