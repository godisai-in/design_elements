# GoDisai UX flows: learn first + video to chapter

Status: draft for review. Nothing here is built. Facts about current behaviour come from `courses/views.py` and `courses/models.py`; items marked **to confirm** were not checked.

## Goal

A person who watches a video, or finds a chapter through search, reads it with no account. They sign in only when they want to save progress. Once they have finished a few chapters, they see a dated live batch for that topic. Returning learners land on a "Today" page.

## What the portal already does

| Need | Existing behaviour | Gap |
|---|---|---|
| Read without login | A course with `is_common` is readable by anyone. `can_track` stores nothing for unenrolled readers. | Only some courses are common. A non-common free course redirects anonymous readers to sign-in. |
| One free page | `Course.preview_page` exposes one HTML page to non-members. A locked chapter redirects to the course page. | Only one page, not "the first few". |
| Enrol button states | `_course_state` returns enrolled, soon, enrol, login, pro, cohort ("Join the next batch"), invite. | Same logic is not shown inside chapter pages. |
| Batch awareness | `_course_state` already knows `open_cohorts`. | Not used outside the catalogue. |
| Progress | `progress.json` and `progress/` endpoints back "Mark as complete", gated by `can_track`. | Signed-out readers see no prompt to save. |
| Sign-in | `/login/` renders the landing page with `?next=`. Google or verified email. | No in-context prompt. |
| Returning learner | `templates/courses/dashboard.html` exists. Streaks, notes, live calendar and quizzes exist as modules. | **To confirm** what the dashboard shows today. |

## Flow A: learn first

| # | Screen | What the visitor sees | One action | Notes |
|---|---|---|---|---|
| 1 | Home `/` | Two doors: Free courses and Live batches. Next batch with date, seats, price if one exists. | `Open chapter 1` | Replaces today's 16-section page. |
| 2 | Catalogue `/courses/` | Free courses first, each with outcome, hours, level. Live batches below with dated cards only. | Open a course | No "Next batch: To be announced" cards. |
| 3 | Course page `/courses/<slug>/` | Outcome, chapter list, who it's for. | `Start chapter 1` | Button does not say "Enrol" for readable courses. |
| 4 | Chapter `/courses/<slug>/docs/<page>` | The chapter, readable with no login. | Read, run, mark done | Needs the access change below. |
| 5 | Save prompt | After the reader scrolls to the end of chapter 1: "Save your progress. Sign in with Google." | `Sign in to save` | A bar at the end of the chapter, not a modal. Dismissible. |
| 6 | After 3 chapters | A quiet banner: "Want a mentor? Next batch for this topic: 15 Nov, 18 seats left." | `See the batch` | Only if a dated open batch exists for this topic. |

### Access change this needs
Today an anonymous visitor reaches a chapter only if the course is `is_common`, or it is the single `preview_page`.

Options:
1. **Mark every free course `is_common`.** Simple. Everything free is readable by anyone. Progress, quizzes and notes still need an account because `can_track` stays false until enrolled. Recommended.
2. **Allow a list of preview pages.** More control, but new field and migration.

Either way, keep: 404 for unknown or forbidden courses, `no-store` on per-user responses, and no CSRF token in cached anonymous HTML.

## Flow B: video to chapter

| # | Screen | What the visitor sees | One action | Notes |
|---|---|---|---|---|
| 1 | YouTube video | Pinned comment and description: "Notes and code for this video: godisai.in/…" | Tap the link | Link format below. |
| 2 | Chapter page | The matching chapter, not the home page. | Read | Slim header only. No hero, no 10-link nav. |
| 3 | Chapter footer | `Next chapter`, `Whole course`, and the save prompt from Flow A step 5. | `Next chapter` | |
| 4 | Topic banner | Dated open batch for this topic, if one exists. | `See the batch` | Hidden when none. |

### Link format
`/courses/<slug>/docs/<page>?from=yt`

- The `from=yt` value only feeds analytics (GA4 already exists). It must not change access or content.
- Each chapter needs a stable page path. Renaming a chapter breaks old video links, so add a redirect when one is renamed.
- A `Watch the video` link at the top of the chapter points back to YouTube. Where the chapter has a video, store its ID next to the chapter in the course folder. **Mapping format to decide.**

## Flow C: returning learner, "Today"

Shown to signed-in users instead of the marketing home.

| Block | Source in the portal |
|---|---|
| Continue where you left off | `PageProgress` |
| Next live class | `live` module |
| Reading streak | `streaks` module |
| Open doubts, notes | community Q&A, `notes` |
| Batch status (if enrolled) | billing `Cohort`, `Order` |
| Browse | Free courses, Live batches |

**To confirm** how much of this the current dashboard already shows before adding blocks.

## Navigation

- Public: `Free courses · Live batches · நடந்தது என்ன? · About`, plus `Start free`.
- Signed in: `Today · Free courses · Live batches`, plus the profile menu.
- A chapter page is a reading page. It keeps a slim bar: logo, course title, progress, profile. No marketing links.

## Metrics

| Flow step | Measure | Where |
|---|---|---|
| Video to chapter | Clicks with `from=yt` | GA4 |
| Chapter 1 reached | Page views, first-chapter PageVisit | `PageVisit` |
| Save prompt shown, accepted | Counts of prompt views and sign-ins | New event |
| Batch banner clicks | Click and reservation counts | GA4, billing orders |
| Visit to seat | Orders per batch page view | billing |

## Build order

1. Decide access: mark free courses `is_common`, or add preview lists.
2. Chapter page: slim bar, end-of-chapter save prompt, `from=yt` handling.
3. Topic-aware batch banner, using the same open-cohort data as the catalogue.
4. Home: two doors, replacing the 16 sections.
5. Today page for signed-in users.
6. Visual style (notebook skin) applied on top, per `docs/DESIGN.md`.

## Tests to add
- Anonymous reader gets the chapter for a common free course (200) and nothing is recorded.
- Anonymous reader still gets the sign-in redirect or 404 for Pro and invite courses.
- `?from=yt` changes nothing about access or content.
- Batch banner appears only when an open dated cohort exists for the course.
- Banner and prompt markup carry no CSRF token in anonymous cached pages.
- Renamed chapter keeps an old-path redirect.

## Open decisions
1. Option 1 or 2 for free access.
2. Where chapter-to-video IDs live.
3. After how many chapters the batch banner appears (draft: 3).
4. Whether `Today` replaces `/` for signed-in users, or sits at its own address.
5. Is the first live batch ready, with real price, date and seats?
