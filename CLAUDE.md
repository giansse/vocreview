# vocreview：單字 artifact 的離線 app

這個 repo 把三份單字 artifact 包成可離線、會自動更新的 PWA，透過 GitHub Pages 發布。

| app | 原稿 artifact | 原始檔 | 網址 |
|---|---|---|---|
| `4500` 4500 單字多義複習 | https://claude.ai/artifact/3jfJxjokFxKU5Hx2yMReSY | `sources/4500.html` | https://giansse.github.io/vocreview/ |
| `essay` 學測作文單字庫 | https://claude.ai/artifact/EmuWcXxKpR4zpYosZJ4QUV | `sources/essay.html` | https://giansse.github.io/vocreview/essay/ |
| `units` 單元單字庫 | https://claude.ai/artifact/1BS11fVDtv5LVg1GgBKm76 | `sources/units.html` | https://giansse.github.io/vocreview/units/ |

**artifact 是唯一的原稿。** 內容一律先改 artifact、發布，再同步到這裡。不要直接改 `index.html` 或 `sources/`。

## 同步流程（artifact 發布之後）

1. 讀取剛發布的 artifact 完整 HTML：Artifact 工具 `action: "read"`、`url` 用上表的網址、`path: "index.html"`。結果會告訴你檔案存在哪裡。
2. 把那個檔案覆蓋到 `sources/<app>.html`。
3. 先跑全模式測試：`NODE_PATH=$(npm root -g) node tools/test/suite.js sources`，要顯示 ALL PASS 才能繼續（有 FAIL 就先修 artifact，不要推）。
4. 執行 `python3 tools/build.py <app>`（`4500`、`essay`、`units` 或 `all`）。會重新產生該 app 的 `index.html`、`sw.js` 和 `version.json`。app 打開或回到前景時會比對 `version.json`：剛打開（或在背景超過 10 分鐘）就自動更新並重新載入，否則在底部顯示「有新版本 · 點這裡更新」。
5. 提交並推送到 `main`：
   ```sh
   git config user.name Claude
   git config user.email noreply@anthropic.com
   git add -A
   git commit -m "Sync <app>: <這次改了什麼>"
   git fetch origin main && git rebase origin/main
   git push origin HEAD:main
   ```
6. 跟使用者回報一句：已推上 GitHub，手機連網打開 app 會自動更新。

## 注意

- 三份 artifact 都內嵌了「單字卡／學習（Quizlet 式）」模組（`<style id="qz-style">` 到 `window.QZ = {…};` 那段）。改 artifact 時保留它；要更新模組本身，改 `tools/quizlet/module.html`，再用 `python3 tools/quizlet/inject.py <4500|essay|units> <來源.html> <輸出.html>` 重新注入（會先移除舊的那段），發布 artifact 後照上面流程同步。

- 作文 app 的「熟悉分類」（不熟／熟・有用／熟・沒什麼用）是使用者在瀏覽頁或「分類卡」（側欄按鈕，獨立於測驗用的單字卡）自己點的，存在手機 localStorage 的 `essay.tier.v1`（以小寫單字為 key，會跟著備份）。沒標過的字一律算「不熟」，所以新加的字不用特別處理，照原本 20 個主題分類放就好；主題分類會變成三大類底下的小分類。

- 作文 app 的星號存在 `essay.star.v1`（小寫單字 → 1，會跟著備份）。清單、背誦模式單字卡、Quizlet 式單字卡（模組的 `A.cardCorner` 掛勾）、分類卡都能點；三種練習都有「只練星號」。

- `sources/*.html` 必須是完整 HTML（有 `</head>` 和 `</body>`）；用 `path: "index.html"` 讀出來的就是。`build.py` 遇到不完整的檔案會直接停下。
- 新增 app：在 `tools/build.py` 的 `APPS` 加一筆，建立資料夾、`manifest.webmanifest` 和三個 icon（180 / 192 / 512 px），再把網址補進 README 和上表。
- GitHub Pages 從 `main` 分支根目錄發布，推上去後約一兩分鐘生效。
