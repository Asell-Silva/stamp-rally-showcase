# Stamp Rally JLPT

**A JLPT N5 study app for phone and computer that plans your study, reviews what you're about to forget, and makes you want to open it every day.**

![JLPT N5](https://img.shields.io/badge/JLPT-N5-E2603C) ![Platform: web app for phone and computer](https://img.shields.io/badge/platform-phone%20%2B%20computer%20(web%20app)-2A9787) ![Unit and server tests: 93 passing](https://img.shields.io/badge/unit%20%2B%20server%20tests-93%20passing-2A9787) ![Release web-v0.2.5](https://img.shields.io/badge/release-web--v0.2.5-33261E)

[![A quick tour of Stamp Rally: sign-in, home, lessons, reviews, planner and listening](media/preview.gif)](media/stamp-rally-demo.mp4)

▶ **[Watch the full 56-second demo with music](media/stamp-rally-demo.mp4)**

I built Stamp Rally for my own JLPT N5 exam (July 2027), and it's now becoming a product for Japanese classes in Sri Lanka. I'm a business analyst, not a developer, so I built it with Claude (Anthropic) as the engineer: I set the goals, made the product, design and business calls, and tested every phase; Claude wrote the code, the content pipeline and the tests. This repo is a showcase. The source code is private.

---

## Where it is now

| | |
|---|---|
| **Stage** | In testing with a group of testers. Beta and stable versions are live. |
| **Runs on** | Any phone or computer, installed from the browser like an app. Works offline. |
| **Accounts** | Sign in with Google or email. Progress is saved to your account and follows you between devices. |
| **Business model** | Free trial, then a one-time payment for the full course. Class codes give students a discount and credit their school. |
| **Running cost** | Free-tier services only: nothing to pay until it earns. |

## What it does

| Feature | What you get |
|---|---|
| **Spaced repetition** | Anki-style reviews with stages, a 4-hour first review, and drills for look-alike characters. Reviews never land on your rest days. |
| **A planner that keeps you on pace** | Weekly study blocks and days off. The daily pace for new items adapts to your exam date. Add it all to Google Calendar, Outlook or Apple Calendar. |
| **Exam-style practice** | Listening in four N5 question types, 25 reading passages, and timed mock exams scored like the real test. |
| **A reason to come back** | A Japanese *stamp rally*: pass a chapter test, collect its stamp, unlock rewards. Plus streaks, stats and a welcome-back plan after time away. |
| **Recorded Japanese voice** | 1,451 pre-recorded lines with natural pitch, so audio sounds the same on every phone and computer. |
| **Reminders** | Pop-ups at your study times, on phone and computer, even when the app is closed. |
| **Phone and computer** | One app, laid out for each screen. Works offline and syncs when you're back online. |
| **Buying and schools** | Free trial, founding price for the first buyers, class codes, bank transfer now and card payment coming. |
| **Staying in touch** | Notices from me on the Home screen, a short "What's new" after updates, and **Report a problem** on every card. |

### Course content

| Kana | Kanji | Words | Grammar points | Reading passages | Listening questions | Chapters |
|---|---|---|---|---|---|---|
| all | 103 | 692 | 70 | 25 | 42 | 56 |

The course covers every N5 kanji and every word on the standard N5 list, plus greetings and set phrases. It runs in the order that is easiest to pick up: greetings first, then the most useful kanji and words; grammar never uses a form before it is taught; reading passages go from easiest to hardest.

## Screens

### On a phone

<table>
<tr>
<td width="33%"><img src="media/12_phone_signin.jpg" alt="Sign-in screen on a phone"><br><b>Sign in:</b> Google or email, with "Keep me signed in" off by default for shared devices</td>
<td width="33%"><img src="media/13_phone_home.jpg" alt="Home screen on a phone"><br><b>Home:</b> today's study at a glance, with a bottom bar for the main pages</td>
<td width="33%"><img src="media/14_phone_review.jpg" alt="A review on a phone"><br><b>Reviews:</b> type the answer; the app tells you which keyboard to use</td>
</tr>
</table>

### On a computer

| | |
|---|---|
| ![Home screen in the day theme](media/01_home.jpg) <br> **Home:** today's study in order: reviews, new lessons, a short drill | ![A new kana lesson](media/02_lesson.jpg) <br> **Lessons:** new items in small batches, with audio |
| ![A typed review](media/03_review.jpg) <br> **Reviews:** type the answer with the Japanese keyboard | ![The weekly planner](media/04_planner.jpg) <br> **Planner:** study blocks, days off, calendar file |
| ![A listening question](media/05_listening.jpg) <br> **Listening:** N5 exam question types | ![A reading passage](media/06_reading.jpg) <br> **Reading:** passages in the exam's formats |
| ![Mock exam results](media/07_mock.jpg) <br> **Mock exams:** scored like the real test | ![The stamp book](media/08_stamps.jpg) <br> **Stamp book:** chapter stamps and rewards |
| ![Stats](media/09_stats.jpg) <br> **Stats:** where your marks come from and where they slip | ![Home screen in the night theme](media/10_night_theme.jpg) <br> **Night theme:** switches on by itself in the evening |
| ![The sign-in screen on a computer](media/11_signin.jpg) <br> **Sign in:** the free trial starts straight away | ![The full course page](media/15_buy.jpg) <br> **Full course:** one payment, founding price, class codes |

*Screenshots use demo data.*

## How it's built

```mermaid
flowchart TB
  CI["GitHub Actions<br/>15 test stages, then deploy"]
  subgraph Device["Phone or computer: the installed web app"]
    direction LR
    UI["Screens<br/>lessons · reviews<br/>exams · planner"] <--> Engine["Learning engine<br/>spaced repetition<br/>and pacing"]
    UI <--> Offline["Offline copy<br/>app · voice · progress"]
  end
  subgraph Google["Firebase (Google), free tier"]
    direction TB
    Auth["Sign-in<br/>Google · email"]
    DB[("Progress and settings<br/>grow-only merge<br/>14 daily safety copies")]
  end
  subgraph CF["Cloudflare, free tier"]
    direction TB
    Host["App hosting<br/>beta and stable"]
    API["Server functions<br/>full course · shop · reminders"]
    SQL[("Orders · codes<br/>reports · notices")]
    Cron["Reminder sender<br/>every minute"]
    API <--> SQL
  end
  Pay["PayHere<br/>card payments"]
  CI --> Host
  Host -- installs --> Device
  Device <-- sign in · save --> Google
  Device <-- course · orders --> API
  Cron -- pop-ups --> Device
  API <--> Pay
```

- **Plain JavaScript**, about 6,900 lines across 30 files, built into one page by a small Python script. No framework. The same core also builds the original desktop version.
- **Content pipeline:** Python tools build each part of the course from freely licensed sources, and each tool checks its own output.
- **Two channels:** every change goes to **beta** first (my own copy). Students get it on **stable** only when I publish a GitHub release.

## Engineering highlights

**Paid content never reaches a free device.** The free trial is built into the app. The full course is only sent by the server, and only to an account that has bought it (or that I've made a tester). The test pipeline fails the build if any paid content ends up in the public files.

**Two devices per account, checked by the database itself.** An account works on a phone and a computer. The limit is enforced by the database's own rules, not by the app, so a modified app can't get around it.

**Progress can't be lost by a bad save.** On 9 December an old copy of the app, left open for a week, saved its out-of-date progress over the online copy. The fix changed how saving works rather than patching it:

- Merges can only **add** progress. Only a deliberate Reset or Restore can remove it.
- A full copy is kept online each day for 14 days and can be restored from Settings.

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

**A tester heard one word wrong, so every word was re-recorded.** A tester reported that がくせい (student) sounded wrong. The cause: single words were recorded as if they were sentence fragments, so some vowels went silent and the pitch split in the wrong places. The fix rebuilt how words are recorded, using each word's dictionary pitch as one unit, and about 1,000 clips were re-recorded. The checks had only compared letters, which is why they missed it. Now anything a test can't hear or feel (sound, a real phone, a slow network, real payments) is listed as "not checked" in every report.

**Content is checked, not trusted.** Audits fixed a wrong meaning, questions where two words share a reading, kanji shown before they're taught (now with furigana that fades as you learn each kanji), duplicate words, 181 generated readings checked one by one, and the course order: a check fails any update where a kanji or a grammar form appears before it is taught. Every recorded voice line is checked against the course's own readings.

**Tested on every push:**

| Stage | What it checks |
|---|---|
| Secret scan, lint, build | No keys in the code; 0 lint errors |
| Unit and server tests (Node) | 93 / 93: learning engine, answers in every spelling, shop and payments, reminders |
| Voice | Every one of the 1,451 lines is present and matches the course's reading |
| Trial lock | No paid content in the public files |
| Database rules | Who can read and write what, including the two-device limit |
| Browser tests (Playwright) | Features, end-to-end study, music, and the web app in 24 sections: sign-in, offline, buying, reports, notices, calendar |
| Stress test | 300 random taps and keys without breaking |
| Every page | Every screen at phone and computer sizes: no cut-off text, overflow or unnamed buttons |
| Content audit | Course content and progression rules |

## The build story

From idea to a product in testing in three weeks: **[docs/BUILD-STORY.md](docs/BUILD-STORY.md)**

## What's next

- A domain name and card payments through PayHere.
- A Japanese teacher's review of the course content.
- The N4 course as a paid upgrade.

## Credits and licence

© 2026 Asell Silva. **All rights reserved.** This repository shows the project. It doesn't grant any rights to use, copy or sell the app or its content. See [LICENSE](LICENSE).

The app uses JMdict and KANJIDIC2 (EDRDG, CC BY-SA 4.0), Tatoeba sentences (CC BY 2.0 FR), JLPT lists by Jonathan Waller (tanos.co.uk, CC BY), voices from **VOICEVOX Nemo**, and the FluidR3_GM soundfont (MIT). Full credits are in the app under Settings → About.
