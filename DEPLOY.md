# 部署 Design Horizon 到線上

## 快速部署指南

### 方案 1: Netlify (最簡單⭐推薦)

**步驟:**

1. **建立 GitHub 帳戶** (如果還沒有)
   - 訪問 https://github.com

2. **建立新 Repository**
   - 點「New repository」
   - 命名: `design-horizon`
   - 選擇「Public」
   - 點「Create repository」

3. **上傳檔案**
   - 拖拽 `index.html` 和 `README.md` 到 repo
   - 點「Commit changes」

4. **連接 Netlify**
   - 訪問 https://netlify.com
   - 用 GitHub 帳戶登入
   - 點「New site from Git」
   - 選擇你的 `design-horizon` repo
   - 點「Deploy」

5. **完成! 🎉**
   - Netlify 會自動給你一個公開 URL
   - 分享這個 URL 給任何人
   - 他們可以立即使用

---

### 方案 2: Vercel

1. 訪問 https://vercel.com
2. 用 GitHub 帳戶登入
3. 點「Import Project」
4. 選擇你的 `design-horizon` repo
5. 點「Deploy」
6. 取得公開 URL 分享

---

### 方案 3: GitHub Pages (免費)

1. 在 GitHub repo Settings
2. 找到「Pages」選項
3. Source 選「main branch」
4. 保存
5. 你的網址會是: `https://你的username.github.io/design-horizon`

---

### 方案 4: 本地執行 (給你的電腦)

```bash
# 進入檔案目錄
cd 你的檔案位置

# 用 Python 3
python3 -m http.server 8000

# 或用 Node.js
npx http-server
```

訪問 `http://localhost:8000` 即可

---

## 常見問題

**Q: 別人打開後會自動抓取最新內容嗎?**
A: 是的!每次進入分類都會即時從 RSS 抓取最新文章。

**Q: 需要付費嗎?**
A: 完全免費!Netlify/Vercel 都有免費額度,足夠個人用途。

**Q: 別人可以修改我的內容嗎?**
A: 不行。別人只能在他們的瀏覽器本地修改(收藏、深色模式等),不會影響你的版本。

**Q: 如何更新內容?**
A: 修改 GitHub 上的 `index.html`,Netlify/Vercel 會自動重新部署。

---

## 快速連結

- Netlify: https://netlify.com
- Vercel: https://vercel.com
- GitHub: https://github.com

**第一次部署可能需要 5-10 分鐘,有任何問題歡迎詢問!** 🚀
