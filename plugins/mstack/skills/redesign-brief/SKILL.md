---
name: redesign-brief
description: Research a company's docs, brand and API, write a redesign brief specific to that company, and build a Mintlify preview against it so the result looks like the company's own developer platform instead of a port of its old docs. Use after a migration when designing a preview's home page, section index pages, article pages and API reference, when asked for a redesign pass on a preview, or when writing a detailed Preview Bot prompt by hand.
---

# Redesign brief

A migrated preview with the right colors and logo still reads as a scrape. What makes a prospect forward a preview is that it looks like their own developer platform a year from now: their real quickstart on the home page, their upcoming breaking changes on a radar, their three docs sites behind one search. None of that comes from a default. It comes from research written down as a brief that is specific enough that whoever builds from it cannot fall back to a template.

This skill has two halves. Steps 1 to 3 produce the brief. Step 4 builds against it. An agent working in a preview repo does both. A person who wants to steer the Preview Bot by hand does steps 1 to 3 and sends the result as a message (see "Writing Preview Bot prompts by hand").

The benchmark for the finished site is developer.suki.ai, which runs on Mintlify and uses hub pages, search filters, reader tools and a custom code-block toolbar.

Earlier previews to learn from, each with its thread in #sales-preview-creation:

- Nuvei: an iterative build with an internal knowledge base and a native API reference, including an OpenAPI 3.1 spec written for its legacy REST 1.0 API.
- Dreamdata: two docs sites consolidated into one.
- Horizon3: a GraphQL reference rebuilt from public docs.
- GMI Cloud: a redesign to the level of the benchmark.
- Swan: a public source repo, an introspected GraphQL schema, custom reader features, and a sample recipe ("Agents prepare, people approve") built from its credit transfer consent and payment control features.
- Modern Treasury: three ReadMe projects behind one search, a payment rails motif, and an upcoming changes radar read from the release notes.

## Use Mintlify to its fullest

A preview is also a demonstration of the product, so every page should show what Mintlify does that the old platform did not. Before writing any custom HTML, CSS or script, check whether a native component or `docs.json` setting already does the job, and use it when it does.

- **Components:** `Steps`, `Tabs`, `CodeGroup`, `Card` and `Columns`, `Accordion` and `AccordionGroup`, `Note`, `Tip`, `Warning`, `Info`, `Check` and `Danger`, `Frame`, `Expandable`, `ParamField` and `ResponseField`, `RequestExample` and `ResponseExample`, `Update`, `Tooltip`, `Icon`, `Badge`, `Tree`, `View`, `Banner`, and Mermaid diagrams. Run `mint migrate --topic conversion` or read the Mintlify docs for the current list, because new components ship often.
- **Settings:** tabs, anchors, dropdowns, products, versions and languages in navigation, breadcrumbs, last-modified timestamps, the contextual page menu, changelog filters and RSS, redirects, the API playground with auth and code samples in several languages, `llms.txt` and the hosted MCP server, reusable snippets.

A page that could use a native component and renders as plain paragraphs, a raw HTML table or a hand-built card is a defect. Custom code is for what Mintlify has no feature for: the signature motif, the home page layout in `mode: "custom"`, and the reader features below.

## Where this sits in the workflow

Run it after `/docs-to-mintlify` and `/fix-broken-links`, when content and navigation are on `main`. It decides *what* the home page, index pages and article pages contain. `/style-docs` and `/create-landing-page` still decide *how* to build those things in Mintlify, and their brand gate (real logo, extracted tokens, committed assets) still applies. Where `/create-landing-page` says to replicate the source's landing page section by section, the brief wins: keep the source's brand and copy, but choose the sections from the menu below.

The requester's own instructions outrank the brief. If they asked for parity with the source and nothing more, skip this skill.

## Inputs

- The docs URL or URLs and the company's website.
- The migrated repo, if there is one. Read `migration-manifest.json`, `migration-flags.md`, `design-notes.md` and `docs.json` before researching, and do not redo research they already answer.
- The audience and the angle, if the requester gave them. The angle is one of: redesign, consolidation of several sites, a native API reference, an internal knowledge base, localization.
- A design reference, if the requester named one. Otherwise the benchmark above.

## Step 1. Research

Do all of it before writing anything. Record each finding with the URL or file path it came from.

1. **Platform.** Find what the docs run on (Docusaurus, ReadMe, GitBook, MkDocs, WordPress, HelpDocs, Zendesk, Mintlify). Check meta generator tags, the "Edit this page" link and the footer. The platform tells you which of its habits to replace: ReadMe's "Updated X ago" and "What's Next" blocks, GitBook hints, Docusaurus admonitions.
2. **Source repo.** If there is an "Edit this page" link or a GitHub org, look for a public docs repo. Read its nav config (`sidebars.js`, `mkdocs.yml`, `docs.json`), redirects file, partials, custom components and changelog folder. Count pages per section.
3. **Page inventory.** Try `/llms.txt`, `/llms-full.txt`, `/sitemap.xml` and `.md` versions of pages. Note any section the migration may have missed, such as a help center behind a 403 (Zendesk's `/api/v2/help_center/` is often open when its HTML is not). Note whether the docs are split across several sites or projects, each with its own search. If they are, one site with one search is the headline.
4. **API spec.**
   - OpenAPI: find the download URLs (often on `*-openapi-specification` pages, in `/downloads/`, or in a public GitHub repo). Note the version, the operation count, the servers and the auth scheme.
   - GraphQL: check whether the live endpoint allows introspection. A build script in their API reference repo often shows the exact endpoint. If it does not, look for a public SDL. Never invent a schema. One that has to be reconstructed carries a review comment.
   - Webhook specs, such as an OpenAPI file for requests the company sends to its partners. These render as native pages.
   - The sandbox and live base URLs, and how auth works in plain words (which value is the username, which key picks the environment).
   - SDKs and their repos, and any MCP server they publish.
5. **Existing playground or explorer.** Note its deep-link format (for example `explorer.example.com?query=<base64>&tab=api`) so code blocks can link into it.
6. **Changelog.** Note its format, section headings, breaking-change markers and any "coming up" or deprecation page. Upcoming breaking changes with dates make a strong home page component.
7. **Brand.** Read the company site's CSS for exact hex values and fonts. Find the logo files (often in the docs repo's `static/img`). Name one visual element of their imagery that can become a signature motif: mountains as contour lines, route maps as node lines, payment rails as parallel tracks, dot grids.
8. **Facts allowed on the page.** Collect the positioning lines and figures that appear on their own docs. The hero uses only these. If the marketing site and the docs disagree on a figure, use the docs' figure.
9. **What they already do well.** Note custom components (field requirement badges, deprecation timelines), MCP servers, topic and guide splits, and languages. Carry these over and build on them. Never write as if their docs are bad when they are not.
10. **Collisions.** If the company already uses "Preview" or "Beta" as a section name or for real product versions, pick another label for illustrative content. "Sample" is the default.

## Step 2. Settle the angle

Write one line that states the audience, the angle and the headline, and what each was inferred from.

- **Audience** is a role, never a named person. Default to the engineering and docs owners who will run the site after they leave their current platform.
- **Angle** comes from the requester if they gave one. Otherwise take the strongest thing research found: several sites become one, an API reference with no playground becomes a native one, a changelog with dated breaking changes becomes a radar.
- **Headline** is the one sentence a reader should be able to say after ten seconds on the home page ("one site, one search, one API reference").

A person using this skill in a chat can be asked one short question if the angle is unresolved. An agent in a build cannot ask, so it states its assumption and carries on.

## Step 3. Write the brief

Write it to `redesign-brief.md` in the repo root and list that file in `.mintignore` (not `.gitignore`), so the team can read what the build was aiming for.

```
Redesign brief for <Company> (<docs url>)

Audience: <role>. Angle: <angle>. Headline: <one sentence>.

Context
• <how their docs are laid out today, and what this preview changes about that>
• OpenAPI or GraphQL: <exact URL, version, operation count, servers, auth>
• Auth: <which value goes where, sandbox vs live>
• SDKs and MCP: <names and repos>

Do not
• Invent product claims, metrics, customers, logos or testimonials. Use only figures from <their docs>.
• Add the AI assistant or any "Ask AI" entry point.
• Change page content beyond the conversions listed under Article pages.
• <label rule: "Sample" tag on anything illustrative>

1. Brand and signature motif
2. Navigation
3. Home page (mode: "custom", rebuilt from scratch, sections a to i)
4. Article pages
5. API Reference
6. Changelog
7. Redirects
8. Custom reader features
9. Quality bar
10. Report back
```

### Rules for the brief

- **Name exact sources.** File paths, URLs, spec file names, hex values, endpoints. A brief that says "use their brand colors" produces a default, and one that says "green `#29735C`, beige cards `#F8F5F4`, black buttons with 2px corners" does not.
- **Every home page section uses real content.** Real code samples from their quickstart, real changelog entries, real page counts computed from files, real blog titles copied exactly.
- **Give a fallback for anything risky.** "If the search filter breaks search, remove it and say so."
- **Say what must not change.** The migrated content, the page order, and whatever of the brand is already right.
- **Never put a person's name on the site.**
- **Anything illustrative carries the Sample label,** and the report lists every place it was used.
- **Pick the home page sections and personalization that fit, not all of them.** Six home page sections that each show something true about the company beat ten that pad. The navigation, article page, API reference and changelog items apply to every preview that has the content for them, and so do the custom reader features.

### Menu

Home page sections:

- Hero with a two-line headline from their own copy, plus an original SVG stack, flow or lifecycle diagram where each step links to its real section.
- "Choose your path" cards by audience or by docs section, with real page counts.
- A numbered journey strip from their getting-started steps, where clicking a step shows its summary and links to it.
- Product hub cards with illustrations and real topic and guide counts.
- "Your first API call": a real request from their docs with tabs per language, a note on sandbox and live, and a deep link into their explorer or the native playground.
- Breaking changes radar: dated upcoming changes read from their changelog at build time, with days remaining. Items whose date has passed read "In effect since <date>".
- Latest releases as linked cards, newest first.
- SDK tiles linking to each repo.
- "Build with AI": their MCP server config, the OpenAPI spec link, and this site's `llms.txt` and MCP.
- A blog or engineering journal grid with exact titles and links.
- Numbered workflow tabs: each tab has three or four real pages on the left and a real code sample on the right.

Navigation:

- Keep the source's tabs and groups. One search across everything.
- Every tab gets an index page: a mini hero with the motif, a one-line description from their own overview page, and a card grid of its groups with real page counts. Show the product name once.
- Last-modified timestamps where the source showed "Updated X ago". Next-page cards where it had "What's Next" blocks.

Article pages:

- Breadcrumbs, a mono eyebrow (content type and product), and a one-line description from frontmatter.
- Numbered procedures become `Steps`. Language variants and request and response pairs become `CodeGroup`s.
- The source platform's callouts become `Note`, `Tip`, `Warning` and `Danger`.
- Ported custom components (field requirement badges, deprecation timelines).
- Contextual menu, "Was this page helpful?", and "Edit this page" pointing at the source repo when it is public. Leave "Edit this page" off when there is no public repo.

API reference:

- Native OpenAPI pages with a playground that defaults to sandbox, with every auth scheme wired up and its fields labelled the way their docs name them.
- Code samples in up to six languages. Use their SDK method names where the spec or SDK READMEs show them, and generic HTTP otherwise.
- The source's sidebar order.
- GraphQL from introspection or a public SDL, grouped by domain with selectors generated by a script. Fall back to generated sections plus domain landing pages.
- An OpenAPI 3.1 spec written for a legacy API that has none (as on the Nuvei preview), marked for the company's review.
- An API overview page: environments table, auth, rate limits, errors, pagination, idempotency, webhooks. Each row links to its topic page.

Changelog: `Update` components, newest first, tagged by section and product, with filters and RSS, and old URLs redirected.

Redirects: every old path pattern redirects, and the report lists any that could not be mapped.

Personalization:

- Sample translations of two or three key pages in the company's home-market language, each with a sample-translation note.
- A sample recipe tied to a theme the buyer cares about, built only from documented API features and linked to real pages (as on the Swan preview).
- An internal knowledge base conversion for an architecture or platform buyer (ADRs, specs, product briefs, a handbook, `groups` access control), with the external docs kept behind a switcher.

### Custom reader features

Every preview gets these. Build them after the rest of the brief is on the site and verified, because each one is a script on top of Mintlify's markup: check each on the rendered site after a client-side navigation, and remove any one that breaks search, navigation or the page layout, saying so in the report.

- **Navigation bridge script, loaded first.** It fires a custom event on every client-side route change (a MutationObserver plus `popstate`, with a pathname poll as fallback) so every other script mounts again. Without it, custom features vanish after the first click.
- **Design tokens in `:root`** for radius and weights, smaller under 1024px.
- **Cmd+K search filter chips** from a build-time path map exposed on `window`. Hide results with a data attribute and CSS, never wrap Mintlify's React nodes, keep the choice in `sessionStorage`, and add an empty state. Remove it if it breaks search.
- **Reader tools by the H1:** focus mode, text size, and Print or Save as PDF with print CSS that expands accordions and tabs and keeps code blocks whole. This suits compliance, partnership or regulated content.
- **Code-block toolbar:** a Wrap toggle, plus a deep link into the company's own explorer or playground where one exists.
- Leave out a custom AI assistant and any feedback-to-PR pipeline. Both need a backend proxy, and previews cannot include the assistant.

## Step 4. Build against the brief

1. **Work through the brief section by section**, in its order. Use `/style-docs` for tokens, chrome and components, and `/create-landing-page` for the home page mechanics and its brand gate.
2. **Do site-wide conversions with a script.** Callout, `Steps` and `CodeGroup` conversions across hundreds of pages are a script over the files with a spot check of the output, not hand edits. Page counts on cards come from a script too, so they stay true.
3. **Keep it native where Mintlify has the feature,** following "Use Mintlify to its fullest". Breadcrumbs, last-modified timestamps, the contextual menu, changelog filters and RSS are `docs.json` settings or built-in components. After the conversions, search the pages for what is still raw (HTML tables and lists, bold-text pseudo-headings used as callouts, numbered procedures, adjacent code blocks in several languages) and convert those too.
4. **Build the custom reader features last,** bridge script first, and test each after clicking between pages.
5. **Verify on the rendered site** in light mode, dark mode, at 1280px and at 375px. No broken links, no empty cards, no placeholder text, no console errors.
6. **Report against the brief.** Each numbered item is done, partly done or skipped, with a reason for anything not done. List the custom components and their paths, everything tagged Sample, the brand values used and any that could not be pulled, and the flags from `migration-flags.md`.

Some things cannot be done from the repo, so the report says so plainly instead of faking them: the AI assistant cannot be turned on, "Was this page helpful?" may need a dashboard switch, and separate sections cannot have their own top bar unless they are separate languages.

## Writing Preview Bot prompts by hand

The Preview Bot runs this skill itself on every build, so a first message needs only the company, the docs link and whatever the requester already knows (the audience, the angle, a spec URL, a public repo). Use this section when the default pass was not enough.

- **Redesign pass.** Do steps 1 to 3, then send the brief in the preview's thread, opening with what to keep: "Redesign pass on <url>. Keep the migrated content, page order and the brand you pulled."
- **Custom features pass.** The build includes the reader features. Send a message only to change them or to replace one the bot removed.
- **Polish pass.** After the bot reports, send a numbered fix list:

  ```
  Polish pass on <url>. Do not change <what's working>. Fix these in order and verify each on the rendered site in light mode, dark mode and at 375px.
  1. ...
  Report back in this thread with each item marked done or skipped, with a reason for anything skipped.
  ```

How the bot behaves:

- It builds from links and pasted text. Screenshots attached to a follow-up reach the agent, each tied to the request it came with.
- It pushes straight to `main`, and the preview builds from `main`. Branch or PR instructions are overridden.
- One agent runs per preview at a time. Requests sent while it is busy are queued and run as one batch, so there is no need to wait and resend.
- A CSS diff can go in the prompt as a starting point. Tell the bot to verify it on the rendered site.
- Ask it to remove anything risky it pulled in, such as security-incident blog posts or stale "recent updates".
