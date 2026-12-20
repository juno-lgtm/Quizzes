# J1 MT3 Infused Review 國一英文 MT3 融合複習測驗

融合兩份國一 MT3 試卷的數位測驗，放在 `Quizzes` repo 的 `j1-mt3-infused/` 子資料夾，
**不影響** repo 根目錄的 Lesson 8 Ban-Doh quiz 與 `mt3-mock-l7-9/`。

- `index.html` — 自足頁面（僅 Firebase CDN；題目與圖片以 base64 內嵌，也可直接開檔自己練習）
- `quiz.json` — 結構化題目資料（含圖片 data URI、聽力文字稿、答案與解析）
- `questions.md` — 教師版全文（融合對照表、原卷瑕疵修正、計分說明、逐題答案解析）

## 內容與配分（共 80 題、80 分，另換算 /100）

GB Book1 U9~11；Hanlin L5~R3；Ivy U5~6。來源 Test A 37 題、Test B 43 題，
兩卷重疊目標字只考一次。

| 部分 | 內容 | 題號 |
|---|---|---|
| A | Listening – Pictures（圖片聽力） | 1–10 |
| B | Listening – Stories & Passages（Jesus 故事、Jenn 短文） | 11–20 |
| C | Listening – Best Response & Calendar（December／January 2026 月曆） | 21–30 |
| D | Listening – Family Tree & Zoo | 31–40 |
| E | Ivy Vocabulary | 41–50 |
| F | Reading（Chinese New Year、Christmas 兩篇） | 51–60 |
| G | Spelling（給首尾字母、寫全字） | 61–70 |
| H | Fill in the Blanks（提示字型態與大小寫需全對） | 71–76 |
| I | Sentence Patterns（完整句，關鍵要素參考分） | 77–80 |

A–D 聽力用裝置內建語音（speechSynthesis，en-US，rate 0.9）：按 ▶ Listen 聽題目／短文，
文字預設隱藏，沒聲音時可按「沒聲音？顯示文字」；交卷後顯示文字稿與中文解析。
I 部分以關鍵要素自動給**參考分，教師可複核**；學生句子原文會出現在老師進度詳情與 CSV。

## 教室功能（與既有 quiz 相同模式）

- Google 登入；只有老師帳號 `juno@cmsh.cyc.edu.tw` 能建立／結束教室、開放重交、看學生進度、匯出 CSV。
- 老師建立教室取得代碼，學生登入後輸入代碼加入；教室文件帶 `quizId: "j1-mt3-infused"`，
  拿其他 quiz 的代碼會被擋下，老師歷史也只列本測驗的教室。
- 教室模式每帳號只能交卷一次（老師可開放重交）；自己練習可重複，交卷後看解析。
- 交卷確認顯示已答題數；未寫完會以紅字列出未完成的部分，「繼續作答」為主要按鈕。
- 各部分底部有醒目的「下一部分 ▶ Next part」與「第 X / 9 部分」進度；最後一部分有提醒。
- 左側 Part 欄（手機只顯示 A–I 與已答數，不遮題目）；閱讀文章寬螢幕左右並排、手機上下排列可收合。
- 老師結束教室時，學生自動交卷並看到成績。
- 學生登入後，進度（自己練習或教室模式）同步到 Firestore `quizProgress/{uid}` 的 **`j1Mt3Infused`** 欄位
  （班級／座號／姓名、完成率、目前分數 /80 與 /100、各部分已答與得分、錯題、I 部分句子原文、狀態、最後活動）；
  老師按「學生進度」看即時表格（統計、班級篩選／搜尋／排序、點列看詳情含句子原文、CSV 匯出）。
  老師帳號不會以學生身分同步；學生看不到進度儀表板。
- 學生自己的歷史成績存 `users/{uid}/attempts`（帶 quizId，只顯示本測驗）。

## Firebase

沿用既有專案 **Lesson 8 Ban-Doh Digital Quiz**（`lesson-8-ban-doh-digital-quiz`，免費 Spark 方案），
不需要新專案、也不需要付費。`quizProgress` 規則已於 2026-12-19 發布，一條規則涵蓋所有 quiz 的欄位，
`j1Mt3Infused` 欄位不需要另外加規則；rooms／participants／answers／users attempts 沿用既有規則。
（注意：教室 rooms 規則仍是開放的課堂讀寫規則，「只能交卷一次」是在網頁程式中執行。）

## 上課前試跑（建議）

1. 老師登入 → 建立教室 → 記下代碼。
2. 用另一個 Google 帳號（或無痕視窗）以學生身分加入，確認 ▶ Listen 在學生裝置有聲音，
   老師「學生進度」即時出現。
3. 學生交卷，確認看到 /80 與 /100、各部分分數、聽力文字稿與解析；老師端匯出 CSV 檢查 I 部分句子原文。
4. 老師結束教室，確認未交卷的學生自動交卷並看到成績。
5. 在手機上檢查 Part 欄、圖片大小與文章收合是否好用。
