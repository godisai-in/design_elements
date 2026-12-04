# GoDisai design system

Status: draft for review. Contrast ratios below were computed, not eyeballed.
Not applied to the portal yet: `static/css/base.css` still holds the old navy/blue tokens.

## 1. Brief

- **Who it is for:** Tamil-speaking learners, many on budget phones and slow data, from students to career switchers.
- **What the screen must make them feel or do:** "I know where to start." One promise, one proof, one next step.
- **Offers today:** free courses (open, no login for chapter 1) and paid live batches (dates, seats, price visible).
- **Brand:** GoDisai (Tamil: திசை, "direction"), Tamil-first. Parottasalna stays as a sub-brand ("by Parottasalna", the weekly நடந்தது என்ன? series, the community).
- **Direction:** Notebook. Warm paper, ruled lines, handwritten headlines, stamped buttons.
- **Signature move:** the stamp. Primary actions and status labels look like a rubber stamp slightly rotated (-3deg), on ruled paper.

## 2. Voice

- Friendly, direct, Tamil-first. Say the job and the number.
- Banned words: unlock, elevate, seamless, revolutionize, supercharge, cutting-edge.
- No "Get Started" plus "Learn More" pair. Use specific verbs: "Open chapter 1", "Reserve a seat".
- No invented stats, logos or testimonials. Seats, dates and prices come from the database.
- Sentence case.
- **No emoji, anywhere.** Not in the interface, emails, generated text, course content, data files, code or docs. Use the outline icons (`<span class="gi" data-ico="i-name" aria-hidden="true"></span>`) or plain words. The test `courses/test_no_emoji.py` enforces it; `python manage.py strip_emoji` cleans database text.

## 3. Colour

Names are brand words; hex values come from the rebrand board.

| Token | Hex | Use |
|---|---|---|
| `--ink` | `#17161A` | Text, borders, dark theme background |
| `--cream` | `#F4EEE3` | Page background |
| `--paper` | `#FFFEF9` | Cards, notebook pages |
| `--line` | `#E3EBF7` | Ruled lines (decoration only, never carries meaning) |
| `--signal` | `#F26A1B` | Fills: primary stamp, progress bars, highlights |
| `--go` | `#2E6B3F` | Free, success, main button |
| `--stop` | `#C9302C` | Errors, warnings, Tamil accent text |
| `--pen` | `#2646A8` | Handwritten emphasis, links |
| `--muted` | `#6B675F` | Secondary text |

### Contrast (WCAG AA needs 4.5:1 for text, 3:1 for large text and UI parts)

| Pair | Ratio | Verdict |
|---|---|---|
| ink on cream | 15.6 | Pass |
| ink on paper | 17.83 | Pass |
| ink on signal | 5.88 | Pass |
| cream on go | 5.53 | Pass |
| go on cream | 5.53 | Pass |
| stop on cream | 4.61 | Pass, tight |
| pen on paper | 8.24 | Pass |
| muted on cream | 4.87 | Pass |
| **signal on cream** | **2.65** | **Fails. Never use orange as text on cream.** |

Rules that follow:
- Orange is a fill only, with ink text on it. Never orange text on cream or paper.
- Accent covers about 10% of a screen: the primary stamp, progress, one highlight.
- `--stop` text only at 14px or larger and bold, or for Tamil accent words at 16px or larger.

### Dark theme (chalkboard)

| Token | Hex | Contrast on `--bg` |
|---|---|---|
| `--bg` | `#17161A` | n/a |
| `--surface` | `#1F1E23` | n/a |
| `--text` | `#F4EEE3` | 14.34 on surface |
| `--signal` | `#F26A1B` | 5.4 on surface, fill or text |
| `--go` (on dark) | `#5DBB7A` | 6.98 on surface. `#2E6B3F` fails on dark (2.82) |
| `--stop` (on dark) | `#E8625C` | 4.99 on surface |
| `--muted` (on dark) | `#9A978F` | 6.17 on bg |

Dark mode is not an inverted light mode: raise surfaces with lighter tones, no shadows. Ruled lines drop to about 6% white. Chalk-green board (`#22362B`) is for a hero or banner only, not the whole app.

## 4. Typography

- **Display (headlines, stamps):** Lilita One, Latin only.
- **Handwriting (hero line, section titles, margin notes):** Caveat. Latin only. Use for short lines, never body text or paragraphs.
- **Body and UI:** a neutral sans with a Tamil companion. Tamil text uses Noto Sans Tamil. Never let the browser pick the Tamil fallback.
- **Wordmark:** `GoDisai` plus `திசை`. The Tamil display face is still to choose; test candidates for how they render ligatures at 16px.
- **Mono:** one mono face for dates, seat counts and code.
- **Scale (marketing, ratio about 1.25):** 14 / 16 / 20 / 25 / 31 / 39 / 49 px. App screens use 13 to 16px.
- Body 16px minimum on public pages, line height 1.6 for Latin and 1.75 for Tamil (Tamil needs more). Line length 45 to 75 characters.
- Max two families plus mono. Three weights at most.
- Handwriting font sizes are 24px or larger.

Open item: Caveat has no Tamil glyphs. A Tamil headline beside a Caveat headline will mix scripts. Decide whether headlines are English-handwritten with Tamil in the sans, or find a Tamil handwritten face.

## 5. Layout and space

- 4px grid. Scale: 4, 8, 12, 16, 24, 32, 48, 64, 96.
- Page content max 1200px; text columns 600 to 720px.
- Left-align text. Centre only a short hero line.
- Every public page has exactly one primary action.
- Avoid the template order (hero, three identical cards, logo strip, testimonials, CTA). The homepage has two different-shaped doors: Free courses and Live batches.
- Phone first: at 375px the primary button is visible on the first screen.

## 6. Surfaces and components

- **Radius:** 2px for stamps and buttons, 4px for cards, 0 for table rows. Nested radius equals outer radius minus padding.
- **Borders over shadows:** 1.5px ink borders on cards, no blur shadows. A hard offset (4px) is allowed on one featured card per screen.
- **Ruled-line background:** on hero and chapter pages only. Not behind forms, tables or dense lists. Lines must never reduce text contrast below the table above.
- **Stamp (primary button):** Lilita One, 12 to 14px, ink or white text on signal or go, rotated -3deg on marketing pages only. App screens use the flat button without rotation.
- **Sticker labels:** `FREE FOREVER` (go) and `PAID · LIVE` (signal), top right of a card.
- **Icons:** one outline family, 1.5px stroke, sized to the adjacent text. Never emoji (see the voice rules above).
- **States:** every control has hover, focus-visible (2px ring, 2px offset, ink), active (scale 0.97) and disabled. Touch targets at least 44px.
- **Page states:** empty (with a first action), loading (skeleton shaped like the content), error (what happened and what to do), success.

## 7. The two offers

### Free courses
- Sticker `FREE FOREVER`, `--go`.
- Shows real course names and the count. Button: `Open chapter 1`.
- No login wall for chapter 1.

### Live batches
- Sticker `PAID · LIVE`, `--signal`.
- Batch card order: name, start date, seats left (progress bar), price, button `Reserve a seat`.
- A batch with no date is not listed. No "Next batch: To be announced" cards.
- Price, dates and seats come from the billing models (plan, cohort, order). Do not hard-code them in templates.

### Navigation
- Free courses · Live batches · நடந்தது என்ன? · About, plus one `Start free` button.
- Signed-in menu keeps profile, notes and dashboard.

## 8. Motion

- Explain change, do not decorate. 150 to 250ms for UI, 300 to 500ms for large surfaces.
- Ease-out on enter, for example `cubic-bezier(0.23, 1, 0.32, 1)`. Never ease-in for UI.
- Animate `transform` and `opacity` only. Never `transition: all`.
- One signature motion per page: the stamp press on the primary button (scale down, then settle).
- Honour `prefers-reduced-motion`.

## 9. Rules from the Taste review

These are condensed from the taste kit and fit this project:
- Tinted neutrals plus one accent. No purple-to-blue gradients, no gradient-filled headline text.
- No pure `#000` on `#fff`.
- Hierarchy from size and weight, not colour.
- Proximity: space inside a group is at most half the space between groups.
- Icons: one family. Real content only.

## 10. Implementation notes for this repo

- Colours live as CSS variables at the top of `static/css/base.css`. Replace the navy/blue values there first.
- Keep HTML, CSS and JS in separate files. New tokens go in one CSS file; page CSS files only use the tokens.
- Dark mode already exists in `base.css`. Map the dark table above onto it.
- Brand name, domain and tagline go into one setting (today `SITE_URL` still points at `learn.parottasalna.com`), and templates read from it.
- Add a small test that fails if a page template hard-codes a hex colour outside the token file.

## 11. Open decisions

1. Tamil display face for the wordmark and Tamil headlines.
2. Whether the hero is Caveat (English handwriting) or Lilita One (bold, no handwriting).
3. Stamp rotation on marketing pages: keep, or drop for a calmer feel.
4. Whether certificates and thumbnails use the same notebook skin or the poster style (style G from the earlier options).
5. Real price, first batch date and seat count for the first live-batch card.
