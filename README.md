# Lesson 8 Ban-Doh — Digital Quiz

The quiz content from the Lesson 8 Ban-Doh live classroom quiz (the Digital Quiz app in Muse).

Source: `L8_Cloze_Tests_Student.pdf` — Integrated Cloze Tests and Reading Comprehension.
There are 80 question numbers (84 answer items) in total:

- **Questions 1–60 — Integrated Cloze Tests** in 6 passages: *My First Ban-Doh* (1–10), *Für Elise and the Garbage Truck* (11–20), *Darts, Shrimp, and Night-Market Fun* (21–30), *When the Ground Shook* (31–40), *Lights, Lanterns, and Rockets* (41–50), *Food Is Not Trash* (51–60). The original worksheet scored these out of 60.
- **Questions 61–70 — Reading Comprehension: *Taiwan Can Help*** (GSAT & TOEFL style): multiple choice (61–68), mixed fill-in questions (69–70).
- **Questions 71–80 — Reading Comprehension: *The Chipmaker the World Depends On*** (GSAT & TOEFL style): multiple choice (71–78), mixed fill-in questions (79–80).

All 84 answer items are auto-graded (76 multiple-choice + 8 fill-in); there are no written questions in this PDF edition. The total score is scaled to **100** — e.g. 42 correct out of 84 shows as 50 / 100. Per-section counts stay as raw numbers (cloze /60, reading /24) with their percentages shown alongside. (This PDF edition replaced the earlier Word edition, which had 82 question numbers including written questions 71 and 82.)

The source worksheet had no answer key. The correct answers and short explanations in `quiz.json` and `questions.md` were worked out from the passages.

## GitHub Pages 版（`index.html`）

`index.html` 是可以直接放在 GitHub Pages 上的靜態測驗網站，會讀取同目錄的 `quiz.json`：

- **自己練習**：個人作答、交卷後立即計分與顯示詳解，不需要連線。
- **我是老師**：建立教室，產生 6 位數代碼，開始／暫停／重新開放／結束測驗，並在同一頁看到即時儀表板（已加入、已交卷、平均分、排行榜、每題答對率）。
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

- 每次交卷（個人練習或教室測驗），只要有登入，就會把一筆作答紀錄存到 Firestore：`users/{uid}/attempts/{attemptId}`，欄位有 `uid`、`name`、`email`、`roomCode`（個人練習為 `solo`）、`createdAt`、`total`／`totalOutOf`（答對題數／84）、`cloze`／`clozeOutOf`（／60）、`reading`／`readingOutOf`（／24），以及完整的 `answers` 對照表（每題：學生答案、對錯、正確答案、詳解）。存的是原始答對題數，畫面上顯示的總成績會換算成滿分 100 分（例如答對 42／84 題顯示 50／100）。
- 登入後點「我的歷史成績」，會列出過去的作答（最新在前：日期、教室／個人練習、總成績滿分 100 分，旁邊也會顯示原始答對題數），點一下可以回看整份作答；「只看錯題」開關只顯示錯的題目，附正確答案和詳解。

### 老師匯出成績 CSV

- 老師儀表板上有「匯出成績 CSV」按鈕（只有老師帳號能用），會直接下載目前教室的成績，資料就是儀表板已載入的學生與作答，不需要再登入一次。
- 欄位順序：姓名、班級、座號、Email、總成績、總分100、答對題數、答對滿分84、克漏字、克漏字滿分60、克漏字百分比、閱讀、閱讀滿分24、閱讀百分比、完成時間，再接著每題一欄（Q1…Q68、Q69a／Q69b／Q69c、Q70、Q71…Q78、Q79a／Q79b／Q79c、Q80）：1＝答對、0＝答錯或未作答。總成績是換算成滿分 100 分的分數（答對題數 × 100 ÷ 84，四捨五入），原始答對題數另外有一欄，方便老師對照。
- CSV 用 UTF-8 加 BOM，Excel 開啟中文不會亂碼；欄位有逗號、引號或換行時會正確加上引號。檔名例如 `Lesson8-BanDoh-成績-123456-2026-12-11.csv`。
- 學生依班級、座號、姓名排序。

### 老師歷史成績

- 老師用老師帳號登入後，首頁會出現「老師歷史成績」按鈕，列出開過的所有教室（最新在前）：教室代碼、建立時間、狀態（大廳等候中／進行中／已暫停／已結束）、已加入人數、已交卷人數、平均分。
- 點一下教室可以回看該次測驗的排行榜、每題答對率，也可以再匯出 CSV；已結束的教室也可以回看。
- 教室是依照建立時記錄的老師帳號（`teacherUid`／`teacherEmail`）找出來的。Google 登入功能上線之後開的教室都有記錄；更早開的教室沒有記錄老師帳號，會改列出全部教室（老師只有一個帳號，正常來說都是你開的），頁面會顯示提醒。

### 一人只能繳交一次（教室測驗）

- 教室測驗每位學生（以 Google 帳號認）每個教室只能繳交一次：按「交卷」後會先跳出確認卡，顯示已作答幾題／84、還有幾題未作答，確認後才真的交卷（按「繼續作答」可以回去寫完）；交卷前會再檢查一次伺服器上的紀錄，確認還沒交過才存檔；交卷後答案會鎖住（不能再改、交卷按鈕停用、「重新作答」也按不動），重新加入同一間教室會看到「你已經繳交過這次測驗，不能重複繳交」和自己的分數，而不是一張新的考卷。以前的版本按一下交卷就直接交卷、沒有確認，如果只寫完第一篇就誤觸，後面七篇會直接顯示詳解而且不能再交——現在不會了。
- 連點交卷兩下也不會重複繳交（第一次點擊後會先鎖住，忽略短時間內的第二次點擊）。
- **學生不會在老師儀表板出現兩次**：學生在教室裡的紀錄文件編號就是他的 Google 帳號編號（`participants/{uid}`），所以不管連點加入、開兩個分頁、重新加入，寫入的都是同一份文件，不可能產生第二列。加入按鈕在加入進行中也會先停用，忽略第二次點擊。萬一舊資料裡已經有重複的紀錄（修復之前產生的），儀表板、老師歷史成績和 CSV 匯出都會自動合併成一人一列：已交卷的那筆優先，否則取作答最多、分數最高的那筆，已加入人數、已交卷人數和平均分都是用合併後的人數算的，所以數字和看到的列數一定對得上。
- 個人練習不受限制，可以重複練習，每次交卷都會再存一筆歷史成績。
- 老師在儀表板的排行榜上，已交卷的學生旁邊有「允許重交」按鈕：按下去會清除該學生在這間教室的作答和已交卷狀態，讓他可以再交一次（例如交錯了）。學生要重新整理或重新加入教室才會看到解鎖後的考卷。注意：學生自己歷史成績裡已經存下的那次作答不會被刪掉，重交後會再多存一筆。
- 老師按「結束測驗」時，正在作答的學生會自動交卷（這是為了讓分數和歷史成績能存下來），學生的畫面會直接顯示分數和詳解，上面會寫「老師已結束測驗，已自動交卷」，不會只停在大廳的「測驗已結束」畫面看不到分數。已交卷後切換文章，題目是真的鎖住的（不是看起來可以點、點了卻沒反應）。
- ⚠️ 提醒：目前 Firestore 的 `rooms`／`participants`／`answers` 規則是課堂用的開放讀寫，所以「只能交一次」是寫在網頁程式裡的檢查，熟悉 Firestore 的人直接寫資料庫還是繞得過去；要真正從伺服器端擋下來，需要收緊安全性規則（課後處理）。

### 老師回到教室（按「回到首頁」不會弄丟教室）

- 老師建立教室或從歷史成績回到進行中的教室時，瀏覽器會記住這間教室的代碼（存在本機 `localStorage`，只有老師自己的瀏覽器看得到）。
- 老師儀表板上的按鈕現在寫「回到首頁（教室繼續進行）」：按下去只是回到首頁，教室還在進行，學生可以繼續作答；回到首頁後會出現「回到目前教室（代碼 XXXXXX）」的卡片，點一下就回到即時儀表板，狀態和人數都是最新的。
- 教室結束時才會忘記這間教室（回到首頁後不會再出現「回到目前教室」）。
- 「老師歷史成績」裡進行中的教室會排在最前面，標示「進行中，點我回到教室」，點下去是回到即時儀表板（會重新連線），不是看舊的快照；已結束的教室點下去才是看過去的成績和匯出 CSV。

### Firebase 設定（教室模式需要）

教室模式使用 Firebase Firestore 即時同步，專案為 **Lesson 8 Ban-Doh Digital Quiz**（專案 ID：`lesson-8-ban-doh-digital-quiz`），**只使用免費 Spark 方案**，不要升級到 Blaze。`index.html` 裡的 `FIREBASE_CONFIG` 已填好網頁應用程式設定。

### Firestore 資料結構

- `rooms/{6 位數代碼}`：教室文件，欄位有 `code`、`title`、`status`（`lobby`／`live`／`paused`／`ended`）、`teacherName`、`teacherEmail`、`teacherUid`、`createdAt`。
- `rooms/{代碼}/participants/{uid}`：學生，文件編號就是該學生的 Google 帳號編號（`uid`），所以一人一列，不會重複；欄位有 `name`、`classLabel`、`seat`、`uid`（Google 帳號，用來認「一人只能繳交一次」）、`email`、`joinedAt`、`answeredCount`、`score`、`finished`、`finishedAt`。`score` 存的是原始答對題數（滿分 84 題），畫面上顯示時會換算成滿分 100 分。
- `rooms/{代碼}/answers/{participantId}_{questionId}`：每一題作答，欄位有 `participantId`、`questionId`、`number`、`part`、`answer`、`correct`、`score`、`updatedAt`。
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
5. The teacher dashboard updates live with who has joined and finished, the average score, a leaderboard, per-student answer grids, and accuracy per question. The teacher can pause, end, reopen, reset, or delete the room.

## Files

- `index.html` — GitHub Pages 靜態測驗網站：個人練習＋Firebase 教室同步（老師建立教室、學生輸入代碼加入、即時儀表板）＋Google 登入、學生歷史成績／錯題回顧、老師匯出成績 CSV、老師歷史成績（回看過去教室）、一人只能繳交一次（教室測驗）＋老師「允許重交」。使用 Firebase JS SDK（compat 版，固定版本 10.12.2：app、firestore、auth）。
- `.nojekyll` — 讓 GitHub Pages 正確提供 `quiz.json` 等檔案。
- `README.md` — this file: what the quiz is and how the live room works.
- `quiz.json` — machine-readable data for all 80 questions: passage title and full passage text, question number, prompt / blank context, options A–D where applicable, correct answer, answer type (`multiple-choice` or `fill-in`), and a short explanation for multiple-choice and fill-in answers. Fill-in questions 69 and 79 are split so each blank is a separate item, so there are 84 answer items for the 80 question numbers. All 84 items are auto-graded; the total score is scaled to 100 (correct × 100 ÷ 84, rounded).
- `questions.md` — the same quiz in human-readable Markdown: full passages, questions and options, with an answer key and explanations at the end.

## Notes

- No room code, credentials, or student data are included in this repository.
- If a question or answer needs correcting, edit `quiz.json` and `questions.md` together so the two stay in sync.

## 學生進度（老師版，L9 Language Arts Pack 格式）

學生用 Google 登入後，不管是自己練習還是教室模式，作答進度都會同步到
Firestore `quizProgress/{uid}` 的 `banDoh` 欄位（班級、座號、姓名、完成率、
目前答對／分數、各部分已答題數、錯題、狀態、最後活動；同步 debounce 約 3 秒，
交卷時立即同步）。老師帳號登入後，首頁會出現「學生進度」按鈕，開啟即時表格：
已同步人數、平均完成率、已交卷／作答中人數，依班級篩選、搜尋、排序，
點一列看錯題明細，並可匯出進度 CSV。學生看不到這個按鈕，老師帳號不會被
當成學生同步。原本的教室房間、即時儀表板、歷史成績與 CSV 都不變。

需要多加一條 Firestore 規則（與既有規則並排，不要刪舊的）：

```js
match /quizProgress/{uid} {
  allow read: if request.auth != null
    && (request.auth.uid == uid || request.auth.token.email == 'juno@cmsh.cyc.edu.tw');
  allow write: if request.auth != null && request.auth.uid == uid;
}
```

這條規則同時供 Lesson 9 Eponyms 測驗（`eponyms` 欄位）使用，加一次即可。
在規則發布之前，登入與作答照常，頁面上會顯示進度同步暫停提示。
