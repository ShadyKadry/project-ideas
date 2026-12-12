# Ideas

Status: `idea` · `picked` · `building` · `shipped` · `parked` · `rejected`
Effort: S = an evening · M = a weekend · L = a week

## Active
**shift-rhythm v1.1** is ready for review: [PR #1](https://github.com/ShadyKadry/shift-rhythm/pull/1) adds the sleep check-in, calendar roster import, metronome + repertoire, and eases bedtime earlier before early shifts. Merging it deploys it.
Ideas 1–6 from round 1 were merged into this one app, because all of them depend on the same shift roster.

| # | Original idea | Became | Status |
|---|---------------|--------|--------|
| 1 | shift-rhythm: sleep plan from the roster | Today + Roster screens | shipped |
| 2 | shift-habits: targets per shift type | Habits screen | shipped |
| 3 | friend-radar: who's overdue + free windows | People screen | shipped |
| 4 | goal-compass: goals + weekly review | Goals screen | shipped |
| 5 | fret-log: guitar practice | Guitar habit + metronome that logs practice + repertoire (v1.1) | in review |
| 6 | firestick-board: TV dashboard | TV view (`#/tv`); needs device sync to be truly useful | partial |

## Backlog
| Name | Pitch | Category | Effort | Status | Notes |
|------|-------|----------|--------|--------|-------|
| shift-rhythm sync | Share data between phone, tablet and Fire TV via a private GitHub Gist | optimization | M | idea | Makes the TV view genuinely useful |
| roster import | Read the roster from an .ics file | optimization | S–M | in review | Built in v1.1. Still unknown: how the Leitstand roster is actually published |
| sleep check-in | One tap each morning: how did you sleep? | health | S | in review | Built in v1.1, with stats per shift type |
| auto-tune sleep rules | Use check-in data to suggest settings (e.g. longer unwind after Lates) | health | S | idea | Needs ~2 weeks of real check-ins first |
| wind-down notifications | Real push reminders without the calendar | health | M | parked | Android PWAs can't schedule local notifications reliably; the calendar export's alarms cover it |

## Shipped
- **shift-rhythm** (2026-12-12): [live app](https://shadykadry.github.io/shift-rhythm/) · [repo](https://github.com/ShadyKadry/shift-rhythm). Ideas 1–6 merged into one app, because they all depend on the same shift roster.

## Rejected / parked (and why)
| Name | Why |
|------|-----|
| Spanish practice app | Duolingo already covers it; nothing to add |
| GCP flashcards | Anki (free) does spaced repetition better |
| Standalone reading tracker | StoryGraph/Goodreads cover tracking. The real problem was consistency, which the Habits screen handles |
