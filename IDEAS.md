# Ideas

Status: `idea` · `picked` · `building` · `shipped` · `parked` · `rejected`
Effort: S = an evening · M = a weekend · L = a week

## Active
**shift-rhythm v1.1–v1.4** is ready for review: [PR #1](https://github.com/ShadyKadry/shift-rhythm/pull/1). It adds the sleep check-in and suggestions, calendar roster import, metronome + repertoire, easing before early shifts, device sync via a secret gist with optional passphrase encryption, unwind time per shift type, a read-only TV link, a shareable free-times message, guided stretching, and a monthly hours summary. Merging it deploys it.
Ideas 1–6 from round 1 were merged into this one app, because all of them depend on the same shift roster.

| # | Original idea | Became | Status |
|---|---------------|--------|--------|
| 1 | shift-rhythm: sleep plan from the roster | Today + Roster screens | shipped |
| 2 | shift-habits: targets per shift type | Habits screen | shipped |
| 3 | friend-radar: who's overdue + free windows | People screen | shipped |
| 4 | goal-compass: goals + weekly review | Goals screen | shipped |
| 5 | fret-log: guitar practice | Guitar habit + metronome that logs practice + repertoire (v1.1) | in review |
| 6 | firestick-board: TV dashboard | TV view + read-only synced TV link (v1.2) | in review |

## Backlog
| Name | Pitch | Category | Effort | Status | Notes |
|------|-------|----------|--------|--------|-------|
| shift-rhythm sync | Share data between phone, tablet and Fire TV via a secret GitHub Gist | optimization | M | in review | Built in v1.2. Needs your token to test for real |
| roster import | Read the roster from an .ics file | optimization | S–M | in review | Built in v1.1. Still unknown: how the Leitstand roster is actually published |
| sleep check-in | One tap each morning: how did you sleep? | health | S | in review | Built in v1.1, with stats per shift type |
| auto-tune sleep rules | Use check-in data to suggest settings (e.g. longer unwind after Lates) | health | S | in review | Built in v1.2 as suggestions with an Apply button, never automatic |
| wind-down notifications | Real push reminders without the calendar | health | M | parked | Android PWAs can't schedule local notifications reliably; the calendar export's alarms cover it |


### Round 2 (2026-12-12), ranked
Ranked by how much they'd actually change your week. **Built tonight:** #1–3 were small and clearly useful, so they're in v1.3. #4 and #5 followed in v1.4. #6 onward wait for real use: each only makes sense once you've lived with the app for a few weeks.

| # | Name | Pitch | Category | Effort | Status | Honest take |
|---|------|-------|----------|--------|--------|-------------|
| 1 | free-times message | Paste "here's when I'm free" into WhatsApp | social | S | in review (v1.3) | The real social bottleneck is that friends can't see your roster; this fixes that without an app for them |
| 2 | guided stretching | 5/10/15 min routines with a timer, logs to the habit | health | S | in review (v1.3) | A desk routine for night-shift breaks is the useful part |
| 3 | hours this month | Night/Sunday/holiday hours to check the payslip | finance | S | in review (v1.3) | Only *scheduled* hours; real value depends on your contract's surcharge rules |
| 4 | per-shift sleep rules | Different unwind time per shift type | health | M | in review (v1.4) | Worth it once suggestions show one shift type is consistently different. Wait for 3–4 weeks of check-ins |
| 5 | encrypted sync | Passphrase-encrypt the gist (Web Crypto) | security | S–M | in review (v1.4) | Do this **before** you put friends' names in a synced gist. The gist link alone is enough to read it today |
| 6 | reading log | Books, pages, a yearly count; feeds the Reading habit | learning | S | idea | Only if the habit's page count isn't enough. Rejected as a standalone app in round 1 |
| 7 | GCP study tracker | Exam date, topics, spaced reviews on days off | learning | M | idea | Only if you're actually booking a certification. Otherwise Google's own skill paths do it better |
| 8 | Fire TV app wrapper | Install the TV view as a real Fire TV app | convenience | M | idea | **Gimmick for now:** the browser bookmark of the TV link does 95% of it |
| 9 | AI sleep coach | Ask an LLM about your sleep log | health | M | rejected | Needs a paid API and sends health data out. The rule-based suggestions are more predictable |

## Shipped
- **shift-rhythm** (2026-12-12): [live app](https://shadykadry.github.io/shift-rhythm/) · [repo](https://github.com/ShadyKadry/shift-rhythm). Ideas 1–6 merged into one app, because they all depend on the same shift roster.

## Rejected / parked (and why)
| Name | Why |
|------|-----|
| Spanish practice app | Duolingo already covers it; nothing to add |
| GCP flashcards | Anki (free) does spaced repetition better |
| Standalone reading tracker | StoryGraph/Goodreads cover tracking. The real problem was consistency, which the Habits screen handles |
