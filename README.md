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

### 手機使用（文章可收起＋計時／進度列）

- 每篇文章上方有一個「收起文章 ▲／展開文章 ▼」按鈕，只收起文章內文，題目一直看得到，收起也不會弄丟已填的答案。手機（寬度 700px 以下）開始作答時文章預設收起，點一下標題就能展開；電腦版預設展開，學生自己按了收起才會收起，切換文章分頁後選擇會保留。
- 作答時頁面最上方有一條固定（sticky）的進度列，捲動時一直看得到：用時（mm:ss，從開始作答／老師開始測驗起算，交卷時停住，重新作答歸零重計）、已答幾題／84（自動計分題），下面還有一條進度條。手機和電腦都一樣。
- 老師儀表板的表格在手機上會在卡片內橫向捲動，不會撐破頁面；選項、按鈕都維持至少 44–48px 的點擊高度。

- 頁面上有「使用 Google 登入」按鈕（Firebase Auth，Google 登入，免費 Spark 方案）。登入後會顯示姓名／Email 和「登出」按鈕。
- **老師身分只有一個帳號：`juno@cmsh.cyc.edu.tw`**。只有用這個 Google 帳號登入，才能建立教室、開始／結束測驗和匯出成績 CSV；其他帳號登入都是學生身分，不能用老師模式。
- **學生用教室模式也要 Google 登入**（任何 Google 帳號都可以）。學生輸入 6 位數教室代碼＋姓名加入，作答即時同步。
- **自己練習不用登入**，但登入後每次交卷也會存到歷史成績。
- Google 登入提供者已在 Firebase Console 開啟，授權網域包含 `juno-lgtm.github.io` 和 `localhost`。

### 學生歷史成績與錯題回顧

- 每次交卷（個人練習或教室測驗），只要有登入，就會把一筆作答紀錄存到 Firestore：`users/{uid}/attempts/{attemptId}`，欄位有 `uid`、`name`、`email`、`roomCode`（個人練習為 `solo`）、`createdAt`、`total`／`totalOutOf`（／84）、`cloze`／`clozeOutOf`（／60）、`reading`／`readingOutOf`（／24），以及完整的 `answers` 對照表（每題：學生答案、對錯、正確答案、詳解）。
- 登入後點「我的歷史成績」，會列出過去的作答（最新在前：日期、教室／個人練習、總成績），點一下可以回看整份作答；「只看錯題」開關只顯示錯的題目，附正確答案和詳解。寫作題 Q71、Q82 會顯示你的作答和參考答案。

### 老師匯出成績 CSV

- 老師儀表板上有「匯出成績 CSV」按鈕（只有老師帳號能用），會直接下載目前教室的成績，資料就是儀表板已載入的學生與作答，不需要再登入一次。
- 欄位順序：姓名、班級、座號、Email、總成績、總分84、克漏字、克漏字滿分60、閱讀、閱讀滿分24、完成時間、Q71作答、Q82作答，再接著每題一欄（Q1…Q68、Q69a／Q69b／Q69c、Q70、Q71、Q72…Q79、Q80a／Q80b／Q80c、Q81、Q82）：自動計分題 1＝答對、0＝答錯或未作答，寫作題 Q71／Q82 那欄留空（文字寫在 Q71作答／Q82作答欄）。
- CSV 用 UTF-8 加 BOM，Excel 開啟中文不會亂碼；欄位有逗號、引號或換行時會正確加上引號。檔名例如 `Lesson8-BanDoh-成績-123456-2026-12-11.csv`。
- 學生依班級、座號、姓名排序。

### Firebase 設定（教室模式需要）

教室模式使用 Firebase Firestore 即時同步，專案為 **Lesson 8 Ban-Doh Digital Quiz**（專案 ID：`lesson-8-ban-doh-digital-quiz`），**只使用免費 Spark 方案**，不要升級到 Blaze。`index.html` 裡的 `FIREBASE_CONFIG` 已填好網頁應用程式設定。

### Firestore 資料結構

- `rooms/{6 位數代碼}`：教室文件，欄位有 `code`、`title`、`status`（`lobby`／`live`／`paused`／`ended`）、`teacherName`、`createdAt`。
- `rooms/{代碼}/participants/{participantId}`：學生，欄位有 `name`、`classLabel`、`seat`、`joinedAt`、`answeredCount`、`score`、`finished`。
- `rooms/{代碼}/answers/{participantId}_{questionId}`：每一題作答，欄位有 `participantId`、`questionId`、`number`、`part`、`answer`、`correct`、`score`、`updatedAt`。寫作題（Q71、Q82）`correct`／`score` 為空，等老師批改。
- `users/{uid}/attempts/{attemptId}`：學生歷史成績（見上），只有該學生本人可讀寫。

### Firestore 安全性規則（歷史成績需要新增）

目前已發布的規則只開放 `rooms`、`participants`、`answers`，**歷史成績還需要加一條，否則「我的歷史成績」存不進去也讀不到**。請在 Firebase Console → Firestore Database → 規則，加入以下規則後發布（與現有規則並列，放在 `match /databases/{database}/documents {` 裡面）：

```js
match /users/{uid}/attempts/{attemptId} {
  allow read, write: if request.auth != null && request.auth.uid == uid;
}
```

這條規則的意思是：只有登入的使用者本人，才能讀寫自己 `uid` 下的歷史作答紀錄；老師帳號也不能直接讀其他學生的歷史紀錄（老師看成績請用教室儀表板和 CSV 匯出）。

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

- `index.html` — GitHub Pages 靜態測驗網站：個人練習＋Firebase 教室同步（老師建立教室、學生輸入代碼加入、即時儀表板）＋Google 登入、學生歷史成績／錯題回顧、老師匯出成績 CSV。使用 Firebase JS SDK（compat 版，固定版本 10.12.2：app、firestore、auth）。
- `.nojekyll` — 讓 GitHub Pages 正確提供 `quiz.json` 等檔案。
- `README.md` — this file: what the quiz is and how the live room works.
- `quiz.json` — machine-readable data for all 82 questions: passage title and full passage text, question number, prompt / blank context, options A–D where applicable, correct answer, answer type (`multiple-choice`, `fill-in`, or `written`), and a short explanation for multiple-choice and fill-in answers. Fill-in questions 69, 70, 80, and 81 are split so each blank is a separate item, so there are 86 answer items for the 82 question numbers. Written questions 71 and 82 include a model answer.
- `questions.md` — the same quiz in human-readable Markdown: full passages, questions and options, with an answer key and explanations at the end.

## Notes

- No room code, credentials, or student data are included in this repository.
- If a question or answer needs correcting, edit `quiz.json` and `questions.md` together so the two stay in sync.
