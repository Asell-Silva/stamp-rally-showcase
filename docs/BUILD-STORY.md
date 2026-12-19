# Build story

How Stamp Rally JLPT was built, from the first idea to the web app in testing (web-v0.2.5). Built by Asell Silva with Claude (Anthropic) as the
engineer: Asell set the goals, made the product and design calls and tested each phase; Claude wrote the code, content
pipeline and tests. Dates are 2026. Exact dates before 2 December were not recorded, so that stretch is given as a range.

## 1. Idea and design (late November)
- Goal: pass JLPT N5 in July 2027 with an app that is fun to open every day.
- Decisions: a Windows desktop app (installed from a Claude artifact) with tray reminders; typed answers with the Windows
  Japanese keyboard; no handwriting; Anki/Wagotabi-style spaced repetition; a stamp-rally theme instead of a map.
- All features were agreed before building, then built in phases, each tested before the next.

## 2. Phases 1–5 (late November)
- Learning engine: spaced repetition with stages, a 4-hour first review, look-alike drills, daily new-item pace that
  adapts to the exam date.
- Course content built from freely licensed sources (see NOTICES.md): the N5 word and kanji lists, readings and meanings,
  example sentences; grammar points, chapter tests, kana charts.
- Planner: weekly study blocks, days off, reminders, and sync to Google Calendar (with a link for other calendar apps).
- Look and feel: themes, mascots, a big-monitor layout, a Japanese scenic background.
- Desktop app: installed from the artifact, with tray icon and notifications.

## 3. Polish and new features (late November – 1 December)
- Planner fixes (spacing; "remove one block removed everything" bug).
- Lo-fi background music: four tracks composed as MIDI and rendered with real sampled instruments.
- Night themes (Tsukimi, Hotaru) and greeting by time of day.
- Seven features: exam-style listening, 25 reading passages, weak-spot drills, stats, "today's study" flow,
  automatic night theme, stamp rewards.

## 4. Content audit (1–2 December)
A full check of the learning content and progression. Found and fixed, among others:
- a wrong meaning (いちにち), unfair questions where two words share a reading or an English prompt,
- a drill answer attached to the wrong sentence (fixed by keying drills by id),
- kanji shown before they are taught (fixed with furigana that disappears as each kanji is learned),
- generated readings checked one by one (181 pairs), counter-question distractors that were real readings.

## 5. Calendar sync and the first saving bug (2 December)
- Study schedule synced to Google Calendar.
- Bug: an open app overwrote changes made elsewhere, because it saved its whole copy without checking.
  Fix: three-way merge before every save, and picking up outside changes while open.

## 6. Re-check against coding guidelines (9 December)
- Fixed activities left half-running in the background (one exit for every activity), the Back button leaving a mock
  exam silently, "Clear all days off" deleting past days that excuse the streak, and a misleading lesson count.

## 7. Recorded Japanese voice (9 December)
- Replaced the Windows-only system voice with 1,380 pre-recorded lines (VOICEVOX Nemo voices; ~30 minutes, 5.2 MB).
- Every line's reading was checked against the course's own readings; 10 misreadings were caught and fixed
  (e.g. 何 read なに instead of なん, 日本 read にっぽん, 一かい read いちかい). Clock times and prices are spelled out.

## 8. Progress wipe incident (9 December)
- What happened: an old copy of the app, open since before the 2 December fix, saved its out-of-date copy over the
  online one; the up-to-date app then treated the missing progress as deliberate and copied it.
- Fixes: progress moved to new storage slots the old code cannot reach; merges can only add progress (only a deliberate
  Reset or Restore can remove it); start-up always merges and uses the merged result. Each failure was reproduced as a
  test first, shown to fail on the old code, then fixed. Progress was restored from the last good snapshot (8:31 pm that day).

## 9. Into git (10 December)
- The private source repository starts here, at v2.0, the app exactly as published on 10 December. Every change from now on is a
  commit, and every release a tag listed in CHANGELOG.md.

## 10. v2.1: daily safety copies (10 December)
- A full copy of progress is kept online each day for 14 days and can be restored from Settings → Your data.
- A save that loses progress can't shrink the day's copy, and a Reset or Restore can itself be undone.
- Tested: the 14-day limit, removing old copies, and repairing the list of copies.

## 11. Phase 0: one core, two apps (10 December)
- The commercial version became a web app that installs on phones and computers. To avoid two codebases, the desktop app
  and the web app are built from the same core; only a thin layer for sign-in and saving differs.
- A test pipeline (GitHub Actions) runs every check on every push and deploys to **beta**. **Stable**, the version
  students use, only changes when a GitHub release is published.

## 12. Phase 1–2: accounts, phones and offline (10–11 December)
- Sign in with Google; progress saved to the account, with the same grow-only merge and daily safety copies.
- Phone layout with a bottom bar; two devices per account, enforced by the database's own rules.
- Works offline, with reminder pop-ups sent by a free scheduled sender, even when the app is closed.
- Free trial built into the app; the full course is only sent by the server to accounts that have it, and the pipeline
  fails if any paid content leaks into the public files.
- A People page for the owner: who uses the app, tester access, and freeing device places.

## 13. Phase 3: the shop (11–13 December)
- Founding price for the first buyers, class codes that give a discount and credit the school, bank transfer confirmed by
  the owner, and card checkout through PayHere (switched on once a domain is bought).
- Sign in with email as well as Google; one account per email even if it's used both ways.
- Rules made airtight with tests: a code added after ordering replaces the unpaid order, the last founding seat can't be
  taken twice, and unpaid orders can hold only a few seats at once.

## 14. Testers' feedback and a deep check (12–13 December)
- A tester heard がくせい pronounced wrongly. Single words had been recorded like sentence fragments (silent vowels, split
  pitch). Words are now recorded as one unit with their dictionary pitch; about 1,000 clips were re-recorded.
- A tester saw the Home screen before first-time setup on a slow connection; setup now opens first, with a short wait.
- A full review then fixed: kanji drawn in Chinese shapes on some phones, phone autocorrect in answer boxes, sound-alike
  words sharing one clip, three duplicate words, very small phones, and Sign out losing unsaved study.
- Lesson learned: checks that compare letters can't hear sound. Every report now lists what couldn't be checked.

## 15. Phase 4: staying in touch (13–15 December)
- Notices from the owner on every student's Home screen, a short "What's new" after updates, a welcome-back plan after
  missed days, and **Report a problem** on every card, sent with the app version and device.
- A one-page website with prices, refunds and terms, its prices filled in from the shop's own numbers.
- Calendar file with step-by-step help for Google Calendar, Outlook and Apple Calendar.
- "Keep me signed in", off by default, so a shared computer doesn't stay signed in.
- Found on the way: Sign out could hang forever when a browser blocked the app's offline helper. Fixed and tested.

## 16. A clearer course order (19 December)
- Checked the course against the N5 kanji and word lists and three N5 grammar lists. All kanji and words were there, but
  greetings and set phrases were missing, and 11 grammar points that at least two lists agree on (ので, んです,
  ほうがいい, たことがある…) were added.
- The order made learning harder: はい and 食べる came in the last round, and 71 grammar lines used grammar taught later.
  Kanji now go by usefulness (numbers, days, people and school first), core words come early, polite verbs come before
  particles, and readings open from easiest to hardest.
- Grammar lines using later grammar: 71 → 0. A new check fails any update that brings one back.
- Every card kept its ID, so nobody lost progress.
