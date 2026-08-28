# Developer Platform (Developer Mode)

> Fetched: 2026-08-28

## Current status
- **Active, but version-locked to 7.0.** Per the official Developer Platform FAQ: "The Developer Platform is available only in version 7.0," and "If your site is on version 7.1, you can still add custom code in other ways" (i.e. Custom CSS panel, Code Injection, Code Blocks — the mechanisms covered in files 01–03).
- Squarespace has **not** ported the file-based/Git Developer Platform to 7.1 as of this fetch. 7.1 sites are limited to the CSS/injection/block surface only — there is no 7.1 equivalent of Git-based template editing found in these docs.

## Plan requirements
- Current-generation plans: **Core, Plus, Advanced**.
- Legacy plans that also qualify (no longer available to new signups): Business, Commerce Basic, Commerce Advanced, Personal (per Developer Tools article), Website Commerce/Professional (per FAQ article) — there is minor inconsistency between the two fetched articles on exactly which legacy tier list applies; treat the legacy-plan list as approximate/**[unverified]** in detail, the current-plan list (Core/Plus/Advanced) as reliable.

## Enabling Developer Mode
- Path: **Settings → Advanced → Developer Tools → Developer Mode** (toggle), on a 7.0 site.
- Enabling it swaps your current template for "an editable developer template."

## Irreversible / one-way-door consequences
- **No template switching**: once enabled, you cannot switch to a different Squarespace template.
- **No template updates**: your site stops receiving Squarespace's own template updates and bug fixes going forward (though "platform-wide updates" — i.e. core platform features — still apply).
- **Demo content disappears** once Developer Mode is enabled.
- **Disabling it later is destructive and irreversible**: "Customizations you made on the Developer Platform will disappear," along with any changes made via the built-in Style Editor while in Developer Mode — this includes custom CSS, HTML, JavaScript, site settings, layouts, collections, integrations, and uploaded assets. There is no "revert to before Developer Mode" safety net.
- Downgrading to the Personal plan after enabling Developer Mode blocks further changes (existing customizations persist but become effectively frozen).
- Two-factor authentication users may need to generate an **app password** for Git access.

## Loss of Style Editor features
- The FAQ confirms that going into (and especially out of) Developer Mode affects the visual Style Editor: changes made there while in Developer Mode are among the things wiped if you later disable Developer Mode. The general trade-off documented: Developer Mode replaces the managed, update-receiving Style Editor/template relationship with a fully custom, developer-owned template you maintain yourself.

## Template file structure
From the Template Annotations doc (developers.squarespace.com):
- Templates are organized as a folder structure containing (at minimum) **collections**, **blocks**, and **assets/scripts** areas, plus root-level region/config files.
- Annotation attributes used across `.region`, `.list`, `.item`, and `.block` files to make elements editable in Squarespace's visual editor (optional, not required for the template to function):
  - `data-content-field` — labels editable elements (site title, main content, nav, connected accounts, item titles, location data, etc.)
  - `data-item-id` — identifies an editable item; typically placed in `.item` and `.list` files.
  - `data-collection-id` — identifies an editable collection; typically placed in `.list` files.
  - Open Block Fields — label block field areas in the editor; default to the field ID if no explicit label is set.
- **Index types**: collections can be configured `"indexType": "stacked"` (edited directly on the index page) or `"indexType": "grid"` (edited on individual item pages), set in the collection's `index.conf`.
- [unverified beyond above] Exact `template.conf` and `site.region` schema/fields were not returned in full by the fetched Template Annotations page — that page covers annotations specifically, not the full config schema. A dedicated fetch of the JSON-T/config reference pages would be needed to document `template.conf`/`site.region` field-by-field.

## JSON-T templating
- JSON-T is the templating language used in region/list/item files, combining standard HTML with JSON-T directives.
- Documented JSON-T components (per developers.squarespace.com nav, not individually fetched in full in this pass): **Directives, Predicates, Formatters, Helpers, System Variables**. [Contents of each not verified in depth here — flag for follow-up fetch of `/json-t-predicates`, `/json-t-directives`, `/json-t-system-variables` if deeper JSON-T reference is needed.]

## Git and SFTP workflow
- Primary supported workflow is **Git**, not SFTP: connect your site to GitHub (Site Manager → Developer Tools flow: Connect to GitHub → Authorize → Name repository), then edit template files locally and push via Git to publish changes.
- No SFTP option was surfaced in the fetched docs — the modern Developer Platform workflow described is Git-only. [If SFTP was ever offered historically, it wasn't documented in what was fetched — do not assert SFTP support without further verification.] **[unverified]**

## Local development server
- Install via npm: `npm install -g @squarespace/server`
- Requires a Squarespace site with Developer Mode already enabled.
- Workflow:
  ```
  git clone https://github.com/{{ your_org }}/{{ your_repo }}.git
  cd {{ your_repo }}
  squarespace-server https://site-name.squarespace.com
  ```
- Runs locally on **port 9000**; preview at `http://localhost:9000`, refreshing the browser to see template changes.
- Trial sites need the `--auth` flag for authentication.
- Custom collections, custom post types, and static page templates must be committed and pushed to Squarespace (and, for custom collections/post types, have items created in the CMS) before they can be previewed locally — local server can't fully synthesize unpushed collection/CMS state.
- Local CSS is served from a different path than production: `http://localhost:9000/local-assets/site.css` (vs. production's asset path).

## Sources
- https://support.squarespace.com/hc/en-us/articles/206545717-Squarespace-Developer-Platform-FAQ
- https://support.squarespace.com/hc/en-us/articles/205815758-Developer-Tools
- https://developers.squarespace.com/quick-start/
- https://developers.squarespace.com/template-annotations
- https://developers.squarespace.com/local-development

## Conflicts with prior belief
- Confirms the Developer Platform is **7.0-only** and has not been extended to 7.1 — this matters a lot: any client site built/migrated on 7.1 cannot use Git/Developer Mode at all, contradicting an assumption that Developer Mode is a universally available "power user" upgrade path.
- Confirms the workflow is Git-based (GitHub-connected), not classic SFTP — if prior belief assumed SFTP was still a live option, that's unconfirmed/likely outdated.
- Confirms enabling/disabling Developer Mode is explicitly irreversible and destructive in both directions (can't switch templates once in; lose everything if you back out) — a harder one-way door than "just a mode toggle."
