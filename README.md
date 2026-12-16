# 山的記憶｜花蓮・卓溪 2天1夜 深度歷史與自然之旅

「一場走入歷史與自然的旅程」——以花蓮卓溪鄉、伊入柑布農部落環境教育中心與古楓部落為核心的兩天一夜人文輕旅行介紹網站。

## 檔案結構

```text
.
├── index.html          # 網站主頁（含思源宋體、RWD 響應式排版與模擬報名表單）
├── README.md           # 專案說明與 GitHub Pages 部署指南
├── .nojekyll           # 停用 Jekyll，加快 GitHub Pages 靜態部署
└── images/             # 水彩山水與景點插畫素材
    ├── hero.jpg
    ├── bridge.jpg
    ├── waterfall.jpg
    └── cabin.jpg
```

## 上傳與部署至 GitHub Pages

1. 在 GitHub 建立一個新的公開 Repository（例如 `mountains-memory`）。
2. 將本資料夾內的所有檔案（`index.html`、`README.md`、`.nojekyll` 與 `images/` 資料夾）上傳至 Repository 根目錄。
3. 進入 Repository 的 **Settings → Pages**。
4. 在 **Build and deployment** 下選擇 **Deploy from a branch**，Branch 選擇 `main` 與 `/ (root)`，點擊 **Save**。
5. 等待約 1～2 分鐘，頁面頂端即會顯示您的專屬網站網址。

## 進階擴充說明

- **串接真實線上表單**：目前 `index.html` 內的「05 線上報名」為前端模擬預覽；若要實際收集報名資料，可將表單串接 **Formspree**、**Tally** 或 **Google 表單（Google Forms）**，無須自行架設後端伺服器。
- **嵌入 YouTube 介紹影片**：在 YouTube 影片點選「分享 → 嵌入」，複製 `<iframe>` 語法貼入想要顯示的區塊即可。

---
台灣民族史 • 大分事件
