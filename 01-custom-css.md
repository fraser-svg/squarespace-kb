# Custom CSS

> Fetched: 2026-08-28

## Location and plan requirement
- CSS editor lives at `/design/custom-css` in the site dashboard ("Custom CSS" panel).
- Available on **all plans** (per the "Add custom code" overview article).

## What it's for / scope
- Official guidance: "Use the CSS editor to customize your site beyond the built-in styling options with CSS code."
- Squarespace's own framing is narrow: "CSS should only be used to change fonts, colors, and backgrounds, as other CSS changes could potentially harm your site." (i.e. Squarespace explicitly discourages layout-altering CSS, though it doesn't technically block it.)
- Applies **site-wide** — there is no per-page custom CSS panel; page/section-level targeting is done via CSS selectors (IDs/classes), not separate injection points.

## Persistence across template changes (7.0)
- Custom CSS does **not** automatically transfer when switching templates on version 7.0 sites.
- It is preserved (not deleted) if you later revert back to the previous template.
- [unverified] Behavior on 7.1 (no discrete "templates" to switch) not addressed in the fetched article.

## Targeting sections/blocks (7.1)
- The official CSS-editor and code-injection articles fetched do **not** document the 7.1 `data-section-id` / Block ID targeting system — this material comes only from third-party sources (Squarestylist, Beaver Hero, Squarespace Forum posts), not primary Squarespace docs, so treat specifics as **[unverified]** against primary sources:
  - Every section on a 7.1 page carries a `data-section-id="<hash>"` attribute; every content block has its own Block ID.
  - Common selector pattern: `[data-section-id="5f1572067b47154ceaf1f6a5"] { ... }` or `section[data-section-id="..."] { ... }`.
  - IDs are found via browser inspector or third-party ID-finder browser extensions (not a native Squarespace tool).
- No official Squarespace Help Center article enumerating the full 7.1 CSS class/ID list was found in this search; the widely-circulated "7.1 CSS ID list" content is community-maintained (forum threads, agency blogs), not Squarespace-published.

## LESS/SCSS
- [unverified] No mention of LESS or SCSS support in the fetched CSS-editor article. Not confirmed either way from primary sources in this pass — do not assert Squarespace supports LESS/SCSS compilation in the Custom CSS panel without further verification.

## Responsive breakpoints
- [unverified] Not addressed in the fetched CSS-editor article. Needs a dedicated primary-source article (not located in this pass).

## `!important`
- Not discussed in the primary CSS-editor article itself, but the common practice of appending `!important` to overrides (seen in the community 7.1 targeting examples above) reflects that Squarespace's built-in Site Styles / template CSS often has higher specificity or loads after custom CSS in some contexts, forcing overrides. This reasoning is **[unverified]** against an explicit primary-source statement — no official article was found stating why `!important` is "often needed."

## Uploading custom files (fonts/images) via Custom CSS
- Supported upload types for the Custom Files area: `.jpg`, `.png`, `.gif`, `.ttf`, `.otf`, `.webp`, `.woff`.
- Workflow: upload a file in the Custom Files area, then click the file to auto-paste its hosted URL into your CSS (e.g. for `@font-face` or `background-image` rules).
- URL protocol matters: if SSL is enabled, URLs should be `https`; otherwise you may get insecure-URL warnings. Squarespace auto-adjusts based on the site's SSL settings.

## Site Styles vs Custom CSS
- Font/colour changes made in the visual Site Styles editor are the sanctioned, supported path; Custom CSS is positioned as the fallback for anything Site Styles can't do — with the explicit caveat that Squarespace support won't help troubleshoot it.

## What breaks on updates / support boundary
- Direct quote: "Custom code might break your site's appearance or behavior, especially on mobile devices. Our support team can't help you add custom code to your site or troubleshoot issues that arise from using it."
- For further help, Squarespace points users to the Style Changes FAQ, the community forum, or hiring a Squarespace Expert via Circle (their professional-partner program).
- Server-side code (PHP, Ruby, Ruby on Rails, SQL) is not supported anywhere on the platform, including via Custom CSS/code tools.

## Sources
- https://support.squarespace.com/hc/en-us/articles/206545567-Using-the-CSS-Editor
- https://support.squarespace.com/hc/en-us/articles/205815928-Add-custom-code-to-your-site
- https://support.squarespace.com/hc/en-us/articles/205815908-Using-code-injection (cross-reference on CSS placement)
- (community, non-primary, flagged unverified above) https://www.squarestylist.com/blog/squarespace-id-finder
- (community, non-primary, flagged unverified above) https://beaverhero.com/squarespace-71-css-list/
- (community, non-primary, flagged unverified above) https://forum.squarespace.com/topic/160059-share-squarespace-71-css-id-list/

## Conflicts with prior belief
- None major. Confirms Custom CSS is site-wide (not per-page), all-plans, and unsupported by Squarespace support — consistent with general prior understanding. The 7.1 section/block-ID targeting mechanism could not be confirmed via an official Squarespace Help Center article in this pass (only community sources) — flag this as a gap, not a contradiction.
