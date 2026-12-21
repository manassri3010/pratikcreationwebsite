# Decisions log

What was decided, when, and by whom. Newest at the bottom. Add an entry here
in the same PR as the change it covers, not after the fact.

Entries from before this log existed (2026-09-16 through 2026-10-26) are
reconstructed from the git history and prior chat context, backfilled on
2026-10-27 when this log was created — dates are accurate, but exact wording
of "why" is a summary, not a transcript.

---

**2026-09-16 — Manas + Claude.** Initial site build from the design/content
brief: hero, trust strip, process, samples, about pages. Sample-kit form
wired to Web3Forms for real submissions.

**2026-09-17** — Added `robots.txt`, `sitemap.xml`, a custom 404 page,
favicon, Open Graph/Twitter cards, and canonical URLs for basic SEO hygiene.

**2026-09-23** — Added the Concepts page with a click-to-enlarge gallery
lightbox.

**2026-10-08 — Brand identity change.** Replaced the original gold palette
with a new "flame" identity (ember orange, `--c-ember` family) across every
page, switched the display typeface to Poppins, and added the new logo,
monogram and favicon assets. Also: removed the homepage's logo-intro opening
animation and scoped the hero background video to just the hero section
(both judged as more distracting than additive), and redesigned the footer
site-wide into the current solid-ink block with CTA and link grid.

**2026-10-08 — Full redesign, staged.** Rebuilt the whole site against a
fuller design spec in 8 stages: shared design-system tokens/components
(Stage 1), Home as a 13-section layout (Stage 2), then Process, Samples,
About, Work, and Concepts in turn (Stages 3–7), finishing with an honesty
pass over every page (Stage 8) to make sure nothing stated a fact that wasn't
in the content brief — unconfirmed items were marked with `dev-flag` spans
instead of invented.

**2026-10-09 — Accessibility pass.** Fixed real contrast failures found by a
Lighthouse audit.

**2026-10-09 — Nav behavior.** Decided the nav should load as a full-width
bar (not a pill) and only morph into the floating pill once the user starts
scrolling, rather than being a pill from first paint.

**2026-10-09 — Home "difference" section, iterated twice.**
1. First replaced the static old-way/new-way comparison cards with an
   interactive toggle diagram (modeled closely on an ecomflow.com reference
   the user liked), with a smooth crossfade between states.
2. Replaced that again, same day, with the current design: two
   always-visible rows ("With Pratik" / "The Usual Way"), each a node chain
   with a continuously travelling pulse dot, the "usual way" row animating
   slower than the Pratik row. Chosen over the toggle because it reads at a
   glance without needing interaction. The "usual way" row intentionally
   shows no invented day-count — content honesty — just "No fixed timeline"
   plus a `dev-flag` asking for a real typical-range figure if one exists.

**2026-10-09 — Sitewide dot-field background.** Added a subtle dot-grid
background (canvas, `position:fixed; z-index:-1`) behind every page, with a
liquid cursor-displacement effect on hover-capable devices and a static
grid everywhere else (touch devices, `prefers-reduced-motion`). Positioned
behind content without needing any section's own background to change,
since a uniform dot grid looks identical whether pinned to the viewport or
scrolling with the page.

**2026-10-09 — Connected section visual.** Replaced a generic concentric-
ripple mark with an actual outlined iPhone (brand-orange stroke) with its
dynamic island as the signal's origin point, rings pulsing outward on a
staggered loop. Four composition variants were mocked up and shown to the
user before building; variant A (large phone, full concentric rings
centered on the island) was chosen.

**2026-10-13 — Trusted-brands logo marquee.** Replaced the 4-name text
placeholder trust strip on Home with an auto-scrolling marquee of 18 real
client logos (supplied by the user, with permission to use). Two visual
treatments — full colour vs. grey/white (brightening to colour on hover,
matching an ecomflow.com reference) — were mocked up and shown before
building; the grey/white treatment was chosen. Two of the 18 logos
(Cambridge, In Look) are brands already named elsewhere on the site as
real clients. **Open:** `about.html`'s own trust strip still has the old
4-name text placeholder — never updated to match, pending a decision on
whether to bring it in line with Home.

**2026-10-13 — Contact details.** Switched the site's contact email from
`hello@pratikcreation.com` to `info@pratikcreation.co.in` everywhere, added
the phone number (`+91 98202 62865`) as a `tel:` link next to it in the
footer and mobile nav, and added Instagram/LinkedIn icon links to the
footer. **Known gap, not yet resolved:** the sample-kit form posts through
an existing Web3Forms access key whose destination inbox wasn't
re-confirmed as part of this change — it may still be delivering to the old
address. Needs the account owner to either repoint that key's destination
in the Web3Forms dashboard, or issue a new key for the new inbox and hand
it over to swap in.

**2026-10-26 — Cookies, Terms & Conditions, rights-reserved, phone field.**
- Added a sitewide dismissible cookie banner. The site runs no analytics or
  tracking cookies today, so the banner and the new Terms page's Cookies
  section say exactly that, rather than listing cookie categories that
  don't apply yet — the only thing stored is a `localStorage` flag
  remembering the banner was dismissed.
- Added `terms.html` (Terms & Conditions, including the Cookies section)
  with generic, honest boilerplate for a Mumbai-based packaging
  manufacturer — explicitly **not** a substitute for the account owner's
  own legal review before relying on it. One fact is flagged rather than
  invented: the registered business name/address for legal correspondence.
- Footer copyright line now reads "All rights reserved", with a small
  Terms & Conditions link next to it.
- Added an optional "Phone / WhatsApp number" field to the sample-kit form.

**2026-10-27 — Project workflow.** Decided to run this project the same
disciplined way as the user's other project: every change on its own
`page/<slug>` or `feature/<slug>` branch, through a PR into `main`, never
pushed to `main` directly. `CLAUDE.md`, this file, and `CONTENT_STATUS.md`
created to carry the rules and state forward. Two stale, unrelated-history
branches (`claude/new-session-3b0v1v`, `backup-old-github-version`, from an
earlier abandoned attempt at this same site, superseded by the current
lineage) were found to add nothing the current project doesn't already
have; this session's GitHub access turned out not to permit deleting a
branch, so that's left for the account owner to do manually on GitHub.

**2026-10-27 — External disk inventoried; "UK Brand" identified.** A full,
read-only inventory of the PRATIK external disk (separate from this repo —
run via a local Claude Code session on the account owner's Mac) turned up
candidate logo/product files for brands already on this site, plus ~39
brands not yet on it. Full results live at
`~/Desktop/Pratik-Brand-Assets/INVENTORY.md` on that Mac.

Directly relevant here: **Manas confirmed the long-standing unnamed "UK
Brand" placeholder is Rawayat by Mannat** — a candidate bag-artwork file
carrying a London E7 address, which he recognized. The name is now
confirmed; the logo/photo assets are not yet added to the site (see
`CONTENT_STATUS.md`, "Pending asset review").

Also decided: no new brands (of the ~39 found) get added to the site right
now — only product photos/files for brands already live (Cambridge
Apparels, Teamo, Rawayat by Mannat). For each of those, a mockup and
screenshot of exactly what's being added and where must be shown and
explicitly approved before it goes live, same as every other page/feature
change under this project's workflow.

**2026-10-27 — Teamo and Rawayat by Mannat product photos went live.**
Manas sent Teamo's three bag-artwork PDFs (three colourways of the same
design) and Rawayat's one. Each was rendered, trimmed to content, and
mocked up in the real Home work-tile component before anything changed
live; Manas reviewed the mockup and approved it as-is ("go ahead and make
it live"). Shipped: real photos for both on the Home work-tile grid
(Teamo's dark/vertical colourway chosen — the other two cropped worse into
the site's 4:5 tile), and "UK Brand" renamed to "Rawayat by Mannat"
everywhere it appeared (About's trust strip, Work page's hero list —
text only, no photo added there, since that wasn't part of what was shown
for approval). Cambridge Apparels stays a placeholder — the only file
found for it is a box dieline, not finished product photography.

**2026-12-21 — Technical SEO foundation.** Manas asked for an SEO plan;
after reviewing it, asked to start with the technical fixes first (on-page
copy/content changes held back for a separate go-ahead). An audit found the
site already had per-page meta descriptions, OG/Twitter cards, canonicals,
`robots.txt`, a working `sitemap.xml`, a single `<h1>` per page, `alt` text
on every image, and `noindex` already on `404.html` — so this pass covers
only what was actually missing:
- `concepts.html` added to `sitemap.xml` (it existed on the site but was
  never listed — `lastmod` set to 2026-09-23, the date it actually shipped,
  per the existing log above).
- `Organization` JSON-LD added to every indexable page (not `404.html`,
  which stays `noindex`) — name, url, logo, `foundingDate: "2007"`, the
  real email/phone/Instagram/LinkedIn already live elsewhere on the site,
  and a partial `PostalAddress` (Mumbai, IN only — no street address exists
  anywhere in the project to confirm, so none was invented).
- `BreadcrumbList` JSON-LD added to every sub-page, matching the real nav
  hierarchy (`work-suzao.html` and `work-matiere.html` nest under Work,
  matching how their own nav already marks "Work" active).
- Verified with a Playwright sweep (phone 390px + desktop 1440px, all 10
  pages): single `<h1>`, no horizontal scroll, and valid JSON (checked with
  Python's `json.loads`, since invalid JSON-LD doesn't throw a browser
  console error the way bad JS would). `work.html`/`concepts.html` showed
  console errors from this environment's sandbox blocking
  `cdnjs.cloudflare.com` (their GSAP CDN script) — pre-existing, unrelated
  to this change, confirmed by checking those same `<script src>` lines
  predate this PR.

**Deliberately not done in this pass** (flagged to Manas as separate,
higher-risk follow-ups, not folded in here):
- Explicit `width`/`height` (or CSS `aspect-ratio`) on `<img>` tags for
  Core Web Vitals/CLS — real gap (zero `aspect-ratio` rules exist in
  `css/shared.css` today), but fixing it site-wide means either measuring
  every image's real pixel dimensions or touching shared layout CSS, which
  deserves its own branch and visual QA rather than riding along with a
  head-only change.
- `work.html` doesn't actually link to `work-suzao.html` or
  `work-matiere.html` anywhere (confirmed by grep — not even via JS) — an
  internal-linking/content gap, not a technical one, left for the on-page
  SEO pass.

**2026-12-21 — Image width/height attributes for Core Web Vitals (CLS).**
Follow-up to the technical SEO pass above: explicit `width`/`height`
attributes added to every real `<img>` tag site-wide (real intrinsic pixel
dimensions, read from each file with Pillow — not guessed), so the browser
can reserve the correct box before the image loads.

Re-auditing before touching anything found the risk was smaller than first
flagged above: nearly every image container already reserves space via CSS
`aspect-ratio` or a fixed pixel size (`.range-bento__photo`,
`.work-tile__photo`, `.craft-tile__photo`, `.about-photo`,
`.samples-kit-image`, `.next-project__img`, `.work-hero__panel` all already
had this). Two **real** gaps were found and are what this change actually
fixes:
- `.logo-marquee__item` (Home's client-logo strip) sets a fixed `height`
  but `width: auto` — without the attributes, the browser didn't know each
  logo's aspect ratio until it loaded, risking a brief horizontal reflow
  in the strip.
- The `.proj-window` / `.proj-window--orange` / `.proj-window--dark`
  "windowed document" pattern on both case-study pages
  (`work-suzao.html`, `work-matiere.html`) sets `width: 100%; height: auto`
  with no `aspect-ratio` — a real, unreserved CLS gap for the hero poster
  and both business-card images on each page.

Everywhere else, the attributes are additive/defensive (also satisfies the
Lighthouse "image elements have explicit width/height" check even where
CSS already prevents visible shift) and change nothing about final
rendered size, since CSS continues to govern the actual box. The two
JS-driven `work-hero__panel-layer` images on `work.html`/`concepts.html`
(empty `src=""`, filled in by `work-hero.js`/`concepts-hero.js` after load)
were deliberately left alone — their container already has a fixed
`height: 68vh` via `position: absolute; inset: 0`, so there's no space to
reserve and no sensible static attribute to put there.

Verified with a Playwright sweep (phone 390px + desktop 1440px, all 10
pages): no broken images, single `<h1>`, no horizontal scroll. Took
full-page screenshots of `work-suzao.html` and `work-matiere.html` (the two
pages where the fix actually changes browser behavior, scrolled through
first to trigger their scroll-reveal animations) to confirm no visual
regression — all images render at their correct aspect ratio, nothing
stretched or squished.

**2026-12-21 — Case-study link-out cards on Work and Concepts.** Last of
the three SEO follow-ups: `work.html` and `concepts.html` had no link
anywhere (static or JS) to `work-suzao.html` or `work-matiere.html` — both
full pages existed, were in the sitemap, and were linkable by direct URL,
but undiscoverable by browsing from either page.

Split the fix by what each project actually is, rather than bolting both
onto one page:
- **Studio Suzao** is a real, finished client project → added a "Full case
  study" link card to `work.html`, right after the main product-photo
  gallery and before the footer.
- **MATIÈRE** is explicitly a concept render (its own page already says
  "Not produced or shipped work") → added an "Explored in full" link card
  to `concepts.html` instead, after the existing concept-renders disclosure
  footnote and before the footer, matching how the page already frames
  itself.

Each card is a fresh, page-prefixed component (`.work-casestudy`,
`.concepts-casestudy`) written in that page's own `<style>` block per the
house convention, rather than reusing `work-suzao.html`'s `.next-project`
classes across pages. Visual language mirrors `.next-project` (thumbnail +
title + one-line description + arrow, same border/hover/spacing tokens)
since that pattern already reads well for this exact job. MATIÈRE's
description text was copied verbatim from `work-matiere.html`'s own
existing, already-approved meta description — no new copy invented.

Verified with a Playwright sweep (phone 390px + desktop 1440px, all 10
pages: single `<h1>`, no horizontal scroll, no broken images) and full-page
screenshots of both pages at both widths — card renders cleanly, stacks
correctly on mobile, thumbnail crops without distortion, sits comfortably
above the giant background wordmark watermark used throughout this page
family.

**2026-12-21 — On-page SEO copy pass (buyer-search-intent terms).** Final
item from the original SEO advisory list: technical SEO and image CLS were
already done; this is the one that touches visible copy, so it waited for
its own go-ahead.

Audited every page's visible headings/body text (not just `<head>` meta)
for product-type and location keyword coverage. Found two real gaps and
made three small, conservative edits — no new facts, numbers, or claims,
only rephrasing/extending sentences that were already true:

- **`index.html`** hero subhead: added "custom packaging manufactured in
  Mumbai, India" — the location claim already exists verbatim on
  `about.html` and in this site's own JSON-LD `Organization` block, so
  nothing new was asserted, just surfaced higher up the page.
- **`about.html`** intro paragraph: this page's only body copy never once
  named a product type (relied entirely on `<meta>` for that signal) —
  added "rigid boxes, hang tags, woven labels and paper bags", reusing the
  exact phrasing already established on `index.html`'s hero rather than
  inventing new wording for the same four categories.
- **`process.html`**: this page had no subhead under its H1 at all and
  never named what's being manufactured — added a one-line `sec-sub` intro
  reusing the same four product-type terms, framed around what this page
  is actually about (how a packaging brief moves from idea to delivery).

Deliberately left unchanged:
- **`samples.html`**: its subhead is about judging materials/finishes/print
  quality via the kit itself, not about naming product lines — forcing the
  same phrase in here would read as repetition rather than information.
  Its "What's inside" copy is still an open `Proof: kit contents` flag, so
  there's nothing confirmed yet to add keywords around either.
- **`work.html` / `concepts.html`**: H1 is a large stylistic wordmark
  ("WORK" / "CONCEPTS"); real keyword signal on these pages already comes
  from the brand list, gallery, and the case-study link cards added in the
  previous PR — adding prose here would fight the page's visual language
  for no real gain.
- **`work-suzao.html` / `work-matiere.html`**: already carry strong,
  specific keyword signal naturally (client, product, and location named
  directly in the intro meta rows) — nothing to add.

Verified with a Playwright sweep (phone 390px + desktop 1440px, the three
changed pages): single `<h1>`, no horizontal scroll, no console errors
(besides the known pre-existing `cdnjs.cloudflare.com` block). Took
screenshots of each changed page at both widths to confirm the new copy
reads naturally and doesn't disrupt layout.
