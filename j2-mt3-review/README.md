# 國二英文 MT3 Review Practice Test（2026）— Digital Quiz

Online active test digitized 2026-12-23 from Jade's student paper
`2026_J2_MT3_Review_Practice_Test_-_Student.docx`, replacing the earlier
compiled J2 MT3 Review at the same link. Stems, options, passages, word
bank and the Winter Street Market map match the paper; every answer was
checked against its passage, deals table and map.

- **Live:** https://juno-lgtm.github.io/Quizzes/j2-mt3-review/
  (subfolder of `juno-lgtm/Quizzes`; the Lesson 8 root quiz is untouched.)
- **150 questions, 150 points (1 point each),** as on the paper:
  Part I Vocabulary in Context 40 (Ivy U28–32 + LTE 12/1–1/15),
  Part II Cloze 25 (Gift of the Magi / flame tree / red crabs),
  Part III Fill in the Blanks 20 (word bank 10 + one-word 10),
  Part IV Reading Comprehension 20 (butterflies, Winter Street Market
  map + deals, Zoe, class pet debate),
  Part V Spelling 20 (Hanlin Units 5–6 + Units 10–12),
  Part VI Sentence Patterns 25 (choose 10, rewrite 8, translation 7).
  Score shown as X/150 with a /100 conversion and raw fully-correct
  count; every item has a Chinese explanation in post-submit review.
  Q136–150 sentences are key-element auto-checked 參考分 (contractions,
  numerals and wording variants accepted); sentence text is stored for
  teacher regrading.
- **Modes:** self-practice (repeatable), live classroom room (6-character
  code, one submission per Google account, teacher can allow
  resubmission), teacher dashboard + 學生進度 progress view + CSV export.
  Only `juno@cmsh.cyc.edu.tw` is teacher. Early submit warns by part;
  part rail sits beside the questions; passages stand side by side on
  tablets/computers and collapse on narrow phones.
- **Backend:** Firebase project **J2 Junior-2 MT3 Review**
  (`jade-j2-mt3-review`), free Spark plan only, Google sign-in only,
  Firestore asia-east1, tightened signed-in-only rules — unchanged from
  the previous edition. New quizId `j2-mt3-review-2026-practice` and
  progress field `j2Mt3Review2026`, so old-edition rooms, history and
  progress do not mix with this paper's numbering.
- **Files:** `index.html` (self-contained; question data + map embedded),
  `quiz.json` (same data, structured), `questions.md` (teacher map:
  answer + explanation + source for every question).
