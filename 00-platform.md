# Squarespace Platform

> Fetched: 2026-08-28

## 7.0 vs 7.1

- New sites today start on **version 7.1**. Older sites (~pre-2022) may still run 7.0. Users starting a trial can build with **Blueprint AI Builder** on 7.1, or access the 7.0 template store separately if they want older designs.
- To check version: open Pages panel, scroll to bottom. 7.0 shows a template name; 7.1 shows only "version 7.1."
- **7.0**: 10 template families (e.g. Brine — 50+ templates; Bedford family — Anya, Bryant, Bedford, Hayden), each with distinct style/feature rules. Switching templates changes available features. Classic editor only (`+` icons to add blocks).
- **7.1**: all sites are one unified template family — same page types and layout options regardless of starting design. **Template switching is not possible** on 7.1; large-scale design/structure changes happen other ways (Site Styles, sections, Blueprint AI). Uses **Fluid Engine** for most editing; blog posts and product pages still use the classic editor.
- Moving 7.0 → 7.1 page-type changes:
  - Removed: Album pages (content disappears), Info pages (Aviator-specific), Project pages (York-specific — converted to portfolio pages), Events calendar view (converts to list-only).
  - Converted: Cover pages → regular pages with hidden header/footer; Gallery pages → layout pages with gallery sections; Index pages → layout pages (stacked) or portfolio pages (grid/slideshow), depending on type.
- 7.1 commerce increases: product limit 200 → 10,000 per page, variants 100 → 250, universal product waitlists, nested categories (unavailable in 7.0).
- 7.1 unlocks new page types/revenue options not on 7.0: course pages, video pages, site-wide animations, auto-layouts.

## Fluid Engine (editing model)

- Fluid Engine is the **primary editing experience on version 7.1** only — not available on 7.0.
- Works in block sections on all page types, portfolio projects, and the site footer.
- Drag-and-drop grid-based system: click **Add Block** (top-left of a section after clicking Edit), drag blocks onto a background grid, press **G** to toggle grid visibility.
- Classic editor (7.0, and still used for 7.1 blog posts/product pages) uses fixed `+` icons to insert blocks in a stacked flow, no free grid placement.
- 7.0 classic sections can be **upgraded** to Fluid Engine one-way — the upgrade cannot be reverted after saving. Sections that exceed a 1000-row grid limit get split into multiple Fluid Engine sections on upgrade.

## Site-wide vs page-level styling (7.1)

- Site Styles panel: click **Styles** under Website in the admin nav, or the **paintbrush icon** while editing a page.
- Site-wide (Site Styles panel) controls: fonts/typography, color palettes, buttons, form design, site-wide animations, spacing, image block layout, and an overall "theme" that unifies these at once.
- Page-level/section-level: fine-tuned overrides on specific sections or text areas layer on top of site-wide settings.
- On 7.1 specifically, the **Fonts panel shows options scoped to the page currently being previewed**; all other Site Styles panels apply site-wide.
- 7.0 site styles work differently (template-driven Style Editor per template) — treated as a separate, older system. [unverified: exact 7.0 Style Editor mechanics — not fetched this session]

## Page types

- **Blank page**: empty canvas.
- **Page (layout) with sections**: pre-built section templates with placeholder content, edited via Fluid Engine on 7.1.
- **Blog**: a collection page; posts are sub-pages, each with its own URL.
- **Store**: commerce collection page with products.
- **Portfolio**: two-tier — landing page + individual project pages; landing page shows projects as featured images or text links, grid or hover layout.
- **Gallery**: on 7.1, gallery *sections* (not standalone gallery pages) are the primary way to show multiple images; support grid and slideshow layouts, each with three variants. Classic 7.0 also has standalone gallery pages.
- **Events**: calendar/list page of event entries (7.1 events lost the calendar *view* — list-only after upgrade from 7.0).
- **Collection pages** generally (container types with sub-items): blog, store/products, portfolio/projects, events/calendar, video pages, and (7.0 only) album/gallery/project pages.
- **Cover page** (7.0 only as a page type; on 7.1 it's a regular page with header/footer hidden): a single landing screen, can include social links and a signup/contact form, used instead of a full site behind a password.
- **Password-protected (lock) page**: hide an individual page via Pages panel → gear icon on the page → Password field (≤30 chars, case-sensitive). Shows a default gray lock screen, customizable via lock screen panel. Same password for all visitors, no per-person passwords. Access session expires after 4 hours. Password-protected pages are not indexed by search engines. Distinct from a site-wide password that gates the entire site.

## Navigation

- Built from the **Pages panel**: position of an item in that panel determines where/how it appears in site nav.
- Link types supported directly in navigation: internal pages, external URLs, email addresses (mailto), phone numbers (tap-to-call/text), uploaded files (e.g. PDFs), and category/tag filter links on collections.
- **Dropdowns/folders** (formerly called folders): group multiple pages under one nav label; drag a page into the dropdown or use "Add page" under it, for nested/sub-menu navigation.
- **Not Linked** section of the Pages panel: place pages here to keep them live (reachable by direct URL) but excluded from visible navigation.

## Member Areas

- Gates content behind **pricing plans** (subscription, one-time/fixed price, or free) tied to a customer account (email + password).
- Gateable content: blog posts, course pages, videos.
- Members log in via a login link placed in site navigation; once subscribed they get access per their plan.
- Squarespace cannot block someone from creating a new account/signing up again after cancelling — no way to fully bar a specific visitor from rejoining.
- Site owner manages members via the Contacts panel's "Members" smart segment: membership history, email, spend, notes/tags.

## Blogging

- A blog is a collection page (landing page of posts) plus individual post pages, each with its own URL; a site can have multiple blog pages.
- Posts are sub-pages of the blog page; support text/image/line blocks; editable via web or mobile app.
- Organize posts with **tags** and **categories**.
- Per-post **comments** can be toggled on/off.
- Post statuses: draft, published, scheduled, or pending review.
- **Paywall**: 7.1 blogs can require payment or email registration to read a post; note a paywalled podcast blog page breaks Apple Podcasts feed reading.
- 7.0-specific: some templates offer **Grid** (modern featured-image grid) vs **List** (classic stacked, newest-first) display for the blog landing page. **Featured posts** can be highlighted via a summary block.

## Forms

- **Form blocks** are added to layout pages, blog posts, footers, or any block content area — customizable multi-field forms for contact forms, surveys, polls, applications.
- Submissions are **not stored in the block itself** — you must connect a storage destination: Squarespace's own storage, an email address, a third-party service (e.g. Mailchimp — available on Core/Plus/Advanced/some Legacy plans), or a combination.
- 7.0-only alternative: cover pages can include a similar multi-field form for landing-page signups. Not available as a cover-page feature on 7.1 (cover pages became regular pages there).

## Sources

- https://support.squarespace.com/hc/en-us/articles/360038270572-Moving-from-Squarespace-version-7-0-to-version-7-1
- https://support.squarespace.com/hc/en-us/articles/6421525446541-Edit-your-site-with-Fluid-Engine
- https://support.squarespace.com/hc/en-us/articles/115005308187-What-s-my-site-s-version-and-template
- https://support.squarespace.com/hc/en-us/articles/205815788-Making-style-changes
- https://support.squarespace.com/hc/en-us/articles/360035953071-Adding-forms-to-your-site
- https://support.squarespace.com/hc/en-us/articles/205814758-Adding-links-to-your-navigation
- https://support.squarespace.com/hc/en-us/articles/360050832691-Managing-members
- https://support.squarespace.com/hc/en-us/articles/205814618-Page-passwords
- https://support.squarespace.com/hc/en-us/articles/206543727-Blogging-with-Squarespace
- https://support.squarespace.com/hc/en-us/articles/208216828-Collection-pages (referenced via search summary — page type list)
- https://support.squarespace.com/hc/en-us/articles/360035611791-Portfolio-pages (referenced via search summary — portfolio structure)

## Conflicts with prior belief

- Pretrained assumption might be that 7.1 still uses distinct "template families" like 7.0 (e.g. "Bedford template on 7.1") — live docs are explicit that 7.1 is **one unified template family** with no template switching at all.
- Pretrained assumption might be that Fluid Engine applies everywhere on 7.1 — live docs say blog posts and product pages on 7.1 **still use the classic editor**, not Fluid Engine.
- Cover pages are commonly remembered as a first-class 7.1 feature — live docs say cover pages as a distinct page *type* are 7.0-only; on 7.1 the equivalent is a regular page with header/footer hidden, and the cover-page-specific signup form is not carried over.
- 7.0 product/variant limits (200 products, 100 variants) are easy to assume as platform-wide constants — 7.1 raised these substantially (10,000 products, 250 variants), so any old figures in memory are stale for 7.1 sites.
