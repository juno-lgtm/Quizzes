# 國一英文 2026-1 MT3 Review — Digital Quiz

Live classroom digital version of Jade's 2026-1 MT3 Review student paper
(Concordia Middle School 國一英文， GB Book 1 U9–11 · Hanlin L5–R3 · Ivy U5–6),
regenerated 2026-12-20, replacing the earlier 80-item fused version at the
same link.

- **Live:** https://juno-lgtm.github.io/Quizzes/j1-mt3-infused/
- **133 questions, 100 points.** Part A Listening 50% (Q1–50: A1 Pictures,
  A2 Hanlin, A3 GB; ▶ Listen buttons only — no show-text/transcript
  toggle (removed 2026-12-20 at Jade's request, so listening text cannot
  be displayed before submit; if a device cannot play audio, students are
  told to ask the teacher). Listening question stems Q6–10 and Q16–50
  are not shown before submit — students hear each question via its own
  ▶ Listen button (passage groups also have a passage Listen button);
  stems appear in post-submit review), Part B Reading & Writing 50% (Q51–133:
  B1 Ivy 0.5 pt, B2 Reading, B3 Spelling 0.5 pt whole-word exact match,
  B4 Fill 0.5 pt exact/case-sensitive, B5 Sentences key-element 參考分，
  教師可複核）. Score shown directly as X/100 with raw correct count.
- **Modes:** self-practice (repeatable), live classroom room (6-digit code,
  one submission per Google account, teacher can allow resubmission),
  teacher dashboard + 學生進度 progress view + CSV export.
  Only `juno@cmsh.cyc.edu.tw` is teacher.
- **Backend:** Firebase project **J1 Junior-1 MT3 Review**
  (`jade-j1-mt3-review`), free Spark plan only — this quiz's own dedicated
  project, split 2026-12-21 from the shared `lesson-8-ban-doh-digital-quiz`
  project (old rooms/records remain in the old project). quizId
  `j1-mt3-review-2026-1`; progress syncs to `quizProgress/{uid}` field
  `j1Mt3Review2026`.
  Old 80-item rooms/records remain under quizId `j1-mt3-infused` and do not
  mix with new rooms. Already-open pages keep the old version until refresh.
- **Files:** `index.html` (self-contained; question data + images embedded),
  `quiz.json` (same data, structured), `questions.md` (teacher map: new #
  ← source paper/section/#, keys, weighting, listening scripts).
- Printable student/teacher files for the 133-question version are in
  `~/workspace/j1-mt3-infused-printable/output/`
  (J1_MT3_Review_2026-1_Student/Teacher .docx/.pdf); the student paper
  likewise shows no listening stems/scripts for Q1–50, only "(Listen.)",
  locator lines/images and options. Updated 2026-12-20 at Jade's request:
  Q6–10, Q16–50 stems hidden in both digital and printable student versions,
  and the digital show-text toggle removed.
