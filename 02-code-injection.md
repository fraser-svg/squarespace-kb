# Code Injection

> Fetched: 2026-08-28

## Plan requirement
- Code injection (all locations) is available on **Core, Plus, Advanced, and some legacy billing plans**. Not available on the entry-level Personal plan.

## Injection points

### Site-wide (Settings → Advanced → Code Injection)
- **Header**: code is injected into the `<head>` tag on every page of the site.
- **Footer**: code is injected before the closing `</body>` tag on every page.

### Page-level (per-page Advanced settings tab)
- **Page Header Code Injection**: adds code into the `<head>` tag of that one specific page only.
  - Caveat: HTML added here won't display if the site header's transparency setting is disabled — a documented interaction quirk.
- **Blog Post / Item Code Injection**: injects into every post of that blog collection; renders above or below the post content depending on the template.

### Specialized pages
- **Lock Page**: code injected here displays above the lock screen's password field (used e.g. for custom messaging/branding on password-protected pages).
- **Order Confirmation Page**: for gift cards, memberships, and subscriptions — runs after a customer completes purchase of these product types.
- **Order Status Page**: for physical, digital, and service products — runs post-checkout status page.

### Not supported
- **Checkout pages do not support code injection at all.**
- Code injection does **not** apply to Index/landing pages built as page collections in the same way — [as documented] injected code won't appear on Index landing pages.

## Dynamic tags (order pages only)
Placeholders available specifically on the Order Confirmation / Order Status injection fields:
`{orderId}`, `{orderSubtotal}`, `{orderSubtotalCents}`, `{orderGrandTotal}`, `{orderGrandTotalCents}`, `{customerEmailAddress}`

- First-visit-only logic: wrap script in `{.if firstPageView}...{.end}` tags so conversion-tracking pixels fire once, not on every reload/back-navigation of the confirmation page.

## Code format requirements
- JavaScript must be wrapped in `<script></script>` tags.
- CSS must be wrapped in `<style></style>` tags — but Squarespace explicitly recommends using the Custom CSS Editor instead of injecting CSS via code injection.

## Interaction with AJAX / page-transition loading
- Documented gotcha: "Ajax loading may prevent CSS added to code injection from loading correctly. Add CSS to the CSS Editor instead." This is Squarespace's own stated reason to keep CSS out of code injection — their AJAX-based page transitions can cause injected `<style>` blocks to not (re)apply consistently across in-app navigation.

## Analytics / GTM / Facebook Pixel guidance
- Squarespace's own guidance is limited to a cookie-consent framing: "If you add third-party integrations to your site using code injection (for example, Google Ads), that code may drop cookies on visitors' browsers."
- They point to their native cookie banner's **"Opt in & out"** consent mode as the mechanism to gate Google Ads/Analytics-style scripts on consent, rather than documenting GTM/Pixel installation steps directly in this article. [No dedicated GTM/Pixel-specific official walkthrough was located in this article — treat step-by-step GTM/Pixel snippets from third parties as unverified against primary docs.]

## Editing / preview behavior
- If injected code interferes with the visual editor, use **"Disable Scripts in Preview"** to edit the page safely.
- Custom code in Code Blocks/injection often does **not** render while logged in and editing (as a safety/preview measure), but does render for actual site visitors — don't mistake this for a bug.

## What's stripped / disallowed
- No explicit blacklist of tags was enumerated in the fetched article beyond the checkout-page and index-page restrictions above.
- Server-side code (PHP, Ruby, Ruby on Rails, SQL) is not supported anywhere on the platform, including code injection.
- CORS: "All requests must originate from a server side application. We don't support CORS requests" — relevant if injected JS tries to call an external API directly from the browser.

## Support boundary
- Direct quote: "Custom code modifications fall outside the scope of our support. This means that we're unable to help further with setup or troubleshooting."

## Sources
- https://support.squarespace.com/hc/en-us/articles/205815908-Using-code-injection
- https://support.squarespace.com/hc/en-us/articles/205815928-Add-custom-code-to-your-site

## Conflicts with prior belief
- Confirms checkout pages categorically block code injection (easy to assume you could inject there — you can't; only pre/post-checkout order pages support it).
- Confirms Squarespace's own docs steer people away from injecting CSS via code injection at all (recommend CSS Editor instead) due to AJAX page-transition reliability — this is a concrete, documented reason, not folklore.
