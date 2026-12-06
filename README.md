# setlist-2

歌曲庫 / 打軸工具（Android WebView 殼，GitHub Actions 打包）。

## 抽卡（取代原本的「直播」）
- 底部導覽列「抽卡」：把曲庫裡的歌做成卡片，無限次數開包（`gacha.html`，由曲庫頁以 iframe 載入，直接讀同一份 IndexedDB `SetlistMusicDB`）。
- 卡包：全部歌曲、各分類、收藏；另有「十連抽」與「快速模式」（跳過開包動畫）。
- 稀有度依歌曲本身固定算出（UR 2% / SSR 8% / SR 20% / R 30% / N 40%），收錄進度存在 localStorage `setlist-gacha-v1`。
- 檔案（根目錄平放）：`gacha.html`、`gacha-bg.jpg` 需與 `index.html` 一起上傳。
- 已移除：YT 直播 WebView、`yt-shim.js`、`yt-mobile-combo.user.js`。`dvr.js` 仍保留給打軸頁使用。
