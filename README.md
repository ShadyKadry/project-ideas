# project-ideas

Running backlog of small project ideas for my own life, learning, work and productivity. See [IDEAS.md](IDEAS.md).

## The apps
All are offline-first PWAs: data in the browser, JSON export, no paid services. Each is MIT-licensed with its own README.

| App | What it does | Links |
|-----|--------------|-------|
| **Home** | The front door: today across all apps (shift, alarm, to-dos, habits, study, reading, people) and a roster-aware to-do list | [app](https://shadykadry.github.io/) · [repo](https://github.com/ShadyKadry/shadykadry.github.io) |
| Shift Rhythm | Sleep plan, habits, friends and goals around the shift roster. Device sync, Google Calendar feed | [app](https://shadykadry.github.io/shift-rhythm/) · [repo](https://github.com/ShadyKadry/shift-rhythm) |
| Exam Study | ITIL 5 Foundation and Google Cloud ACE: topics, flashcards, spaced reviews moved to days off | [app](https://shadykadry.github.io/cloud-study/) · [repo](https://github.com/ShadyKadry/cloud-study) |
| Reading Log | Pages read, streaks, finish estimates, yearly goal | [app](https://shadykadry.github.io/reading-log/) · [repo](https://github.com/ShadyKadry/reading-log) |
| Fire TV Rhythm | Shift Rhythm's TV view as a sideloaded Fire TV app | [repo](https://github.com/ShadyKadry/fire-tv-rhythm) |

## How ideas move
1. An idea gets a row in IDEAS.md with effort and an honest take.
2. Picked ideas get a GitHub issue in the app's repo (or here, for a new app) with a "done when".
3. Built on a branch, tested, merged by PR; the app's CHANGELOG records it.

Sync and backups: Shift Rhythm holds the one sync connection (a secret, passphrase-encrypted GitHub gist). The other apps share the site, so they reuse it and each keep their own file there. A home server copies all of them every night. No personal data (roster, names) is ever committed to these repos.
