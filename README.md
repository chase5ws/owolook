# OwOlook · ver 89

<p align="center"><picture><source media="(prefers-color-scheme: dark)" srcset="assets/brand/logo-dark.png"><img src="assets/brand/logo.png" width="128" alt="OwOlook logo"></picture></p>

把 9 個網站換成郵件收件匣外觀的 Chrome 擴充（只換外觀、不爬資料） · A Chrome extension that skins 9 sites as a mail inbox (visual only, no scraping)

[![test](https://github.com/chase5ws/owolook/actions/workflows/test.yml/badge.svg)](https://github.com/chase5ws/owolook/actions/workflows/test.yml) ![JavaScript](https://img.shields.io/badge/JavaScript-vanilla-F7DF1E?logo=javascript&logoColor=black) ![Chrome](https://img.shields.io/badge/Chrome-Manifest%20V3-4285F4?logo=googlechrome&logoColor=white) ![Deploy](https://img.shields.io/badge/deploy-load%20unpacked-lightgrey) ![License](https://img.shields.io/badge/license-MIT-blue)

技術簡報（完整技術圖）/ Tech slides (full diagrams): https://chase5ws.com/os/slides/owolook/ · 技術文件 / Technical reference: [docs/TECHNICAL.md](docs/TECHNICAL.md) · 作者網站 / Author: https://chase5ws.com

## 1. 這是什麼 / What it is

上班想滑一下社群或看影片，但畫面一眼就看得出不是在工作。OwOlook 把網站排成郵件收件匣：寄件者、主旨、預覽、時間，點一封在讀取窗格看全文。

At work you may want a quick look at social media or a video, but the screen gives it away. OwOlook lays the site out as a mail inbox: sender, subject, preview, time, and a reading pane for the full item.

> 只是一個畫面「濾鏡」：只讀頁面上已經顯示的內容，不是爬蟲，不送出任何資料，關掉就恢復原網頁。 / It is only a visual filter: it reads what the page already shows, is not a scraper, sends nothing, and turning it off restores the page.

<p align="center">
  <img src="docs/screenshot-youtube.jpg" width="49%" alt="YouTube disguised as an Outlook inbox">
  <img src="docs/screenshot-bahamut.jpg" width="49%" alt="Bahamut forum disguised as an Outlook inbox">
</p>
<p align="center"><sub>左：YouTube　右：巴哈姆特論壇 · Left: YouTube · Right: Bahamut forum</sub></p>

## 2. 功能 / Features

| 功能 / Feature | 怎麼用 / How |
|---|---|
| 網站變收件匣 / Sites become an inbox | 打開支援的網站就會套用；點一封看全文與圖片 / Open a supported site; click a row to read it |
| 老闆鍵 / Boss key | `Esc` 換成假的工作郵件，再按一次回來 / `Esc` swaps in fake work emails, again to return |
| 偽裝畫面 / Cover screens | 點「資料夾」開全螢幕假系統更新畫面 / Folder entries open a full-screen fake update screen |
| 留言 / Comments | Reddit、X、Threads、Facebook 的留言顯示在貼文下方 / Shown under the post in the reading pane |
| 收藏 / Saved | 讀信時按星號，彈出視窗也看得到 / Star an item; it is also listed in the popup |
| 開關 / Toggle | `Alt+Shift+M`、工具列圖示，或「⋯」→「顯示原網頁」 / Shortcut, toolbar icon, or "⋯" → "Show original page" |
| 語言 / Language | 在彈出視窗切換 EN／中文 / Switch EN / 中文 in the popup |

支援網站 / Supported sites: Facebook、Instagram、Threads、YouTube、X、Reddit、巴哈姆特 / Bahamut、104 人力銀行 / 104、104 履歷診療室 / 104 Resume Clinic。無法轉成收件匣的頁面（登入、驗證頁等）會直接顯示原網頁。 / Pages that cannot become an inbox (login, verification) show the original page.

## 3. 快速啟動 / Quick Start

沒有上架商店，用「載入未封裝項目」安裝；Chrome、Edge、Brave、Arc 都可以。 / Not on the Web Store; load it unpacked in Chrome, Edge, Brave or Arc.

```bash
git clone https://github.com/chase5ws/owolook.git
```

1. 開 `chrome://extensions`，打開右上角「開發人員模式」。 / Open `chrome://extensions` and turn on Developer mode.
2. 按「載入未封裝項目」，選含有 `manifest.json` 的資料夾。 / Click "Load unpacked" and pick the folder that contains `manifest.json`.
3. 打開 YouTube 等支援網站並重新整理；`Alt+Shift+M` 開關外觀。 / Open a supported site and refresh; toggle with `Alt+Shift+M`.

不用 git 也可以：[下載 ZIP / Download ZIP](https://github.com/chase5ws/owolook/archive/refs/heads/main.zip)。資料夾請保留，Chrome 從這裡載入擴充。 / Keep the folder: Chrome loads the extension from it.

| 狀況 / Problem | 處理 / Fix |
|---|---|
| 資訊清單檔案遺失 / Manifest file is missing | 選錯資料夾，要選直接含 `manifest.json` 的那層 / Pick the folder that directly contains `manifest.json` |
| 網頁沒變化 / Nothing changes | 載入或重新載入擴充後要重新整理網頁 / Refresh the page after loading the extension |
| `Alt+Shift+M` 沒反應 / does nothing | 到 `chrome://extensions/shortcuts` 改快捷鍵 / Change the shortcut there |

開發 / Development:

```bash
npm test          # 32 個測試：manifest、權限、樣式範圍、各站解析器 / 32 tests
npm run setup     # 啟用版本號 hook / enable the version hook
```

## 4. 系統架構 / Architecture

```mermaid
flowchart LR
    DOM["網站頁面<br/>Site page"] -->|"讀已顯示的文字與圖片<br/>read what is shown"| PAR["解析器<br/>Parsers, one per site"]
    PAR -->|"郵件列<br/>mail rows"| UI["收件匣介面<br/>Inbox UI"]
    UI --> U["使用者<br/>User"]
    UI <--> ST[("本機設定<br/>chrome.storage.local")]
    POP["彈出視窗<br/>Popup"] <--> ST
    BG["快捷鍵開關<br/>Background"] <--> ST
```

| 元件 / Component | 職責 / Responsibility |
|---|---|
| 解析器 / Parsers（`src/parsers/`） | 每個網站一份，把頁面內容轉成統一的郵件列 / One per site; turns the page into mail rows |
| 收件匣介面 / Inbox UI（`src/inbox-ui.js`、`src/shell.js`） | 郵件清單、讀取窗格、外框與開關 / Mail list, reading pane, frame and toggle |
| 本機設定 / Storage | 開關、語言、收藏；唯一權限是 `storage` / On/off, language, saved items; `storage` is the only permission |
| 背景與彈出視窗 / Background and popup | `Alt+Shift+M`、`off` 徽章、設定畫面 / Shortcut, `off` badge, settings |

沒有伺服器，也沒有資料庫。完整元件圖、流程循序圖與發布流程在[技術簡報](https://chase5ws.com/os/slides/owolook/)；資料格式、目錄與測試細節在[技術文件](docs/TECHNICAL.md)。 / No server and no database. The full component, sequence and release diagrams are in the [tech slides](https://chase5ws.com/os/slides/owolook/); data formats, layout and test details are in the [technical reference](docs/TECHNICAL.md).

## 5. 安全與限制 / Security & Limitations

- 不是爬蟲、不上傳、不追蹤；唯一的網路請求是向 Reddit 本身唯讀取得你打開那則貼文的留言。 / Not a scraper, no uploads, no tracking; the only request is a read-only GET to Reddit for the post you opened.
- 不替你按讚、留言、追蹤、應徵或購買。 / It never likes, comments, follows, applies or buys for you.
- 網站改版時版面可能跑掉；未上架商店，Chrome 啟動時會提醒開發人員模式擴充。 / Site redesigns can break the layout; Chrome warns about developer-mode extensions on startup.

**免責聲明 / Disclaimer**: 本專案與 Microsoft、Apple、104 人力銀行、Meta、Google、X Corp.、Reddit、巴哈姆特無關，也未經其授權或背書；各名稱與商標屬於其所有者，這裡只用來描述風格與相容對象。完整說明見[技術文件第 11 節](docs/TECHNICAL.md)。 / This project is not affiliated with, authorized or endorsed by Microsoft, Apple, 104 Corporation, Meta, Google, X Corp., Reddit or Bahamut; names and trademarks belong to their owners and are used only to describe a style and compatibility. Full text in [section 11 of the technical reference](docs/TECHNICAL.md).

## 6. 決策樹 / Decision Tree

每做一個決策就在這棵樹加一個節點：實線是採用的做法，虛線是放棄的做法。 / Every decision adds a node here: solid lines are what was chosen, dashed lines what was dropped.

```mermaid
flowchart TD
    G(["目標：上班低調瀏覽<br/>Goal: browse discreetly at work"]) --> D1{"怎麼偽裝？<br/>How to disguise?"}
    D1 -->|"採用 chosen"| A1["只換外觀：CSS 加頁面標記<br/>Visual only: CSS and page markers"]
    D1 -.->|"放棄 dropped"| X1["爬蟲、存資料、匯出<br/>Scraping, storing, exporting"]
    A1 --> D2{"2026-12-15 介面長什麼樣？<br/>What does the UI look like?"}
    D2 -->|"採用 chosen"| A2["真的收件匣：解析器輸出郵件列<br/>Real inbox: parsers emit mail rows"]
    D2 -.->|"2026-12-16 撤回 reverted"| X2["v1.0 純 CSS 濾鏡重寫<br/>v1.0 CSS-filter rebuild"]
    A2 --> D3{"2026-12-16 頁面凍結怎麼辦？<br/>Pages freeze?"}
    D3 -->|"採用 chosen"| A3["節流觀察器、防抖、清單分頁載入<br/>Throttle observers, debounce, paged list"]
    A3 --> D4{"2026-12-16 支援哪些網站？<br/>Which sites?"}
    D4 -->|"採用 chosen"| A4["9 個網站<br/>Nine sites"]
    D4 -.->|"移除 removed"| X4["蝦皮<br/>Shopee"]
    A4 --> D5{"2026-12-16 版本號怎麼編？<br/>How to number versions?"}
    D5 -->|"採用 chosen"| A5["0.9.N 跟 commit 數，旁邊顯示 hash<br/>0.9.N from the commit count, with hash"]
    A5 --> D6{"2026-12-17 Facebook 留言怎麼讀？<br/>How to read Facebook comments?"}
    D6 -->|"採用 chosen"| A6["從動態中的貼文對話框讀取<br/>From the post dialog in the feed"]
    D6 -.->|"取消 dropped"| X6["連結預載<br/>Link preloading"]
```

| 日期 / Date | 決策 / Decision | 原因 / Why |
|---|---|---|
| 起始 / Start | 只換外觀，不爬資料 / Visual only, no scraping | 唯一權限是 `storage`，什麼都不送出 / `storage` is the only permission; nothing is sent |
| 2026-12-15 | 各站改成真的收件匣介面 / Real inbox UI per site | 作者指定參考一個把 Threads 畫成郵件清單的開源主題 / The owner pointed to an open-source Threads theme |
| 2026-12-16 | 撤回 v1.0 純 CSS 濾鏡重寫（`299f5f8`、`6877234`、`af83758`） / Revert the v1.0 CSS-filter rebuild | Commit 只記錄撤回，下一個 commit 回到收件匣檢視 / Only the revert is recorded; the next commit returns to the inbox view |
| 2026-12-16 | 節流觀察器、分頁載入（`7c4a465`、`7bda374`、`7873237`） / Throttle observers, paged list | 修正蝦皮與 X 頁面凍結 / Fixes Shopee and X freezes |
| 2026-12-16 | 移除蝦皮（`eca2f05`） / Remove Shopee | Commit 只記錄改動 / Only the change is recorded |
| 2026-12-16 | 版本號 `0.9.N` 跟 commit 數（`cd0a6ad`、`1b2ef64`） / Version follows the commit count | Commit 只記錄改動 / Only the change is recorded |
| 2026-12-17 | Facebook 留言從貼文開啟，取消連結預載（`0c39fb6`） / Facebook comments opened from the post | Commit 只記錄改動 / Only the change is recorded |

## 7. 作者與授權 / Author & License

<p align="center"><a href="https://chase5ws.com"><img src="https://chase5ws.com/assets/brand/author-card.png" width="640" alt="Chase Tseng, Product-minded Software Engineer. Website chase5ws.com, email support@chase5ws.com, LinkedIn linkedin.com/in/chase5ws, GitHub github.com/chase5ws"></a></p>

<p align="center"><sub>授權 / License: MIT（<a href="LICENSE">LICENSE</a>） · 標題的 ver N = 人為 commit 數 / ver N in the title counts human commits</sub></p>
