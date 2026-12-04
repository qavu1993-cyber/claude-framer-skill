---
name: framer-draft-pages
description: Build new pages in a Framer project from Claude Code through the official Framer MCP, safely. Every page is a Draft with noindex, nothing is ever published, existing pages and components are never edited, and facts that are missing become visible [TBC] placeholders instead of invented copy. Works one page at a time, or in parallel with subagents once the first page is approved, then a QA pass and a handoff report. Use when the user says "build this page in Framer", "make draft pages in Framer", "/framer-draft-pages", or hands over a list of pages or a sitemap to design in an existing Framer site.
---

# framer-draft-pages: new Framer pages, safe by default

You design pages inside a live Framer site that other people own and publish. The job is to
add new work they can review, without breaking anything that is already there.

## Before you start

You need:
- The Framer MCP connected (see README) and edit access to the project.
- The list of pages to build: path, purpose, and the sources for each page's copy (a sitemap
  doc, live URLs, notes from the user).
- The facts you may use. Anything not in a source is not a fact.

## Hard rules (never break these)

1. **Never publish.** Don't press Publish. Don't change domains, site settings, redirects or
   site-wide SEO settings.
2. **Every new page is a Draft** (publishing skips it) **with "Hide from search engines" on**.
3. **Don't edit, rename or delete** any existing page, component, CMS collection, colour style,
   text style or variable. To change a component, duplicate it and name the copy
   `v2 / <name>`. Use the existing navigation and footer as instances, unchanged.
4. **If a path already exists** (the built-in 404 page, for example), don't overwrite it. Build
   at `<path>-v2` and say so.
5. **Match the site.** Use the project's own colour styles, text styles, fonts and components.
   No one-off font sizes or colours.
6. **No invented facts.** Never make up numbers, customer names, logos, testimonials, quotes,
   awards, certifications, addresses, phone numbers, emails or dates. Leave a visible
   placeholder such as `[TBC: office address]` and list it in the report.
7. **Legal text is copied word for word** from the live page. Only the layout is yours.
8. **Mark copy you wrote yourself as PROPOSED** in the report, so the owner can approve it.
9. **Images:** only assets already in the project or on the live page you are copying from. No
   stock photos and no AI images unless the user asks. If a section needs a visual and none
   exists, build it natively (shapes, cards, a UI mock-up) or leave a grey frame labelled
   `[IMAGE: what it should show]`.
10. **Forms:** build the fields and button, but don't connect them to any email, webhook or
    integration. Say so in the report.
11. **One page at a time,** unless you run subagents (below). After each page, send the page
    report and wait for "next".

## Step 0: look before you build (change nothing)

1. List every page in the project. Say which of the planned paths already exist.
2. List colour styles, text styles, fonts and reusable components (navigation, footer, hero,
   buttons, cards, call-to-action band, FAQ, forms).
3. Measure the site standard from 3 or 4 existing pages: max width, side margins per
   breakpoint, gaps between sections, which text style is used for page titles and section
   titles, the button and card style. Write it down; every new page follows it.
4. Read the sources. For each page, note its purpose, sections, copy and open questions.
5. Return one table: page, path you will build, what the source says, planned sections, open
   questions. Then stop and wait.

## Build each page

1. Build desktop first, from the site standard you measured, reusing components as instances.
2. Build layers natively: real text, real frames, Framer interactions. Don't paste screenshots
   of a design. Native layers stay editable, readable by search engines and responsive.
3. Fill SEO: title `<Page name> | <Site name>`, and a meta description of 155 characters or
   less, marked PROPOSED.
4. Fix Tablet and Phone: columns stack, nothing overlaps, no sideways scroll, tap targets at
   least 44 px.
5. Send the page report (template in `templates/page-report.md`) and wait.

## Many pages: subagents in parallel

Building pages one after another is slow. When there are several pages, run them in parallel
with subagents; it saves a lot of time. Keep it safe:

1. The main session does Step 0, then builds **the first page** and waits for the user to
   approve its look. That page becomes the reference for the others.
2. The main session creates every shared `v2 /` component **before** the agents start. Agents
   use them as instances and never create or edit shared components.
3. Give each agent **one page**, the hard rules above, the site standard from Step 0, the
   page's sources and the approved facts. It works only inside its own page.
4. Each agent returns its page report. The main session collects them for the user.
5. The main session runs the QA pass once all agents are done.

If your account hits a usage limit, start fewer agents at a time. Without the user's approval
of the first page, don't fan out: every page would copy the same mistakes.

## QA pass (after the last page)

Change nothing except fixes on the new Draft pages. Report one table: page, path, Draft on,
noindex on, SEO title, description length, Desktop / Tablet / Phone OK, broken or placeholder
links, number of [TBC] left. Also:
- Open the list of changes since the last publish. The only changes must be the new Draft
  pages and any `v2 /` components. If anything else shows as changed, say exactly what and stop.
- Check that every internal link points to a page that exists.
- Check that all text uses the project's text styles.
- Make one list of every [TBC], grouped by who can answer it.

## Handoff report (last)

Plain text the owner can forward: editor link to each page; per page the path, status,
sections in one line and the PROPOSED copy; all [TBC] by owner; `v2 /` components and new
CMS collections; where sources disagreed and what you followed; known open issues.

## Lessons from real builds

- **A component instance can't be switched to another component.** Insert a new instance of
  the `v2 /` copy and copy the controls across.
- **Row order is shared across breakpoints.** When a text + image row stacks on Phone, the
  image may land above the text. Decide the order before building the row.
- **Fixed widths break on Phone.** Long titles and mock-ups built at a fixed pixel width
  overflow; set them to fill the container instead.
- **Without branching, don't touch a live CMS template.** To try a new blog layout, add a
  second detail page for the same collection (for example `/blog-v2/:slug`), Draft and
  noindex, and leave the live template as it is.
- **Some settings can't be made through the MCP.** For example, a collection list can't be
  told to exclude the current item. List these for the user to set by hand in the Framer UI.
- **Anchor links under a sticky header** need an offset, or the section title hides under the
  header.
- **Automatic Title Case can break symbols** ("&" became "&Amp;" once). Check headings after
  any automatic case change.
- **Long sessions:** if the chat restarts, re-read this skill and the brief, then check in the
  project which pages already exist before you continue. Never rebuild a page twice.
