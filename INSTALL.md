# LogTree 安裝與版本差異說明（INSTALL）

本文件說明 **LogTree** 各平台版本的差異，以及對應的下載、安裝、執行與無縫升級步驟。  
所有版本皆可至 [GitHub Releases](https://github.com/pd3mnd/logtree/releases) 下載；除 Windows 一鍵安裝檔（`.exe`）外，其餘版本皆以 `.zip` 壓縮檔封裝。

---

## 一、各版本差異總覽

| 版本名稱 | 檔案格式（以 v1.2.3 為例） | 適用裝置／情境 | 支援的 AI 連線 | 資料儲存位置 |
| :--- | :--- | :--- | :--- | :--- |
| **Windows 一鍵安裝版** | `LogTree-Setup-v1.2.3.exe` | 固定使用的 Windows 電腦，希望有桌面捷徑與開始功能表、日後一鍵覆蓋升級 | Gemini API、OpenAI 相容（含本機 Ollama／LM Studio） | `%APPDATA%\LogTree`（與綠色版共用，重裝與升級皆完整保留） |
| **Windows 綠色免安裝版** | `LogTree-v1.2.3-Windows-Portable.zip` | 不想執行安裝精靈、隨身碟攜帶或想多版本並存測試 | Gemini API、OpenAI 相容（含本機 Ollama／LM Studio） | `%APPDATA%\LogTree`（與安裝版共用資料與金鑰） |
| **Android 裝置端版（APK）** | `LogTree-v1.2.3-Android-Pixel-APK.zip` | Android 8.0 以上手機（Pixel 9／10 系列可啟用裝置端 AICore 免金鑰離線 AI） | **Android AICore（Gemini Nano TPU）**、Gemini API、OpenAI 相容 | App 內部私有儲存（覆蓋升級保留資料） |
| **單檔離線網頁版（PWA）** | `LogTree-v1.2.3-Web-Offline.zip` 或 [線上版](https://pd3mnd.github.io/logtree/) | 任何具備現代瀏覽器的裝置（Windows / macOS / iOS / Android） | Gemini API、OpenAI 相容 | 瀏覽器本機 `localStorage` |

> **跨裝置資料同步**：Windows 版、Android APK 版與網頁版皆內建 **AES-GCM 端對端加密雙向自動同步**（支援 GitHub Private Gist 或 Supabase）。只要在各裝置「設定 → 跨裝置加密同步」填入同一組設定與加密密碼，啟動或切回前景時就會自動比對最新進度同步，且**各裝置的 API 金鑰會獨立保留、互不覆蓋**。

---

## 二、各版本安裝與執行教學

### 1. Windows 一鍵安裝版（`LogTree-Setup-vX.Y.Z.exe`）

1. 從 [Releases](https://github.com/pd3mnd/logtree/releases) 下載最新版的 `LogTree-Setup-vX.Y.Z.exe`。
2. 雙擊執行安裝檔。
   - 若 Windows 跳出 **「Windows 已保護您的電腦（SmartScreen）」** 提示（因個人開源版本未付費購買商業程式碼簽章憑證），請點 **「其他資訊」 → 「仍要執行」**。
3. 依安裝精靈選擇安裝路徑（預設安裝於使用者目錄，無需系統管理員權限），點擊安裝即可建立桌面與開始功能表捷徑。
4. **無縫升級與重裝說明**：
   - 日後下載新版 `.exe` 直接雙擊覆蓋安裝即可，安裝程式會自動關閉執行中的舊版 `LogTree.exe`。
   - 你的所有聊天紀錄、角色卡、生活紀錄與 **Gemini／OpenAI API 金鑰** 均獨立存放於 `%APPDATA%\LogTree`（並備份於 `logtree-persistent-vault.json`），即使先反安裝舊版再安裝新版也**不會遺失**。

---

### 2. Windows 綠色免安裝版（`LogTree-vX.Y.Z-Windows-Portable.zip`）

1. 從 [Releases](https://github.com/pd3mnd/logtree/releases) 下載 `LogTree-vX.Y.Z-Windows-Portable.zip`。
2. 右鍵點擊 `.zip` 檔選擇 **「全部解壓縮」** 到任意資料夾（請勿直接在壓縮檔預覽視窗內雙擊執行）。
3. 進入解壓縮後的 `LogTree-win32-x64` 資料夾，雙擊 **`LogTree.exe`** 即可直接啟動。
4. 若需要升級新版綠色版，直接解壓縮新版資料夾並執行新版的 `LogTree.exe` 即可，原本在 `%APPDATA%\LogTree` 的紀錄與 API 金鑰會自動無縫繼承。

---

### 3. Android 手機版（`LogTree-vX.Y.Z-Android-Pixel-APK.zip`）

#### 安裝步驟
1. 從 [Releases](https://github.com/pd3mnd/logtree/releases) 下載 `LogTree-vX.Y.Z-Android-Pixel-APK.zip` 至手機。
2. 使用手機內建「檔案（Files）」App 點選該 `.zip` 檔進行**解壓縮**，取得內部的 `LogTree-vX.Y.Z-Pixel-debug.apk`。
3. 點擊 `.apk` 檔案進行安裝：
   - 首次側載安裝時，Android 會提示授權「允許安裝未知應用程式」，請點「設定」開啟該檔案管理員的安裝權限後返回安裝。
   - 若出現 Google Play 安全防護掃描提示，點選「仍要安裝」即可。
4. **無縫升級**：日後新版 APK 採用相同簽章金鑰與套件識別碼（`com.logtree.app`），直接點擊新版 APK 選擇「更新」即可保留全部資料覆蓋升級。

#### 啟用 Pixel 裝置端離線 AI（Android AICore）前置準備
若你使用 **Pixel 9／Pixel 10 系列** 等支援 AICore 的機型，並希望**免 API 金鑰、完全離線免費對話**，請確認以下準備：
1. 手機 **未解鎖 Bootloader**（解鎖會導致 AICore 安全驗證停用）。
2. 開啟 Google Play 商店，搜尋並將 **「Android AICore」** 與 **「Private Compute Services」** 更新至最新版；並於手機「設定 → 系統 → 系統更新／Google Play 系統更新」保持最新。
3. 首次使用前讓手機連上 Wi-Fi 並插電靜置，讓系統於背景自動下載內建的 **Gemini Nano** 模型。
4. 開啟 LogTree App，進入「設定 → AI 連線設定 → AICore」，確認綠標顯示 **「已連線：Gemini Nano...」** 即可開始離線使用。

---

### 4. 純離線單檔網頁版／PWA（`LogTree-vX.Y.Z-Web-Offline.zip` 或線上版）

- **方式 A（線上 PWA）**：直接以手機或電腦瀏覽器開啟 [https://pd3mnd.github.io/logtree/](https://pd3mnd.github.io/logtree/)，點擊瀏覽器選單的「加到主畫面」或「安裝應用程式」，即可離線運行。
- **方式 B（完全離線本機版）**：下載 `LogTree-vX.Y.Z-Web-Offline.zip` 解壓縮後，直接雙擊 `index.html` 以 Chrome／Edge／Safari 開啟即可使用（零外部 CDN）。

---

## 三、首次啟動後連線 AI

開啟 LogTree 後，點擊右下角 **「設定」 → 「AI 連線設定」**，依需求擇一連線：
- **Gemini API**：貼上 Google AI Studio（`aistudio.google.com`）申請的金鑰，選擇標註「免費額度」的 Flash-Lite／Flash／Gemma 3 模型，或點擊「`↻ 同步帳號可用模型`」即時刷新清單。
- **OpenAI 相容 API**：支援 OpenAI、OpenRouter、DeepSeek、Groq，以及本機離線 Ollama（`http://localhost:11434/v1`）／LM Studio（`http://localhost:1234/v1`）。
- **Android AICore**：僅於 Android APK 內自動啟用。

更多詳細申請與設定步驟，可隨時點擊程式右上角的 **`?`** 按鈕查閱內建指南。
