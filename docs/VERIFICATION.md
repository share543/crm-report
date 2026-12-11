# 驗證方法

> 最後核對：2026-12-02

**專案沒有測試框架、沒有建置步驟、沒有 npm。** 驗證只有一條路：把 `report.html` 尾端的主 script 抽出來在 Node 跑純函式，或用真實 Chromium 跑 E2E。

## 0. 現況（先看清楚你有什麼）

| 項目 | 狀態 |
|---|---|
| repo 內的測試 | **只有 `tools/test-catsplit.js`（27 項）** |
| 完整 harness | **不在 repo 裡**。158 支 `test-*.js`／`probe-*.py`／`verify-*.py` 在撰寫者的機器 `~/crm-fixture/tools/`，未版控 |
| 真實資料 | 不在 repo（`.gitignore` 擋 `customer*.xlsx`） |

⇒ 在乾淨 clone 上你能跑的只有：

```bash
node tools/test-catsplit.js     # 期望：通過 27 / 失敗 0
```

要做完整驗證得自己建 harness，或向維護者索取 `~/crm-fixture/tools/`。

## 1. 三層驗證（缺一層不算驗完）

### 第 1 層：純函式（Node）

做法：把檔尾主 `<script>` 抽成獨立的 `.js`，在 Node 補 stub 後 `require`，呼叫 `module.exports` 裡的函式。

要點：

- 需要 stub `document` / `window` / `localStorage`。**Node 沒有 `DOMParser`**，所以 `parseXlsx` 在 Node 跑不起來 —— 要資料請用 python/openpyxl 讀 xlsx 產 JSON 再餵純函式。
- ⚠ **模組頂層的 `document.addEventListener` 會讓 `require` 直接 `ReferenceError`**，五支測試一起掛，而錯誤訊息只顯示 Node 版本號，很容易誤判成環境問題。新加的頂層程式碼一律加守衛：

```js
if (typeof document !== 'undefined' && document.addEventListener) { … }
```

- 斷言要含「既有函式未回歸」，不要只驗新功能。

### 第 2 層：E2E（真實 Chromium）

```bash
python3 -m http.server 8000          # 必須用 http://，不能用 file://
# 另開 chromium（headless）載入 http://localhost:8000/report.html
```

要點：

- **`file://` 下 localStorage 停用** → 資料不會還原，畫面全 hidden、按鈕 disabled，看起來像功能壞了，其實是環境。
- **seed 必須是 JSON 字串**：`localStorage.setItem('crm-data', JSON.stringify(payload))`。直接塞物件會被字串化成 `[object Object]`（15 字元），解析失敗後**靜默移除 key 回 null**，沒有 console error。
- **seed 要插在主 script 之前**：主 script 尾端同步執行 `initApp()`，插在它之後 `tryRestoreData()` 讀不到。
- **插在最後一個 `</body>` 之前**：檔案裡「存檔（含資料）」的序列化字串也含 `</body>`，插到第一個等於插進 JS 字串裡。
- **一定要加 cache-buster**：`python -m http.server` 不送 `Cache-Control`，Chromium 用啟發式快取，會讓你測到舊檔（「改了卻測不到」的頭號原因）。
- **互動類測試不能用 `--virtual-time-budget`**：該模式下 compositor 不跑，`scrollIntoView()` 不會 commit。改用真實時間，結果用 `fetch('/__result?d=' + encodeURIComponent(JSON))` 回報給本機 http server，再用 `/__done?n=PASS_FAIL` 當完成信號。
- **文字結果寫 `documentElement` 的 data 屬性，不要寫 `document.title`**（會被頁面覆蓋）；`--screenshot` 不反映捲動位置。
- 量「可見」元素用 `getClientRects().length`，不要用 `querySelectorAll().length`（隱藏節點也算）。

### 第 3 層：真實產物

```bash
chromium --headless=new --print-to-pdf=/tmp/out.pdf http://localhost:8000/report.html
pdfinfo /tmp/out.pdf            # 頁數
pdftotext /tmp/out.pdf - | grep 區塊標題
pdftoppm -png /tmp/out.pdf /tmp/pg   # 轉圖做像素量測
```

要點：

- **PDF 是最強證據**：很多 bug 只在紙上出現（收合的 `<button>` 內容被 `button{display:none}` 藏掉、`position:fixed` 的膠囊每頁重複）。
- `pdftotext` 抽取會多出空白：`零擔（8）` 可能變 `零擔（ 8 ）`。grep 原字串會誤判成「沒印出來」，要用容許空白的樣式或改數 `零擔（`。
- 存圖 PNG 要**目視**：數字右對齊、千分位、未填灰字、有無裁切重疊。

## 2. 回歸比對（比手寫斷言強）

改動涉及計算或版面時，這樣做：

1. 改動前先把舊版存成 `report.before.html`。
2. 同一份資料分別載入兩版。
3. 逐區塊比對 `textContent` 的**雜湊與長度**。

判準：**沒動到的區塊必須 0 差異**。任何非預期的差異都要能解釋，不能「看起來差不多」。

⚠ 比對前要關快取（`Network.setCacheDisabled` ＋ cache-buster），否則兩版可能都在跑同一份舊檔，得到假綠燈。

## 3. 造測試資料

- 真實檔乾淨，測不到「有空白才看得到」的分支（如 `(課別未填)` 標籤）。這類要**刻意準備含空值的檔案**。
- 要讓 `classifyStatus` 回「合作成功」，必須有 `結案='導入完成'`；只有簽約／導入日期不夠。
- 合成資料的類別要涵蓋：單勾、多勾（零擔+1P）、甲配、未填。
- 測試檔放 `~/crm-fixture/tools/`，**不要放 scratch**（會被 24 小時清理規則刪掉）。

## 4. 環境陷阱總表

| 症狀 | 原因 | 做法 |
|---|---|---|
| 畫面全空、按鈕 disabled | `file://` 停用 localStorage | 用 `http.server` |
| 改了卻測不到 | 啟發式快取 | cache-buster + `Network.setCacheDisabled` |
| 捲動／互動斷言全失敗 | `--virtual-time-budget` 不跑 compositor | 真實時間 + `fetch` 回報 |
| 印出來少一整塊 | `button{display:none}` 藏掉按鈕內容 | `@media print` 逐條還原，必要時提高特異性（`#id .class`） |
| 深色主題列印仍是亮紅 | `:root[data-theme="light"]`(0,2,0) 蓋不掉 `html`(0,0,1) | 用 `:root:root:root`(0,3,0) |
| `NaN%` 或整塊空白、console 無錯 | 衍生值放在不被讀的那一層 | 確認渲染端讀的欄位存在 |
| 只砍 headers 沒重建 matrix | `buildModel` 以 index 對應 | 先算 `idxKeep` 再逐列投影 |
| 改 A 蓋掉 B（樣式／底色） | 對 `<td>` 下 `background`/`box-shadow` 是覆寫不是疊加 | 標記下在 `<tr>`，用 `outline` |
| snap chromium 寫檔 Permission denied | AppArmor 擋隱藏目錄 | 輸出到家目錄非隱藏路徑 |
| `require` 就 `ReferenceError: document` | 模組頂層直接摸 DOM | 加 `typeof document !== 'undefined'` 守衛 |

## 5. 文件與程式的一致性

規則說明（`BLOCK_RULES`）是「人會照著唸出口的字」，但它住在資料結構裡 —— **改程式不會紅，改說明也不會紅**。
新功能若動到既有區塊的口徑，要一併檢查：

- `BLOCK_RULES` 裡的敘述是否還成立
- `PRESENT_SLIDES` / `PRINT_SECTIONS` 的標題是否等於該區塊 `h2`
- `README.md` 的欄位說明與版本號
