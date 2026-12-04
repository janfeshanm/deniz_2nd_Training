# Deniz – 2nd Grade Reading & Writing Training

## Purpose
Resources to assess and improve Deniz's reading and writing. Deniz is in Year 2 at a
public primary school in Sydney (NSW curriculum). English is her second language. She
speaks and listens well in English, but her teacher has reported that she is well behind
in reading and writing. The goal is to bring her reading and writing up to the expected
Year 2 level.

## Workflow (one loop per session)
1. Plan the next session in chat (assessment or training).
2. Build `docs/sessions/session-NN.html`: one self-contained page, about 30 minutes of work.
3. Deniz works through it on the parent's phone, with the parent next to her.
4. The last screen exports `session-NN-result.json` (Web Share API, with a download fallback).
5. The parent uploads the JSON in chat. Save it to `data/results/session-NN-result.json`,
   update `docs/progress/progress.json` (skill statuses and evidence), and plan the next session
   around the gaps.

Schedule: daily sessions.
- Sessions 1–3 are the baseline assessment:
  - S1: letter sounds, phonics, high-frequency words
  - S2: reading aloud and comprehension
  - S3: spelling and writing
- After the baseline, every 5th session is a short re-check. The rest are training sessions.

## Target device and design rules
- **Samsung Galaxy A52s 5G**, Chrome on Android, portrait. CSS viewport is about 412 × 915.
  Design for widths 360–430 px. No desktop or print layouts and no printable material.
- Mobile first: `<meta name="viewport" content="width=device-width, initial-scale=1">`,
  layouts in a single column, nothing that scrolls sideways.
- Tap targets at least 48 px. Body text at least 18 px; words being read are 28–40 px.
- One task per screen. Show a step progress indicator. Fixed bottom action bar for Next/Back.
- Child-friendly: lots of white space, very short instructions, friendly encouragement
  (no red crosses or "wrong" shown to the child). English only (no first-language support).
- 🔊 button on instructions and on dictated words, using `speechSynthesis` (prefer an
  `en-AU` voice, fall back to any `en-*` voice).
- **Typing** is the writing mode. Use inputs with `autocomplete="off" autocorrect="off"
  autocapitalize="off" spellcheck="false"`. The parent setup screen reminds the parent to
  turn off Samsung Keyboard predictive text and auto-correct.
- **Parent-scored items** (reading aloud, fluency) use a clearly marked parent panel with
  large ✓ / ✗ / skip buttons.
- Keep the screen awake (`navigator.wakeLock`, wrapped in try/catch).
- Autosave progress to `localStorage` (wrapped in try/catch), so an accidental reload resumes
  where she was.
- Self-contained: inline CSS and JS, no frameworks. Google Fonts are optional, with system
  font fallbacks.
- **Every time a new session page is built**, update BOTH `next_session` in `docs/progress/progress.json` and the
  fallback `href` and "Session N" label in `docs/index.html`, so the child's Start button always opens the latest session.

## Session page structure
1. Parent setup screen: keyboard tips, volume on, "hand the phone to Deniz".
2. Warm-up (~3 min): easy items for a confidence win.
3. 2–3 main blocks (6–8 min each), with a short break screen between them.
4. Finish: Deniz rates how it felt (emoji), plus an optional parent note, then Export.

## Result JSON (schema `deniz-session/1`)
```json
{
  "schema": "deniz-session/1",
  "session": 1,
  "kind": "assessment | training | recheck",
  "title": "Baseline 1 – sounds and words",
  "started_at": "ISO-8601",
  "finished_at": "ISO-8601",
  "duration_sec": 0,
  "device": "navigator.userAgent",
  "steps": [
    {
      "id": "s1-digraphs",
      "skills": ["ph2"],
      "mode": "auto | parent",
      "started_at": "ISO-8601",
      "duration_sec": 0,
      "items": [
        { "prompt": "ship", "expected": "ship", "response": "sip",
          "correct": false, "attempts": 1, "ms": 4200, "skipped": false }
      ],
      "score": { "correct": 0, "total": 0 },
      "notes": ""
    }
  ],
  "child_feeling": "great | ok | hard",
  "parent_note": ""
}
```
- Optional extra fields (added in Session 1, additive, so the schema version stays `deniz-session/1`):
  `parent_context` (home reading, first-language reading, vision/hearing, school info),
  `observations` (parent-tapped behaviour chips), `summary` (letters, per-group and per-tier
  scores, indicative level, `flags`, `suggested_progress`, `evidence`, `not_reached`).
  Items may carry `quality` (`quick | slow | wrong` for sight words), `score` (0, 0.5 or 1 for
  meaning items), `skills` (item-level skill IDs) and `notShown: true` (skipped by an
  early-stop rule, so exclude from totals). A step may carry `stopped_early`.
- Early-stop rules in Session 1: a phonics group stops after 4 shown words with 1 or fewer
  correct; phonics halts after 3 stopped groups in a row; made-up words are skipped if the
  first group stopped; a sight-word tier stops after 10 words with 2 or fewer correct, and
  later tiers are then skipped.
- Every step lists the skill IDs it gives evidence for. Skill IDs come from
  `docs/curriculum/year2-reading-writing.html` (ph1–ph12, fl1–fl7, co1–co13, wr1–wr22,
  sp1–sp15, hw1–hw6, vo1–vo7, li1–li5, ol1–ol4).
- Keep timing data: it gives evidence for automaticity.

## Progress (`docs/progress/progress.json`, schema `deniz-progress/1`)
- One entry per skill: `status` (`not_checked` | `not_yet` | `learning` | `secure`) and
  an `evidence` list of `{ "session": N, "correct": x, "total": y, "note": "" }`.
- Rough guide: below 50% correct = `not_yet`; 50–89% = `learning`; 90% or more,
  reasonably quick, and seen in 2 sessions = `secure`.
  Adjust using the parent's notes.
- Every time results are processed, append the session number to `sessions_completed`.

## Repository rules
- This repo is the single home for everything in this project.
- Deliverables are static HTML in `docs/` (published with GitHub Pages: branch `main`,
  folder `/docs`). Data lives in `data/`. The repo is public, so use only Deniz's first
  name: no school name, photos or other identifying details.
- Australian English spelling (colour, favourite, Mum).
- `docs/` layout: `curriculum/` (reference), `sessions/` (one page per session).

## Git
- Default branch: `main`. Remote: GitHub (`janfeshanm/deniz_2nd_Training`).

## Scoring rules (from Session 2)
- A skipped or "couldn't read" item counts as **wrong** and stays in the totals. Only items never shown
  because of an early-stop rule (`notShown: true`) are excluded. (Session 1 results excluded skips, so its
  sight-word, trigraph and less-common-spelling totals are slightly generous.)
- Parent ✓ / ✗ buttons are disabled for about 1.8 s after each word appears, so taps reflect real reading.
- Session 2 adds step-level fields on passage steps: `level`, `words`, `errors`, `accuracy`, `seconds`, `wcpm`,
  `self_corrections`, `behaviours`. Comprehension items carry `kind` and `modality` (`reading` or `listening`);
  listening evidence is kept but not used for a skill's status.
- `docs/progress/progress.json` also holds `school_context` (EAL/D phase and levels only: no names).
- **Voice recordings** (Session 2 on): the page can record Deniz reading each story and exports the audio files
  next to the result JSON (`session-NN-<step>.webm`). Audio is never committed: the repo is public. Keep it in
  `data/audio/` (git-ignored). Do not put the EAL/D report or other school documents in the repo; only extracted
  levels go in `progress.json` (`school_context`).

## Session 3 additions
- No early-stop cascades: a group may stop on its own (0 of first 3 correct), but it never causes later groups to be skipped.
  (Session 2 skipped every later phonics group after two stopped groups; avoid that.)
- Spelling items carry `sentence`, `group`, `first_key_ms` and `deletes` (delete key presses while typing).
- Writing steps use `mode: "writing"` and have `score: null` at step level (not auto-scored; Claude reviews the text).
  Writing items carry `kind` (`dictation | picture | recount`), `stats` (word count, capitals, full stops, lowercase "i",
  joining words; for dictation also `words_right`, `words_expected`, `misspelled`, `exact`) and, for dictation, `score`
  (fraction of words right). The recount also has `planned_aloud`, `used_starter`, `edited_after_reading`, `first_text`.
- `parent_context.predictive_off`: if not "yes", treat typed spellings with caution.
- **‹ Back button** (Session 3 on, every future page): a small button in the header undoes the last answer or goes back one
  screen (restoring typed text). The phone's back gesture does the same instead of leaving the page. "Start over" on the
  resume screen is a small link with a double confirm.

## Training sessions (Session 4 on)
- `kind: "training"`, plus `focus` (skill IDs). After a mistake the page shows the answer and she tries again.
  `correct` is always her FIRST try (used for status); retries are kept as `retry_response` / `retry_correct` (spelling)
  or `responses` / `correct_final` (tricky words). Teaching steps use `mode: "teach"` and are not scored.
- Repeated reading: one passage step with `read1` (cold, scored: items = read 1) and `read2` (after the phone reads it),
  each with errors, accuracy, seconds, wcpm, misread. Recordings `session-NN-read-<key>-1/2.webm`.
- Typing screens: the Done button sits right under the text box, and the bottom bar hides while the keyboard is open
  (it covered the box on the phone in Session 3).
- About 20–25 minutes per training session (31–33 minutes tired her).
- Session 5 adds: a 1-minute **keyboard game** (`type: "keys"`, one text box kept open; items carry `ms` to the right key and
  `attempts`; track the median over sessions for hw6), a **cold check** of the previous session's pattern before any re-teaching
  (`sN-cold-read` / `sN-cold-spell`, the retention evidence), tap-the-spelling **review** of earlier tricky words (no typing), and
  **word-tile sentence building** (`type: "build"`) to practise "and" without typing. Writing steps can prefill a sentence start.
- Session 6 adds **phrase reading** (a `read` step with `phrase: true`; ✓ = read as one smooth chunk; evidence for fl5) and a
  rule screen (ai in the middle, ay at the end). Feedback hints follow the pattern taught (magic e, ai/ay, phrase).
  Recordings live only in memory: if the page reloads they are lost, and the wrap-up and `summary.flags` now say so.
- Each training session opens with a **cold check** of the previous session's pattern and tricky words (no reminder first).
- **Curriculum page** (`docs/curriculum/year2-reading-writing.html`) reads every skill's status and evidence from
  `docs/progress/progress.json` (no manual or localStorage statuses). Keeping progress.json up to date after each session
  is enough; the skill IDs in the page and in progress.json must stay identical (91 skills).
- Session 7 adds a **long-or-short check** (`sN-check`: mixed pairs like fun/fine; `summary.check.short_wrong` = short words
  given a long sound) and a data-driven rule screen (`RULE`). Tricky words now come in families (could / would / should).

## Re-checks (Session 8 on, every 5th session)
- `kind: "recheck"`, about 20 minutes, **no teaching and no hints**: steps carry `check: true` (no feedback screens, no spelling
  retry), and the story is read once with no model reading (`single: true`, `read2: null`). Spelling items carry `before`
  (her attempt at the same word in the baseline) for a direct before/after comparison.
- **Voice picker** (Session 8 on): the setup screen lists the phone's English voices with an f/s test ("fish, sun, fan, sock,
  feet, seat"). The choice is saved in localStorage `deniz-voice` and shared by all later pages; `parent_context.voice` records it.
  Some phone voices make f sound like s (S7: feet typed as "seat"), so treat f/s spelling errors with caution.
- Keyboard-game letters are said with a word ("f, as in fish"); items carry `as`.
- Session 9 adds a **pattern sort** (`pick` step with `feedback: "pattern"` and `q`: hear a word, tap its vowel pattern; no typing)
  followed by **mixed no-cue spelling** with retry, and a tricky-word speed round (`read` with `trickyRead: true`). New pages are
  built from the latest page (S8 onward keeps the voice picker); training pages set `check` off and `single` off.
- Session 10 is a **short** session (about 20 min): no keyboard game and no phrases; writing comes early in a two-line
  `First \nThen ` frame (summary counts `lines` and `lines_with_full_stop`); mixed spelling runs with **no pattern sort first**
  to test whether choosing the pattern is becoming automatic; new pattern "all" (ball, tall, small, with bell as a contrast).
- Session 11 puts the **story first** (Deniz asked for reading first; the cold read is then fresh). The story uses no new
  pattern. Teach items may carry `html` (custom highlight) so tricky words like there/where aren't shown as magic e;
  tricky-word families are taught by adding a letter (here→there/where, hen→when, hat→what). "all" and "ar" are logged under
  ph6 (the /or/ and /ar/ sound families).
- From Session 12, pages **keep everything until the parent clears it**: answers in localStorage, recordings in IndexedDB
  (`deniz-audio`, one entry per take and read). ‹ Back, Start over and reloads never delete: replaced answers go to `S.redo`,
  every story read to `S.readLog` (take number), page openings to `S.loads`, wiped tries to `S.archive`; all exported as
  `attempt_history`, recordings named `…-take<N>-<read>.webm`. After export a "Clear this session from the phone" button
  asks for confirmation, then removes the localStorage key and that session's recordings. When evaluating, judge from
  attempt_history: a story with more than one take is not a cold read.
- From Session 13 the top bar has a **⏸ Pause** button. While paused, `Date.now()` stands still (it is wrapped), so every
  item time, the story timer and writing time leave the pause out; running recordings are paused and resumed too.
  Pauses are logged in `attempt_history.pauses` and the result has `paused_sec` / `active_sec`.
- Session 14 is a one-off **Year 1 check** (kind `y1check`), done after the Session 13 re-check: 40 words in the style of
  the NSW Year 1 Phonics Screening Check (20 real, 20 made-up "alien" words; items carry `nonsense` and `gpc`), endings and
  two-syllable words, 30 Year 1 high-frequency words, Year 1 spelling rules, one written question (wr17, scored by hand).
  The NSW check's expected level (28/40) is shown for reference only.
- Session 15 (training) is built from the Session 14 page, so training pages keep the pause button, alien-word support
  in `read` steps (items with `alien` show 👽 to her and the pronunciation to the parent) and keep-everything storage.
  Adds "igh" to the pattern highlights, `ed: true` on a read step (feedback: cover the e d), and a writing frame that fades
  (only "First " given). Short-vowel pairs (hot/hut, hill/hall) are logged under ph1, short-vowel blend words under ph3.
- `docs/vocab.html`: flip cards for the Year 2 word list. It reads `docs/voc.md` (table: Word | Meaning | Example) at load time,
  with an embedded copy as a fallback (re-embed after editing voc.md if the page is opened as a file). Ticks are kept in
  localStorage `deniz-voc-v1` (this phone only, not sent in results). Linked from the home page as "📖 Word cards".
- Session 16 (training) is built from the Session 15 page. Adds "ew" and "ue" to the pattern highlights (`TEAMS` regex,
  `teamSays`), logged under ph5 (vowel teams, as in the S14 check). The writing frame keeps "First " and adds a ➕ Then button
  (`thenBtn: true`) that starts the second sentence on a new line; the item records `used_then_btn`. The cold check mixes the
  previous session's patterns (igh, -ed) with short u / a by ear.
- Speech-to-text needs the whisper model in `data/models/` on the computer (it was missing for S15); without it, the audio
  file gets a pause analysis only (ffmpeg silencedetect).
- Session 17 (training, last before Re-check 3) is built from the Session 16 page. Adds "ou" (logged under ph7, diphthongs,
  as in the S14 check) with a rule screen (ou in the middle, ow at the end), a second writing button ➕ At the end (`endBtn`,
  `used_end_btn`) for three sentences, and the look-cover-write `tricky` step again (here, were; sp2).
- Session 18 is **Re-check 3** (kind `recheck`), built from the Session 17 page with `check` / `single` switched on as in Session 13:
  one level B story read once (`s18-read-beach`), 16 new words covering every pattern taught (items carry `gpc`; `summary.words.by_pattern`),
  the four made-up words missed in the Session 14 check (`s18-alien`), 18 tricky words (the first 12 are the S8 / S13 set: `summary.tricky_same12`),
  14 spellings with no retry (the first 10 are the S8 / S13 set: `summary.spell_same10`; `before` = her last spelling), a hearing step
  (short u / a under ph1, ee / short i under ph5) and free writing with no frame or buttons. The parent is asked to tap every misread
  word in the story and to count self-corrections, because the S16 audio showed more errors than were marked.
- Audio review: when the transcript and the parent marks disagree, keep the status on the parent marks, add an `AUDIO` evidence note
  to the skill, and check again at the next re-check. If one pass of the model loops on a phrase after a long pause, transcribe the read
  in 30-second pieces.
- Re-check 3 result (S18): word-level skills up (same 12 tricky words 7 → 10 → 11, same 10 spellings 4 → 9 → 9), but story reading flat since S8
  (about 90% on marks, 87% on audio, about 20 wcpm). The audio was below 90% again, so fl2 and sp3 went back to `learning`, ph6 to `not_yet` (ar / or).
- Session 19 (training) is built from the Session 17 page (training engine; S18's re-check parts not needed). Story first, **70 words** (longer, passage text
  23 px so it fits without scrolling), read twice. New: the `pick` step can show a sentence (`sent: true`, items carry `sent` and `say`; more than two options
  wrap two per row) with `feedback: "wword"` (look-alike w-words went / want / what / were / was / saw, tips in `WTIP`; logged under fl1). New writing
  **read back and fix** (`readBack: true`): after Done, the phone reads her text exactly as typed and she can edit it; the item keeps `first_text`,
  `edited_after_reading`, `write_ms`, `fix_ms`, `first_stats`. ar / or re-taught (teach, rule, hear, read with jarn / torb, spell). Cold check of her S18 slips.
  The parent wrap-up reminds about 10 minutes of book reading off the phone each day (the parent agreed to this on 18 Nov).
- Session 19 result (21 Nov): story 'The red hat' read 1 cold 94% on marks (audio 90-94%), 19 wcpm; read 2 after the model read 99%, 46 wcpm.
  Cold pace still about 20 wcpm since S8, but repeated reading more than doubles it. want/went is the core w-word swap (story, pick step, quick words);
  pond -> 'puddle' (guessing by meaning). ar / or taught again and all right the same day (jarn, torb read for the first time): ph6 not_yet -> learning,
  check it cold in S20. Still not holding cold: queen, ou (sound, zoud), hut/hat by ear, boat/seat spelling. Read back and fix: she edits by sound
  (icecrim -> icecreim). Audio transcribed with whisper.cpp (pywhispercpp) and the model in data/models/. progress.json next_session now points to 20.
- Session 20 (training) is built from the Session 19 page (same engine, ids `s20-`). Story first, "The storm" (71 words), read twice; it carries
  the S19 ar / or words (farm, dark, start, barn, storm, short) as a cold check in real text. Cold check: ar / or in new words (shark, horn, star, sport,
  made-up zarp), queen, green, cloud; short u / a by ear (hut, mud, cut, fun); spelling park, corn, boat, seat. **want or went?**: 8 sentence items in the
  `pick` step (`feedback: "wword"`), mostly want / went, with an intro screen (want has an a, went has an e). ou / ow re-taught (teach, rule, hear with
  wrong spellings lowd / cou / rownd / nou / showt, read with made-up voud, spell out, loud, cow). `aiTip` / `teamSays` now say "ow" for cow, now, how, wow.
  Look-cover-write dropped (3/3 in S19) to keep it near 25 min (S19 took 34). Tested end to end at 412×915 in headless Chrome (playwright): no script errors,
  no sideways scroll, story fits without scrolling, result JSON checked.
- Session 20 result (21 Nov, 27 min): story 'The storm' read 1 cold 93% on marks (audio 90-93%), 19 wcpm; read 2 97%, 32 wcpm. ar / or held cold
  (shark, horn, star, sport, zarp 5/5; dark, storm, short in the story; barn missed, start shaky). hut / hat by ear 4/4; boat, seat right first try.
  want or went? 7/8 (when -> went), want read but slow (21 s). ou / ow 14/14 after re-teach, but cloud (cold) and loud (story) not read before it.
  New pattern: past-tense words read or written in another form (sat -> 'said' / 'sit', sang -> 'sing', went -> 'were', "Then it rains").
  Read back and fix: no change ('footboll' kept). No status changes. next_session now points to 21.
- Session 21 (training) is built from the Session 20 page (ids `s21-`). Story first, "The lost ball" (69 words), read twice, full of past-tense
  words (went, had, kicked, looked, found, jumped, sat, saw, sang) and ou / ow (out, round, found, brown). Cold check: cloud, sound, proud, made-up zoud,
  barn, start, corn, saw; cold spelling shout, round, brown, corn. NEW **yesterday words** (past tense, logged under wr15): a rule screen (sit → sat,
  jump → jumped, go → went), a `pick` step with `sent: true` where the phone says the sentence with "beep" for the gap (items carry `say` with beep and
  `full` with the word; the wword feedback speaks `full`, tips in `WTIP` as "Today I sit. Yesterday I sat."), then reading the past forms alone
  (sat, sang, ran, had, jumped, looked, played, kicked; `ed: true`). Read back and fix now asks her to point to each word and find ONE word to fix.
  No phonics teaching block and no hearing step (shorter). Summary keys: `past`, `past_read`. Tested end to end at 412×915 in headless Chrome: no errors,
  no sideways scroll.
- Session 21 result (21 Nov, evening, 31 min): story 'The lost ball' read 1 cold 91% (audio agrees), 17 wcpm; read 2 99%, 49 wcpm (best gain).
  5 of 6 story errors were ou / ow (out -> 'up', round, found, brown, down): ou does not hold in text even the day after re-teaching (cloud missed cold
  3 times). Past tense fixed: sat, sang, kicked, looked, jumped right in the story; yesterday words 8/8 in sentences and 8/8 alone. ar / or cold 3/3.
  Spelling: round -> 'roud', brown -> 'broun'. Read back with "find one word": changed 'prazate' -> 'prezet'. Status: ph11 learning -> secure.
  Session 22 is the last training before Re-check 4 (S23). progress.json next_session now points to 22.
- Session 22 (training, last before Re-check 4) is built from the Session 21 page (ids `s22-`). Story first, "The brown cow" (71 words, full of ou / ow:
  out, brown, cow, loud, found, round, ground, shout, mouse, down), read twice. Cold check cloud, ground, clown, now, torch, march, when. ou or ow? with a new
  rule card (ow before n: down, brown, town; `aiTip` / `teamSays` now cover -own), tap the spelling (6, wrong spellings broun / rownd / doun / clowd / toun /
  fownd), ou / ow **phrases** (`phrase: true`, fl5), spell round, brown, cloud, down; when or went? (6 sentence items, `feedback: "wword"`); quick words.
  Read-back checklist asks for a doing word in each sentence. Summary keys: `hear`, `phrases` (`not_smooth`), `spell`, `wpick`. Tested end to end at 412×915
  in headless Chrome: no errors, no sideways scroll, story fits without scrolling.
- Session 22 result (22 Nov, 39 min active + a 26-min pause between read 1 and the model read): story 'The brown cow' read 1 cold 96% on marks
  (audio 93-96%), 19 wcpm; read 2 100%, 41 wcpm. ou / ow in text much better (only loud missed; S21 missed most). Cold: cloud read at last; clown not.
  "ow before n" (brown, town) not yet: 'broun', 'toun'. when right alone and in sentences, but when -> 'what' in the story; quick words all read but slow
  (what 35 s). Writing: verbs in both sentences (swam, ate) and she fixed 'sooems' and 'watrmelen' herself after read back. No status changes.
  Next: Session 23 = Re-check 4. progress.json next_session now points to 23.
- Session 23 is **Re-check 4** (kind `recheck`), built from the Session 18 page (same steps, `check` / `single` on, ids `s23-`). Story "Under the tree"
  (level B, 54 words, read once, no pattern loaded); 17 new words for every pattern taught (`summary.words.by_pattern`; adds ue, ou, ow); the same four
  made-up words, the same 18 tricky words (`summary.tricky_same12` with s8 / s13 / s18 counts), the same 14 spellings (`before` = her S18 answer,
  `same10` = the first 10) and the same 6 hearing items as S18; free writing about a new picture (kite, wind, tree), no frame. The wrap-up story table
  compares with S18 / S13 / S8. The parent is asked to do it on its own day. Tested end to end at 412×915 in headless Chrome: no errors, no sideways scroll.
- Session 23 result (Re-check 4, 24 Nov, morning, own day, 23 min): cold story 'Under the tree' 98% (under), 22 wcpm (S18 91% / 20, S13 91% / 13,
  S8 95% / 21; audio 94-98%): best accuracy of the re-checks but pace still about 20 wcpm, word by word. Questions 3/3. New words 15/17 (bright, count
  not read). Alien words 4/4 (S18 2/4). Tricky 17/18 (what not read), first 12 11/12. Spelling 12/14: boat -> 'bout' again, seat -> 'saet'.
  By ear ship -> sheep. Free writing: 2 sentences, capitals and full stops, no help. Status: ph6, ph12, co7, sp2 -> secure.
- Session 24 (training) is built from the Session 22 page (ids `s24-`). Story "The boat at night" (69 words: igh night, high, bright, lights; ou out,
  count; what, under, ship, seat, boat, coat) read twice. Cold check bright, count, what, under, clown, boat, seat. igh rule (`RULE`, 3 cards) then igh
  words read by the parent-scored `s24-igh` step (night, light, right, high, bright, fright, sight, alien vight; summary key `igh`). Hear and tap long ee
  vs short i (ship/sheep, seat/sit, feel/fill, bin/bean, heat/hit; `aiTip` now gives a short-i tip). Phrases (fl5), spell boat, seat, night, count;
  what or when? (`wpick`, mostly what); quick words what, come, again, here, with, when. Tested end to end at 412×915 in headless Chrome: no errors,
  no sideways scroll. progress.json next_session now points to 24.
- Session 24 result (27 Nov, morning, 30 min + a 2-min pause): the page reloaded during the first story read and Start over was used (take 1, 130 s,
  not in readLog), so the scored read 1 was her second look: 'The boat at night' 96% (lots, count, under), 20 wcpm; read 2 99%, 46 wcpm. Cold check 7/7
  (bright, count, what, under, clown, boat, seat). igh 8/8 after the rule (vight too). By ear heat -> 'hit'. Spelling boat -> 'bout' a 4th time (ou / oa
  mix-up); seat right. what / when / want / went 6/6; quick words all read, faster. Writing: 2 sentences, past verbs, read back added 'the'. No status
  changes. No whisper model in the cloud (HuggingFace blocked, model only on the computer): audio got a pause analysis only.
- Session 25 (training) is built from the Session 24 page (ids `s25-`). Story "The goat on the road" (73 words: oa road, goat; ou out, loud, shout; bright,
  what, come, again, here, under; girl, her, bird as a before-teaching baseline for er / ir) read twice; `STORY.sents` regex now keeps "said the girl." with
  its quote. Writing with ➕ Then and ➕ At the end (three sentences). Cold check tight, might, mouth, shout, lots, under, what. **oa or ou?** rule card
  (`renderRule(done, R)` now takes the rule object: `RULE_OA`, `RULE_ER`), a spelling `pick` (`s25-oaou`, boat/bout, loud/load …; summary `oaou`), spell
  boat, coat, road, loud. Hear ee or short i with new pairs (heel/hill, feet/fit, peel/pill, seek/sick, heat/hit, leap/lip). NEW **er / ir / ur** (logged under
  ph6): teach her, bird, turn; rule; read her, fern, girl, bird, first, turn, hurt, alien zirm (summary `er`); `TEAMS`, `aiTip`, `teamSays` cover er / ir / ur.
  Phrases, quick words come, here, with, when, does, were. what-or-when pick dropped (6/6). Tested end to end at 412×915 in headless Chrome: no errors, no
  sideways scroll, story fits. progress.json next_session now points to 25.
- Session 25 result (28 Nov, midday, 43 min, page reloaded 3 times during writing): story 'The goat on the road' read 1 cold 97% (loud, goat), **28 wcpm**
  (first clear rise in cold pace since S8); read 2 99%, 43 wcpm. Writing: three sentences on her own. Cold check 7/7 (tight, might held). oa or ou? 5/6
  (toad -> toud); spelled boat, coat, road, loud 4/4. er / ir / ur 8/8 after teaching. Long ee vs short i by ear only 2/6 (both directions). Status: ph8, fl5 ->
  secure. Audio: the whisper model was staged from the computer (`data/models/` there) and transcribed in the cloud with pywhispercpp; S24 audio showed
  ship read as 'sheep', high -> 'hot', count -> 'crown'.
- Session 26 (training) is built from the Session 25 page (ids `s26-`). Story "The bird at the farm" (74 words: er / ir / ur her, first, bird, hurt, turn;
  ee / short i; toad, shout, does) read twice. Writing, three sentences. Cold check shirt, burn, church, alien vurt, loud, mouth, goat, does. **ee or i?**
  re-taught: `RULE_EE` (smile and hold / quick), hear-and-tap with `twice: true, rate: 0.65` on the pick step (each word said twice, slowly), then
  `s26-ee-read`: she reads ship, sheep, sit, seat, fill, feel, hit, heat aloud (parent listens for the vowel; summary `ee_read`). er / ir / ur **which spelling?**
  pick (`s26-erpick`: bird/burd, girl/gerl, turn/tirn, her/hur, first/furst, hurt/hirt). Cold spelling boat, soap, cloud, sheep. Quick words does, come,
  here, with, were, again. Phrases dropped (fl5 secure). Tested end to end at 412×915 in headless Chrome: no errors, no sideways scroll, story fits.
  progress.json next_session now points to 26. Re-check 5 = Session 28.
- Session 26 result (29 Nov, morning, 39 min, no reloads): story 'The bird at the farm' read 1 cold 92% on marks (toad, does, hurt, seat, turn, feels),
  20 wcpm (S25's 28 did not hold); audio about 85% (sheep -> 'ship', seat -> 'set', feels -> 'felt': long ee said short). Read 2 99%, 49 wcpm.
  er / ir / ur picks 6/6 but shirt not read cold, hurt / turn misread in the story. ee or i by ear 4/6; saying short i unclear. Cold spelling boat, soap,
  cloud, sheep 4/4. Quick words 2/6 (does, come, with, were). Writing: Done tapped after one sentence, the rest written in the fix stage (15.5 min).
  Status: sp3 -> secure; ph6 -> learning (er / ir / ur not holding; ar / or fine).
- **Bug found 29 Nov (parent):** the Welcome screen's visible text in S24–S26 still said the S22 line ("round or brown?"); only the spoken `msg` was
  updated. From S27 both come from one `INTRO = { say, html }` object in the content block: update INTRO for every new page.
- Session 27 (training, last before Re-check 5) is built from the Session 26 page (ids `s27-`). Story "The red shirt" (67 words: girl, shirt, her, first,
  hurt, turn; green, seat, feels; does, come, with, were) read twice. Writing: `minSents: 3` on the write item makes the first Done tap with fewer than
  3 sentences ask for more (the item keeps `nudged_at`); `with_end_mark` now ignores trailing emoji (♡). Cold check shirt, skirt, third, curl, alien jert,
  toad, does. **does / come / with / were** in sentences (`s27-wpick`, `feedback: "wword"`, `WTIP` is back in the content block; summary `wpick`).
  ee or i: new pairs by ear (twice, slowly), then the same 8 to say as S26. Spell her, bird, turn, seat. Quick words does, come, with, were, here, want.
  Tested end to end at 412×915 in headless Chrome: no errors, no sideways scroll, story fits, Welcome text checked. progress.json next_session now
  points to 27. Next: Session 28 = Re-check 5.
- Session 27 result (29 Nov, evening, the same day as S26, 29 min): story 'The red shirt' read 1 cold 91% on marks (were, swing, green, grass, turn,
  again), 22 wcpm; audio about 85%. Read 2 100%, **62 wcpm** (best read 2). Writing: three sentences with the buttons in 8.2 min (no nudge needed), fixed
  prezt -> present. Cold check 7/7 (shirt, skirt, third, curl, jert, toad, does). does / come / with / were 6/6 in sentences, quick words 6/6. ee or i by ear 5/6;
  saying the same 8 as S26: 8/8 (S26 4/8). Spelling her, bird, turn, seat 4/4. No status changes.
- Session 28 is **Re-check 5** (kind `recheck`), built from the Session 23 page (same steps, `check` / `single` on, ids `s28-`). Story "At the beach" (level B,
  61 words, read once, no pattern loaded); 20 new words for every pattern taught, now with er / ir / ur (`summary.words.by_pattern`); the same four alien
  words; the same 18 tricky words + does (`summary.tricky_same12` carries s8 / s13 / s18 / s23 counts); the same 14 spellings (`before` = her S23 answer;
  `same10` with s23_correct 9); the same 6 hearing items; free writing about a new picture (boy, dog, rain, umbrella), no frame. The wrap-up story table compares
  with S23 / S18 / S8. Its Welcome text ("Show-me day") is fixed in the page and matches the spoken line. Tested end to end at 412×915 in headless Chrome:
  no errors, no sideways scroll, story fits. progress.json next_session now points to 28.
- Session 28 result (Re-check 5, 29 Nov, 20:22, the THIRD session that day, 24 min): cold story 'At the beach' 93% on marks (his, water, far, from),
  17 wcpm (audio about 85-88%, word by word): S23 98% / 22, S18 91% / 20, S13 91% / 13, S8 95% / 21. New words 18/20 (crate, cloak; er / ir / ur 3/3),
  alien 4/4, tricky 19/19 (first 12: 12/12), spelling 13/14 and same 10: 10/10 (boat, seat fixed; jumped -> jomped), by ear 6/6, free writing 2 sentences /
  15 words. Status: fl1, ph6, ph7 -> secure. Word level is strong; first-read pace on new text (fl3) is the main gap. Ask for one session a day.
- Session 29 (training, first of a fluency block) is built from the Session 27 page (ids `s29-`). Story "The lost rabbit" (59 words, with two-syllable
  rabbit, garden, basket, eating, carrot as a baseline) read twice. **Beat your time:** a second passage step re-reads the S28 Re-check story once
  (`story: BEACH`, `single: true`; summary `reread` with `compare_s28`). **Speed words:** a third passage step with 24 known words as the "story"
  (`story: SPEED`, `level: "words"`; summary `speed`). Passage steps take `q1` for their first prompt. Writing (three sentences). NEW **two-syllable words**
  (ph10): teach sun·set, pic·nic, rab·bit, bas·ket; `RULE_2S` (cover half, read each part, put together); read kitten, napkin, carpet, insect, rocket,
  magnet, thunder, alien zimpot (summary `two`). Spell jumped, hunted, picnic, sunset (sp8, sp6). Quick words his, from, water, there, friend, have.
  Tested end to end at 412×915 in headless Chrome: no errors, no sideways scroll, all three passages fit. progress.json next_session now points to 29.
- Session 29 result (30 Nov, afternoon, the only session that day, 42 min): story 'The lost rabbit' read 1 cold 93% on marks (under, green, bush, basket),
  25 wcpm; audio about 85% (Pop -> 'Pip', garden -> 'ground', basket -> 'box', hug -> 'hog'). Read 2 100%, 62 wcpm. **Beat your time:** the S28 Re-check story
  a day later 93%, 34 wcpm (S28 cold 17): pace doubles on familiar text. Speed words 22/24 in 61 s (crate, cloak). Two-syllable words 7/8 after teaching
  (kitten not read, insect 98 s). Writing: three sentences but present tense after "Yesterday" (picks, goes). Spelling 1/4 first try (jump, honted, picnik).
  Questions 2/3 on first answers (one changed after ‹ Back). The zip upload carried an extra 9 KB speed-words take 1 (false start). No status changes.
- Session 30 (training, fluency block) is built from the Session 29 page (ids `s30-`). Story "The kitten in the rain" (60 words, many two-syllable words)
  read twice. Beat your time on the S29 rabbit story (`s30-read-rabbit-again`, summary `reread.compare_prev`). NEW **yesterday words** pick (`s30-ypick`,
  `feedback: "wword"`, sentences said with "beep", `WTIP` "Today she picks. Yesterday she picked."; summary `ypick`) before writing. The SAME 24 speed words
  as S29 (summary `speed.compare_prev`). Long words: rule card + 8 new words (insect, dentist, tablet, contest, goblin, velvet, plastic, alien bimtok).
  Spell jumped, hunted, picnic, magnet. Quick words water, friend, have, people, because, once. The parent is asked to tap every slip in read 1 (meaning-
  keeping swaps too), as the S29 audio showed more than was marked. Tested end to end at 412×915 in headless Chrome: no errors, no sideways scroll, all
  three passages fit. progress.json next_session now points to 30.
- Session 30 result (30 Nov, 20:54, the second session that day, 36 min + 21 min of pauses): story 'The kitten in the rain' read 1 cold 95% on marks
  (kitten, gave), 20 wcpm; audio about 85% (had -> 'has', began -> 'begun', gave -> 'got'). Read 2 98%, 51 wcpm. Beat your time on the S29 story 25 -> 53 wcpm.
  Speed words 22/24 in 62 s (S29 61 s): not moving. Yesterday words 5/6 (had -> have); writing all in the past (kicked, got, was). Long words 7/8 (goblin).
  Spelling jumped -> 'jump' again, picnic -> 'piknick'. Status: sp6 -> learning.
- Session 31 (training, fluency block) is built from the Session 30 page (ids `s31-`). Story "The cheeky monkey" (58 words) read twice; beat your time on the
  S30 kitten story (`s31-read-kitten-again`); 4 yesterday words that change (had, ate, made, came); writing (family drives to the beach); the same 24 speed
  words (3rd time); long words (goblin, velvet, plastic + blanket, hiccup, button, chicken, alien flintop); new `RULE_ED` card ("we say jumpt but write ed")
  right before spelling jumped, played, rabbit, basket; quick words water, after, every, many, any, again. Tested end to end at 412×915 in headless Chrome:
  no errors, no sideways scroll, all three passages fit. progress.json next_session now points to 31. S32 = last training, Re-check 6 = S33.
- Session 31 result (1 Dec, 18:34, the only session that day; about 35 min of work with a ~1 h 45 min break during speed words; the page was reloaded while
  paused, so the pause was lost and `active_sec` is too long): story 'The cheeky monkey' read 1 cold 93% on marks, 24 wcpm (audio about 89%); read 2 63 wcpm.
  Beat your time on the S30 story 20 -> 48 wcpm. **Speed words 36 s** (S30 62 s) but 21/24 (cloak 4th time, shout, chirp). Long words 8/8, all quick.
  Writing in the past on her own again (drove, ate, went). jumped, played right after the `RULE_ED` card; rabbit -> 'rabett'. Quick words water, many, any slow.
  Status: wr15 -> secure.
- Session 32 (training, last before Re-check 6) is built from the Session 31 page (ids `s32-`). Story "The frog in the pond" (58 words, many -ed words)
  read twice; beat your time on the S31 monkey story (`s32-read-zoo-again`); writing with NO yesterday-word hint; the same 24 speed words (4th time,
  "every word right"); long words COLD, no rule card (hamster, tennis, public, cobweb, mascot, alien pidnub); spell jumped, played, rabbit, kitten cold
  (no `RULE_ED` card); quick words water, many, any, every, after, people. Yesterday-word pick dropped (wr15 secure). Tested end to end at 412×915 in
  headless Chrome: no errors, no sideways scroll, all three passages fit. progress.json next_session now points to 32. Next: Session 33 = Re-check 6.
- Session 32 result (2 Dec, 20:10, the only session that day, 29 min, no pauses or reloads, felt great): story 'The frog in the pond' read 1 cold 93% on marks
  (her, away, wanted, smiled), 17 wcpm; audio about 80-85% (Kim -> 'Tim', plant -> 'pick', smiled -> 'smelt'). Read 2 100%, 47 wcpm. Beat your time on the S31
  monkey story 24 -> 62 wcpm. Speed words 22/24 in 47 s (S31 36 s; cloak, chirp). Long words cold 5/6 (pidnub). Writing: three sentences, all past with no hint,
  fixed fech -> fetch. Spelling cold 2/4 (played -> 'play', rabbit -> 'rabbet'). Quick words 6/6, all fast. No status changes.
- Session 33 is **Re-check 6** (kind `recheck`), built from the Session 28 page (same steps, `check` / `single` on, ids `s33-`). Story "A cake for Gran" (level B,
  60 words, read once); 17 new pattern words; NEW cold **long words** step (`s33-two`: cactus, problem, trumpet, absent, bandit, alien rontab; summary `two`);
  the same four alien words; the same 19 tricky words; NEW **speed words** passage (`s33-speed`, the same 24 as S29–S32, `story: SPEED`, `q1`; summary `speed`
  with S29–S32 compare); the same 14 spellings (`before` = her S28 answer) plus played and rabbit (`before` = S32); the same 6 hearing items; free writing about
  a new picture (girl, cookie, dog), no frame. The passage step now takes `q1` (as in S29). Wrap-up story table compares with S28 / S23 / S8 and shows speed words.
  Tested end to end at 412×915 in headless Chrome: no errors, no sideways scroll, story fits. progress.json next_session now points to 33.
- Session 33 result (Re-check 6, 5 Dec, 09:54, own day, 37 min, felt great): cold story 'A cake for Gran' 92% on marks (milk, kitchen, when, cut, best), 19 wcpm,
  word by word (audio about 80%: Gran -> 'grand', hot -> 'pot', hug -> 'cup'). New words 17/17, long words 6/6 but slow (bandit 118 s), alien 4/4, tricky 19/19,
  speed words 22/24 in 58 s, spelling 15/16 and same 10: 10/10 (rabbit -> 'rabbet' a 3rd time), by ear 6/6. Free writing: 2 sentences, the second did not make
  sense ("And the girl ate the dog."). Status: ph3, sp1 -> secure. Note: the story step id is `s33-read-kite` although the story is the cake one.
- Session 34 (training) is built from the Session 32 page (ids `s34-`). Story "The sock puppet" (54 words, her S33 slips milk, when, cut, soon, kitchen, hug, best)
  read twice; beat your time on the S33 Re-check story (`s34-read-cake-again`, `compare_prev` S33 read once); writing with read back and "does it make sense?"
  in the intro; the same 24 speed words (6th time); long words cold (helmet, wombat, sandal, tinsel, pocket, alien dinsop); NEW `RULE_DBL` card ("two letters
  in the middle": rab·bit, kit·ten, pup·pet) right before spelling rabbit, kitten, puppet, button (sp6); quick words when, could, there, here, what, many.
  Tested end to end at 412×915 in headless Chrome: no errors, no sideways scroll, all passages fit. progress.json next_session now points to 34.
  Next re-check = Session 38.
