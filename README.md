# 曼谷 × 北碧 7 日互動行程美食地圖（PWA v2 完整版）

可安裝於 **Android** 與 **iOS** 手機、支援離線地圖快取與全螢幕類原生 App 操作介面。

## 壓縮檔內容（共 14 個檔案）
- `index.html`：主程式（全 `./` 相對路徑，適用 GitHub Pages 子路徑與 Netlify）
- `manifest.json`：Web App Manifest（standalone 全螢幕、主題色 `#0f172a`、3 項長按快捷鍵）
- `sw.js`：Service Worker v2.0（分層快取、圖磚上限 350 張、排除 Firebase/OSRM/Apps Script）
- `photo_uploader.gs`：Google Apps Script 照片分類上傳後端腳本（免上傳 GitHub）
- `icons/`：全尺寸 PNG 與 SVG App 圖示（Android 標準/maskable、iOS 180/167/152、favicon-32、icon.svg）
- `README.md`：本說明檔

## 部署至 GitHub Pages
1. 先解壓縮本壓縮檔。
2. 將資料夾「裡面」的項目（`index.html`、`manifest.json`、`sw.js` 與保留層級的 `icons/`）直接上傳至 GitHub Repository **根目錄**。
3. 確認設為 Public → `Settings` → `Pages` → `main` / `/ (root)`。

## 手機安裝
- **Android**：Chrome 開啟部署網址 → 點「安裝」橫幅或右上選單「安裝應用程式」。
- **iOS**：務必用 **Safari** 開啟 → 點底部「分享」→「加入主畫面」→「新增」。
