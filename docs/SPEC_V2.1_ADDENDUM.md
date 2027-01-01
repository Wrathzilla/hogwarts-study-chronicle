# Hogwarts Study Chronicle: Spec v2.1 addendum

Read with MASTER_SPEC.md (v2.0). Where they differ, this file wins. The full v2.0 scope is to be built. Harry Potter names are kept; all artwork and audio must be original or properly licensed (no official crests, logos, film images or music).

Items marked **(proposed)** are defaults awaiting the owner's approval. Keep all numbers in one config file.

## 1. Streaks (replaces rest-day handling)
- A day counts only with at least 30 focused minutes in total. Several sessions add up.
- There are no planned rest days. Remove "Rest days" from 5.3. The planner may schedule light days, never below 30 minutes.
- Pauses and breaks do not count. Days use the phone's local time. A session crossing midnight is split between the two days.
- Only protections (Hufflepuff perk, Time-Turner) can cover a missed day.

## 2. House perks (proposed numbers)
| House | Perk | Rule |
|---|---|---|
| Gryffindor | Challenging sessions | +25% Gold for a session of 75+ minutes, or 30+ minutes on a high-difficulty topic |
| Slytherin | Planned targets | +25% XP for completing an accepted plan entry |
| Ravenclaw | New topics | +1 drop roll for the first 30+ minute session on a Not Started topic, once per topic |
| Hufflepuff | Consistency | Automatically protects 1 missed day every 14 days; +50 Gold for each 7 days actually studied in a row |

Perks do not stack after a house change: the new perk applies from the next session.

## 3. Time-Turner (proposed)
One inventory item, sold in the shop or found as a rare drop. It restores a single missed day within 48 hours. Hold at most 2.

## 4. Syllabus upload (replaces hand-edited JSON in Part 3)
- The maintainer uploads `.docx` or text-based `.pdf` files to `syllabus/` on GitHub. Scanned PDFs are not supported.
- A GitHub Action converts them to the catalogue JSON, validates it and redeploys. No paid AI or API.
- Reliable format: a Word template with Heading 1 = subject, Heading 2 = topic, Heading 3 = subtopic, and an optional code per topic (for example `ANA-01`). Optional line under a heading: `Difficulty: high; Minutes: 60`.
- PDF parsing is best-effort and needs numbered headings (1, 1.1, 1.1.1). Prefer `.docx`.
- The code is the stable ID. Without codes, renaming a topic creates a new one and archives the old progress.
- If conversion fails or would remove many topics, keep the last good catalogue and report the reason in the Action log.
- The app fetches the catalogue network-first, with the cached copy for offline use.
- A public repository makes the uploaded files public. Upload nothing confidential or that cannot be shared.

## 5. Other changes
- Reminders (5.7): export the study plan as a calendar (.ics) file. No push server.
- **(proposed)** Move GitHub Pages deployment, PWA setup, data export/import and a first iPhone test into Phase 1.
- **(proposed)** Remind the user to export a backup weekly.
- Before Phase 8, Claude Code must propose prices, drop odds, XP levels, artefact effects and consumable effects, and wait for approval.
