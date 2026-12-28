# 今日抹茶研究所 3D

京都職人茶室・五感手刷抹茶體驗。在 3D 茶席間親手篩粉、控溫注水、W 字點茶與漸層特調，解鎖 20 款特調圖鑑與突發茶室事件。

本專案為純靜態前端網站（React + Three.js + Tailwind CSS + Vite），所有存檔儲存在瀏覽器 `localStorage`，**不需要任何後端伺服器或 API Key**。

## 本機開發

```bash
# 安裝套件（推薦使用 Bun，對應 bun.lock）
bun install
# 或使用 npm
npm install

# 啟動開發伺服器
npm run dev

# 型別檢查與正式打包
npm run lint
npm run build
npm run preview
```

> Windows PowerShell 若遇 `npm.ps1` 執行原則限制，請改用 `npm.cmd`。

## 部署到 GitHub Pages

本專案已內建 GitHub Actions 部署設定（[`.github/workflows/deploy.yml`](.github/workflows/deploy.yml)）與相對路徑設定（`base: './'`）：

1. 將專案推送到 GitHub 的 `main` 分支。
2. 前往 GitHub Repository 的 **Settings → Pages**。
3. 在 **Build and deployment → Source** 選擇 **GitHub Actions**。
4. 等待 **Actions** 分頁中的 `Deploy to GitHub Pages` 執行完成，即可透過畫面顯示的網址開啟網站。

> 若之後想讓分享連結（LINE / Discord / X）顯示預覽縮圖，可在 `public/` 放入 `og-image.png`，並於 `index.html` 補上 `og:image` 與改回 `summary_large_image`。
