# Andy & Lettie 婚禮請柬 ・ 2026.06.28

電子請柬 + RSVP 單頁網站。

## 檔案

- `index.html` — 整個請柬，單一檔案，含 RSVP 表單。
- `卡通人物圖片.png` — 主視覺卡通插畫（請放在 `index.html` 同層）。
- `CURSOR_PROMPT.md` — 給 Cursor 的 prompt，可繼續調整與部署。
- `README.md` — 本檔。

## 在本機預覽

開啟資料夾後執行：

```bash
python3 -m http.server 8000
```

然後在瀏覽器打開 http://localhost:8000

> 直接 double-click `index.html` 也能看，但有些瀏覽器在 `file://` 之下載入中文檔名圖片會失敗，建議用上面 server。

## 啟用 RSVP（最簡單做法：Formspree）

1. 到 https://formspree.io/ 註冊免費帳號（個人方案就夠）。
2. 建立新表單，通知 email 填 `andykang151@gmail.com`。
3. 拿到 Form ID（像 `mvojabcd`）。
4. 在 `index.html` 找到：
   ```html
   action="https://formspree.io/f/REPLACE_WITH_YOUR_FORM_ID"
   ```
   把 `REPLACE_WITH_YOUR_FORM_ID` 換成你的 Form ID。
5. 第一次送出後 Formspree 會寄一封 verify 信，按下確認連結即可。

之後所有 RSVP 都會：
- 寄到你的信箱（標題：🌸 婚禮 RSVP 來信 — Andy & Lettie）
- 同時記錄在 Formspree 後台（可以 export CSV）

## 部署上線（推薦 Vercel，免費）

```bash
npx vercel
```

跟著指示走，最後會給你一個 `.vercel.app` 的網址。把這個網址設為 Formspree 的「Allowed domains」即可。

也可以用 Netlify Drop：直接把這個資料夾拖到 https://app.netlify.com/drop。

## 啟用照片牆 QR Code（賓客上傳當天的照片）

頁面底部的「📸 共享相簿」會顯示一個 QR Code，賓客掃了之後就能把當天拍的照片、影片直接傳到你們的共享相簿。設定步驟：

1. 用 Andy 的 Google 帳號打開 [Google Photos](https://photos.google.com/)。
2. 左側選單 → **共享 / Sharing** → **建立共享相簿**（或上傳一張封面照後選「分享」）。
3. **重要**：開啟「**允許他人協作 / 新增照片**」（Allow others to add photos）。
4. 點「分享」 → **取得連結 / Copy link**，會得到類似：
   ```
   https://photos.app.goo.gl/aBcDeFgHiJkLmNoPq
   ```
5. 在 `index.html` 找到這一行（大約在 `<script>` 區塊頂端）：
   ```js
   var PHOTO_ALBUM_URL = "https://photos.app.goo.gl/REPLACE_WITH_YOUR_ALBUM";
   ```
   把 URL 換成你剛剛拿到的連結即可，QR Code 與按鈕都會自動更新。

> 賓客掃 QR 後第一次需要登入 Google 帳號，之後就直接點「新增到相簿」上傳。Apple 用戶也能無痛使用（Safari 會在 iCloud Drive 開啟）。

如果你比較喜歡用 **Dropbox 檔案請求**（賓客完全不用登入任何帳號），把 URL 換成 Dropbox file request 的連結也行：例如 `https://www.dropbox.com/request/XXXXXXXX`。

## 修改

風格、顏色、文字都集中在 `index.html`。色票寫在 `:root` CSS 變數區塊，改一次到處生效。詳細指令見 `CURSOR_PROMPT.md`。
