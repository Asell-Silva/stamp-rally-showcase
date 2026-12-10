# Stamp Rally JLPT

**A JLPT N5 study app that plans your study, reviews what you're about to forget, and makes you want to open it every day.**

![JLPT N5](https://img.shields.io/badge/JLPT-N5-E2603C) ![Platform: Windows desktop](https://img.shields.io/badge/platform-Windows%20desktop-2A9787) ![Unit tests: 63 passing](https://img.shields.io/badge/unit%20tests-63%20passing-2A9787) ![Version 2.1](https://img.shields.io/badge/version-2.1-33261E)

[![A quick tour of Stamp Rally: home, lessons, reviews, planner, listening, mock exams, stamp book and night theme](media/preview.gif)](media/stamp-rally-demo.mp4)

▶ **[Watch the full 52-second demo with music](media/stamp-rally-demo.mp4)**

I built Stamp Rally for my own JLPT N5 exam (July 2027). I'm a business analyst, not a developer, so I built it with Claude (Anthropic) as the engineer: I set the goals, made the product and design calls and tested every phase; Claude wrote the code, the content pipeline and the tests. This repo is a showcase. The source code is private.

---

## What it does

| Feature | What you get |
|---|---|
| **Spaced repetition** | Anki-style reviews with stages, a 4-hour first review, and drills for look-alike characters. |
| **A planner that keeps you on pace** | Weekly study blocks and days off. The daily pace for new items adapts to your exam date. Syncs to Google Calendar, or any calendar app via a link. |
| **Exam-style practice** | Listening in four N5 question types, 25 reading passages, and timed mock exams scored like the real test. |
| **A reason to come back** | A Japanese *stamp rally*: pass a chapter test, collect its stamp, unlock rewards. Plus streaks and stats. |
| **Recorded Japanese voice** | 1,380 pre-recorded lines, so audio works on any PC, with no Japanese language pack needed. |
| **Calm look** | Day and night themes, a scenic background, and lo-fi music composed for the app. |

### Course content

| Kana | Kanji | Words | Grammar points | Reading passages | Listening questions | Chapters |
|---|---|---|---|---|---|---|
| all | 103 | 675 | 168 | 25 | 42 | 53 |

## Screens

| | |
|---|---|
| ![A new kana lesson](media/02_lesson.jpg) <br> **Lessons:** new items in small batches, with audio | ![A typed review](media/03_review.jpg) <br> **Reviews:** type the answer with the Japanese keyboard |
| ![The weekly planner](media/04_planner.jpg) <br> **Planner:** study blocks, days off, calendar sync | ![A listening question](media/05_listening.jpg) <br> **Listening:** N5 exam question types |
| ![A reading passage](media/06_reading.jpg) <br> **Reading:** passages in the exam's formats | ![Mock exam results](media/07_mock.jpg) <br> **Mock exams:** scored like the real test |
| ![The stamp book](media/08_stamps.jpg) <br> **Stamp book:** chapter stamps and rewards | ![Stats](media/09_stats.jpg) <br> **Stats:** where your marks come from and where they slip |

| | |
|---|---|
| ![Home screen in the day theme](media/01_home.jpg) <br> **Home:** today's study at a glance | ![Home screen in the night theme](media/10_night_theme.jpg) <br> **Night theme:** switches on by itself in the evening |

*Screenshots use demo data.*

## How it's built

```mermaid
flowchart TB
  Content[("Course content<br/>words · kanji · grammar<br/>listening · readings")]
  subgraph App["Windows desktop app"]
    direction LR
    UI["Screens<br/>lessons · reviews<br/>exams · planner"]
    Engine["Learning engine<br/>spaced repetition<br/>and pacing"]
    Store["Saving and sync<br/>grow-only merge<br/>daily copies"]
    Sound["Voice and music<br/>recorded clips"]
    Engine <--> UI
    UI --> Sound
    UI <--> Store
  end
  Cloud[("Online save<br/>progress + 14 daily copies")]
  Cal["Google Calendar"]
  Content --> App
  Store <--> Cloud
  UI -- study blocks --> Cal
```

- **Plain JavaScript**, about 4,300 lines across 13 files, built into one page by a small Python script. No framework.
- **Content pipeline:** Python tools build each part of the course from freely licensed sources, and each tool checks its own output.
- **Desktop app:** installed on Windows from a Claude artifact, with a tray icon and reminders.

## Engineering highlights

**Progress can't be lost by a bad save.** On 9 December an old copy of the app, left open for a week, saved its out-of-date progress over the online copy. The fix wasn't a patch on top. It changed how saving works:

- Progress moved to new storage that old copies of the app can't reach.
- Merges can only **add** progress. Only a deliberate Reset or Restore can remove it.
- A full copy is kept online each day for 14 days and can be restored from Settings.

Each failure was first reproduced as a test, shown to fail on the old code, and then fixed. This is the merge rule, slightly simplified:

```js
// Merging two copies of progress never loses anything: numbers keep the higher value,
// lists the longer one, and objects are merged key by key.
function grow(l, r) {
  if (typeof l === 'number' && typeof r === 'number') return Math.max(l, r);
  if (isObj(l) && isObj(r)) { /* merge every key with grow() */ }
  if (Array.isArray(l) && Array.isArray(r)) return l.length >= r.length ? l : r;
  ...
}
```

**Content is checked, not trusted.** A full audit fixed a wrong meaning, questions where two words share a reading, kanji shown before they're taught (now with furigana that fades as you learn each kanji), and 181 generated readings checked one by one. Every recorded voice line was checked against the course's own readings, which caught 10 misreadings (for example 何 read as なに instead of なん).

**Tested every release:**

| Check | Result (v2.1) |
|---|---|
| Unit tests (Node) | 63 / 63 pass |
| Browser tests (Playwright): features, end-to-end, music, final | all pass |
| Recorded voice: every line present and readable | 1,380 / 1,380 |
| Lint (eslint) | 0 errors |
| Secret scan before every commit | clean |

## The build story

From idea to v2.1 in about two weeks: **[docs/BUILD-STORY.md](docs/BUILD-STORY.md)**

## What's next

A commercial version for Japanese classes in Sri Lanka: a phone app with cross-device saves, sign-in with class codes, and N4 content. It will run on free-tier services so it costs nothing to run.

## Credits and licence

© 2026 Asell Silva. **All rights reserved.** This repository shows the project. It doesn't grant any rights to use, copy or sell the app or its content. See [LICENSE](LICENSE).

The app uses JMdict and KANJIDIC2 (EDRDG, CC BY-SA 4.0), Tatoeba sentences (CC BY 2.0 FR), JLPT lists by Jonathan Waller (tanos.co.uk, CC BY), voices from **VOICEVOX Nemo**, and the FluidR3_GM soundfont (MIT). Full credits are in the app under Settings → About.
