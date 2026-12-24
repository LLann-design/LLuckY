# Lucky Jar v1

這是一個可安裝到 iPhone 主畫面的 PWA 網頁 App。

## 部署方式（免費）
1. 將此資料夾中的所有檔案上傳到 GitHub repository。
2. 在 GitHub repository 的 Settings → Pages。
3. 選擇 Deploy from a branch，Branch 選 `main`、資料夾選 `/ (root)`，儲存。
4. 等待 GitHub Pages 提供網址。
5. iPhone 用 Safari 開啟該網址 → 分享 → 加入主畫面。

## 第一版功能
- 每日 100 點幸運，依台灣時間午夜重置。
- 加權隨機抽取；小額較常見、大額較稀有。
- 抽取前可選心情及留下文字（也可跳過）。
- 本機保存紀錄、顯示統計。
- 匯出 JSON 備份。
- PWA 快取，部署後可支援基本離線開啟。

## 注意
資料存在目前 iPhone 的 Safari 網站資料中。清除網站資料或更換裝置可能造成資料遺失，請定期匯出備份。PWA 安裝需透過 HTTPS 網址（例如 GitHub Pages）。
