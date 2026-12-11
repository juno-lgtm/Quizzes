# Lesson 8 Ban-Doh — Digital Quiz

The quiz content from the Lesson 8 Ban-Doh live classroom quiz (the Digital Quiz app in Muse).

Source: `L8_Cloze_Tests_Student__2___1.docx` — Integrated Cloze Tests and Reading Comprehension.
There are 82 question numbers in total:

- **Questions 1–60 — Integrated Cloze Tests** in 6 passages: *My First Ban-Doh* (1–10), *Für Elise and the Garbage Truck* (11–20), *Darts, Shrimp, and Night-Market Fun* (21–30), *When the Ground Shook* (31–40), *Lights, Lanterns, and Rockets* (41–50), *Food Is Not Trash* (51–60). The original worksheet scored these out of 60.
- **Questions 61–71 — Reading Comprehension: *Taiwan Can Help*** (GSAT & TOEFL style): multiple choice (61–68), mixed fill-in questions (69–70), and one written question (71).
- **Questions 72–82 — Reading Comprehension: *The Chipmaker the World Depends On*** (GSAT & TOEFL style): multiple choice (72–79), mixed fill-in questions (80–81), and one written question (82).

The source worksheet had no answer key. The correct answers and short explanations in `quiz.json` and `questions.md` were worked out from the passages.

## GitHub Pages 版（`index.html`）

`index.html` 是可以直接放在 GitHub Pages 上的靜態測驗網站，會讀取同目錄的 `quiz.json`：

- **自己練習**：個人作答、交卷後立即計分與顯示詳解，不需要連線。
- **我是老師**：建立教室，產生 6 位數代碼，開始／暫停／重新開放／結束測驗，並在同一頁看到即時儀表板（已加入、已交卷、平均分、排行榜、每題答對率、寫作題作答）。
- **我是學生**：輸入 6 位數教室代碼＋姓名加入，先在大廳等老師開始，開始後逐篇作答；選擇題與填空題作答會即時同步，交卷後顯示分數與詳解。

### Firebase 設定（教室模式需要）

教室模式使用 Firebase Firestore 即時同步，專案為 **Lesson 8 Ban-Doh Digital Quiz**（專案 ID：`lesson-8-ban-doh-digital-quiz`），**只使用免費 Spark 方案**，不要升級到 Blaze。

使用前，請到 Firebase Console → 專案設定 → 你的應用程式 → 網頁應用程式，複製設定值，填入 `index.html` 最上方 `FIREBASE_CONFIG` 的 `apiKey`、`authDomain`、`storageBucket`、`messagingSenderId`、`appId`、`measurementId`（`projectId` 已填好）。設定未填好時，頁面會顯示提醒，教室模式無法使用，但個人練習不受影響。

### Firestore 資料結構

- `rooms/{6 位數代碼}`：教室文件，欄位有 `code`、`title`、`status`（`lobby`／`live`／`paused`／`ended`）、`teacherName`、`createdAt`。
- `rooms/{代碼}/participants/{participantId}`：學生，欄位有 `name`、`classLabel`、`seat`、`joinedAt`、`answeredCount`、`score`、`finished`。
- `rooms/{代碼}/answers/{participantId}_{questionId}`：每一題作答，欄位有 `participantId`、`questionId`、`number`、`part`、`answer`、`correct`、`score`、`updatedAt`。寫作題（Q71、Q82）`correct`／`score` 為空，等老師批改。

資料庫目前是空的，集合會在寫入第一筆資料時自動建立。

⚠️ **安全性規則提醒**：已發布的 Firestore 規則對 `rooms`、`participants`、`answers`（含子集合）開放讀寫，方便課堂使用。課後請收緊規則（例如只允許特定網域或加上驗證），不要長期保持完全開放。

## How the live room works

This repository holds the quiz *content* as text. The live quiz itself runs in the Digital Quiz app in Muse:

1. The teacher creates a room in the app and gets a 6-digit join code.
2. Students open the same Digital Quiz page, tap **“I’m a student”**, enter the 6-digit code and their name (class and seat number are optional), and wait in the lobby.
3. The teacher starts the quiz. Students answer passage by passage.
4. Multiple-choice and fill-in answers are graded instantly, with the correct answer and a short explanation shown.
5. The teacher dashboard updates live with who has joined and finished, the average score, a leaderboard, per-student answer grids, written responses, and accuracy per question. The teacher can pause, end, reopen, reset, or delete the room.

Questions 71 and 82 are written answers for teacher review. They are **not auto-graded** — students' responses are collected for the teacher to read and mark, and a model answer is given in `quiz.json` and in the answer key in `questions.md` as a guide.

## Files

- `index.html` — GitHub Pages 靜態測驗網站：個人練習＋Firebase 教室同步（老師建立教室、學生輸入代碼加入、即時儀表板）。使用 Firebase JS SDK（compat 版，固定版本 10.12.2）。
- `.nojekyll` — 讓 GitHub Pages 正確提供 `quiz.json` 等檔案。
- `README.md` — this file: what the quiz is and how the live room works.
- `quiz.json` — machine-readable data for all 82 questions: passage title and full passage text, question number, prompt / blank context, options A–D where applicable, correct answer, answer type (`multiple-choice`, `fill-in`, or `written`), and a short explanation for multiple-choice and fill-in answers. Fill-in questions 69, 70, 80, and 81 are split so each blank is a separate item, so there are 86 answer items for the 82 question numbers. Written questions 71 and 82 include a model answer.
- `questions.md` — the same quiz in human-readable Markdown: full passages, questions and options, with an answer key and explanations at the end.

## Notes

- No room code, credentials, or student data are included in this repository.
- If a question or answer needs correcting, edit `quiz.json` and `questions.md` together so the two stay in sync.
