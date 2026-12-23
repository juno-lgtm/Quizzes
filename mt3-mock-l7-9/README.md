# Mock 3rd Monthly Test L7~L9（加強版）— Digital Quiz

數位化、稍微加難的 Mock 3rd Monthly Test（LT B2 L7~L9 + R3、RIU U49, 04, 10, 22），
放在 `quizzes` repo 的 `mt3-mock-l7-9/` 子資料夾，**不影響** repo 根目錄的 Lesson 8 Ban-Doh quiz。

- `index.html` — 自足頁面（僅 Firebase CDN；題目資料內嵌，也可直接開檔自己練習）
- `quiz.json` — 結構化題目資料（含加強版修改清單與答案總表）
- `questions.md` — 教師版全文（加強版題目、答案、中文解析、修改清單）

## 內容與配分（共 80 分；聽力 20% 另行施測）

8 個部分 A–H、61 題：A Vocabulary 15、B Cloze（Braille）8、C Fill-in（Night Market，選項 A–BC、2 個不用）8、
D Discourse（Austronesian，句子選項 A–E、1 個不用）4、E Reading 10（三篇文章）、
F Mixed（astronaut）4（Q46 單選、Q47 雙選 B+E 各 1 分多選扣 0.5、Q48 單選、Q49 填 restriction）、
G Spelling 10（給首尾字母、寫全字）、H Translation 2。
配分：A 15、B 8、C 8、D 4、E 20、F 7、G 10、H 8。成績顯示 X/80 與換算 Y/100、各部分分數與錯題解析。

加強方式：目標字彙／句型／文章／配分／**正確答案字母**與原卷相同，只換上較接近的干擾選項
（同詞性、同語意場、反義陷阱、文章原字眼的過度推論等），每題仍只有一個正解。
逐題修改見 `questions.md` 的「加強版修改清單」。

H 翻譯以關鍵要素（Upon/On + V-ing、couldn’t wait、authentic Taiwanese snacks；
unless、give it a try、never know、broaden your horizons）自動給**參考分**，
標示「參考分，教師可複核」；學生翻譯原文會出現在老師進度詳情與 CSV，方便複核改分。

## 教室功能（與既有 quiz 相同模式）

- Google 登入；只有老師帳號 `juno@cmsh.cyc.edu.tw` 能建立／結束教室、開放重交、看學生進度、匯出 CSV。
- 老師建立教室取得代碼，學生登入後輸入代碼加入；教室文件帶 `quizId: "mt3-mock-l7-9"`，
  學生加入時會檢查，拿其他 quiz 的代碼會被擋下，老師歷史也只列本測驗的教室。
- 教室模式每帳號只能交卷一次（老師可開放重交）；自己練習可重複，交卷後看解析。
- 交卷確認顯示已答題數；未寫完會以紅字列出未完成的部分，「繼續作答」為主要按鈕。
- Parts 1–7 底部有醒目的「下一部分 ▶ Next part」與「第 X / 8 部分」進度；Part 8 有最後一部分提醒。
- 左側 Part 欄（手機只顯示 A–H 與已答數，不遮題目）；寬螢幕文章與題目左右並排、文章固定可捲，
  手機上下排列、文章可收合。
- 老師結束教室時，學生自動交卷並看到成績。
- 學生登入後，進度（自己練習或教室模式）同步到 Firestore `quizProgress/{uid}` 的 **`mt3Mock`** 欄位
  （班級／座號／姓名、完成率、目前分數 /80 與 /100、各部分已答與得分、錯題、翻譯原文、狀態、最後活動）；
  老師按「學生進度」看即時表格（統計、班級篩選／搜尋／排序、點列看詳情含翻譯原文、CSV 匯出）。
  老師帳號不會以學生身分同步；學生看不到進度儀表板。
- CSV（含教室、進度、歷史教室三種匯出）欄位：班級、座號、姓名、Email、狀態、模式、教室代碼、
  已答、完成率、總分 /80、換算 /100、A–H 各部分分數、錯題、H1／H2 翻譯原文、最後活動。
- 學生自己的歷史成績存 `users/{uid}/attempts`（帶 quizId，只顯示本測驗）。

## Firebase

本測驗有自己的專屬專案 **S1 MT3 Mock L7-L9**（`jade-s1-mt3-mock`，免費 Spark 方案，
Google 登入、Firestore asia-east1），2026-12-23 自共用專案
`lesson-8-ban-doh-digital-quiz` 分出。規則已收緊：rooms／participants／answers
只有登入者能讀寫；`users/{uid}/attempts` 只有本人；`quizProgress` 只有本人可寫、
本人或老師帳號可讀。quizId `mt3-mock-l7-9` 與進度欄位 `mt3Mock` 不變。
舊教室與進度紀錄以暫時的 `migrate-temp.html` 搬遷（搬完即移除該頁）；
學生個人歷史成績（attempts）留在舊專案。已開啟的舊頁面在重新整理前仍連舊專案。

## 上課前試跑（建議）

1. 老師登入 → 建立教室 → 記下代碼。
2. 用另一個 Google 帳號（或無痕視窗）以學生身分加入，隨意作答幾題，確認老師「學生進度」即時出現。
3. 學生交卷，確認看到 /80 與 /100、各部分分數與解析；老師端匯出 CSV 檢查翻譯原文欄位。
4. 老師結束教室，確認未交卷的學生自動交卷並看到成績。
5. 在手機上檢查 Part 欄與文章收合是否好用。
