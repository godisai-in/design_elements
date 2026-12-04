# AGENTS.md: GoDisai design, templates and structure

Instructions for any coding agent that touches the portal's look, templates, CSS or JavaScript. It sits beside `CLAUDE.md`
(the maintainer's hard rules) and `.claude/skills/portal-frontend/SKILL.md` (the module skill). Read those first; this file
adds the design system and the file structure in one place.

## 0. Source of truth

The live code wins over prose. In order of authority:

1. `static/css/base.css` (tokens at the top of the file), `static/css/buttons.css`, `static/css/app.css`
2. `templates/base.html`, `templates/app_base.html`, `templates/partials/`
3. `courses/branding.py` (names, taglines, links, SEO strings)
4. `docs/DESIGN.md`

`docs/DESIGN.md` is stale: it describes a "Notebook" direction (cream paper, orange stamp, Lilita One, Caveat) that was
never applied. The shipped system is flat blue and white with ink outlines and hard offset shadows. Take the voice,
motion, spacing and accessibility rules from `docs/DESIGN.md`; ignore its colour and font tables. If you change the
design, update that file in the same change.

## 1. Hard rules (never break)

- **No emoji anywhere**: templates, CSS, JS, emails, generated text, course content, tests, comments, docs. Use
  `<span class="gi" data-ico="i-name" aria-hidden="true"></span>` or plain words. Yes/No instead of tick/cross glyphs in tables.
  Check marks U+2713 and U+2717, arrows and card suits are allowed. `courses/test_no_emoji.py` fails the suite otherwise.
- **HTML, CSS and JS live in separate files.** No `<style>` blocks, no large inline scripts, no `style="..."` attributes
  (use the helper classes in `base.css`: `.m0 .mt0 .mt-1 .mb-1 .jc-center` and so on). Pass data to scripts with
  `json_script`. Known debt: `templates/landing/home.html` still has a `<style>` block, and about 100 inline `style=`
  attributes remain. Do not add more; remove them when you touch the file.
- **Flat colour only. No gradients** (including gradient text). `--bg-grad` is deliberately a no-op.
- **Do not run `git commit` or `git push`.** Leave changes uncommitted.
- **Never hard-code brand names, taglines or links.** Read `{{ brand.NAME }}`, `{{ brand.NAME_GO }}`,
  `{{ brand.NAME_TA_DISAI }}`, `{{ brand.SEO_TITLE }}` and so on from `courses/branding.py`. `PRODUCT` must match the
  Google sign-in consent screen exactly.
- **Never hard-code prices, dates or seat counts.** They come from the billing models.
- **No hex colours in page CSS.** Use the tokens from `:root` in `base.css`. (The existing files have some literals;
  do not copy them.)
- Auto-escaping stays on. Use `|safe` only for output that was sanitised on the server.
- Cached public pages carry no CSRF token; load forms that need one after the page.

## 2. Brand

- Product: **GoDisai**. Wordmark: English `GO` then Tamil `திசை` (rendered by `partials/header.html` as
  `{{ brand.NAME_GO }} <b lang="ta">{{ brand.NAME_TA_DISAI }}</b>`, the Tamil part in `--accent`). Under it, the small
  uppercase `GoDisai` line.
- **Parottasalna** is the community sub-brand ("by Parottasalna", the weekly series, the YouTube channel). Never
  present it as the product name.
- Assets: `static/brand/` (favicons, logos, OG image), `static/brand/kit/` (mark, wordmark, icon, social, svg),
  `static/brand/logos/` (technology logos for course art). The brand kit source is `design/brand-kit/`
  (`kit.html`, `kit.css`, `render.py`). Use `{% include "partials/logo.html" with size=38 %}` for the mark.
- Tamil text: mark `lang="ta"` and add the `.ta` class so it uses Noto Sans Tamil. Never let the browser choose the Tamil
  fallback. Tamil needs more line height than Latin (about 1.75 vs 1.6).

## 3. Design tokens (`:root` in `static/css/base.css`)

| Token | Value | Use |
|---|---|---|
| `--bg`, `--card` | `#ffffff` | Page and card surface |
| `--fg` | `#0d1626` | Text, ink borders, hard shadows |
| `--muted` | `#596475` | Secondary text |
| `--line` | `#d5dfeb` | Hairlines and dividers |
| `--accent` | `#0056d2` | The GoDisai blue: primary buttons, links, active states |
| `--accent-strong` | `#0048b0` | Hover of blue fills |
| `--accent-soft` | `#f0f6ff` | Hover and selected backgrounds |
| `--accent-fg` | `#ffffff` | Text on `--accent` |
| `--hero-1/2/3` | `#0b2654` / `#0b2654` / `#0056d2` | Flat hero blocks (still flat, no gradient) |
| `--ok`, `--ok-soft` | `#15803d`, `#e6f6ec` | Success, free |
| `--warn`, `--warn-soft` | `#9a4a07`, `#fbebd3` | Warning, solutions |
| `--stop` | `#c0392b` | Errors, unread badges |
| `--pen` | `#0056d2` | Emphasis |
| `--shadow`, `--shadow-hover` | soft 1px and 4px drop | Cards only |
| `--display` | Baloo Thambi 2, Noto Sans Tamil, Inter | Headings, buttons, wordmark |

Rules:

- Light theme only (`color-scheme: light`). Do not add a dark theme without a design decision.
- Accent is about 10% of a screen: the primary action, active nav item, one highlight. Never decorate with it.
- Body text on white must keep at least 4.5:1 contrast; large text and UI parts at least 3:1.
- Add a new colour as a token in `base.css` first, then use it by name. Do not sprinkle new hex values.
- `::selection` is deliberately transparent with accent-coloured text: selected words turn blue, no block behind them.
- The cursor is a compass on the landing page only (`body.page-home`). Elsewhere the normal cursor.

## 4. Typography

- Headings, buttons, wordmark: `var(--display)` (Baloo Thambi 2, weights 600 to 800).
- Body and UI: Inter 16px, line height 1.6. Tamil: Noto Sans Tamil.
- Fonts load once, in `templates/base.html` (Google Fonts: Baloo Thambi 2, Inter, Noto Sans Tamil). Do not add families.
- Max two families plus the Tamil companion. Sentence case. Body at least 16px on public pages (app screens 13 to 16px).
- Line length 45 to 75 characters for reading text.

## 5. Components

| Component | Classes | Notes |
|---|---|---|
| Primary button | `.gd-btn` (blue), `.gd-btn.light` (white), `.gd-btn.big` | The brand button: 2px ink border, 12px radius, 4px hard offset shadow, presses down on hover (`translate(2px,2px)`) and active. The compass glyph comes from `{% include "partials/_gd_ico.html" %}`; the needle turns 45deg on hover. |
| Site buttons | `.btn`, `.btn.ghost`, `.btn.sm`, `.btn.block`, `.btn-outline`, `.btn-danger` | `buttons.css` loads last (see `base.html`) and restyles every older per-page button class to the same look. Add new buttons to this file, not to a page stylesheet. |
| Link-buttons | `.help-btn(.primary)`, `.dash-link`, `.hint-btn` | Same pair: blue primary plus white secondary. |
| Card | `.card` | White, 1px `--line` border, 16px radius, `--shadow`. Featured items may use the 2px ink border plus hard shadow, at most one per screen. |
| Message | `.msg` | Accent-soft notice. |
| Icon badge | `.icon-badge`, `.icon-badge.warn` | 56px rounded square. |
| Inline icon | `.gi` with `data-ico="i-name"` | Outline icons masked from the text colour, 1.8 stroke. The set (`i-home`, `i-courses`, `i-blog`, `i-series`, `i-prep`, `i-design`, `i-challenge`, `i-stories`, `i-db`, `i-jobs`, `i-resume`, `i-qna`, `i-plans`, `i-user`, `i-calendar`, `i-admin`, `i-signout`, `i-lock`, `i-check`, `i-x`, `i-flame`, `i-pin`, `i-clock`, `i-print`, `i-globe`, `i-cap`, `i-link`, `i-mic`, `i-refresh`, `i-shuffle`, `i-upload`, `i-chart`, `i-flask`, `i-bell`, `i-bulb`, `i-snow`) lives in `base.css`. Add a new icon there as a 24px viewBox outline path; never use an emoji or a second icon family. |
| Header pill | `.pill-link`, `.pill-link.solid` | Top bar actions. |
| Account menu | `details.acct` | A `<details>` dropdown that works without JS; `menu.js` only adds closing. |
| Tamil text | `.ta` plus `lang="ta"` | |
| Hidden label | `.sr-only` | Every input needs a label, visible or `sr-only`. |

States: every interactive element needs hover, `:focus-visible` (visible ring, outline offset), active and disabled.
Touch targets at least 44px on phones. Page states: empty (with a first action), loading, error (what happened and what
to do), success.

Shape: radii 10 to 12px on buttons and inputs, 16 to 18px on cards, 999px on pills and badges. Borders over blur shadows;
the only shadows are the soft card shadow and the hard offset on buttons and one featured card.

Motion: 120 to 250ms, transform and opacity only, never `transition: all`, ease-out. Wrap any animation in a
`@media (prefers-reduced-motion: reduce)` override (see the end of `buttons.css`).

## 6. Voice and copy

- Friendly, direct, Tamil-first. Say the job and the number.
- Banned words: unlock, elevate, seamless, revolutionize, supercharge, cutting-edge.
- Specific verbs on buttons ("Open chapter 1", "Reserve a seat"). No "Get Started" plus "Learn More" pair.
- No invented stats, logos, testimonials or lorem ipsum. Real names and counts from the database.
- A batch with no date is not listed; no "To be announced" cards.
- Every public page has one primary action. At 375px the primary action is on the first screen.

## 7. Template structure

```
templates/
  base.html            the shell: SEO blocks, fonts, base.css, help.css, buttons.css, header, footer, analytics
  app_base.html        extends base.html; signed-in pages get the sidebar shell (app.css)
  _help_box.html       the chapter help box
  404.html 500.html    error pages (errors.css)
  partials/            header.html, logo.html, nav_links.html, _app_nav.html, _gd_ico.html, _marquee.html, og_meta.html
  landing/             the home page and its sections (_crack, _dashboard_preview, _open_courses, _resume, _reviews, ...)
  <app>/               one folder per Django app: courses, billing, quizzes, assessments, arena, polls, live,
                       prep, sysdesign, blog, books, community, notes, panel, profiles, spaces, ...
  account/ allauth/ socialaccount/ admin/   sign-in and admin overrides
  sitemap.xml
```

`base.html` blocks you can fill:

| Block | Purpose |
|---|---|
| `title`, `meta_description`, `canonical`, `robots`, `og_title`, `og_description`, `og_url`, `og_image`, `og_type`, `twitter_image`, `seo` | SEO. Default `robots` is `noindex, follow`; public pages that should rank set `index, follow`. |
| `extra_head` | The page's own `<link rel="stylesheet">`. |
| `body_attrs`, `main_attrs` | Attributes on `<body>` and `<main>` (for example `class="page-home"`). |
| `content` | The page body. |
| `extra_js` | The page's own `<script defer src=...>`. |

`app_base.html` replaces `extra_head` with `page_head` and `content` with `app_content`. Signed-out visitors see the page
without the sidebar, so pages built on it must work both ways.

Conventions:

- Start every template with `{% extends "base.html" %}` (or `app_base.html`) and `{% load static %}`.
- Partials are prefixed with an underscore (`_course_card.html`) and live in the app's folder when only that app uses
  them; `templates/partials/` is for what several apps share.
- One `<h1>` per page. Headings in order. Landmarks: `<header>`, `<nav aria-label>`, `<main>`, `<section aria-labelledby>`.
- Images need `alt` text (empty `alt=""` when decorative); icons next to text get `aria-hidden="true"`.
- Use `{% url %}` names, never hard-coded paths. Use `{% static %}` for assets.

## 8. CSS and JS structure

```
static/css/   base.css       tokens, shell, header, footer, icons, .gd-btn, .card, helpers (loaded on every page)
              buttons.css    the one button style (loaded after page CSS so it wins)
              help.css       chapter help box (loaded on every page)
              app.css        signed-in sidebar shell (loaded by app_base.html)
              <area>.css     one file per page area: catalog.css, quiz-take.css, pricing.css, program.css, ...
static/js/    menu.js        account menu close behaviour (every page)
              analytics.js, posthog.js   loaded only when the key is configured
              <feature>.js   one file per feature: assessment-timer.js, pricing.js, quiz-hints.js, ...
static/brand/ static/landing/ static/services/ static/notifications/ static/drawdb/
```

- Name by area and feature, matching what is there (`quiz-take.css`, `assessment-timer.js`). Reuse an existing
  file when the page belongs to an existing area; create a new one only for a new area.
- Page CSS uses tokens and the shared components; it does not redefine buttons, cards or colours.
- A page stylesheet is linked from `{% block extra_head %}`; a script from `{% block extra_js %}` with `defer`.
- Mobile first. Nothing wider than the viewport (`html { overflow-x: clip }` is a backstop, not a fix). Test at 375px
  and 1440px. Main content max 1400px (`main`), reading columns 600 to 720px.
- Spacing on a 4px grid (0.25rem steps). More space between groups than inside them.
- JS: no framework and no build step. Small files, `defer`, progressive enhancement (the page works without it where
  possible, as the account menu does). Keep logic on the server; scripts call JSON endpoints and are tested through
  the endpoint in Python.
- WhiteNoise serves static files; `collectstatic` runs in the image build. A template that references an asset needs the
  asset to exist.

## 9. Adding a page (checklist)

1. Pick the base: `base.html` for public pages, `app_base.html` for signed-in tools.
2. Create `templates/<app>/<page>.html`; fill the SEO blocks; set `robots` deliberately.
3. Create or extend `static/css/<area>.css`; use tokens and shared components only.
4. If it needs behaviour, add `static/js/<feature>.js` and the JSON endpoint it calls; test the endpoint.
5. Use `.gd-btn` or `.btn` for actions, `.card` for panels, `.gi` icons for symbols. One primary action.
6. Brand strings from `brand.*`, money and dates from the models.
7. Add view tests: key text, the form, the asset link, hostile input escaped, access matrix (see `portal-testing`).
8. Check at 375px and 1440px in the preview server named `django` (port 8001); read the console for 404s and errors.
9. Run the suite, then report what you ran and what you did not. Do not commit.

## 10. Verification

```bash
.venv/bin/python manage.py test courses.test_no_emoji    # emoji guard
.venv/bin/python manage.py test                          # full suite, must stay green
```

Done means: tests pass (including a new test for each behaviour you changed), no emoji, no new inline `<style>` or
`style=` attributes, no new hex literals outside `base.css`, no gradients, focus states present, and the page checked at
phone width.

## 11. Known gaps (do not work around silently; tell the maintainer)

- `docs/DESIGN.md` describes a different, unapplied direction (Notebook). Decide whether to rewrite it to match the
  shipped blue system.
- Older per-page button classes (`.rv-btn`, `.pf-btn`, `.pl-btn`, `.panel-btn`, `.dash-btn`) are restyled by
  `buttons.css` rather than migrated to `.gd-btn` or `.btn`. Prefer the two canonical classes for new work.
- Inline `<style>` in `templates/landing/home.html` and about 100 inline `style=` attributes.
- No test yet fails on hard-coded hex colours outside the token file.
- Light theme only; no dark theme.
