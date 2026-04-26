# Cursor Prompt — 婚禮請柬 + RSVP 網站

> 把整段（從 `===PROMPT START===` 到 `===PROMPT END===`）複製到 Cursor 的對話框，按 Cmd+L 開啟對話，貼上即可。
>
> 已經有了一份 `index.html` 與卡通圖 `卡通人物圖片.png` 在同一個資料夾。你只需要照這份 prompt 完成「Formspree 接線」「部署到 Vercel/Netlify」「（可選）改文案 / 加 RSVP 名單頁」。

---

## ===PROMPT START===

You are working in a folder that contains:

- `index.html` — a complete, single-file 婚禮請柬 + RSVP 網站（zh-Hant-TW 繁體中文台式正式語氣，水彩 + 簡約風格）。
- `卡通人物圖片.png` — Andy 與 Lettie 的卡通插畫，請柬主視覺。
- `CURSOR_PROMPT.md` — 這份 prompt。

**About the wedding (do NOT change unless I tell you to):**

- 新人：**Andy Kang & Lettie Tan**
- 日期：**2026 年 6 月 28 日（星期日）**
- 地點：**Lotuswood Organic Wellness Farm, 21 Finchville Turnpike, Middletown, NY 10940**
- 流程：Cocktail 入場 3–4 pm｜Ceremony 4 pm｜Dinner 5 pm
- 我的 email：`andykang151@gmail.com`
- 語言：**繁體中文 zh-Hant-TW（台灣正式書面語）**，避免簡體用字（例如：「邀请」→「邀請」、「请柬」→「請柬」、「联络」→「聯絡」）。
- 風格：奶油底色 + 水彩花飾 + 手繪虛線 + Noto Serif TC 襯線 + Caveat 手寫感。色票：`#fdf7ef #f7ebdd #e9b6ad #c97a73 #f0c89f #b9c9d9 #a9b89a #b89360`。

---

### 任務 1 — 把 RSVP 接到 Formspree（必做）

`index.html` 的表單目前 `action="https://formspree.io/f/REPLACE_WITH_YOUR_FORM_ID"`，請：

1. 提示我去 https://formspree.io/ 註冊免費帳號，建立一個新表單，把通知 email 設為 `andykang151@gmail.com`，**複製它給我的 Form ID**（格式像 `mvojabcd`）。
2. 等我把 Form ID 貼給你之後，把 `index.html` 中所有 `REPLACE_WITH_YOUR_FORM_ID` 換成那個 ID。
3. 確認 form 的 hidden 欄位 `_subject` 仍是 `🌸 婚禮 RSVP 來信 — Andy & Lettie`。
4. 在我本機用 `python3 -m http.server 8000` 起一個服務，提醒我去 http://localhost:8000 測一下：
   - 表單必填驗證 OK
   - 「無法出席」時，飲食偏好/同行人數那一列要隱藏
   - AJAX 送出後不會跳頁，看到「♡ 收到您的回覆，感謝您！」
   - 我的信箱會收到一封通知
5. 第一次測試請告訴我去 Formspree 後台確認首封信，因為 Formspree 第一次需要 verify。

---

### 任務 2 — 部署到 Vercel（推薦）或 Netlify

**Vercel 路徑（最快）：**

1. 在這個資料夾執行 `npx vercel` 並依指引登入。
2. 一路 Enter 接受預設（framework: Other，root: `.`，build command: 留空，output: `.`）。
3. 部署完把 production URL 給我。
4. 提醒我去 Formspree 後台把這個域名加進「Allowed domains」白名單，避免 spam 標記。

**Netlify 路徑（替代）：**

1. 把資料夾拖到 https://app.netlify.com/drop 即可，把 URL 給我。

部署成功後，幫我準備一段給賓客的「邀請文案」（中英對照），可以直接貼到 LINE / iMessage / WhatsApp，內含網址與一句溫暖的開場。

---

### 任務 3 — 設定共享相簿 QR Code（賓客當天上傳照片用）

`index.html` 已經內建 QR Code 區塊「📸 共享相簿」，目前 placeholder：

```js
var PHOTO_ALBUM_URL = "https://photos.app.goo.gl/REPLACE_WITH_YOUR_ALBUM";
```

請：

1. 提示我去 https://photos.google.com/ 建立一個「共享相簿」、開啟「允許他人協作 / 新增照片」。
2. 等我把短連結（`https://photos.app.goo.gl/XXXX` 格式）貼給你之後，把這行的 URL 替換掉，**只動這一行**。
3. 在我本機重新整理頁面，提醒我用手機拍 QR 測一下，確認：
   - 掃描可以打開 Google Photos 共享相簿
   - 「前往相簿上傳」按鈕也能打開同一個連結
   - 在第三方手機（Lettie 的）也能直接上傳一張測試照片

如果我之後說「不要 Google Photos，改 Dropbox 檔案請求」，把 URL 換成 `https://www.dropbox.com/request/XXXX` 即可，QR 會自動更新（程式邏輯不變）。

---

### 任務 4 — （可選）做一個我自己看的 RSVP 名單頁

我會看到所有賓客回覆。最簡單做法：

- 在 Formspree 後台直接看 submissions（免費版有，足夠）。
- 如果我希望「在自家網站登入後查看」，再幫我用 Cloudflare Pages + D1 或 Supabase 改寫成一個有 password 保護的 `/rsvp-list` 頁面。先問我要不要。

---

### 任務 5 — 文字微調（每次我說「改文案」時）

請遵守：

- **繁體中文台式書面**。例：「敬邀」「謹訂於」「假 Lotuswood…舉行」「誠摯邀請」「您」（不要用「你」）。
- 卡片裡的詩句保持四到六行內、節奏感短、可讀。
- 數字用阿拉伯，但典禮敬語段落用「二〇二六年 六月 二十八日」這種寫法。
- 任何時候改完 `index.html`，請輸出一個 diff 摘要（這次改了哪幾段，理由是什麼），不要改其他段。

---

### 任務 6 — 視覺微調（當我說「太花了」「再素一點」「改成藍色系」等）

色票統一寫在 `:root` CSS 變數，請只改變數，不要硬寫顏色到元件層。我可能說：

- 「換成莫蘭迪藍綠系」→ 把 `--pink/--rose/--gold` 改成藍綠暖灰調，但保留階層對比。
- 「拿掉飄落花瓣」→ 把 `.petals` 區塊與相關 JS 註解掉（不要刪除，留註解）。
- 「圖片想要方形不要橢圓」→ 改 `.portrait` 的 `border-radius`。

---

### 任務 7 — 不要做的事

- **不要**改新人姓名、日期、地點、信箱，除非我明確說。
- **不要**把語言切成簡體中文或拿 Google Translate 翻一輪——我自己潤稿就好。
- **不要**加 Google Analytics / Meta Pixel / 任何追蹤碼。
- **不要**在沒問我之前接其他第三方（Mailchimp、Klaviyo、ConvertKit 等）。
- **不要**動 `卡通人物圖片.png`。

---

開始之前：先讀 `index.html`，告訴我你看到哪些區塊（封面 / 邀請卡 / 流程 / 場地 / RSVP / Footer）、目前的 `action` URL、以及你準備先做哪一個任務。等我確認後再動手。

## ===PROMPT END===
