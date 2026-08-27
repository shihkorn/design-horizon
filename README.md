# Design Horizon

一個精心設計的設計靈感聚合工具,集合全球頂級設計媒體的最新內容。

## 功能特色

✨ **5 大設計分類**
- 平面設計 (Creative Boom、Logonews、Design Week、Core77、Dezeen)
- Digital (Awwwards、Webflow、One Page Love、Design Shack)
- UI/UX (SiteInspire、One Page Love、Smashing Magazine)
- 配色趨勢 (The Dieline、Design Week)
- 設計靈感 (Abduzeedo、Design Shack、Dribbble Stories)

🎨 **設計美學**
- Chanel 風格粗體字體 (Montserrat)
- 原研哉極簡設計風格
- 深色模式支持
- 響應式設計

🔍 **強大搜尋**
- 本地搜尋已抓取內容
- Google 全網搜尋
- Unsplash 設計圖片搜尋

💾 **離線功能**
- 自動儲存抓取的文章
- 支援離線瀏覽
- localStorage 自動同步

❤️ **收藏系統**
- 保存喜愛的設計文章
- 跨分類收藏管理
- 持久化儲存

## 使用方式

1. 直接在瀏覽器打開 `index.html`
2. 點擊分類進入查看最新設計內容
3. 使用搜尋功能找尋特定靈感
4. 點愛心收藏喜愛的內容

## 部署

### Netlify (推薦)

1. Fork 這個 repo
2. 在 [Netlify](https://netlify.com) 連接你的 GitHub repo
3. 自動部署完成!

### Vercel

1. Fork 這個 repo
2. 在 [Vercel](https://vercel.com) 導入專案
3. 自動部署完成!

### 本地執行

```bash
# 用 Python 3
python3 -m http.server 8000

# 或用 Node.js
npx http-server
```

訪問 `http://localhost:8000`

## 技術棧

- 純 HTML + CSS + JavaScript
- 無依賴
- RSS 2 JSON API (https://rss2json.com)
- Unsplash API (免費)

## 配置

所有 RSS 源都已預設配置,無需任何 API key。

如果要自定義 Unsplash 搜尋,可在 JS 中設置 `YOUR_UNSPLASH_KEY`。

## 特別感謝

設計靈感來自於原研哉的極簡美學和 Chanel 的高級設計語言。

---

Made with ❤️ for designers
