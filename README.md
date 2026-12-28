# 蕭群恩 個人學術網站 — 規格書

🔗 **網站：<https://xiaoce.me/>**（原址 <https://xiao-0001.github.io/> 會自動轉址）

用 Vibe Coding 跟 AI（Claude）一起做的單頁式個人學術網站。整個網站就是一個 `index.html`，CSS 和 JavaScript 都直接寫在裡面，用 GitHub Pages 公開。

![首頁](screenshots/home.png)

---

## 一、動機與目標

我是做 AI 研究的大學部學生，申請實習、找研究合作、投稿的時候，需要一個能讓人很快看懂「我做什麼研究、做過哪些東西」的地方。
PDF 履歷看不出研究方向之間的關係，所以我想做一個能**互動**的網頁，讓訪客自己挑有興趣的研究方向，直接看到相關的論文、經歷和獲獎。

## 二、目標使用者

教授、實驗室、業界招募人員、研討會上遇到的研究者。
這些人通常只會停留 30 秒左右，所以重點要一眼就能找到，**用手機看也要正常**。

## 三、頁面架構（單頁式，由上往下）

| 區塊 | 內容 |
|---|---|
| 左側圓點目錄 | 浮在內容欄左邊的各區塊目錄（scroll-spy），固定在左上角；左下角是 SO-ARM100 機械手臂、右下角是奔跑的人形機器人（見 F8）；視窗不夠寬或手機上變成置頂頁首加漢堡選單 |
| About | 姓名、所屬單位與指導教授簡介、Email / CV / GitHub / LinkedIn 連結，右邊是照片；下方一列 Now / Previously 的機構 logo |
| News | 近期消息 |
| Research | 研究問題與方向說明，加上四個研究方向（Embodied AI、Trustworthy AI、World Models & Physical AI、Interpretability） |
| Publications | 論文，附 Paper / Slides / Copy BibTeX |
| Research / Work Experience | 依時間倒序排列的研究與工作經歷 |
| Honors & Awards | 獲獎 |
| Education、Activities | 學歷和課外活動 |
| Contact | 聯絡方式 |

## 四、互動功能規格

### F2 固定淺色

- 網站固定用白底，不跟系統的深色模式切換，也沒有主題切換鈕。

### F3 目前位置

- 目錄會標出你目前讀到哪一區（藍色圓點）。
- 桌機版目錄固定在左側，從頂端一路排到手臂上方，間距隨視窗高度伸縮；窄螢幕變成頂端列加漢堡選單。

### F4 一鍵複製

- 論文的「Copy BibTeX」會把引用格式複製到剪貼簿。
- 複製完會跳出 toast 提示。如果瀏覽器不支援 Clipboard API，會改用 fallback 的複製方式。

### F6 響應式設計

手機寬度（390px）不會出現橫向捲軸。左側目錄會改成置頂的頁首，收成漢堡選單，展開後按鈕變成 ✕，目前所在的區塊會標示出來；點選單外面的地方會自動收起來。

<img src="screenshots/mobile.png" alt="手機版" width="300">

### F8 兩隻機器人

**左下角：SO-ARM100 機械手臂（`arm.js`）**

- 平常它會自己動：不斷把物件夾起來、搬到別處或疊到另一個上面。
- 滑鼠移到它那一角時，它會停下自己的工作，夾爪張開跟著游標走（游標往上，手也會跟著抬高）。
- 點一個物件，它會過去把那個夾起來；之後物件跟著滑鼠走，再點一下就放在那裡（點在另一個物件上就疊上去）。
- 物件放下時會自動避開、不會互相重疊；捲到新的區塊時夾爪會連點兩下。
- 寬 ≥ 1240px、高 ≥ 800px 時才載入（約 310 KB）；手機不會下載。

**右下角：奔跑的人形機器人（`humanoid.js`）**

- 原地朝游標的方向移動，左右各轉到約 100 度（共 200 度），不會轉到背面。從站著起步先走，越走越快變成跑；游標移到它身上就停下來面向你。
- 按住它左右拖曳，它會停下來像站在轉盤上一樣跟著手轉；放開後帶著慣性繼續轉、慢慢停下（轉到底就停），再回去追游標。
- 快速點一下會跳起來，點大腿一半以下會蹲一下。
- 寬 ≥ 1400px、高 ≥ 800px 時才載入（約 450 KB）。

模型來自 MuJoCo Menagerie：SO-ARM100（© The Robot Studio，Apache-2.0）、Unitree G1（© Unitree Robotics，BSD-3-Clause），授權聲明寫在兩支 JS 檔開頭。運動學、步態與 WebGL 繪製都是為這個頁面寫的，沒有用到第三方函式庫。

### F7 列印友善

列印時強制使用淺色，並隱藏按鈕、提示這些互動元件。

## 五、技術規格

- **單一 `index.html`**：CSS 和 JavaScript 都是 inline，沒有用任何框架或建置工具。唯一的例外是 `arm.js`（左側機械手臂的模型資料與繪圖程式，約 115 KB）。
- **跟著瀏覽器寬度縮放**：內容欄沒有固定寬度，永遠是瀏覽器寬度扣掉兩側邊距（寬螢幕再扣掉左側目錄）；所有尺寸都用 `rem`，根字級是 `clamp(16px, 0.36vw + 11.4px, 21px)`，視窗越寬整個版面跟著放大，不是固定寬度。
- **機械手臂**：模型是 MuJoCo Menagerie 的 `trs_so_arm100`（Apache-2.0），網格先簡化、量化成 int16；正向運動學、阻尼最小平方法的逆向運動學和 WebGL 繪圖都是自己寫的。只在寬度 ≥ 1240px、高度 ≥ 800px 時載入，尊重 `prefers-reduced-motion`。
- 圖片、CV 和論文 PDF 是同一個 repo 裡的靜態檔案。
- 用 **GitHub Pages** 部署，綁定自訂網域 `xiaoce.me`（`CNAME` 檔加上 DNS A record，有 HTTPS）。
- SEO：meta description、Open Graph 分享卡片、JSON-LD、`sitemap.xml`、`robots.txt`。
- 無障礙：研究方向用 `<button>` 搭配 `aria-pressed`，有鍵盤 focus 樣式，也支援 `prefers-reduced-motion`。

## 六、和 AI 反覆修改的過程

這個網站從 2026 年 3 月開始，跟 AI 一起來回改了 80 幾個 commit，完整紀錄都在 [commit history](https://github.com/xiao-0001/xiao-0001.github.io/commits/main)。幾個主要階段：

1. **3 月：初版與花俏期**。做出基本版面後，陸續加上漸層背景、動態色塊、游標粒子特效、打字機效果。中間也試過一次「進度條 + 深色模式」，覺得不合適就 revert 了。
2. **7 月：改走極簡學術風**。拿掉 vibe 特效，參考 Jon Barron 的學術個人頁重新設計；加入 Publications、實習經歷，整理研究方向；做一次全站 audit（手機選單、SEO、無障礙）。
3. **9 月：內容與細節打磨**。加中研院經歷、ECCV 得獎、機構 logo；調整版面寬度和斷行；加 SEO 分享卡片、深色模式、列印樣式、sitemap；最後搬到自訂網域 `xiaoce.me`。
4. **10 月（本次作業）**：依照作業規格，把 CSS 合進單一 `index.html`，並新增 F1–F5 的互動功能，用無頭瀏覽器逐項驗收。
5. **12 月：重新設計視覺語言**。覺得版面還是太像 AI 生成的樣板（Inter 字體、靛紫色、圓角卡片、膠囊按鈕、時間軸圓點），於是參考 Jon Barron、Yilun Du、Deepak Pathak 等人以及 [Ting-Hsuan Chen](https://koi953215.github.io) 的個人頁重做：置中單欄、照片在右、斜線分隔的連結、Now / Previously 機構 logo 列、News 區塊、左側圓點目錄；標題用襯線體 Source Serif 4、內文用 IBM Plex Sans，拿掉所有卡片外框改用細線和留白，連結用單一鈷藍色，篩選的高亮改成左側藍色標線；拿掉主題切換鈕和深色模式，固定白底；版面改用 rem 隨螢幕等比例縮放；左側加上自己寫的 SO-ARM100 機械手臂。
