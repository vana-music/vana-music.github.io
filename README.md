# vana 官方網站

vana — 音樂製作、電影配樂與獨立廠牌。這是一個純靜態網站，可直接放在 GitHub Pages 上。

## 檔案結構

```
index.html        首頁（主視覺）
production.html   音樂製作
scores.html       電影配樂
artists.html      廠牌藝人
studio.html       工作室
contact.html      聯絡我們
assets/style.css  共用樣式（含手機版）
assets/site.js    手機選單開關
```

## 上線前要替換的內容

用編輯器搜尋 `[`，把以下佔位文字換成真實資料：

- `[LINE ID]`：LINE 官方帳號 ID（出現在聯絡頁、手機選單與底部按鈕）
- `[EMAIL]`：聯絡信箱
- `[藝人 A]`、`[專輯名稱]`：藝人資料
- `[片名]`、`[年份]`、`[導演]`：配樂作品
- `[地址]`、`[回覆天數]`、`[設備清單]`
- `[藝人照片]`、`[錄音室照片]`、`[精選作品劇照／預告片]`：圖片位置

## 聯絡表單

目前的表單只有外觀，還不會寄信。可以串接 Formspree 或 Google 表單這類服務，把 `contact.html` 裡 `<form>` 的 `action` 換成服務提供的網址。
