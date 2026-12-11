# Lesson 8 Ban-Doh — Digital Quiz

The quiz content from the Lesson 8 Ban-Doh live classroom quiz (the Digital Quiz app in Muse).

Source: `L8_Cloze_Tests_Student__2___1.docx` — Integrated Cloze Tests and Reading Comprehension.
There are 82 question numbers in total:

- **Questions 1–60 — Integrated Cloze Tests** in 6 passages: *My First Ban-Doh* (1–10), *Für Elise and the Garbage Truck* (11–20), *Darts, Shrimp, and Night-Market Fun* (21–30), *When the Ground Shook* (31–40), *Lights, Lanterns, and Rockets* (41–50), *Food Is Not Trash* (51–60). The original worksheet scored these out of 60.
- **Questions 61–71 — Reading Comprehension: *Taiwan Can Help*** (GSAT & TOEFL style): multiple choice (61–68), mixed fill-in questions (69–70), and one written question (71).
- **Questions 72–82 — Reading Comprehension: *The Chipmaker the World Depends On*** (GSAT & TOEFL style): multiple choice (72–79), mixed fill-in questions (80–81), and one written question (82).

The source worksheet had no answer key. The correct answers and short explanations in `quiz.json` and `questions.md` were worked out from the passages.

## How the live room works

This repository holds the quiz *content* as text. The live quiz itself runs in the Digital Quiz app in Muse:

1. The teacher creates a room in the app and gets a 6-digit join code.
2. Students open the same Digital Quiz page, tap **“I’m a student”**, enter the 6-digit code and their name (class and seat number are optional), and wait in the lobby.
3. The teacher starts the quiz. Students answer passage by passage.
4. Multiple-choice and fill-in answers are graded instantly, with the correct answer and a short explanation shown.
5. The teacher dashboard updates live with who has joined and finished, the average score, a leaderboard, per-student answer grids, written responses, and accuracy per question. The teacher can pause, end, reopen, reset, or delete the room.

Questions 71 and 82 are written answers for teacher review. They are **not auto-graded** — students' responses are collected for the teacher to read and mark, and a model answer is given in `quiz.json` and in the answer key in `questions.md` as a guide.

## Files

- `README.md` — this file: what the quiz is and how the live room works.
- `quiz.json` — machine-readable data for all 82 questions: passage title and full passage text, question number, prompt / blank context, options A–D where applicable, correct answer, answer type (`multiple-choice`, `fill-in`, or `written`), and a short explanation for multiple-choice and fill-in answers. Fill-in questions 69, 70, 80, and 81 are split so each blank is a separate item, so there are 86 answer items for the 82 question numbers. Written questions 71 and 82 include a model answer.
- `questions.md` — the same quiz in human-readable Markdown: full passages, questions and options, with an answer key and explanations at the end.

## Notes

- No room code, credentials, or student data are included in this repository.
- If a question or answer needs correcting, edit `quiz.json` and `questions.md` together so the two stay in sync.
