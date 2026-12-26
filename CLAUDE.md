# CLAUDE.md

本檔提供 Claude Code（及其他協作者）在此 repo 工作時所需的背景與規範。

## 專案概要

- **內容**：Coin Master「失落探險隊（Lost Explorers）」活動攻略頁，說明活動玩法、主活動獎勵、恐龍血量、全隊估算、下注順序與每週活動時間表。
- **署名**：大佬群製作（不要改回舊署名）。hero 標題旁的印章按鈕「大佬群製作」與頁尾 `Copyright © {年份} 大佬群 製作` 必須保留，兩者點擊後都開啟隊伍視窗；瀏覽器分頁標題只顯示各語言的活動名稱，不加署名。
- **線上網址**：https://der46.github.io/cm-lost-explorers/
- **部署**：GitHub Pages，來源為 `main` 分支根目錄。push 到 `main` 後約 30 秒自動重新部署，不需建置步驟。

## 檔案結構

| 檔案 | 用途 |
|---|---|
| `index.html` | 整個網站：CSS、SVG sprite、HTML、資料、翻譯與 JS 全部內嵌於單一檔案（點陣圖除外） |
| `mark.webp` | 大佬群 logo（480×480、透明背景），用於開場動畫與隊伍視窗 |
| `team-cm.webp`、`team-sof.webp`、`team-gangster.webp`、`team-cmb.webp` | 四個隊伍的截圖 |
| `README.md` | 對外說明與網址 |
| `.nojekyll` | 讓 GitHub Pages 略過 Jekyll 處理 |
| `CLAUDE.md` | 本檔 |

刻意維持**單一 HTML 檔、零依賴、無建置工具**，圖片以相對路徑引用。外部資源只有 Google Fonts（Baloo 2、Nunito）；CJK 與泰文依賴系統字型 fallback（見 `--font-display`、`--font-body`）。除非使用者明確要求，不要引入框架、打包工具或 npm 套件。

## `index.html` 內部結構

依序為：

1. **`<style>`**：以 `/* ---------- 區塊名 ---------- */` 分段（header、hero、sections、prize trail、dinos、plan、bets、schedule、footer、splash、team dialog）。
2. **SVG sprite**（`<svg class="sprite">`）：
   - `<defs>` 內是共用漸層（`gGold`、`gGlass`、`gCoin`…）與 `chestClip`。
   - 獎勵圖示以 `r-` 開頭（`r-chest-green`、`r-token`、`r-spins`、`r-chest-mystery`、`r-chest-purple`、`r-tokenbox`、`r-chest-red`、`r-spins-grand`），依使用者提供的附圖繪製；寶箱共用 `chest-frame`。
   - 介面小圖示以 `i-` 開頭（`i-flag`、`i-elixir`、`i-dino`、`i-bolt`…）。
   - 不使用 emoji 當圖示，一律用 sprite 的 `<use href="#id">`；JS 端用 `ico(id, viewBox)` 產生。
3. **HTML 區塊**（依頁面順序）：`.hero`、`#how`、`#schedule`、`#prizes`、`#plan`、`#bets`、`#dinos`、`footer`，依操作流程排列：玩法 → 時間 → 獎勵目標 → 要準備多少 → 怎麼下注 → 血量查表。導覽列順序相同。時間表刻意緊接在「活動怎麼玩」之後，讓使用者一進頁面就看到玩法與時程；導覽列也以「時間表」為第一項。區塊背景以 `.alt` 交替。靜態文字以 `data-i18n="key"` 標記，動態內容由 JS 渲染進對應容器。
4. **`<script>`**（單一 IIFE，ES5 寫法：`var`、`function`，請維持一致）：
   - **資料**：`DINO_HP`（20 隻恐龍血量）、`PRIZES`（8 關獎勵：旗數 `cost`、圖示、名稱 key、`detail`）、`SEQS`（兩套下注順序）、`SCHEDULE`（每週活動）。
   - **翻譯**：`I18N`（主要字串）與 `EXTRA`（時區、提醒卡片、資料版本與隊伍視窗字串，啟動時合併進 `I18N`）。
   - **時區**：`SRC_TZ` / `SRC_OFF_H`（原始資料為台灣時間 UTC+8）、`ZONES`（各語言對應時區）。
   - **工具函式**：`T(key, vars)` 翻譯並代入 `{var}`，缺字時退回英文；`N()` 依語系格式化數字；`esc()` HTML 跳脫；`ico()` 產生圖示。
   - **渲染**：`renderAll()` 依序呼叫 `renderStatic`、`renderPrizes`、`renderDinos`、`renderPlan`、`renderSeqs`、`renderSchedule`、`syncHeader`；切換語言時整頁重繪。

## 多語系

支援 9 種語言，順序與下拉選單一致：

| 代碼 | 選單顯示 | 時區（`ZONES`） |
|---|---|---|
| `zh-Hant` | 中文 | Asia/Taipei |
| `en` | English | America/New_York |
| `vi` | Tiếng Việt | Asia/Ho_Chi_Minh |
| `ja` | 日本語 | Asia/Tokyo |
| `ko` | 한국어 | Asia/Seoul |
| `th` | ไทย | Asia/Bangkok |
| `id` | Bahasa Indonesia | Asia/Jakarta |
| `es` | Español | America/Mexico_City |
| `pt` | Português | America/Sao_Paulo |

- 語言決定順序：網址 `?lang=` → `localStorage` 的 `coin999_lang`（所有攻略站共用）→ 舊的 `cm-lost-lang`（只讀）→ 瀏覽器語言（任何 `zh*` 皆對應 `zh-Hant`）→ 預設中文。只有使用者在選單選語言時才寫入 `coin999_lang`，並移除網址的 `?lang=`。
- **新增或修改文字時，9 種語言都要同步更新**，不可只改中文。字串內的變數用 `{name}` 佔位，數字一律經 `N()` 格式化後再代入。
- 活動名稱（各語言的 `ev` 物件）的外語版本為字面翻譯，非遊戲官方譯名；若使用者提供官方名稱，以官方為準。
- 「探險狂潮」中文名稱固定為 `探險狂潮(可洗)`，其他語言同樣附上「可重複」的註記。
- 提醒卡片第一點中文為「這次活動不要先合併閃電。」，各語言譯文須保留「先／暫時不要」的語意。
- 泰文、越南文有上下附加符號，行高需較寬鬆（已有 `html[lang="th"]` 規則）。任何使用 `background-clip:text` 的文字（例如 hero 標題）都要留足行高與上下 padding，否則字形會被切掉。

## 時間表與時區規則

- `SCHEDULE` 的 `d` 為 0–6（星期一至星期日），`d: 7` 代表下週一；`time` 一律填**台灣時間**。
- 「藥水競賽改回正常競賽」發生在**星期日 00:00**（原始攻略圖將它列在星期六最後一行，已證實實際是週日 00:00），資料放在 `d: 6`。
- 時間表上方的「提醒您」卡片（`tipsTitle`、`tip1`–`tip3`）與下方標語（`motto`）來自大佬群活動時間表攻略圖；資料版本（`schedVer`）目前為 2026.9.7–9.14，2026.11.16 更新，新版攻略圖發布時一併更新 `renderSchedule()` 內的版本與日期。
- `renderSchedule()` 以「本週台灣時間星期一 00:00」為基準，把每個活動換成絕對時間，再依目前語言的時區重新分組到當地日期；同一個星期名稱第二次出現時以 `nextDay` 字串標示（例如「下星期一」）。
- 「今天」標記以所選時區的當地日期判斷。
- 時區標籤（例如 `UTC+8`）由 `offsetLabel()` 動態計算，會自動反映夏令時間。

## 開場動畫與隊伍視窗

- `#splash` 必須是 `<body>` 的第一個元素並寫死在 HTML，避免先閃出網頁。每次開啟都播放：logo 淡入 0.45 秒、1 秒後淡出 0.4 秒；`animationend`、點擊或 1.8 秒保險計時都會移除它。
- 全域的 `prefers-reduced-motion` 規則會關掉所有動畫，`.splash` 因此以 `!important` 另設 0.01 秒動畫，不可移除。
- 隊伍視窗為 `<dialog id="mk">`，任何帶 `data-mk-open` 的按鈕都能開啟。`showTeam(-1)` 顯示 logo，`0`–`3` 對應 `TEAMS`；開啟與關閉時都重設為 logo。
- 徽章熱區（`.mk-hot`）的百分比是依 `mark.webp` 實際量測；更換 logo 時必須重新量測。`.mk-stage` 固定為正方形，讓熱區對齊且切換時按鈕不會移動。
- `.mk-body` 必須是 `flex:1 1 auto`，寫成 `flex:1` 在 iPhone Safari 會被壓扁。
- 隊伍名稱與「大佬群」不翻譯；提示文字 `mkHint` 與關閉鈕 `mkClose` 需 9 種語言。

## 資料規則

- 數值以使用者提供的社群攻略圖為準（2026 年 9 月資料）。`DINO_HP` 總和應為 1,541,000，4 人平均 385,250。
- 魔藥換算：1,000 魔藥 ≈ 30,000–40,000 點（常數 `PTS_LO`、`PTS_HI`、`PTS_PER_ELX`）。
- 下注倍數 ×1 = 10 魔藥。
- 主活動獎勵條為**靜態展示**，重點是讓使用者看到每關獎勵與所需旗數；不要加入「擊倒幾隻恐龍」的滑桿或進度互動。
- 手機版以 `.only-s`／`.only-l` 切換長短寫法（短星期名 `daysS`、`nextDayS`，恐龍只顯示編號，魔藥以圖示代替文字並保留 `.sr-only`）。
- 「集中攻擊建議」與「隊伍固定 4 人」字樣已依使用者要求移除；除非使用者再次要求，否則不要加回。

## 設計規範

- 主題：古代叢林與恐龍。色彩以 `:root` 的 CSS 變數為準（`--canopy` 深叢林綠底、`--parchment` 羊皮紙卡片、`--amber` 琥珀強調、`--lava` 熔岩紅、`--moss` 苔綠）；新增元素時使用既有變數，不要另寫色碼。
- 字型：標題 `--font-display`（Baloo 2），內文 `--font-body`（Nunito）。
- 視覺重點只有一個（hero 標題與場景），其餘區塊保持克制，不要加入大量進場動畫；既有動畫需遵守 `prefers-reduced-motion`。
- 無障礙：可點擊元素最小 44×44px，保留 `:focus-visible` 外框，裝飾性 SVG 加 `aria-hidden="true"`。
- 頁首為 sticky；`syncHeader()` 會把實際高度寫入 `--hdr`，各 section 以 `scroll-margin-top` 避免標題被遮擋。調整頁首時要確認錨點跳轉不會蓋住標題。

## RWD

- **以手機為優先**：手機版規則集中在各區塊的 `@media (max-width:600px)`。其他斷點：900px（隱藏頁首品牌文字與「首頁」文字；760px 以下連品牌圖示也隱藏；601–900px 時間表改雙欄流動）、860px、760px、700px、350px，以及橫向手機 `(min-width:601px) and (max-height:500px)`。
- 驗收寬度至少：320px、375px、768px、1024px、1440px。任何語言都不得出現整頁橫向捲動、文字溢出或導覽列被截斷。
- **手機頁首為單列**：最左邊是「首頁」連結（`.home-link`，回到 coin-schedule），接著五個導覽項目加上語言鈕（地球圖示＋語言代碼，透明的 `<select>` 蓋在上面）。`nav*` 字串必須維持很短，新增項目前要先確認 320px 放得下。
- **手機各區塊**：「活動怎麼玩」三步驟同一列；獎勵為 2×4 小卡；兩套下注順序並排；20 隻恐龍分左右兩欄（直向排序 1–10、11–20）。目標是中文 375px 整頁高度約 3,050px、其他語言不超過約 3,350px，修改後不要明顯變長。
- **手機（≤600px）時間表**：緊湊排版（左欄短星期、右欄時間與活動、標籤同列），並由 `fitSchedule()` 依「視窗高度 − 頁首高度」以二分搜尋算出縮放比例，讓使用者點「時間表」後一個畫面看完（含提醒卡片與標語）。下限 `MIN_FIT = 0.8` 用來保證字級可讀，因此高度約 640px 以下的小手機可能需要少量捲動。修改時間表內容或樣式後，務必確認 9 種語言在 375×812 與 375×667 下 `#schedBox` 都不超過可視區。
- 只在視窗**寬度**改變時重新計算縮放；手機網址列收合只改變高度，若重算會讓頁面跳動。
- 翻譯要精簡：手機上每個活動的名稱與標籤盡量在同一行。韓文使用 `word-break:keep-all`。
- 手機版 hero 背景圖以 `preserveAspectRatio="xMaxYMax slice"` 顯示右側火山場景。

## 修改後的驗證

本專案沒有自動化測試，修改後請在瀏覽器實際檢查：

1. 開啟 `index.html`（或線上網址），切換全部 9 種語言，確認沒有 console 錯誤，也沒有顯示成原始 key 的字串。
2. 在 375px 寬度下確認 `document.documentElement.scrollWidth <= innerWidth`，且 hero 標題字形完整（上下緣沒有被切到）。
   同時確認「活動怎麼玩」三個步驟在同一列，且捲到 `#schedule` 時整個時間表在頁首下方一個畫面內完整顯示。
3. 確認恐龍血量合計為 1,541,000，全隊估算為每人 385,250 點、約 9,600–12,800 魔藥。
4. 時間表：中文版星期六只有 22:05，星期日依序為 00:00、02:00、23:50；切換日文時星期六為 23:05，星期日為 01:00、03:00。
5. 以本機 HTTP 伺服器（`python -m http.server`）開啟，確認開場動畫約 1.4 秒後消失；印章與頁尾按鈕都能開啟隊伍視窗，四個徽章與五顆切換按鈕顯示正確圖片，且在 320×640、375×812、1280×800 下視窗不需捲動、文字不被截斷。

## Git 與部署

- 直接在 `main` 上提交並 push（使用者要求修改後直接 push）。
- commit 訊息用英文祈使句標題，內文條列重點。
- push 後可用以下指令確認 Pages 已部署到最新 commit：

```bash
gh api repos/Der46/cm-lost-explorers/pages/builds/latest --jq '.status+" "+.commit[0:7]'
```

## 分享預覽圖與相關工具

- `og.jpg`（1200×630）是貼到 LINE 時的預覽圖，由 `index.html` 的 `og:image` 引用；網址必須是完整網址。
- 頁尾的「相關工具」由 coin-schedule 的 `tools.js` 產生（14 站共用）；要改顯示哪些工具，改那個檔案的 `related`。本機單獨預覽這個 repo 時不會出現。
