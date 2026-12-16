# Oracle EE 與 SE2 功能差異指南（PWA）

Oracle AI Database 26ai Enterprise Edition（EE）與 Standard Edition 2（SE2）功能差異查詢站：164 項功能、8 大分類，逐項標明 SE2 狀態、限制、替代做法與官方來源連結；支援關鍵字（含中文別名）搜尋、分類與狀態篩選、複製結果附來源。

## 使用
- 線上版（GitHub Pages 固定連結）：https://zz0071.github.io/oracle-ee-se2-guide/
- 可安裝為 PWA（手機／桌機瀏覽器「加入主畫面／安裝應用程式」），安裝後可離線查詢。

## 版本管理
- 本 repo 即版本來源：每次更新 commit 到 `main`，GitHub Actions 自動產生 PNG 圖示並部署 GitHub Pages，固定連結不變。
- 內容口徑：SE2 可用 53／不可用 93／有限制 14／另購 3／官方未明言 0／不適用 1（總數 164）；判定依 Licensing Information User Manual 26ai（G43241-15，2026-11）確認資料，Deep Data Security 正式環境建議向 Oracle 書面確認。

## 結構
- `index.html`：指南本體（單檔，CSS/JS 內嵌）
- `manifest.webmanifest`、`sw.js`、`icons/icon.svg`：PWA 設定（PNG 圖示由 Actions 部署時產生）
- `.github/workflows/pages.yml`：自動部署
