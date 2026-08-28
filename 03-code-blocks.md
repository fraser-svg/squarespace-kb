# Code Blocks, Markdown Blocks, Embed Blocks

> Fetched: 2026-08-28

## Code Block

### What it accepts
- Base support (**all plans**): plain text, HTML, Markdown, and CSS code (CSS must be wrapped in `<style></style>` tags to render — otherwise displays as plain text).
- JavaScript and iframes: only render/execute on **Core, Plus, Advanced, Business, Commerce Basic, Commerce Advanced** plans. On lower/unsupported plans this content displays as inert text rather than executing.

### Type menu / modes
The block's **Type** selector offers:
- **HTML** — renders the code.
- **Markdown** — renders as formatted Markdown.
- **CSS** — displays as plain text by default; to actually render/apply it you must switch Type to HTML and wrap the CSS in `<style></style>` tags.
- **JavaScript** — same pattern: displays as text by default; to execute, switch Type to HTML and wrap in `<script></script>` tags.
- **Plain Text** — always shows literal source, never renders.

### Script execution: editor vs. live site
- While logged in and editing, injected/block scripts commonly do **not** display or execute, as a built-in safety measure — even though they will execute for actual visitors on the published site.
- To verify embedded/scripted content while logged in, use **"Preview in Safe Mode"**, which more closely emulates the visitor experience.

### iframes / sandboxing
- iframes are gated behind the same plan tier as JavaScript (Core, Plus, Advanced, Business, Commerce Basic, Commerce Advanced).
- No explicit sandboxing attributes (e.g. `sandbox="..."`) were documented in the fetched article — Squarespace does not describe iframe sandboxing behavior for Code Blocks. **[unverified]**

### Size limit
- Direct quote: **"Code blocks have a 400 KB limit, which is around 300,000 characters."**

### Support boundary
- Direct quote: "Code-based customization falls outside the scope of our support." Squarespace does not troubleshoot custom code, guarantee functionality, or ensure mobile/template compatibility for code-block content. Recommends external resources or hiring a Squarespace Expert (Circle partner program).

## Markdown Block

### Supported syntax
- Lists (ordered/unordered), links, bold/italic text, block quotes, headings — standard Markdown, per Squarespace's own Markdown cheat sheet reference.
- **MultiMarkdown is not supported**: "It's not possible to use MultiMarkdown in Markdown blocks."

### What's stripped
- No custom HTML, CSS, or JavaScript support in Markdown blocks — Squarespace's own guidance redirects: "To add custom HTML, CSS, or JavaScript to your site, use code blocks." This implies script/style tags entered into a Markdown block are not rendered as code (effectively stripped/ignored in Markdown rendering context).

### Plan requirement
- No plan restriction documented — available broadly.

### Support boundary
- "Our support team can help with adding Markdown blocks to your site, but we can't help with troubleshooting Markdown language [syntax itself]."

## Embed Block

### What it accepts
- Content from any service using the **oEmbed standard**, or a manually pasted embed code.
- Typical sources: video hosts (Wistia, Animoto, YouTube, Vimeo), X/Twitter posts, Facebook posts, and other oEmbed-compatible external media.

### Behavior/limitations
- "If the embed code doesn't work, the video host you're using probably doesn't use the oEmbed standard" — Embed Block reliability is contingent entirely on the source service supporting oEmbed (or your manual embed code being valid).
- Adding a **custom featured image** to a video embed disables autoplay.
- The custom featured-image/description fields are specifically for **video** embeds — applying them to non-video embedded content will prevent that content from displaying.
- Like Code Blocks, embedded content sometimes won't display while logged in/editing, but should display correctly to visitors.

### iframe/sandboxing
- Not explicitly documented in the fetched article. **[unverified]**

### Plan requirement
- No plan restriction documented — available on all plans.

### Support boundary
- Same general "code-based customization falls outside the scope of our support" boundary applies to embed troubleshooting.

## Official support boundary (applies to all three block types)
Squarespace consistently frames Code/Markdown/Embed blocks as "advanced modification" outside their support scope: they'll help you locate/insert the block, but not debug the code/markup/embed content itself, guarantee cross-device compatibility, or fix breakage caused by template updates.

## Sources
- https://support.squarespace.com/hc/en-us/articles/206543167-Code-blocks
- https://support.squarespace.com/hc/en-us/articles/205813788-Markdown-blocks
- https://support.squarespace.com/hc/en-us/articles/206543617-Embed-blocks
- https://support.squarespace.com/hc/en-us/articles/205815928-Add-custom-code-to-your-site

## Conflicts with prior belief
- The explicit 400KB / ~300,000-character size limit on Code Blocks is a concrete figure worth flagging — confirms a real ceiling exists (useful for anyone dumping large embed scripts into a single block).
- JavaScript/iframe execution being plan-gated (not just a UI toggle) is a hard platform restriction, not merely a best-practice recommendation — matters for client sites on lower tiers.
