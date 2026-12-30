# Ideas

Status: `idea` · `picked` · `building` · `shipped` · `parked` · `rejected`
Effort: S = an evening · M = a weekend · L = a week

## Where things stand (2026-12-30)
- **Live versions:** Home 1.11.0, Shift Rhythm 1.14.0, Workout Log 1.5.0, Reading Log 1.5.0, Exam Study 1.6.0.
- **Opens at once, updates itself** (all five apps): the apps start from the files on the device, so a weak signal no longer holds them up. New versions download in the background.
- **Two devices, nothing lost** (all five apps): if you change things on the phone and the laptop at the same time, sync now combines both instead of keeping only the newest copy.
- **Passphrase and token** (Shift Rhythm → Settings → Sync): show or copy your passphrase, change it for every app at once, and replace an expired GitHub token safely. Every app warns you when sync stops working.
- **Easier to read and tap** (all five apps): stronger colours in the light theme, bigger buttons on the phone, and a warning if the browser is out of storage.
- **Home v1.9** (2026-12-24): fill in missed check-ins for the last 7 days with one tap, and reminders that notice when the streak broke and can still be saved.
- **Safer sync** (2026-12-23, all five apps): a device that joins sync takes the synced copy first, so it can't overwrite your history.
- **Round 4 is done** (2026-12-20): weekly review and year in review with a copy-ready AI question (Home 1.8), trainer review (Workout Log 1.3), Spanish and guitar habits (Shift Rhythm 1.11), next week's free time as a notification to yourself.
- **[Workout Log](https://shadykadry.github.io/workout-log/) v1.2** (new, 2026-12-20): Strong/Hevy-style logging (set rows with last time's numbers, rest timer, records), imports the workout journal from your notes app (.docx or pasted text) and copies each workout back as text for the same note. Week plan around your shifts, a lighter restart after a break, a quick version, pain-aware swaps, and a nudge for legs and rehab. Export for AI. The journal itself stays on your devices, never in a repo.
- **Round 3 is done** (2026-12-20): work ledger (Shift Rhythm 1.10), Urlaub balance and off switches for tips (1.9), mock exams from your own questions (Exam Study 1.4), add a book by ISBN (Reading Log 1.3), Daylio import and mood by shift type (Home 1.7). Home 1.6 added “Everything, for AI” and a workout goal on suitable days.
- Left on purpose: Samsung Health import (needs one of your exports to build against) and shift handover notes (check your employer's rules first).

### Earlier (2026-12-19)
- **Daily loop in every app** (2026-12-19): Reading Log v1.2 (10 pages a day, freezes, reading timer), Exam Study v1.3 (15 cards a day, study streak), Home v1.4 (all streaks side by side; the reminder says what is still open).
- **Home v1.3: Daily** (2026-12-19): ten-second mood check-in, 🔥 streak with freezes, goals across the apps, mood grid, “what makes a good day”, and phone reminders sent by the home server around your shift ([server/](https://github.com/ShadyKadry/shadykadry.github.io/tree/main/server)).

- **[Home](https://shadykadry.github.io/)** (new, v1.0) is the front door: today’s shift, alarm and leave time, to-dos, habits, study, reading and people on one page, plus a to-do list that knows your roster. One icon on the phone.
- **shift-rhythm v1.8.1** is live with your real roster: F/S/Na, T and Ts (home office), LT/NL, U and a 45-minute commute. It syncs between devices through a secret, passphrase-encrypted gist, and your shifts appear in Google Calendar in Berlin time.
- **Exam Study v1.2** covers ITIL Foundation (Version 5) and the Google Cloud ACE, now with 88 ITIL key-term flashcards.
- **Sync is central:** Exam Study, Reading Log and Home sync through Shift Rhythm’s encrypted gist, each in its own file. Nothing to set up per app.
- **Home server** downloads every app’s synced file every day and keeps it in the nightly versioned backup on the 3.6 TB disk. We decided backups are enough: no server-side sync.

### Waiting on you
- [ ] **Passphrase:** Shift Rhythm → Settings → Sync → Show my passphrase, then save it in a password manager. Without it, the synced data and the backups can't be opened.
- [ ] **Laptop:** connect Firefox to sync: Shift Rhythm → Settings → Sync, with your token and the same passphrase as on the phone. Then open each app once.
- [ ] **Exam Study:** open it once on the phone so it joins the sync, and set the exam date once it's booked.
- [ ] Fire TV (optional): sideload the app via Downloader, following the [fire-tv-rhythm README](https://github.com/ShadyKadry/fire-tv-rhythm#install-on-a-fire-tv).

## Next up: round 3 (2026-12-13), ranked
Each idea is a GitHub issue with the details and a "done when". Ranked by what you'd actually use: work and the ITIL exam first, then nice-to-haves.

| # | Idea | Where | Effort | Honest take |
|---|------|-------|--------|-------------|
| 1 | ~~Exam Study sync + home-server backup~~ **shipped v1.2** | [cloud-study#2](https://github.com/ShadyKadry/cloud-study/issues/2) | M | Done: syncs through Shift Rhythm’s gist, backed up nightly |
| 2 | ~~ITIL 5 key-terms flashcards~~ **shipped v1.2** | [cloud-study#3](https://github.com/ShadyKadry/cloud-study/issues/3) | S–M | Done: 88 cards, Leitner boxes on days off, add your own |
| 3 | ~~Work ledger: actual hours, overtime, Springer call-ins~~ **shipped Shift Rhythm 1.10** | [shift-rhythm#7](https://github.com/ShadyKadry/shift-rhythm/issues/7) | M | The most useful work feature: nothing tracks overtime or call-ins today, and it makes the payslip check use real hours |
| 4 | ~~One home page for all apps~~ **shipped as [Home](https://shadykadry.github.io/) v1.0**, with to-dos (your request) | [project-ideas#1](https://github.com/ShadyKadry/project-ideas/issues/1) | M | Done: repo [shadykadry.github.io](https://github.com/ShadyKadry/shadykadry.github.io) |
| 5 | ~~Caffeine cut-off + light tips~~ **already in the planner; 1.9 adds the off switches** | [shift-rhythm#9](https://github.com/ShadyKadry/shift-rhythm/issues/9) | S | Small, and targets your main pain point (falling asleep) |
| 6 | ~~Mock exam with your own questions~~ **shipped Exam Study 1.4** | [cloud-study#4](https://github.com/ShadyKadry/cloud-study/issues/4) | M | Worth it closer to the exam date. No official questions (copyright) |
| 7 | Samsung Health sleep import | [shift-rhythm#8](https://github.com/ShadyKadry/shift-rhythm/issues/8) | M | Removes the manual check-in, but it's a file import, not live. Only worth it if you skip check-ins |
| 8 | ~~Leave balance~~ **shipped Shift Rhythm 1.9** | [shift-rhythm#10](https://github.com/ShadyKadry/shift-rhythm/issues/10) | S | Your 2027 leave is already planned in the roster, so this is mainly a check |
| 9 | ~~Reading log sync + backup~~ **shipped v1.1** | [reading-log#1](https://github.com/ShadyKadry/reading-log/issues/1) | S | Done |
| 10 | ~~Add books by ISBN~~ **shipped Reading Log 1.3** (Open Library, free) | [reading-log#2](https://github.com/ShadyKadry/reading-log/issues/2) | S | Saves typing, nothing more |
| 11 | ✅ Shipped as **Home → Daily** (2026-12-19), plus Daylio import and mood by shift type in Home 1.7 (2026-12-20) | [project-ideas#2](https://github.com/ShadyKadry/project-ideas/issues/2) | S–M | Only meaningful after months of Daylio data |
| 12 | Shift handover notes | [project-ideas#3](https://github.com/ShadyKadry/project-ideas/issues/3) | S | Check your employer's rules first: work details don't belong in a personal app. Lowest priority |

## Round 1 (2026-12-12)
**shift-rhythm v1.1–v1.5** shipped 2026-12-13 ([PR #1](https://github.com/ShadyKadry/shift-rhythm/pull/1)). It added the sleep check-in and suggestions, calendar roster import, metronome + repertoire, easing before early shifts, device sync via a secret gist with optional passphrase encryption, unwind time per shift type, a read-only TV link, a shareable free-times message, guided stretching, a monthly hours summary, and a copy-ready chatbot question about your sleep. v1.6–v1.8.1 added the Excel roster paste and your real shift types, per-shift commute, finding the sync gist automatically, and the Google Calendar feed.
Ideas 1–6 from round 1 were merged into this one app, because all of them depend on the same shift roster.

| # | Original idea | Became | Status |
|---|---------------|--------|--------|
| 1 | shift-rhythm: sleep plan from the roster | Today + Roster screens | shipped |
| 2 | shift-habits: targets per shift type | Habits screen | shipped |
| 3 | friend-radar: who's overdue + free windows | People screen | shipped |
| 4 | goal-compass: goals + weekly review | Goals screen | shipped |
| 5 | fret-log: guitar practice | Guitar habit + metronome that logs practice + repertoire (v1.1) | shipped |
| 6 | firestick-board: TV dashboard | TV view + read-only synced TV link (v1.2) | shipped |

## Backlog
| Name | Pitch | Category | Effort | Status | Notes |
|------|-------|----------|--------|--------|-------|
| shift-rhythm sync | Share data between phone, tablet and Fire TV via a secret GitHub Gist | optimization | M | shipped | Built in v1.2. Needs your token to test for real |
| roster import | Read the roster from an .ics file, or paste the Excel row | optimization | S–M | shipped | .ics in v1.1. The roster is an Excel row per year, so v1.6 adds pasting that row |
| sleep check-in | One tap each morning: how did you sleep? | health | S | shipped | Built in v1.1, with stats per shift type |
| auto-tune sleep rules | Use check-in data to suggest settings (e.g. longer unwind after Lates) | health | S | shipped | Built in v1.2 as suggestions with an Apply button, never automatic |
| wind-down notifications | Real push reminders without the calendar | health | M | parked | Android PWAs can't schedule local notifications reliably; the calendar export's alarms cover it |
| host on the home server | Serve the apps from the home server instead of GitHub Pages | optimization | S | rejected | Worse, not better: over plain HTTP the apps can't install or work offline, a new address starts with empty data and loses Cloud Study's roster link, and it only works at home. Pages is free and works anywhere |
| home-server sync | Replace the gist with a small sync service on the home server | security | M | parked | Decided 2026-12-13: backups are enough. It would need HTTPS on the server (Tailscale Serve) and Tailscale on every device |
| home-server backup | Server downloads the synced data daily and keeps it in its nightly versioned backup | security | S | shipped | 2026-12-13. Data stays passphrase-encrypted. Other apps join once they sync (round 3 #1, #9) |
| Google Calendar feed | Shifts in Google Calendar, kept up to date | convenience | S–M | shipped | v1.8 / v1.8.1. Calendar file in the sync gist, in Berlin time |


### Round 2 (2026-12-12), ranked
Ranked by how much they'd actually change your week. **Built tonight:** #1–3 were small and clearly useful, so they're in v1.3. #4 and #5 followed in v1.4. #6–9 were built on request on 2026-12-12: #6–8 as their own apps, #9 as a free, no-API feature in shift-rhythm v1.5.

| # | Name | Pitch | Category | Effort | Status | Honest take |
|---|------|-------|----------|--------|--------|-------------|
| 1 | free-times message | Paste "here's when I'm free" into WhatsApp | social | S | shipped | The real social bottleneck is that friends can't see your roster; this fixes that without an app for them |
| 2 | guided stretching | 5/10/15 min routines with a timer, logs to the habit | health | S | shipped | A desk routine for night-shift breaks is the useful part |
| 3 | hours this month | Night/Sunday/holiday hours to check the payslip | finance | S | shipped | Only *scheduled* hours; real value depends on your contract's surcharge rules |
| 4 | per-shift sleep rules | Different unwind time per shift type | health | M | shipped | Worth it once suggestions show one shift type is consistently different. Wait for 3–4 weeks of check-ins |
| 5 | encrypted sync | Passphrase-encrypt the gist (Web Crypto) | security | S–M | shipped | Do this **before** you put friends' names in a synced gist. The gist link alone is enough to read it today |
| 6 | reading log | Books, pages, a yearly count; feeds the Reading habit | learning | S | shipped | [reading-log](https://github.com/ShadyKadry/reading-log): log the page you're on; streak, finish estimate, yearly goal. Separate from the Reading habit, which still covers the daily minimum |
| 7 | GCP study tracker | Exam date, topics, spaced reviews on days off | learning | M | shipped | [cloud-study](https://github.com/ShadyKadry/cloud-study): ACE topics, spaced reviews moved to days off using Shift Rhythm's roster, practice scores. Most useful once you book a date |
| 8 | Fire TV app wrapper | Install the TV view as a real Fire TV app | convenience | M | shipped | [fire-tv-rhythm](https://github.com/ShadyKadry/fire-tv-rhythm): sideloaded WebView app. Still mostly a convenience over the browser bookmark |
| 9 | AI sleep coach | Ask an LLM about your sleep log | health | M | shipped | Built without an API: copies a question with your sleep stats to paste into any chatbot. Nothing sent by the app, no names |

## Shipped
- **shift-rhythm** (2026-12-12): [live app](https://shadykadry.github.io/shift-rhythm/) · [repo](https://github.com/ShadyKadry/shift-rhythm). Ideas 1–6 merged into one app, because they all depend on the same shift roster.
- **Home** (2026-12-13): [live](https://shadykadry.github.io/) · [repo](https://github.com/ShadyKadry/shadykadry.github.io). Round-3 idea #4 plus to-dos: one page for today across the apps.
- **reading-log** (2026-12-12): [live app](https://shadykadry.github.io/reading-log/) · [repo](https://github.com/ShadyKadry/reading-log). Round-2 idea #6.
- **cloud-study**, now **Exam Study** (2026-12-12, v1.1 2026-12-13): [live app](https://shadykadry.github.io/cloud-study/) · [repo](https://github.com/ShadyKadry/cloud-study). Round-2 idea #7. Reads the roster from shift-rhythm (same site, read-only). v1.1 adds ITIL Foundation (Version 5) from the official syllabus and switching between exams.
- **fire-tv-rhythm** (2026-12-12): [repo](https://github.com/ShadyKadry/fire-tv-rhythm), APK in its releases. Round-2 idea #8.

## Rejected / parked (and why)
| Name | Why |
|------|-----|
| Spanish practice app | Duolingo already covers it; nothing to add |
| GCP flashcards | Anki (free) does spaced repetition better |
| Standalone reading tracker (round 1) | Rejected in round 1 in favour of the Habits screen; built later on request as reading-log (round 2, #6) |
