# Ideas

Status: `idea` · `picked` · `building` · `shipped` · `parked` · `rejected`
Effort: S = an evening · M = a weekend · L = a week

## Active
**shift-rhythm v1.1–v1.5** is ready for review: [PR #1](https://github.com/ShadyKadry/shift-rhythm/pull/1). It adds the sleep check-in and suggestions, calendar roster import, metronome + repertoire, easing before early shifts, device sync via a secret gist with optional passphrase encryption, unwind time per shift type, a read-only TV link, a shareable free-times message, guided stretching, a monthly hours summary, and a copy-ready chatbot question about your sleep. Merging it deploys it.
Ideas 1–6 from round 1 were merged into this one app, because all of them depend on the same shift roster.

### Waiting on you
Everything else is done. These need you (about 20 minutes in total):
- [ ] Merge [PR #1](https://github.com/ShadyKadry/shift-rhythm/pull/1). Checks pass and it merges cleanly. Merging deploys v1.1–v1.5 to the live site.
- [ ] Shift Rhythm → Settings → Shift types: fix the start and end times (currently guesses: 06–14, 14–22, 22–06, weekend 12h 07–19 / 19–07).
- [ ] Sync (optional): create a GitHub token with only the *gist* permission, paste it in Settings → Sync, and set a passphrase. Then try it on a second device. It hasn't been tested against real GitHub yet.
- [ ] Fire TV (optional): sideload the app via Downloader, following the [fire-tv-rhythm README](https://github.com/ShadyKadry/fire-tv-rhythm#install-on-a-fire-tv). Untested on a real device, so tell me if anything is off.
- [ ] Cloud Study: set the exam date once you book it.
- [ ] Roster import: find out how the control-room roster is actually published (.ics link, PDF, Excel, a portal?).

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
| host on the home server | Serve the apps from the home server instead of GitHub Pages | optimization | S | rejected | Worse, not better: over plain HTTP the apps can't install or work offline, a new address starts with empty data and loses Cloud Study's roster link, and it only works at home. Pages is free and works anywhere |
| home-server sync | Replace the gist with a small sync service on the home server | security | M | parked | Real gain is small, because gist sync is already passphrase-encrypted (v1.4). Needs HTTPS for the server (Tailscale Serve) plus Tailscale on the phone and Fire TV. Revisit if you'd rather not create a GitHub token at all |


### Round 2 (2026-12-12), ranked
Ranked by how much they'd actually change your week. **Built tonight:** #1–3 were small and clearly useful, so they're in v1.3. #4 and #5 followed in v1.4. #6–9 were built on request on 2026-12-12: #6–8 as their own apps, #9 as a free, no-API feature in shift-rhythm v1.5.

| # | Name | Pitch | Category | Effort | Status | Honest take |
|---|------|-------|----------|--------|--------|-------------|
| 1 | free-times message | Paste "here's when I'm free" into WhatsApp | social | S | in review (v1.3) | The real social bottleneck is that friends can't see your roster; this fixes that without an app for them |
| 2 | guided stretching | 5/10/15 min routines with a timer, logs to the habit | health | S | in review (v1.3) | A desk routine for night-shift breaks is the useful part |
| 3 | hours this month | Night/Sunday/holiday hours to check the payslip | finance | S | in review (v1.3) | Only *scheduled* hours; real value depends on your contract's surcharge rules |
| 4 | per-shift sleep rules | Different unwind time per shift type | health | M | in review (v1.4) | Worth it once suggestions show one shift type is consistently different. Wait for 3–4 weeks of check-ins |
| 5 | encrypted sync | Passphrase-encrypt the gist (Web Crypto) | security | S–M | in review (v1.4) | Do this **before** you put friends' names in a synced gist. The gist link alone is enough to read it today |
| 6 | reading log | Books, pages, a yearly count; feeds the Reading habit | learning | S | shipped | [reading-log](https://github.com/ShadyKadry/reading-log): log the page you're on; streak, finish estimate, yearly goal. Separate from the Reading habit, which still covers the daily minimum |
| 7 | GCP study tracker | Exam date, topics, spaced reviews on days off | learning | M | shipped | [cloud-study](https://github.com/ShadyKadry/cloud-study): ACE topics, spaced reviews moved to days off using Shift Rhythm's roster, practice scores. Most useful once you book a date |
| 8 | Fire TV app wrapper | Install the TV view as a real Fire TV app | convenience | M | shipped | [fire-tv-rhythm](https://github.com/ShadyKadry/fire-tv-rhythm): sideloaded WebView app. Still mostly a convenience over the browser bookmark |
| 9 | AI sleep coach | Ask an LLM about your sleep log | health | M | in review (v1.5) | Built without an API: copies a question with your sleep stats to paste into any chatbot. Nothing sent by the app, no names |

## Shipped
- **shift-rhythm** (2026-12-12): [live app](https://shadykadry.github.io/shift-rhythm/) · [repo](https://github.com/ShadyKadry/shift-rhythm). Ideas 1–6 merged into one app, because they all depend on the same shift roster.
- **reading-log** (2026-12-12): [live app](https://shadykadry.github.io/reading-log/) · [repo](https://github.com/ShadyKadry/reading-log). Round-2 idea #6.
- **cloud-study** (2026-12-12): [live app](https://shadykadry.github.io/cloud-study/) · [repo](https://github.com/ShadyKadry/cloud-study). Round-2 idea #7. Reads the roster from shift-rhythm (same site, read-only).
- **fire-tv-rhythm** (2026-12-12): [repo](https://github.com/ShadyKadry/fire-tv-rhythm), APK in its releases. Round-2 idea #8.

## Rejected / parked (and why)
| Name | Why |
|------|-----|
| Spanish practice app | Duolingo already covers it; nothing to add |
| GCP flashcards | Anki (free) does spaced repetition better |
| Standalone reading tracker (round 1) | Rejected in round 1 in favour of the Habits screen; built later on request as reading-log (round 2, #6) |
