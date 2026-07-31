# 登革檢體血清抗體檢測紀錄表單產生器 (TMC-SOP-04A)

單一靜態網頁工具：匯入 Tecan i-control 96 孔盤 IgM / IgG `.xls` 檔，
在瀏覽器內判讀陰性/陽性，並匯出成 Word (.docx) 或 PDF，格式對應
`TMC-SOP-04A_SD登革檢體血清抗體檢測紀錄表單`。

## 功能
- **所見即所得**：畫面下方顯示的表單本身就是 Word/PDF 匯出的內容，不是另外
  一個介面。畫面上填什麼、勾選什麼，匯出的檔案就長什麼樣。
- 匯入 `IgM.xls`、`IgG.xls`（Tecan i-control 匯出檔），自動抓取
  「Calculated difference between measurement and reference measurement」
  區塊的 8×12 (A–H × 1–12) OD 值。
- 「檢體放置位置」表格可直接在每個孔位輸入檢體編號（例如 `NDF-829`、
  `NC`、`PC`），對應到下方 IgM / IgG OD 值表格的相同孔位座標。
- 在 IgM / IgG 表格上點選 3 個孔位設為陰性對照組 (NC)，自動計算
  `Cut-off = 3 組 NC 平均 OD + 0.300`，並依 Cut-off 自動標示每孔陰性/陽性
  （NC/PC 以外會顯示綠色=陰性、粉紅色=陽性）。
- IgM、IgG 各自獨立選取陰性對照孔與 Cut-off。
- 按「依判定自動產生結果文字」，會依「檢體放置位置」+ 判定結果自動組出
  例如 `NDF-829:IgM(P),IgG(P)` 這種一行一筆的結果清單，可再手動編輯微調。
- 填寫收件日期、操作日期、檢驗人員、試劑批號、簽核欄位。
- 一鍵匯出：
  - **PDF**：呼叫瀏覽器列印功能，另存為 PDF（版面與畫面上完全一致）。
  - **Word (.docx)**：直接下載可編輯的 .docx 檔（輸入框會轉成純文字，
    保留你填寫/點選的內容）。

所有運算都在瀏覽器端（JavaScript）完成，不會把任何檢驗資料上傳到伺服器，
適合部署在 GitHub Pages 上直接使用。

## 部署到 GitHub Pages
1. 建立一個新的 GitHub repository（例如 `dengue-elisa-form`）。
2. 把這個資料夾內的 `index.html` 上傳到 repository 根目錄（`README.md` 可選擇性上傳）。
3. 到 repository 的 **Settings → Pages**，「Build and deployment」的
   Source 選擇 `Deploy from a branch`，Branch 選 `main`（或你的預設分支）、
   資料夾選 `/ (root)`，儲存。
4. 等待 1–2 分鐘，GitHub 會提供一個網址，例如：
   `https://<你的帳號>.github.io/dengue-elisa-form/`
5. 之後每次要使用，直接開啟這個網址、匯入當次的 IgM.xls / IgG.xls 即可。

## 目前的假設 / 設計決定
- 陰性對照組孔位：**每次由使用者在網頁上手動點選**（不是固定孔位）。
- 檢體（病患）編號：**已加入「檢體放置位置」表格**，可直接在孔位輸入，
  並用於自動產生「結果」文字清單。
- 匯出格式：**PDF 與 Word 都已提供**，且匯出內容與畫面上顯示的表單
  完全一致（所見即所得）。

## 已知限制 / 之後可以加強的方向
- `.xls` 解析是抓「Calculated difference between measurement and reference
  measurement」這個區塊；如果儀器軟體版本不同、區塊標題文字不同，需要微調
  `parseWorkbookToGrid()` 裡的比對字串。
- Word 匯出使用 `html-docx-js`（純前端函式庫），格式已對應原表單的標題、
  日期列、OD 表格、判讀標準文字與簽核欄位；若要完全複製原 .doc 的字型/框線
  細節，可以再微調 `<style>` 區塊裡 docx 專用的 CSS。
- 目前「結果」欄位為手動輸入的自由文字，如果之後想要根據 IgM/IgG 陰陽性
  自動產生建議文字（例如「近期感染」「陳舊感染」等判讀），可以再加一段
  規則邏輯。
