# 賽爾號戰術模擬器 · Starburst Companion

> 給《賽爾號》實戰玩家的離線戰術輔助工具：查精靈、算屬性、配隊伍、試算傷害。
> 官方從未公開完整數值公式與屬性表，這個專案把散落在 H5 客戶端、BWIKI 與社群資料的碎片，整合成一個可查詢、可計算的本地資料庫。

[![Electron](https://img.shields.io/badge/Electron-35-47848F?logo=electron&logoColor=white)](https://www.electronjs.org/)
[![SQLite](https://img.shields.io/badge/SQLite-better--sqlite3-003B57?logo=sqlite&logoColor=white)](https://github.com/WiseLibs/better-sqlite3)
[![Node](https://img.shields.io/badge/Node.js-20%2B-339933?logo=node.js&logoColor=white)](https://nodejs.org/)
[![Tests](https://img.shields.io/badge/tests-node%3A%3Atest-brightgreen)]()

---

## 這是什麼

《賽爾號》的戰鬥資訊分散在遊戲客戶端、Wiki 與玩家攻略裡，查一隻精靈的種族值、技能、魂印、刻印，往往要開好幾個分頁。這個工具把它們收進同一個桌面視窗，定位是「遊戲旁的第二螢幕」：

- 開著遊戲的同時，開這個工具查資料、算傷害、配隊伍
- 不需要連網，資料存在本機 SQLite
- 視窗可透明、可滑鼠穿透，直接疊在遊戲畫面上

## 功能

### 1. 精靈圖鑑
- 6,460 隻精靈的種族值、屬性、性別、進化鏈、身高體重
- 27,089 筆技能，含威力、命中、PP、分類、效果描述
- 魂印與刻印資料（名稱、類型、初始／隱藏數值、稀有度、角數、專屬精靈）
- 搜尋、排序、屬性篩選、種族值區間篩選、分頁

### 2. 屬性克制計算
- 26×26 屬性表，支援單屬性與雙屬性
- 即時計算攻擊方對防禦方的倍率（0、0.5、1、2、4）
- 可從精靈自動帶入屬性，也可手動指定

### 3. 隊伍模擬（6v6）
- 能力值計算：種族值 + IV + EV + 性格 + 刻印
- 傷害試算：一般傷害、固定傷害、百分比傷害、暴擊、增減傷
- 兩隊屬性克制矩陣
- 26 軸 SVG 雷達圖，看隊伍的屬性覆蓋
- 多組配置（profile）管理、隊伍匯入／匯出

### 4. 收藏清單
- 自訂分類，把精靈加入不同收藏
- 適合整理「本週要練」「PVP 候補」「素材機」之類的清單

### 5. 桌面整合
- 無邊框透明視窗
- 系統匣常駐、全域快捷鍵 `Alt+Q`
- 幽靈模式（滑鼠穿透），可疊在遊戲上
- 記憶視窗位置、失焦時降低記憶體

## 技術棧

| 層 | 使用 |
|---|---|
| 桌面殼 | Electron 35（`main.cjs` / `preload.js`） |
| 前端 | 原生 HTML / CSS / JavaScript（無框架，SPA 三視圖） |
| 後端（dev） | Express 4 |
| 資料庫 | SQLite（`better-sqlite3`） |
| 資料處理 | Node.js 腳本、`fast-xml-parser`、`opencc-js`（簡繁轉換） |
| 測試 | `node:test` |
| 打包 | electron-builder（Windows NSIS） |

> Electron 模式下不走 HTTP，而是 `preload.js` → IPC → `main.cjs` → `src/db.js`；`src/server.js` 只給 `npm run serve` 的開發模式用。

## 資料從哪裡來

| 來源 | 內容 | 用法 |
|---|---|---|
| `dawnnights/seerh5` 結構化資料 | 6,460 精靈、27,089 技能、138 屬性組合、532 魂印效果 | 主要資料源，一次性全量匯入 |
| BWIKI（`wiki.biligame.com/seer`） | 刻印、魂印的結構化模板欄位 | MediaWiki API 抓取，補齊 seerh5 缺的刻印欄位 |
| 4399 圖鑑 | 210 隻精靈（已棄用） | 第一版爬蟲，資料量不足，移到 `deprecated/` |
| 社群攻略與實測 | 傷害公式、屬性表、性格 | 交叉比對後寫成程式常數 |

### 資料層的設計決定

- **為什麼放棄 4399 爬蟲**：頁面結構一變就壞，而且只收 210 隻，沒有進化鏈、屬性表、效果描述。改成 seerh5 的結構化 JSON 後，資料量是 30 倍（精靈）到 15 倍（技能）。
- **為什麼台服校對機制被 deprecated**：台服尚未上線 H5，沒有公開資料源可以比對。沒有資料源就先建校對框架，只是空轉。
- **簡繁轉換**：seerh5 全部是簡體，匯入時用 `opencc-js` 轉繁，前端再用 50+ 詞彙對照表修台灣用語。

## 快速開始

```bash
# 需求：Node.js 20+
git clone https://github.com/zorrokurro/starburst-companion.git
cd starburst-companion
npm install

# 初始化資料庫（第一次需要）
npm run init-db
npm run seed

# 匯入資料（依序）
npm run import:seerh5
npm run import:advance
npm run import:gacha
npm run import:engravings
npm run import:soul-seals

# 啟動桌面版
npm start

# 或啟動瀏覽器開發版
npm run serve   # http://localhost:3000
```

> 資料庫 `db/seer.db` 不會進 git（見 `.gitignore`）。第一次跑請照上面的匯入順序。

## 常用指令

| 指令 | 作用 |
|---|---|
| `npm start` | 啟動 Electron |
| `npm run dev` | 開發模式（開 DevTools） |
| `npm run serve` | 只跑 Express，瀏覽器開 |
| `npm test` | 跑 `node:test` 測試 |
| `npm run build` | 打包 Windows 安裝檔 |
| `npm run import:seerh5` | 匯入精靈／技能主資料 |
| `npm run fetch:effects` | 補技能效果描述 |
| `npm run download-sprites` | 批次下載精靈圖（約 6,000 張） |

## 專案結構

```
.
├── main.cjs                 # Electron 主進程：視窗、IPC、系統匣、更新
├── preload.js               # contextBridge，暴露安全 API
├── src/
│   ├── db.js                # SQLite schema 與查詢
│   ├── server.js            # Express（dev 模式）
│   ├── api.js               # URL → IPC 映射
│   ├── damageCalculator.js  # 傷害公式
│   ├── statCalculator.js    # 能力值、性格、IV/EV/刻印
│   ├── typeCalculator.js    # 屬性克制、STAB
│   ├── import-*.js          # 各資料源匯入腳本
│   └── seed-type-chart.js   # 26×26 屬性表
├── public/
│   ├── index.html           # SPA 外殼
│   ├── css/
│   └── js/
│       ├── app.js           # 圖鑑
│       ├── type-chart.js    # 屬性計算
│       ├── team-sim.js      # 隊伍模擬
│       ├── collections.js   # 收藏
│       └── radar-chart.js   # SVG 雷達圖
├── test/                    # 傷害與戰術測試
├── deprecated/              # 走過但不再用的嘗試（保留脈絡）
└── PROJECT_CONTEXT.md       # 完整的架構與決策紀錄
```

## 測試

```bash
npm test
```

目前涵蓋：
- 傷害公式的邊界（固定傷害、百分比傷害、暴擊、減傷）
- 屬性倍率與 STAB
- 能力值計算（IV/EV/性格）
- 資料更新流程（jsDelivr → 本地 DB）

## 已知限制

| 限制 | 說明 |
|---|---|
| **傷害公式未經官方驗證** | 目前是社群資料交叉比對的暫定版本，實戰數值可能有些微誤差 |
| **台服資料未校對** | 台服尚未上線 H5，5,576 隻精靈的 `region_status` 仍是 `pending_verify` |
| **魂印觸發條件不完整** | BWIKI 有描述文字，但 `trigger_condition` 多為 NULL，需要語義解析 |
| **精靈圖未內建** | `download-sprites.js` 已寫好，但預設不執行（約 6,000 張，會佔空間） |
| **性格只定 20 種** | 賽爾號 25 種性格，官方未公開完整對應，未定義者回退為無修正 |
| **自動更新為 placeholder** | `your-update-server.com` / `your-data-server.com` 是佔位符，尚未架站 |

> 這些限制寫出來，是因為**知道自己的資料哪裡不可靠**，比假裝算得準更重要。

## 設計取捨

1. **本地優先**：所有資料存 SQLite，不依賴伺服器。查詢延遲低，也避免遊戲時網路不穩。
2. **Electron 而非純網頁**：需要透明視窗、滑鼠穿透、系統匣、全域快捷鍵，這些瀏覽器做不到。
3. **無前端框架**：三個視圖、共用狀態不多，原生 JS 足夠，也讓打包體積小。
4. **資料匯入與執行時分離**：匯入是一次性腳本，執行時只讀 DB。資料更新不會拖慢介面。
5. **deprecated 不刪**：走錯的路留著，後面的人（包括未來的我）才知道為什麼不這樣做。

## 免責聲明

本專案為個人學習與戰術研究用途，非官方產品，與《賽爾號》原廠及代理商無關。
遊戲名稱、精靈、技能、圖像等素材版權屬原權利人所有。

## 作者

賴柏勳（zorrokurro）
- GitHub：https://github.com/zorrokurro
- Email：layjack102389@gmail.com
