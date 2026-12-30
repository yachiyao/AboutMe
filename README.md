# 鄧棋耀 (Cassell Teng) - 個人作品集 Portfolio

> 具備 10 年以上動漫與遊戲跨界歷練，全程參與 PSVita《出包王女-真實公主》對日開發與規格推進；精通日文商務溝通 (JLPT N1)、背景美術繪圖與 Unity 專案管理。目前深造 AI 專案管理與前端技術，專精運用大型語言模型輔助專案落地。

---

## 📱 專案亮點 (Highlights)

- **整合式個人主頁入口**：進入根目錄 `index.html` 即直接呈現完整「關於我」主頁，整合樹狀工作經歷時間軸、重點代表作、專業核心職能、常見問題、背景音樂切換與線上聯絡表單。
- **個人專題與獨立開發專區**：獨立展示緯育個人專題《揪一下 | 線上即時聚會協調》（[https://squad-up-tw.vercel.app/](https://squad-up-tw.vercel.app/)）與個人開發像素風彈珠台 Boss 戰小遊戲《星落彈珠團》（[https://yachiyao.github.io/StarFlipper/](https://yachiyao.github.io/StarFlipper/)）。
- **精選課堂網頁作品目錄**：收錄 8 款純前端課堂網頁實作（HTML5 / Tailwind CSS / Vanilla JS），支援分類篩選與預設摺疊／展開瀏覽，免建置即開即用。
- **完整參與作品與專案庫**：收錄遊戲開發、遊戲營運／社群與日本動畫背景美術共 36 項參與紀錄，支援關鍵字搜尋、分類篩選與摺疊／展開瀏覽。
- **高隱私與安全演算法**：包含純瀏覽器端運算之《企業資料去識別化》工具，資料 100% 不上傳伺服器。

---

## 📂 目錄結構 (Directory Structure)

```text
PORTFOLIO/
├── index.html                  # 整合式個人主頁與作品集入口
├── README.md                   # 專案說明與版本紀錄文件
├── audio/                      # 音訊素材檔案
│   └── 進修課堂中的音樂生成/
│       ├── Mechanical Overture.mp3
│       ├── Relax in forest BGM.mp3
│       └── Siege_of_the_Iron_Spire.mp3
├── docs/                       # 履歷與簡歷文件 (PDF / DOCX)
│   ├── 履歷_繁中_鄧棋耀_260908.pdf
│   ├── 履歴書_日本語_鄧棋耀_260810.docx
│   ├── 简历_简中_邓棋耀_260810.pdf
│   └── 简历_简中_邓棋耀_260810.docx
├── pic/                        # 證照、架構圖與視覺展示素材
│   ├── AI_me.png
│   ├── N1日本語能力認定書.jpg
│   ├── ビジネス検定3級.jpg
│   ├── 我的作品集網站架構與技術解析.png
│   └── 鄧棋耀跨領域職涯歷程.png
└── web/
    ├── about me/               # 舊版個人介紹路徑（自動導向根目錄 index.html）
    │   └── index.html
    └── tibame/                 # 緯育職訓課堂實作檔案（首頁精選收錄 8 款展示）
        ├── blood-pressure-tracker.html                     # 血壓健康紀錄管家 (Chart.js / LocalStorage)
        ├── water-tracker.html                              # 每日喝水日記與統計 (CSS Animation / Web Storage)
        ├── boss-yang-beverage-shop.html                    # 楊老大飲料線上點餐 (Google Apps Script / LINE URL Scheme)
        ├── forest-kindergarten-lucky-draw.html             # 森林幼兒園幸運抽籤機 (Google Sheets CSV / Web Audio)
        ├── public-cashflow-observatory.html                # MOPS 現金流分析室 (SVG Engine / FileReader API)
        ├── taiwan-weekly-weather-forecast-gemini-pro.html  # 全台一週天氣預報 (Open-Meteo REST API)
        ├── enterprise-data-deidentification-claude.html    # 企業資料去識別化工具 (RegExp Engine)
        ├── enterprise-data-deidentification-gemini-flash.html # 企業資料去識別化（多工作表 Excel 備存）
        ├── local-pii-pseudonymization-gemini.html          # 本地端個資假名化工具（備存）
        ├── pii-pseudonymization-claude-sonnet.html         # 個資假名化工具（備存）
        ├── tarot-divination-gpt-plus.html                  # 月隱塔羅 (Tarot API / 78 張牌義庫)
        ├── tarot-divination-gemini.html                    # 星語萌寵可愛星座運勢（備存）
        └── tarot-divination-claude-free.html               # 塔羅牌占卜（備存）
```

---

## 🛠️ 技術棧與 API 整合 (Tech Stack & APIs)

| 分類 | 技術 / API | 應用說明 |
| :--- | :--- | :--- |
| **前端框架與樣式** | Tailwind CSS, FontAwesome, Lucide Icons | 現代化響應式 UI、卡片式佈局與深淺色主題 |
| **圖表與遊戲引擎** | Chart.js, 原生 SVG 向量引擎, HTML5 Canvas | 血壓趨勢圖、現金流瀑布圖與像素風彈珠台 120Hz 物理遊戲 |
| **第三方開放 API** | Open-Meteo API, Tarot API, Free Horoscope API | 即時氣象觀測、78 張塔羅牌庫抽取、每週星座運勢資料串接 |
| **自動化與雲端** | Google Apps Script, Google Sheets CSV, LINE URL Scheme | 飲料線上訂單轉發、試算表即時名冊同步、LINE 訊息轉送與聯絡表單 |
| **資料處理與隱私** | HTML5 File API, RegExp Engine, Web Audio API | 報表解析、企業機密欄位掩碼去識別化與遊戲合成音效 |

---

## 🌐 線上展示與社群連結 (Links)

- **個人專題**：[揪一下 | 線上即時聚會協調](https://squad-up-tw.vercel.app/) — 緯育受訓個人專題（線上即時聚會協調平台）
- **獨立開發遊戲**：[星落彈珠團 (Starfall Pinball)](https://yachiyao.github.io/StarFlipper/) — 純前端像素奇幻風格彈珠台 Boss 戰網頁遊戲
- **LinkedIn**：[https://www.linkedin.com/in/cassellteng](https://www.linkedin.com/in/cassellteng)
- **Behance**：[https://www.behance.net/cassellteng](https://www.behance.net/cassellteng)

---

## 📄 版權宣告 (License)

本專案所有程式碼、美術圖素與文字內容均為作者鄧棋耀（Cassell Teng）所有。
專案內容僅供個人求職展示與技術交流使用。

---

## 版本紀錄 (Changelog)

### v0.2.5 (2026-12-30)
- **調整**：移除首頁作品目錄中的「星語萌寵 ✦ 一週星座運勢」卡片與對應日文翻譯鍵值，並同步更新作品收錄數量顯示（9 款改為 8 款）。
- **調整**：移除 `web/tibame/` 課堂作品網頁中的「Builded by Cassell」字樣，並於所有課堂作品網頁頁尾統一加入「© 2026 Cassell Teng. All rights reserved.」版權宣告。

### v0.2.4 (2026-12-12)
- **新增**：新增網站 Favicon 與書籤／主畫面圖示（`favicon.ico`、`favicon-16x16.png`、`favicon-32x32.png`、`apple-touch-icon.png`），於首頁及舊版個人頁跳轉頁以相對路徑引入，支援瀏覽器分頁與加入書籤顯示圖示。

### v0.2.3 (2026-12-09)
- **調整**：將背景音樂（BGM）預設播放音量調整為 50%（`0.5`），改善開啟播放時音量過大的問題。

### v0.2.2 (2026-12-09)
- **調整**：移除首頁上方 Hero 區塊的「瀏覽 Behance 作品集」按鈕與對應日文翻譯鍵值，並保留頁尾的 Behance 圖示與連結。

### v0.2.1 (2026-12-02)
- **調整**：日文版《揪一下》卡片副標「オンラインでリアルタイムに集まりを調整」改為獨立換行顯示於第 2 行，並將《星落彈珠團》日文名稱更新為「スターフリッパー」。

### v0.2.0 (2026-12-01)
- **新增**：於【工作經歷】下方新增【學歷】區塊（日本工學院專門學校、義守大學、復興高中），以響應式三欄卡片呈現。
- **新增**：於頂部導覽列 BGM 按鈕旁新增下拉式語系切換選單，支援「繁體中文」與「日本語」整站即時切換（涵蓋導覽列、經歷與學歷、個人專題、作品目錄、代表作、36 筆參與作品資料庫、核心職能、常見問題與聯絡表單），並自動記憶於 `localStorage`（亦支援 `?lang=ja`）。
- **調整**：依日文版面需求調整主視覺姓名下方三行職務標籤與 CTA 按鈕文字精簡排版，避免桌面版按鈕強制換行。

### v0.1.0 (2026-11-30)
- **新增**：將原「關於我的全頁」整合至網站首頁，並獨立設立「個人專題與獨立開發」區塊，收錄《揪一下 | 線上即時聚會協調》與像素風網頁小遊戲《星落彈珠團》。
- **調整**：將【作品目錄】與可搜尋／摺疊展開的【完整參與作品與專案庫】整合進首頁主版面；精簡作品目錄為 9 款課堂實作作品並移除 AI 模型括弧備註，同步移除【音樂生成創作】區塊及將舊版個人頁導向首頁。
