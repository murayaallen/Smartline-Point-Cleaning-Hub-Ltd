# Smartline Point Cleaning Hub Ltd — project notes

## Client
Smartline Point Cleaning Hub Ltd — commercial, residential, post-construction
cleaning and landscaping. Established 2018.
Location shown everywhere: **ICIPE Road, Kasarani, Nairobi** (client, 23/11/2026 — no Sports Drive /
Suite 8) · P.O. Box 48018-00100, Nairobi
+254 711 128736 · their printed profile shows info@smartlineltd.co.ke — superseded: the site and
mailboxes use **@smartlinepointcleaning.co.ke** (see Domain below)
Source material: `smart.pdf` (their current 5-page company profile).

## Quotation — settled figures (AMM-Q-2026-187, 16/11/2026; no validity period stated)
| Item | KES |
|---|---|
| Website — full build (design, dev, content, Google set-up, company profile, launch) | 35,000 |
| Domain .co.ke — 1 year | 2,000 |
| Server space + company email — 1 year | 3,000 |
| **Total** | **40,000** |

Payment: 40% of the build (14,000) + domain + hosting = **19,000 to start**;
**21,000 on go-live**. Renewal from year two: **3,000/yr flat** (domain + server space).
M-Pesa Send Money 0792 507 750 (Allen Muraya Maina), ref SMARTLINE.

Emails included in hosting: info@, accounts@, operations@, marketing@ plus any
others the client needs, at no extra cost.

Settled wording — do not re-litigate:
- Build timeline **14–21 days** from deposit.
- **No revisions clause** (removed at client-facing request).
- Support is **constant and included**, no 30-day window.
- **No validity/expiry date** on the quote.
- Scope includes **social media launch posts** (Facebook, Instagram, LinkedIn, WhatsApp).
- Website description is written technically (hand-coded HTML5/CSS3/JS, WebP + lazy loading,
  LocalBusiness schema, CSP/HSTS, sitemap + robots).
- **No signatory/acceptance block** — page 2 closes with a one-line call to action.
- Page 2 carries a value section ("What this buys the business") framing the spend as investment.

## Repo
https://github.com/murayaallen/Smartline-Point-Cleaning-Hub-Ltd — branch `main`.
**Public by Allen's choice (16/11/2026)**, including the quotation PDF (KRA PIN,
M-Pesa number, client pricing) and the client's profile and share card. Do not ask again;
do not add anything more sensitive than that (bank statements, IDs, registers) to this repo.

## Files
- `make_quotation.py` — ReportLab generator, single source of truth for the
  figures with `verify()` on import. Re-run it to regenerate the PDF.
- `Smartline Point Cleaning Hub - Website Quotation.pdf` — 2-page A4 quotation.
- `PLAN.md` — domain, sitemap, design direction, build plan, timeline.
- `site_layout.py` — **single source of truth for the website layout**: every page, section,
  copy, SEO title/description, palette, type scale. `make_layout.py` renders it to
  `LAYOUT.md` (spec) and `wireframes.html` (clickable wireframe, desktop/mobile toggle,
  deep links like `wireframes.html#page=home&w=mobile`). `verify()` fails the build on
  titles > 60 chars, descriptions outside 110–160, contrast below AA, ≠ 8 pages,
  ≠ 13 services, or fumigation anywhere on the site. Edit the data, never LAYOUT.md.
- `brandkit.py` — shared ReportLab house style (palette, fonts, logo mark, masthead, footer).
- **Final invoice** `make_invoice.py` → `Smartline Point Cleaning Hub - Final Invoice AMM-I-2026-187.pdf`
  (23/11/2026, 3 pages): balance KES 21,000 due on receipt (contract 40,000 less deposit 19,000 received),
  M-Pesa 0792 507 750 ref SMARTLINE. p1 account + payment, p2 the nine delivered areas in detail, p3 quality
  checks, *Included — to follow* (company profile redesign, Google Business Profile, Analytics) and next
  steps (indexing over the coming weeks, support, ownership, KES 3,000 renewal from November 2027).
  Figures from **`quote_figures.py`** (single source, `verify()` on import — the quotation reads it too);
  drawing kit **`amm_doc.py`** (moved out of make_quotation.py; the quotation re-renders pixel-identical).
  `check()` re-reads the PDF: every figure present, old address absent, smartlineltd.co.ke only in the
  profile note, no text in a non-embedded font. The deposit is shown as received — confirm before sending.
- `make_choices.py` / `Smartline Point Cleaning Hub - Domain & Choices.pdf` — one-page
  tick-sheet sent to the client: 6 available domain names (recommendation flagged) plus
  client-naming, pricing-display and WhatsApp-number decisions. Ref AMM-D-2026-187.
  Note: run these scripts with plain `python`, not `python -I` (brandkit import).

## GitHub Pages preview (21/11/2026)
https://murayaallen.github.io/Smartline-Point-Cleaning-Hub-Ltd/ — the link for showing the client before the domain is registered.
`make_pages.py` → `dist/pages` (prefixed paths, noindex, share images re-pointed, server-only files
dropped, form shows a preview note); `.github/workflows/pages.yml` republishes it to `gh-pages` on every
push to main touching the site. Never edit `gh-pages` by hand. Details: RUNBOOK §2b.
**LIVE and verified 21/11/2026**: all 10 pages 200 on extensionless URLs, missing pages get the real
404 page, browser QA on the live URL passed (desktop + phone, motion on, no request escapes the prefix,
page loading screen, preview form note). Lesson: Pages did **not** switch on when the Actions bot created
`gh-pages`; one push to `gh-pages` from Allen's own account enabled it. Settings → Pages now serves
`gh-pages` / root — leave it.

## Status
Quote **accepted** (16/11/2026). **Website v2 BUILT and verified (20/11/2026)** — `site/`.
**Launch-ready (23/11/2026):** upload zip `dist/smartlinepointcleaning.co.ke-upload.zip` (rebuild with
`make_upload.py`), deploy per `RUNBOOK.md` §3, Google/Bing per §4. Client sign-offs in `CLIENT-REVIEW.md` do not block launch.
**Allen, 23/11/2026: "we will proceed as is"** — launch with what we have. The map stays on the ICIPE Road
geocode, no hours/geo/sameAs in the schema, no testimonials; the client's pin, hours, profile photos (REAL-07)
and social links are post-launch upgrades, not blockers. Do not hold the upload for them.

## Domain — SETTLED
- **Client chose `smartlinepointcleaning.co.ke`** (16/11/2026). Register this.
  Emails: info@ / accounts@ / operations@ / marketing@ **@smartlinepointcleaning.co.ke**.
- Their printed profile still shows smartlineltd.co.ke → the profile reprint is now
  mandatory (already inside the quoted scope). smartlineltd.co.ke is still free if they
  ever want it as a redirect.
- **smartline.co.ke is TAKEN** by another party (KWE/Shujaahost, exp. 07/04/2027).
  Do not print or chase it.
- Also free if a defensive second name is wanted: smartlinecleaning.co.ke,
  smartlinecleaners.co.ke, smartlinepoint.co.ke, smartlinehub.co.ke.
- Canonical: https://smartlinepointcleaning.co.ke (apex), www 301s to apex.

## Client brand colours — exact, read from the vectors in their profile PDF
Indigo S `#2F2483` (CMYK 100/100/0/0) · navy droplet `#101238` · swoosh gradient
`#FF6600 → #FFC200 (17%) → #F8951A (38%) → #FC621C`. Wordmark set in **Gotham Black**.
Tagline: *Assuring you the best*.

## Logo — the client's ORIGINAL logo is live (Allen, 20/11/2026: "use their original logo but high quality")
`logo_original.py` lifts it as **exact vector** from page 1 of `smart.pdf` — no tracing: it parses the
content stream for the S, droplet, gradient swoosh (stops + axis from the shading dictionary) and the
outlined tagline, and sets the wordmark from the profile's embedded Gotham Black subset (fontTools).
`verify()` on import. `python logo_original.py` writes the master set to `logo/original/`
(mark, full logo with tagline, two-line lock-up, each colour + reverse, PNG 512/1024).
`site_content.LOGO_CONCEPT = "original"`; the reverse version (white S + droplet, gradient kept)
is for navy. Header lock-up = S + SMARTLINE / POINT CLEANING HUB LTD in Gotham Black.
Rasters (favicons, share cards) are rendered from the profile page itself. The round-2 concepts
below are **superseded** — kept for the record, do not re-propose.

## Logo — round 2 concepts (superseded 20/11/2026)
Round 1 (`logo_concepts.py`, flat SVG marks) was **rejected by Allen as childish**:
uniform round-capped strokes, cartoon sparkles, saturated orange. Do not revive it.

Round 2 = `logo_premium.py` + `make_logo_premium.py` →
`Smartline Point Cleaning Hub - Logo Concepts Rev B.pdf` (6 pages, ref AMM-L-2026-187 rev B):
01 The Seal · 02 The Plate · 03 The Letter · 04 The Cipher · 05 The Droplet · 06 The Stamp.

What makes it premium — keep these rules for anything else in this identity:
- letterforms from **Bodoni MT**, never drawn blobs; **Copperplate Gothic** tracked for
  the wordmark; Bodoni italic for the tagline
- flat cut terminals, no rounded caps anywhere
- hairlines (0.3–0.6pt), double-rule borders, engraved rings
- palette: ink navy `#0E1430`, indigo `#241E63`, **brass `#B8862F`** (not orange),
  paper `#FAF8F4`
- air around the mark — it should read as a seal, not a sticker
Marks are drawn as vector on the canvas (not rasterised SVG). No longer awaiting a pick —
the client's own logo replaced them.

## Services — settled
13 lines (see `PLAN.md`): commercial, office carpet, residential, apartment,
move in/out, post-construction, deep, one-time, school, church, sofa set,
toilet bowl & sink, **landscaping**.
**Fumigation is omitted everywhere — not licensed yet.** Revisit when the licence lands.
Source: `share_card.jpeg` (client-supplied 16/11/2026) + the company profile.

## Website layout — SETTLED, build from this
`LAYOUT.md` + `wireframes.html`, generated from `site_layout.py`. 8 content pages (64 sections),
3 utility pages (thank-you, privacy, 404), 9 global elements incl. cookie notice (GA4 only after
consent). Home is 10 sections: hero → proof + trusted-by → welcome → services (+ schedules)
→ why → how we work → trained cleaners → guarantee → FAQ → CTA (testimonials removed 17/11/2026). Quote form is two
steps (the job, then you), six required fields, pre-filled from `?service=`.
- **Service copy for all 13 is DRAFT** — written by us, needs client approval. So do the
  one-line proofs under the six reasons (incl. the re-clean promise).
- Build standards (a11y, perf budget, SEO tech, security headers) and the image spec are in
  LAYOUT.md §4b–4c — that is the launch bar.

## Media — sourced online, by Allen's decision (17/11/2026)
`media_plan.py` is the source of truth → `MEDIA.md` (brief) + `Smartline - Image Sourcing List.xlsx`
(tracker). 29 stock images to source (21 P1), 6 reuses, 8 real-photo items only the client can
supply, 8 assets we produce. `verify()` fails if any image slot in site_layout.py has no media
planned, if a service row lacks its own photo, or if a brief mentions fumigation.
Wireframe notes now carry the image IDs (IMG-/REAL-) per section.
- Downloads go to `media/incoming/<folder>/` under the **Save as** name; client photos to
  `media/real/`. Both are **gitignored** — binaries stay out of the public repo.
- Rules that are not negotiable: stock is illustration, never evidence. No stock image is
  captioned as a Smartline job, team or client. No stock faces on testimonials. Before/after
  sliders stay hidden until REAL-03–05 arrive; the gallery runs as “Spaces we look after”
  until REAL-06 arrives. Google Business Profile needs REAL-07 — Google strips stock.
- Record source URL + photographer + licence for every approved image; the tracker flags
  any approved image with a blank licence.

## Images — COMPLETE, nothing is waiting (17/11/2026)
**Allen: do not wait for the real photographs.** Every slot is filled; `media_plan.missing()`
returns empty. 45 files in `media/all`: **29 placed, 9 gallery tiles, 7 dropped.**
- 19 new Pexels images downloaded at 2400px to close the last 12 gaps (team, About hero,
  supervisor, community, church, apartment linen, move in/out, sofa, homes hero,
  post-construction hero, hero alternate, BG-02). `review_media.py` holds the decision per file.
- `IMG-S10` upgraded from the scraped webp to `pexels-15798784.jpg` — same subject, licensed,
  three times the resolution. Provenance of placed images: 19 Pexels/Unsplash, 11 unknown
  (Allen's call, already settled).
- Only 3 of 30 are 1x-only, and each sits somewhere small (404 page, two gallery tiles).
- **Before/after sliders**: a stock pair would pass off another company's job as ours, so
  CC/RA/PC-05 ship as **“What finished looks like”** — photo + the written standard + the
  24-hour promise. The slider drops into the same slot when REAL-03–05 arrive. No layout change.
- **Gallery** ships now as “Spaces we look after” (true of stock); becomes “The work” when real
  job photos replace it.
- **Team photo caption stays generic** — “Trained, supervised teams”, never “our team”, while stock.
- Still genuinely blocked, and not by us: **REAL-07** (10+ real photos for Google Business
  Profile — Google strips stock). (Testimonials dropped and client naming granted — see below.)

## Client decisions — SETTLED 17/11/2026
- **No testimonials anywhere on the site.** Both testimonial sections removed (Home and
  Clients). Do not propose them again. The **named clients carry the proof instead** —
  stronger than a quote and impossible to fake.
- **Permission granted to name clients.** All ten publish (Mowlem Heights added 23/11/2026): Jewel Complex, Uwezo Microfinance
  Bank, Richland Pointe, ACK St Paul's Mukuyuini, St Christopher's International School,
  Canon Kimani's House Airbnbs, Pataya Properties, Seven Point, Steph Underground Lounge, Mowlem Heights.
- **Clients are presented as SERVED, past and present** (client, 23/11/2026: some jobs were earlier).
  Wording: “Clients we have served”, “Clients served include …”, “Why clients choose Smartline”.
  Never “trusted by”, “current clients” or “clients who stay”.
  They appear in the Home proof strip, the Clients page and beside the contact form.
- Home 10 sections, Clients 5. Client logo files are an upgrade, not a blocker.

## Website build — DONE 20/11/2026
Pipeline: `build_assets.py [--force]` → `build_site.py` (verify gates) → `make_upload.py`
(zip in gitignored `dist/`) · preview `serve_local.py 8765` · QA `tools/qa_browser.cjs`
(puppeteer-core 23.11.1 + Chrome, falling back to Edge — Edge 158 refused to start headless on
21/11/2026 mid-update; `$QA_BROWSER` overrides; must end `ALL CHECKS PASSED`). Full steps in `RUNBOOK.md`.
- Content edits go in `site_layout.py` / `site_content.py`, never in `site/*.html` (generated).
  CSS/JS in `site/assets/` ARE hand-written source — edit them directly.
- Switches in `site_content.py`: `LOGO_CONCEPT="original"` (the client's logo),
  `GA_ID=None` (no analytics, no cookie bar), `PRICES=None` (pricing block explains quoting).
- Last verification (20/11/2026, v2): `verify()` OK (11 pages, JS 26.7 KB, fonts 67 KB, phone hero
  ≤ 200 KB, desktop hero ≤ 300 KB); browser QA all passed (11 pages × 1440/390 + menus, two-step
  form, filter, lightbox, loader, header hide/return, progress bar); motion-on check: loader, hero
  intro, statement scrub, pinned rail, steps all run with zero console errors; Lighthouse local:
  a11y/best-practices/SEO **100** on all 10 runs, perf 96–99 desktop, 83–94 phone (local server
  sends uncompressed; observed LCP 210 ms). 21/11/2026 width sweep: every page at 1920, 1280, 1024,
  768 and 360 — no overflow, no script errors.
- Schema is **LocalBusiness** (schema.org has no CleaningService type) — no geo, openingHours,
  sameAs or aggregateRating until the client supplies real values. The 404 page has no canonical.

## Website design v2 — "Clean Line" (Allen, 20/11/2026: v1 hero font "looks common for AI")
**Reversal, do not undo:** v1's Bodoni Moda + Manrope with an italic accent word, beige paper and
brass is gone — that serif-italic luxury look is the AI-template tell Allen named. v2 is built from
the client's own logo and from Allen's own sites (Vistex motion system, Viwanda kinetic type):
- **Type:** Mona Sans (OFL, self-hosted, one variable file wght 400–900 × wdth 100–125, 67 KB).
  Display wide and heavy (width 125%, weight 780–820, tight tracking) to sit beside their Gotham
  Black wordmark; body at normal width. Labels: wide caps with a gradient dash.
- **Colour:** navy/indigo from the logo, the swoosh gradient for primary buttons and accents,
  cool white/paper (`#F5F5FA`) for light sections. `--amber-ink #B04E08` for small amber text on
  white (plain amber fails contrast). Brass is retired.
- **Backgrounds** (systems, used with intent): *depth* on navy (two drifting glows, dot field,
  the S as a 4.5% watermark, film grain); *tiles* (fading tile grid) behind the welcome, approach
  and scope sections; *sun* warm wash behind the guarantee; photo washes in page heroes and CTA.
- **Motion** (`main.js`, one rAF loop, all off under reduced motion): loader where the S assembles
  (swoosh wipes, S rises, droplet drops) then a diagonal wipe; hero squeegee pass (fog clears behind
  a light blade), masked word rise, gradient pan; header goes solid, hides scrolling down, returns
  up, gradient progress line; headings split into masked words; the welcome statement lights word
  by word; parallax on hero/framed photos/band backgrounds; services rail **pinned and driven
  sideways by vertical scroll** on desktop (swipe deck on phones); How-we-work pinned scrollytelling
  with a big gradient step counter; diagonal wipe reveals on photos; drawn timelines; velocity
  marquees (client names, outlined CTA words); magnetic buttons + cursor glow on cards (mouse only);
  cross-page **view transitions** (Chromium). `boot.js` reveals everything if `main.js` never runs.
- **Prefetch on hover** (21/11/2026): `.htaccess` sends `Speculation-Rules: "/speculation-rules.json"`
  (a file, not inline script, so the CSP stays strict); Chromium prefetches same-site pages on hover
  (`eagerness: moderate`; `/form/*` and new-tab links excluded). Prefetch, **not prerender** — a
  prerendered page would play its hero intro unseen. `serve_local.py` sends the same header.
  Verified: hover fetched /about and /clients with `Sec-Purpose: prefetch`; clicks land in ~200 ms.
- Squeegee sheen: a diagonal light band wipes across card/gallery photos on hover.
- Keyboard: tabbing to an off-screen card in the pinned rail scrolls the page until it is in view.
- Icons: Lucide restyled, square caps, miter joins (Allen rejected rounded/childish icons) — now
  1.6px to match the heavier type, in tinted rounded tiles with a gradient dot.
- Home is full-bleed: art-directed hero (`hero-wide` 16:9 for laptops, `hero-tall` 9:16 for phones,
  same corridor photo) under a navy shade, glass stats strip, seal.
- **v3 (21/11/2026, Allen's brief):**
  - **No metrics anywhere.** Allen: "I dont want the fake metrics remove them." The hero stats strip
    (2018 / 9+ / 13 / 24h) is gone; QA fails if `[data-count]`/`.hstats` ever come back. Do not add
    counters, figures or "trusted by N" claims.
  - **Welcome** is kinetic: the client's statement splits into words that sharpen from blur, flash
    warm as they land and settle navy; key phrases (cleanliness meets excellence, spotless, fresh,
    healthier happier, satisfaction) carry the gradient with a drawn underline; the S outline draws
    itself in the margin with scroll; faded office photo in the white space.
  - **Interactive type:** on mouse devices the logo's colours follow the cursor through the hero
    headline, every display heading, the CTA title and the footer line (per-character colour, no
    layout shift); welcome words react the same way. Buttons and nav labels roll on hover.
  - **Why Smartline** is a **reasons index**, not cards: six large rows (accordion, `aria-expanded`),
    a sticky photo stage that wipes to each reason's photo, autoplay with a progress line on desktop
    (pauses on hover/focus), tap on phones. Photos per reason in `REASON_IMAGE` (build_site.py).
  - **White space carries photos and colour:** `bg_photo()` lays a faded, masked photo into light
    sections (welcome, guarantee, FAQ, About approach); `orbs()` drifts blurred sun/indigo colour
    (still on phones and under reduced motion).
  - **Every inner page hero has photos:** a background photo under the navy wash plus a framed photo.
    Two photos dropped only for being black-and-white are back as **navy duotones** (`duo-*-bg`,
    `_duotone()` in build_assets.py); two unused small shots frame heroes (`trolley`, `office-mop`).
    `verify()` now **fails if the same photo appears twice on one page**.
  - Phone performance: statement split, heading colour and text roll run at idle time; pointer-only
    effects are skipped on touch; blur off on phones; phone hero has a 760w step.
  - JS budget (≤ 30 KB, LAYOUT.md) is measured on what ships: `main.js` is the readable source,
    `build_site.py` writes `main.min.js` (comments/indent stripped) and pages load that.
- **v4 (21/11/2026):**
  - **"Wipe the glass"** (Allen: "the window wipe image can be used"): home section *The finish*
    between Training and the guarantee. `window cleaning.jpg` (key `wipe`) sits under a misted pane
    drawn on a canvas; the cursor (hover) or a finger (drag) clears it, a two-row demo pass runs on
    first view and yields the moment the visitor touches the glass, the button runs a full squeegee
    pass, "Streak-free" + sheen when ≥ 88 % is clear. `site/assets/js/wipe.js` → `wipe.min.js`
    (5 KB, own 8 KB budget), fetched by main.js only when the section is within 700 px; never under
    reduced motion (the photo is then simply clean). The home CTA band uses `duo-team-bg` because
    the window photo now leads its own section (no photo twice on a page).
  - **Training (home) is a training record**: one document card, six entries with icons, ticks that
    draw in sequence, "Before placement" stamp, supervisor sign-off line.
  - **Bug fixed — photos invisible with motion on:** Chrome counts `clip-path` when deciding
    visibility, so every `data-reveal="wipe"` photo (inner-page hero photos, About/service-page
    photos, home training) started fully clipped and never revealed. The reveal observer now
    watches the photo's parent, and a 300 ms safety net reveals anything already scrolled to (fast
    flings, anchor jumps, restored scroll). `qa_browser.cjs` now runs a **motion-ON sweep of every
    page on both devices** — the reduced-motion passes could not see this class of bug.
  - JS shipped is 29.5 KB of the 30 KB budget — new behaviour should go in an on-demand module
    like `wipe.js`, not into main.js.
- **v5 (21/11/2026) — no plain cards left on the inner pages:**
  - `training_record()` is shared: home Training and About Training both use the record card
    (About pairs it with the carpet-machine photo, `svc-carpet`).
  - Service pages: "What is included" is one **scope-of-work document** (`.record.scope`):
    groups flow in columns with drawn ticks, "Agreed in writing" stamp, supervisor sign-off and a
    link to get it scoped.
  - Clients: an **editorial index** — numbered rows, client names in large display type, a rule
    that extends and a warm wash on hover, sector chip; the filter and deep links are unchanged.
- **v6 (21/11/2026) — page loading screen, vector shapes, more on the inner pages:**
  - **Loading screen between pages** (Allen: "have a loading screen when switching across pages"):
    an internal link click wipes a navy panel in from the right (gradient squeegee edge, the client's
    S, a loading line), then navigates; `boot.js` sees the `sl-pt` flag and the next page paints
    covered, then the panel wipes off left. A valid form submit shows it while posting. Back/forward
    from bfcache clears it; a CSS-only exit fires at 2.6 s if JS never does; off under reduced
    motion. Cross-document view transitions were **removed** in favour of this (they snapshot it).
    The first-visit S-assembly loader is unchanged. QA checks leave + arrive + no stuck classes.
  - **Vector shapes** — original, generated by `build_assets.build_shapes()` from the logo's own
    geometry (`logo_original.part_path()`), so nothing to license: `waves` (wiped streaks along
    light-section edges), `drops` (the logo's droplet, faint, in inner heroes), `rings-light/dark`
    (seal rings behind inner heroes and the CTA phone number), `ribbon` (the swoosh echoed, on navy
    sections). Helpers: `shape()`, `waves()`, `bg_depth(ribbon=, hero=)`. Still under reduced motion.
  - **Services**: "Find your service — start with your premises": eight premises tabs (CSS-only
    radios, no JS) each showing a photo, a line and the services usually booked, with a quote link.
  - **Contact**: WhatsApp QR for desktop visitors (segno → `wa-qr.svg`, hidden on phones).
    `build_assets.py` now needs `pip install segno`.
  - **Privacy**: sticky "On this page" contents + "Ask about your data" link.
  - **Service pages**: a photo laid into the intro white space + streaks.
  - Mouse-only effects moved to **`fx.js`** (3.7 KB, loaded at idle on pointer devices only); main
    JS back to 27.7 KB. Gallery photos can share files with service photos (g-church = svc-church,
    g-linen = svc-apartment, g-newbuild = pc-hero) — the duplicate-photo guard catches it.
- QA note: images inside the phone swipe deck load when swiped to, so `qa_browser.cjs` skips
  `.rail__viewport` in its "never loaded" check — that is correct lazy behaviour, not a gap.
- CSP is strict (`script-src 'self'`, `style-src 'self'`): no inline scripts or style attributes;
  `verify()` fails on either. JSON-LD is the only inline script allowed.
- Images: one grade, focal-point crops, WebP 1x/1.5x/2x (hero adds 700w for phones). Cached
  30 days (filenames are not versioned); CSS/JS carry `?v=hash` and cache a year.
- The form posts to `/form/enquiry.php`, sending **from website@** — that mailbox must exist on
  the host. Honeypot, 3-second time trap, 5/hour per IP, customer copy.
- `security.txt` expires 20/11/2027 — rebuild before then.

## Website v7 "Bright" + social pack (22/11/2026) — Allen's brief, do not undo
Allen: "vivid, visible, bright to imply the cleaning aspect, animated, **remove photos of actual
people — we don't want fake personnel**; it's about showcasing the service."
- **No people in any photo.** 14 image keys that showed faces or full figures were replaced with
  people-free Unsplash photos (Unsplash License, downloaded 22/11/2026 at full resolution into
  gitignored `media/all/unsplash-<id>.jpg`; page = unsplash.com/photos/<id>): hero/hero-wide/hero-tall
  vrNujj2iGGY · about-hero 7NvBEeHDY7M · story 9gzU1mtTzWM · community SaVqlZczQXs · why TPyA1_0a1uE ·
  svc-commercial pYlBAu3de0w · svc-apartment + g-linen ooDvIpnXkwo · svc-landscaping BoVg3wUOJ_g ·
  ra-hero 7pvC_d2iXSE · ra-standard 12WFO8yWrsw · pc-standard XKLZia7hPYI · workspace (was trolley)
  zWWhupBREII · kitchen-bg (was duo-kitchen-bg) GliaHAJ3_5A · glass-bg (was duo-team-bg) mN4sEfN79SE.
  Faceless "hands on a tool" shots (training, g-glass, svc-sofa, svc-carpet…) stay: they show the service.
  New sources take a bright grade (`_grade(bright=True)` for `unsplash-*`).
- `build_assets.py` no longer needs the originals: a missing source reuses the WebP files already
  built from it (fresh clones have no `media/all`). `--force` still needs every original.
- **Design:** the navy bands are gone except the footer. `main.css` ends with a v7 layer that remaps
  `--on-dark*`/`--line-dark` inside `.hero/.phero/.cta/.sec--navy`, so navy-era components read on
  light. Water-blue accent `--aqua #0EA5E9` / `--aqua-ink #0272A8` and `--grad-fresh` (aqua→indigo)
  beside the swoosh; gradient words on light use `--grad-deep` (legible). Header is dark-on-light
  from first paint. theme-color `#F2FAFF`.
- **Home hero:** daylight ground, framed photo right (squeegee fog pass kept), three floating badges
  (Streak-free finish / Sanitised touchpoints / Checked by a supervisor), seal on the frame corner.
  ≤1040px: text first, photo card below. Fixed the phone hero eyebrow running into the header.
- **Bubbles + sparkles:** `fizz()` in build_site.py — pure CSS (`.fizz i` rise, `.fizz b` twinkle),
  in the home hero, inner heroes and CTA band; still scatter under reduced motion.
- **Phones: section-by-section transition** — every section arrives like a sheet (rounded top
  corners, inset edges, rise) via CSS `animation-timeline: view()`; no JS, off under reduced motion,
  absent where unsupported.
- QA fix: `qa_browser.cjs` jumps to #why/#finish with `behavior: "instant"` — `html` is
  `scroll-behavior: smooth`, and a 4,700 px glide was still moving when the test clicked (flaky).
- Verified 22/11/2026: `verify()` OK, `make_pages.py` OK, `qa_browser.cjs` **ALL CHECKS PASSED**.
- **Social media pack:** `python make_social.py` → `social/` (gitignored, regenerate any time):
  46 images — 9 brand/company posts + 13 service spotlights (1080²), a 6-slide Instagram carousel
  (1080×1350), 11 stories/WhatsApp Status (1080×1920), 3 link posts (1200×630), Facebook/LinkedIn/X
  covers and a profile picture — plus `CAPTIONS.md` (caption + hashtags per image, 4-week calendar)
  and `00-overview.jpg`. Copy comes from site_layout, so it matches the site. Its `verify()` fails on
  fumigation, testimonial/metric wording, or ≠ 13 service posts. MuPDF drops SVG gradient fills, so
  `svg()` repaints each gradient through a mask (the logo swoosh must stay orange).

## v8 — slim type, three tones, loader with the name, hero concepts (22/11/2026)
Allen: "the letters and words look fat — a slimmer approach"; "three tones, two baseline and a
third that is striking"; "where did the loading screen with the logo and company name go?"
- **Slim type:** every display weight/width in main.css mapped down (780–850 → 560–640, width
  120–125% → 100–112%); hero title 560 / 104%. Share cards' static Mona "display" instance is
  108 / 600. **Do not bring back the heavy wide display.**
- **Three tones, from the logo:** white (base, ~60%) · navy/indigo (base, ~30%) · swoosh orange
  (the one accent, ~10%: CTAs, one word per headline, sparks). v7's water-blue is folded into
  indigo (`--aqua*` now alias indigo; sky tints are indigo-tinted whites). No fourth hue.
- **Loader** now sets SMARTLINE / POINT CLEANING HUB LTD letter by letter in the profile's Gotham
  Black (`loader_wordmark()`), after the S assembles, tagline in orange. Shows on **every fresh
  landing** (boot.js: skipped only when arriving page-to-page, which has its own panel). Never
  under reduced motion — that is the OS "Show animations" switch on Windows.
- **Hero concepts for review** (dev only): `python make_concepts.py` → gitignored `dist/concepts`,
  served by `serve_local.py` at `/concepts/a|b|c` (real home page, hero swapped; switcher pill).
  Source in `concepts/concepts.css|js`. A Squeegee (mist wiped by a blade, frosted panel, scroll
  settles into a card) · B Droplet (logo droplet falls with the photo inside, scroll grows it from
  the bulb centre to full screen) · C Navy deck (navy statement, accent word cycles services,
  card deck fans out as white rises). **Allen picked A** (22/11/2026) — now the live hero (v9).

## v9 — the Squeegee hero, the neon S, auras (22/11/2026)
- **Home hero = concept A**, wired into the real site: `.hero.hx` (keeps `.hero` so main.js and QA
  see the entrance), 190vh with a sticky `.hx__pin`; main.js writes `--p` (replaced the old hero
  parallax). Photo `hero-wide` 16:10 / `hero-tall` 4:5 from vrNujj2iGGY, full-bleed. Mist + blade
  entrance, frosted panel, scroll settles into a rounded card with "Assuring you the best."
- **Welcome S is neon** (`neon_mark()`): glowing tubes draw on with scroll (`.nm-tube`), then at
  `p > .56` `.is-lit` flickers the real logo colours on (indigo S, swoosh gradient, navy droplet)
  with a breathing glow. Sits in the left column on desktop; a soft watermark on phones.
- **Aura on every content section** (`add_auras()` in `page()`): drifting indigo / orange / sun
  light (radial gradients, no blur filter — cheap on phones) and travelling squeegee streaks along
  the swoosh curve; variants a/b/c alternate down the page. The faint v3 `.orbs` are hidden.
- Verified: verify OK, make_pages OK, qa_browser ALL CHECKS PASSED (motion on and off, both devices).
- Final sweep 22/11/2026 before merging to main: rebuild unchanged, qa_browser ALL CHECKS PASSED,
  every page at 1920/1280/1024/768/360 with a full scroll-through — no overflow, no script errors
  (the 404 page's own 404 status is the only console line, by design); make_social 46 images OK.

## Client suggestions round (23/11/2026)
- **About "Our story" photo:** the paper-towel + spray shot (`unsplash-9gzU1mtTzWM`) is replaced by
  detergent sprayed onto a blue microfibre cloth — client: "a cloth instead of tissue". Pexels 4008563
  (Pexels License, free), original kept as `media/all/pexels-4008563.jpg`; the site uses
  `pexels-4008563-tight.jpg` = top 63.8 % of the frame, x from 15 %, 4:5 — cut above a stickered laptop.
  Takes the bright grade via `BRIGHT_SOURCES` in build_assets.py.
- **Clients are "served", not current** — wording rules recorded under Client decisions above.
- **Mowlem Heights** added (sector Residential — assumed from the name; confirm with the client).
- **Location** is ICIPE Road, Kasarani, Nairobi everywhere (footer, contact, about, map label, schema
  streetAddress "ICIPE Road"). Postal box unchanged. The sent quotation PDF is left as issued.
- **Client-name marquee is one style:** every name solid navy Mona Sans 580; the alternate outlined
  names are gone. Do not bring back mixed outline/solid in that strip.
- `make_social.py` falls back to the largest built WebP when a `media/all` original is missing
  (fresh clones), like build_assets.py; the clients post spaces rows to fit ten names.
- This machine's `build_cache/mona-*.ttf` were pre-v8 (heavy) — delete them if share cards ever come
  out bold; build_assets regenerates the slim instances.
- Verified: verify OK, make_pages OK, qa_browser ALL CHECKS PASSED, make_social 46 images, upload zip OK.
- **Live Google map on /contact** (Allen: "embed a map of the location") — *Find us* (`#find-us`) is a framed
  Google Maps embed: address bar with a pulsing dot and Directions, iframe `loading="lazy"`, 4:3 (1:1 on
  phones), "Get directions" + "Open in Google Maps". URLs in `site_content.MAP_QUERY/MAP_EMBED/MAP_DIRECTIONS`
  — use the `/maps/embed?origin=mfe&pb=` form (the `?output=embed` form 301s through X-Frame-Options
  SAMEORIGIN). Pin currently geocodes "ICIPE Road, Kasarani, Nairobi" (Icipe Rd by Kasarani Police
  Station) — **swap MAP_QUERY for the client's exact pin or GBP name when they send it.** CSP gains
  `frame-src https://www.google.com` (only that). Privacy notice discloses Google Maps. The contact-card
  office line and the footer address link to the map. The schematic `map.svg` is retired. QA ignores
  Google's own map traffic and checks the frame is lazy, loads at #find-us and fills its box.
- **The same map closes the home page** (Allen: "add it to the bottom of the home page as well"):
  `find_us()` in build_site.py is shared; home = … → CTA band → **Find us (H-11)** → footer. QA checks the
  map on both / and /contact, desktop and phone.

## Launch pass — SEO, indexing, performance (23/11/2026) — READY TO UPLOAD
- **Sitemap** has honest `<lastmod>` dates: `build_site.lastmod_stamps()` hashes each indexable page
  (asset `?v=` ignored) into `build_cache/lastmod.json` (committed) and moves a date only when that page
  changed. No changefreq/priority (Google ignores them). `verify_seo()` fails the build if a sitemap URL
  is not the page's canonical, is noindex, or an indexable page is missing; thank-you/404 must be noindex.
- **Schema:** LocalBusiness gains `hasMap` + `contactPoint`; the meaningless `priceRange: "KES"` is gone;
  WebSite has `alternateName` (Smartline, Smartline Point Cleaning) for Google's site name. Still no geo,
  openingHours or sameAs until the client gives the pin, hours and profile URLs.
- **Clients title** regained its keyword: "Clients We Have Served in Nairobi | Smartline".
- **Verification switches** `site_content.GSC_VERIFY` / `BING_VERIFY` (None = no tag). Preferred route is a
  Search Console Domain property by DNS TXT — no tag needed.
- **IndexNow:** key `INDEXNOW_KEY` → `site/<key>.txt` (in the upload, not in the Pages preview);
  `python tools/indexnow.py [--send]` pings Bing/Yandex after an upload. Google does not use IndexNow.
- **RUNBOOK §3–4 rewritten** for go-live: search-engine live checks, Search Console (Domain/DNS TXT,
  sitemap, URL inspection), Google Business Profile (categories, service areas = site list, ready
  750-char description, video verification, REAL-07, reviews, sameAs), Bing import + IndexNow, check-ins.
  FAQ rich results are limited to gov/health sites since 2023 — FAQPage stays as valid markup only.
- **Performance fixes found in this pass** (do not undo):
  - Hero blade animated `left` → CLS 1 on desktop. Now `transform: translateX(100cqw)` (`.hx__pin` is a
    size container). Never animate left/top/width for motion.
  - Services rail switched its `.orbs` to `position: fixed` when pinning → full-viewport layout shift
    (CLS 1, showed once responses were compressed). Orbs now live inside `.rail__pin`.
  - Off-screen decoration burned phone CPU (18 SVG streaks animate stroke-dashoffset on the main
    thread + ~70 loops). `main.js` sets `.deco-off` on sections > 300px off screen and CSS pauses their
    animations; the page-change loading bar only runs while the loading screen shows.
  - Phone sheet transition no longer fades text (rise only) — Lighthouse read the dimmed state as a
    contrast failure.
  - `serve_local.py` now gzips text like the live `mod_deflate`, and has a 64-socket queue.
- **Verified 23/11/2026:** verify OK (incl. verify_seo), qa_browser ALL CHECKS PASSED, width sweep
  1920/1280/1024/768/360 × 11 pages clean (no unclipped overflow, no script errors), CLS 0.000 on all
  9 pages while scrolling (desktop + phone). Lighthouse (local, compressed): phone perf 96–97, desktop
  97–100; accessibility, best practices and SEO 100 on all ten runs.

## Social media — launch + December campaign (02/12/2026)
`python make_social.py` now builds **54 images** (46 from v7 + 8 new in `social/00-launch-december/`): website live,
Find us (ICIPE Road, Kasarani + the site's service areas + live-map link), Jamhuri Day (slim Kenyan-flag rule),
festive deep clean, Christmas, Fresh start 2027, and festive + find-us stories. Also:
- **Dated posting plan** `CALENDAR` (Thu 03/12/2026 → Fri 08/01/2027, three posts a week, seasonal) — in
  CAPTIONS.md and the guide; `verify()` fails if a calendar row points at a missing file or a date is not `Day DD/MM/YYYY`.
- Every captioned image gets a **`.txt` caption beside it** (caption + call/WhatsApp line + hashtags) for copy-paste.
- **Client guide** `social/Smartline - Social Media Pack Guide.pdf` (18 pages: cover, how to use, posting plan with
  thumbnails, every post with its caption; emoji stripped in the PDF only) and handover zip
  **`dist/Smartline - Social Media Pack.zip`** (both gitignored — rebuild any time).
- Fixed: the "Why Smartline" caption said "clients **stay**" → "choose"; verify now bans "clients stay", "trusted by",
  "current clients".

## Open
- Client: sign-off on drafted copy (13 services, 20 FAQs, re-clean promise, standards,
  areas, privacy retention) — all listed in `CLIENT-REVIEW.md`. None blocks launch.
- Client supplies when ready: REAL-07 photos (GBP), REAL-03–06, hours, social handles,
  guide prices or none, map pin, GA4 yes/no.
- Deploy: register domain, DirectAdmin + SSL, upload zip, mailboxes incl. website@,
  SPF/DKIM/DMARC, live checks, Search Console, GBP — `RUNBOOK.md` §3–4.
