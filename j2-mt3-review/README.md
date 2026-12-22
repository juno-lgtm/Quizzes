# 國二英文 MT3 Review — Digital Quiz

Live classroom digital review test compiled 2026-12-22 from five sources
Jade supplied: `J2-2025-MT3_Review.docx`, December Key Words (LTE 12/1–12/31),
Hanlin Unit 5 / Unit 6 tests, and the Kami U10–12 handout (BB).
Overlapping targets (spend/take/cost/pay, clothing vocabulary) are tested once.

- **Live:** https://juno-lgtm.github.io/Quizzes/j2-mt3-review/
  (subfolder of `juno-lgtm/Quizzes`; the Lesson 8 root quiz is untouched.)
- **150 questions, 100 points.** Part 1 Spelling 20 (0.5 pt each),
  Part 2 Vocabulary 30 (Ivy & LTE + December Key Words, 0.5 pt),
  Part 3 Grammar I 20 (Hanlin Unit 5–6, 0.5 pt),
  Part 4 Grammar II 30 (BB U10–12 patterns, 0.5 pt),
  Part 5 Cloze 15 (wildlife + The Gift of the Magi, 1 pt),
  Part 6 Reading 20 (Valentine's Day, grocery bags, field-trip vote chart,
  street map, summer sale, aspen trees, 1 pt),
  Part 7 Sentence Patterns 15 (translations/rewrites with key-element
  參考分，教師可複核， plus correct-sentence choices, 1 pt).
  Score shown directly as X/100 with raw correct count; every item has a
  Chinese explanation in post-submit review.
- **Modes:** self-practice (repeatable), live classroom room (6-character
  code, one submission per Google account, teacher can allow resubmission),
  teacher dashboard + 學生進度 progress view + CSV export.
  Only `juno@cmsh.cyc.edu.tw` is teacher.
- **Backend:** Firebase project **J2 Junior-2 MT3 Review**
  (`jade-j2-mt3-review`), free Spark plan only — this quiz's own dedicated
  project per Jade's standard setup (Google sign-in only, Firestore
  asia-east1, tightened signed-in-only rules). quizId
  `j2-mt3-review-2025-1`; progress syncs to `quizProgress/{uid}` field
  `j2Mt3Review2025`.
- **Corrections to source material** (see `questions.md` for detail):
  the J2 Review field-trip reading key in the source header (B, D) does not
  fit its own vote chart — Penghu has the most votes (34%) and Jun 24–27 is
  three nights, so Q124 = A and Q125 = C here. Also fixed
  "between you and I" → "between you and me", cloze "That it" → "That is".
  Flawed handout items (two defensible answers, garbled options) were left out.
- **Files:** `index.html` (self-contained; question data + images embedded),
  `quiz.json` (same data, structured), `questions.md` (teacher map:
  answer + source for every question, corrections, omissions).
