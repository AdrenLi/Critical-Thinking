# 思辨實驗室 — GitHub Pages 手機版 PWA 部署包

內建 **57 宗港臺刑案卷宗（28 港 + 29 台）**、底部單手導覽列、iPhone 瀏海／Home Bar 安全區域適配、離線快取、桌面圖示與 Google Sheets 一鍵同步功能。

## 檔案結構
- `index.html`：主程式（已適配手機 PWA）
- `manifest.json`：桌面安裝與全螢幕啟動設定
- `sw.js`：離線快取 Service Worker
- `icons/`：`icon-192.png`、`icon-512.png`、`apple-touch-icon.png`

## 3 步驟部署到 GitHub Pages
1. 在 GitHub 建立一個新的 **Public** Repository（例如 `critical-thinking-lab`）。
2. 解壓縮本 ZIP 後，將所有檔案（`index.html`、`manifest.json`、`sw.js` 與 `icons/` 資料夾）上傳至 Repo 根目錄並 Commit。
3. 前往 Repo 的 **Settings → Pages**，在 **Source** 選擇 **Deploy from a branch** → Branch 選 `main` / `/ (root)` → 按 **Save**。約 1 分鐘後即可取得專屬網址：`https://<你的帳號>.github.io/<repo名稱>/`。

## 安裝至手機主畫面
- **iPhone (Safari)**：開啟 GitHub Pages 網址 → 點底部「分享」→「**加入主畫面**」。
- **Android (Chrome)**：開啟網址 → 點右上角選單 →「**安裝應用程式**」或「**加入主畫面**」。

## 啟用 Google Sheets 自動同步新案（選用）
打開你的 [港臺刑案思辨資料庫](https://docs.google.com/spreadsheets/d/1G_BrZIG7Nh4mZiePyalKiQA6_7CgIn-YyPFJOdH_9rw/edit)，將共用權限設為「**知道連結的使用者皆可檢視**」。之後在 App 的「刑案推演 → 匯入今日推送案」點一下「**雲端同步新案**」，即可把每日 18:00 排程新增的案件拉進手機！
