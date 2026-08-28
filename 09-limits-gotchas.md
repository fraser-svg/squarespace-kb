# Limits & Gotchas

> Fetched: 2026-08-28

## Support boundary for custom code — verbatim

From the Code Injection Help Center article:

> "Custom code modifications fall outside the scope of our support. This means that we're unable to help further with setup or troubleshooting."

> "...with a code-based solution, we can't guarantee its functionality or full compatibility with Squarespace."

Squarespace explicitly will not:
- Debug or write custom code for you.
- Guarantee custom code keeps working across responsive breakpoints, mobile devices, or all templates.
- Guarantee custom code survives future platform/template updates.

Recommendation given by Squarespace itself: only add custom code if you (or someone you hire) has coding knowledge; otherwise use the Forum or Squarespace Circle community for peer help — not official support.

## Trial-site limitation on custom code
Verified 2026-08-28: "It's not possible to add code injection to the lock screen during your site's trial period."
Only the **lock screen** is called out — site-wide and per-page Code Injection are not listed as trial restrictions.
Source: https://support.squarespace.com/hc/en-us/articles/206536827-Starting-a-Squarespace-trial-site

## Things custom code cannot do

- No server-side code execution — Squarespace is a closed hosted platform; no Node/PHP/etc. runtime exposed to site owners.
- No direct database access.
- Checkout pages do **not** accept code injection.
- Code injection into the **lock page** only shows above the password field on hidden/password-protected pages/sites — limited placement.
- Per-page Advanced-settings code injection exists but is still bounded by the same head/footer-only injection points, not arbitrary DOM control at build time.

## DOM changes lost on template/platform updates

- Anything injected or altered outside Squarespace's own editor (raw DOM edits via injected JS, hacked class names, etc.) is not guaranteed to persist — template updates and platform-side markup changes can silently break or remove custom DOM tweaks. This is implied by Squarespace's own "can't guarantee... full compatibility" language above, not a separately quoted policy line.

## Scripts breaking due to AJAX page loading

- On 7.0 sites with AJAX/page-transition loading enabled: "Ajax may conflict with embedded custom code, code-based customizations, anchor links, and URL redirects."
- AJAX loading can prevent CSS placed in **Code Injection** from applying correctly — Squarespace's own workaround is to put CSS in the **CSS Editor** instead of Code Injection.
- With AJAX loading on, **Google Analytics undercounts** — it only logs the first page a visitor lands on, missing subsequent AJAX-loaded page views within the same session.
- URL Mappings (redirects) can also misbehave/404 on AJAX-loading 7.0 sites (see 07-seo-domains.md).
- Standard fix Squarespace itself points to: disable AJAX loading if custom code/redirects/analytics need to behave reliably.

## Editor-preview vs. live-site differences

- Not separately quoted this pass, but implied throughout code-injection and AJAX docs: code that appears to work in the on-site editor/preview can behave differently once AJAX loading, mobile rendering, or caching apply on the live, published site. `[unverified as an explicit named article — inferred]`.

## Mobile app editing limitations

- In the **Squarespace mobile app**: you can edit existing block *content*, but **cannot add or rearrange blocks** on a page.
- Mobile blog editor is an exception — allows adding/editing line, text, and image blocks.
- App does not cover the full editor surface; Squarespace's own guidance for anything unsupported in-app is "use the full version of Squarespace on a computer."
- Mobile **browser** editing (Chrome/Android, Safari/iOS+iPadOS) covers more than the app but still: "some areas of Squarespace aren't yet optimized for mobile browsers" — for those, fall back to app or desktop.

## File upload size/type limits

- **Images**: max 20 MB per file (Squarespace recommends keeping images under 500 KB for performance).
- **Videos uploaded directly** (video blocks, course pages, video pages, section backgrounds): every site gets **30 minutes of total video storage** free; each individual video capped at **3 hours** length, storage permitting. Additional video storage can be purchased ("Increase your video storage").
- **Form-field file uploads**: capped at **10 MB** per file.
- **Link-editor file uploads** (e.g. attaching a downloadable file via a link): capped at **20 MB**.

## Bandwidth / storage limits

- No explicit bandwidth cap surfaced in fetched docs — Squarespace markets "unlimited bandwidth" historically; storage is effectively unlimited for standard site content but video storage specifically is capped/metered as above. `[unverified — no dedicated bandwidth-limits article fetched this pass]`.

## Page / block / product / content count limits

Confirmed from the "Page limits" article and related pages:

| Content type | Limit |
|---|---|
| Pages (current plans) | up to **1,000** pages per site |
| Pages (legacy Personal plan) | **20** pages |
| Blog posts per blog page | no limit |
| Products (site-wide) | up to **10,000** products |
| Videos per Videos page | up to **10,000** videos |
| Images/videos per gallery or project page | up to **250** |
| Projects per portfolio page | up to **60** |
| Blocks per layout page | recommended max **60** blocks |

## No server-side code / no direct database access

Reiterated: Squarespace is a fully managed hosted platform. There is no shell/server access, no custom backend runtime, and no raw database access for site owners at any plan tier — all customization happens through code injection (client-side HTML/CSS/JS in head/footer) or, for advanced users, the separate **Developer Platform** (template-level HTML/LESS CSS/JSON-T via a Git-based workflow), which is still constrained to Squarespace's templating system, not a general application backend.

## Export limitations — what a Squarespace export does and does not include

**Included:** page types such as album, cover, index, info, calendar, portfolio, and store pages, plus content in page-specific headers/footers/sidebars — exported generally as a WordPress-compatible XML file for content portability.

**Not included:**
- Bulk image export — not possible; images must be downloaded **individually** from the Asset Library.
- Uploaded videos are **not included** in the export.
- Uploaded files (non-image) are **not included** in the export XML — but direct download links to those files are provided so they can be fetched individually.
- Separately: mailing lists can be exported as `.csv` from the **Lists & Segments** panel; the **Contacts** panel can export all contacts (customers, subscribers, members, donors) — these are separate export flows from the site-content export.

## Migration constraints

- Because images, videos, and non-image files are excluded from the bulk export, any full site migration off Squarespace requires manually re-downloading media assets one at a time (or via direct links) in addition to the XML content export — plan for this as a manual, time-consuming step on any migration project, not an automatic one.
- Design, templates, custom CSS, code injection content, and commerce/product configuration are **not portable** via the standard export — export is content-only (pages/posts/text), not a site backup or a full replatforming package.

## Sources

- https://support.squarespace.com/hc/en-us/articles/205815908-Using-code-injection
- https://support.squarespace.com/hc/en-us/articles/206543087-Page-limits (via search snippet)
- https://support.squarespace.com/hc/en-us/articles/115000253288-Ajax-loading-in-version-7-0 (via search snippet)
- https://support.squarespace.com/hc/en-us/articles/206545657-My-site-is-loading-slowly (via search snippet)
- https://support.squarespace.com/hc/en-us/articles/214199477-Editing-your-site-on-mobile-devices (via search snippet)
- https://support.squarespace.com/hc/en-us/articles/360002093708-Edit-your-site-with-the-Squarespace-app (via search snippet)
- https://support.squarespace.com/hc/en-us/articles/206542457-Preventing-visitors-from-downloading-your-images-videos-and-audio (via search snippet)
- https://support.squarespace.com/hc/en-us/articles/45267153140365-Increase-your-video-storage (via search snippet)
- https://support.squarespace.com/hc/en-us/articles/205814018-Form-fields-explained (via search snippet)
- https://support.squarespace.com/hc/en-us/articles/205813928-Uploading-and-managing-files (via search snippet)
- https://support.squarespace.com/hc/en-us/articles/206566687-Exporting-your-site (via search snippet)
- https://support.squarespace.com/hc/en-us/articles/205814028-Importing-and-exporting-content (via search snippet)
- https://support.squarespace.com/hc/en-us/articles/206545717-Squarespace-Developer-Platform-FAQ (title only)

## Conflicts with prior belief

None to compare against (no prior KB file existed on this topic). Flag: bandwidth/storage caps and editor-preview-vs-live-site differences could not be confirmed with a dedicated primary-source article this pass — marked `[unverified]` above; do not repeat as settled fact without a follow-up fetch.
