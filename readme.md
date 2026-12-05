# LogTree

繁體中文 | 简体中文 | 日本語 | English | 한국어

Live Site: [https://pd3mnd.github.io/logtree/](https://pd3mnd.github.io/logtree/)

LogTree 是一款支援五語系（繁體中文、简体中文、日本語、English、한국어）即時切換、主打「零外部 CDN、純離線安全架構」的森系極簡 AI 陪伴與生活紀錄工具。選擇繁體中文時可啟用嚴格台灣用語過濾，確保輸出自然在地。

介面依日常使用頻率整合為四大核心：支援單人與多人關係群組互動（單次連線即可多位成員接力對話）；無痛匯入多人卡與時刻表，支援固定週課表、輪值排休與寒暑假覆寫，只抽取當日作息送給模型，更貼近現實又大幅省 Token；底部單行、雙擊全螢幕的動態牆支援 @ 標記角色、文字與表格附檔討論及表情回應；生活手帳涵蓋身心體感、運動快選、電影、追星、遊戲、行事曆匯入與獨立現實記帳（經期與開支預設私密）。另內建隱藏式插卡中心，支援 AES-GCM 防窺加密封裝與跨裝置端對端加密同步。

## Languages

- [繁體中文](#繁體中文)
- [简体中文](#简体中文)
- [日本語](#日本語)
- [English](#english)
- [한국어](#한국어)

## 繁體中文

### 專案簡介

LogTree 是一個可完全離線運作的單檔網頁應用程式，同時結合 AI 角色對話、日常動態互動與全方位生活紀錄。介面採暖白紙感底色搭配深松綠點綴，底部導覽列依日常使用頻率排列為「對話」、「動態」、「紀錄」、「設定」四個分頁，所有靜態樣式與幾何圖示皆內嵌於單一檔案中，不依賴任何外部 CDN。

### 核心功能

#### 1. 對話與多人關係群組

* 支援單人私訊與多人關係群組聊天室。

* 群組聊天採用單次 API 多角接力機制，花一次額度即可演出多位成員依照相對關係網彼此接話與互動，並可隨時點擊「成員自聊」觸發自動對話。

* 支援群組共有記憶，重要事件可同步帶入各成員的私訊上下文。

* 聊天訊息支援即時表情回應、分類表情／顏文字／語意貼圖面板，以及手機返回鍵分層退回。

#### 2. 動態牆

* 發文框位於畫面底部，採單行精簡設計；雙擊發文框或點擊左側微縮圖示即可展開為全螢幕編輯模式，再次雙擊即可縮回。

* 支援附加圖片、上傳 TXT／CSV／MD 純文字與表格附檔、貼上新聞連結與重點摘要，以及使用 `@` 標記特定角色優先回覆。

* 每則貼文皆支援表情回應與角色留言互動。

#### 3. 全方位生活紀錄

* 身心紀錄：包含精力 1 至 5 格電量、睡眠時數、喝水杯數計數器（可自訂每杯預設毫升數）、多維度情緒標籤、常見上班族體感標籤（支援自訂新增）與每日一句小記。經期預測與相關體感標籤預設關閉，可於設定中自由開關。

* 行程與月曆：支援手動新增行程與匯入 `.ics` 行事曆檔，並可選擇是否分享給角色，讓角色針對電影首映、遊戲發售日或重要約定主動提醒與討論。

* 獨立現實記帳：與虛擬送禮點數徹底分離，支援日常、餐飲、購物、交通、娛樂等分類記帳、本月支出統計與雲端發票 CSV 匯入；開支內容預設完全私密，不開放角色討論。

* 興趣與運動紀錄：內建散步、跑步、重訓、瑜珈、騎車、游泳等常做運動與對應預設單位（支援自訂管理），並提供電影、追星、遊戲專屬紀錄欄位。

#### 4. 隱藏式角色插卡中心與省 Token 作息引擎

* 角色管理入口收整於「設定」分頁內，維持主介面純淨。

* 支援匯入 JSON、內嵌中繼資料的 PNG 角色卡、TXT／MD 純文字檔，以及一口氣匯入多位成員與關係網的「多人批次插卡」。

* 支援將角色打包為 AES-GCM 加密的防窺封裝卡（`.scard.json`），匯入後隱藏後台人設與範例對話。

* 角色行程支援「固定每週（週一至週日）」、「輪值排休（做 N 休 M 自動推算天數）」與「寒暑假／排休／演訓特殊期間覆寫」，系統只會依當天日期抽出當日作息送給模型，大幅節省 Token。

### 隱私與安全架構

* 零外部 CDN：無外部腳本、無外部樣式表、無外部字型請求，杜絕靜態資源供應鏈風險。

* 本機優先儲存：所有對話、生活紀錄、角色卡與 API 金鑰僅保存於使用者裝置本機。

* 端對端加密同步：支援於 GitHub Private Gist 或 Supabase 擇一啟用同步，資料上傳前均於瀏覽器前端以 AES-GCM 加密。

* 獨立雲端硬碟備份：另提供 Google Drive 與 Dropbox 的 OAuth 2.0 帳號登入／登出與手動 Access Token 上傳下載備份。

### 快速開始與部署

1. 線上直接使用：開啟 [https://pd3mnd.github.io/logtree/](https://pd3mnd.github.io/logtree/) 即可使用，透過手機或電腦瀏覽器「加到主畫面／安裝應用程式」即可作為離線 PWA 運作。

2. 本機或自行部署：可從 [https://github.com/pd3mnd/logtree](https://www.google.com/search?q=https://github.com/pd3mnd/logtree) 下載 `index.html`、`manifest.json` 與 `sw.js` 本機開啟或自行部署至任意 HTTPS 靜態空間。

3. 連線真實 AI：前往「設定 → AI 連線設定」，填入 Gemini API、OpenAI 相容端點，或透過預留的 `window.AndroidAICore` 介面於 Android WebView 封裝環境中連接裝置端模型。

## 简体中文

### 项目简介

LogTree 是一款可完全离线运行的单文件网页应用，融合 AI 角色对话、日常动态互动与全方位生活记录。界面采用暖白纸感底色与深松绿点缀，底部导航栏按日常使用频率排列为“对话”、“动态”、“记录”、“设置”四个标签页，所有静态样式与几何图标均内嵌于单一文件，不依赖任何外部 CDN。

### 核心功能

#### 1. 对话与多人关系群组

* 支持单人私信与多人关系群组聊天室。

* 群组聊天采用单次 API 多角接力机制，一次请求即可呈现多位成员依照相对关系网彼此接话与互动，并可随时点击“成员自聊”触发自动对话。

* 支持群组共有记忆，重要事件可同步带入各成员的私信上下文。

* 消息支持即时表情回应、分类表情／颜文字／语义贴图面板，以及移动端返回键分层退回。

#### 2. 动态墙

* 发文框位于界面底部，采用单行精简布局；双击发文框或点击左侧缩放图标即可展开为全屏编辑模式，再次双击即可缩回。

* 支持附加图片、上传 TXT／CSV／MD 纯文本与表格附件、粘贴新闻链接与重点摘要，以及使用 `@` 标记特定角色优先回复。

* 每条动态均支持表情回应与角色留言互动。

#### 3. 全方位生活记录

* 身心记录：包含精力 1 至 5 格电量、睡眠时长、喝水杯数计数器（可自定义每杯默认毫升数）、多维度情绪标签、常见上班族体感标签（支持自定义新增）与每日一句小记。经期预测与相关体感标签默认关闭，可在设置中自由开关。

* 行程与日历：支持手动新增行程与导入 `.ics` 日历文件，并可选择是否分享给角色，让角色针对电影首映、游戏发售日或重要约定主动提醒与讨论。

* 独立现实记账：与虚拟送礼点数彻底分离，支持日常、餐饮、购物、交通、娱乐等分类记账、本月支出统计与发票 CSV 导入；开支内容默认完全私密，不开放角色讨论。

* 兴趣与运动记录：内置散步、跑步、重训、瑜伽、骑车、游泳等常做运动与对应默认单位（支持自定义管理），并提供电影、追星、游戏专属记录栏目。

#### 4. 隐藏式角色插卡中心与省 Token 作息引擎

* 角色管理入口收整于“设置”页面内，保持主界面简洁。

* 支持导入 JSON、内嵌元数据的 PNG 角色卡、TXT／MD 纯文本文件，以及一次性导入多位成员与关系网的“多人批次插卡”。

* 支持将角色打包为 AES-GCM 加密的防窥封装卡（`.scard.json`），导入后在界面中隐藏后台人设与参考对话。

* 角色行程支持“固定每周（周一至周日）”、“轮值排休（做 N 休 M 自动推算天数）”与“寒暑假／排休／出差特殊期间覆写”，系统仅按当天日期抽取当日作息发送给模型，显著节省 Token。

### 隐私与安全架构

* 零外部 CDN：无外部脚本、无外部样式表、无外部字体请求，降低供应链安全风险。

* 本地优先存储：所有对话、生活记录、角色卡与 API 密钥仅保存在用户设备本地。

* 端到端加密同步：支持在 GitHub Private Gist 或 Supabase 中任选其一启用同步，数据上传前均在前端以 AES-GCM 加密。

* 独立云盘备份：另提供 Google Drive 与 Dropbox 的 OAuth 2.0 账号登录／登出及手动 Access Token 上传下载备份。

### 快速开始与部署

1. 在线直接使用：访问 [https://pd3mnd.github.io/logtree/](https://pd3mnd.github.io/logtree/) 即可体验，通过手机或电脑浏览器“添加到主屏幕／安装应用”即可作为离线 PWA 运行。

2. 本地或自行部署：可从 [https://github.com/pd3mnd/logtree](https://www.google.com/search?q=https://github.com/pd3mnd/logtree) 下载 `index.html`、`manifest.json` 与 `sw.js` 本地打开或自行部署至任意 HTTPS 静态托管服务。

3. 连接真实 AI：在“设置 → AI 连接设置”中填入 Gemini API、OpenAI 兼容接口，或在 Android WebView 封装环境中通过预留的 `window.AndroidAICore` 接口调用端侧模型。

## 日本語

### 概要

LogTree は完全オフラインで動作する単一ファイル構成の Web アプリケーションです。AI キャラクターとの会話、タイムライン投稿、多角的なライフログをひとつの落ち着いた紙質感デザインに統合しています。下部ナビゲーションは日常の利用頻度に基づき「トーク」「タイムライン」「記録」「設定」の4タブで構成され、すべての CSS と SVG アイコンを内部に埋め込むことで外部 CDN への依存を完全に排除しています。

### 主な機能

#### 1. 1対1会話と複数人グループチャット

* 個別チャットと複数メンバーが参加するグループチャットの両方に対応しています。

* グループチャットでは1回の API 呼び出しで複数メンバーが関係性に基づき連続して会話するリレー方式を採用し、ユーザーの入力なしにメンバー同士で会話を進める機能も備えています。

* グループ共有メモリ機能により、グループ内の出来事を個別チャットの文脈にも自然に反映できます。

* メッセージごとのリアクション、絵文字・顔文字・テキストスタンプパレット、モバイル端末の戻るボタンによる階層復帰に対応しています。

#### 2. タイムライン

* 投稿欄は画面下部に1行のコンパクトなバーとして配置され、ダブルクリックまたは左端のアイコンで全画面エディタへ拡大、再度のダブルクリックで縮小できます。

* 画像添付、TXT／CSV／MD ファイルの読み込み、ニュースリンクと要約の添付、特定キャラクターへの `@` メンションに対応しています。

#### 3. ライフログとカレンダー連動

* 心身ログ：エネルギー残量（5段階）、睡眠時間、水分摂取カウンター（1杯あたりの ml を変更可能）、気分タグ、体調タグ（カスタム追加対応）、一言メモを記録できます。生理周期予測と関連タグは初期状態でオフになっており、必要に応じて切り替え可能です。

* スケジュールとカレンダー：予定の手動追加および `.ics` ファイルのインポートに対応し、共有をオンにした予定（ゲーム発売日、映画公開日、重要な約束など）はキャラクターが会話内で参照します。

* 独立した家計簿：キャラクターへのギフト用仮想ポイントとは分離されており、日常・飲食・買い物・交通・娯楽などの実支出管理と CSV インポートに対応します。支出内容の会話共有は初期状態でオフです。

* 運動・趣味ログ：散歩・ランニング・筋トレ・ヨガなどの定番運動と単位プリセットをワンタップで入力でき、映画・推し活・ゲームの専用記録欄も備えています。

#### 4. 格納型キャラクター管理と省トークンスケジュール

* キャラクター管理画面は「設定」タブ内に収められており、普段の画面をすっきり保ちます。

* JSON、メタデータ埋め込み PNG、TXT／MD の個別インポートに加え、複数メンバーと関係性をまとめて登録できる一括インポートに対応しています。

* AES-GCM 暗号化による閲覧制限カード（`.scard.json`）の作成・読み込みが可能です。

* キャラクターの生活リズムは「固定週間予定」「シフト制（N日勤務・M日休暇の自動計算）」「長期休暇・特別期間の上書き」に対応し、当日に該当するスケジュールだけをプロンプトへ抽出することでトークン消費を抑えます。

### プライバシーとセキュリティ

* 外部 CDN 不使用：外部スクリプト、外部スタイルシート、外部フォントを一切読み込みません。

* ローカルファースト：会話履歴、ライフログ、API キーはすべて端末内に保存されます。

* エンドツーエンド暗号化同期：GitHub Private Gist または Supabase のどちらか一方を選択し、ブラウザ側で AES-GCM 暗号化したデータのみを同期できます。

* クラウドストレージバックアップ：Google Drive および Dropbox の OAuth 2.0 サインイン／サインアウトと手動アクセストークンによるバックアップに対応しています。

### クイックスタート

1. オンラインですぐ使う：[https://pd3mnd.github.io/logtree/](https://pd3mnd.github.io/logtree/) を開き、ブラウザの「ホーム画面に追加」またはアプリインストールを実行するとオフライン対応 PWA として利用できます。

2. ローカル・セルフホスト：[https://github.com/pd3mnd/logtree](https://www.google.com/search?q=https://github.com/pd3mnd/logtree) から `index.html`、`manifest.json`、`sw.js` を取得してローカル実行や独自の HTTPS 環境へ配置できます。

3. AI 接続：「設定」から Gemini API、OpenAI 互換エンドポイント、または Android WebView ブリッジ（`window.AndroidAICore`）を選択して接続します。

## English

### Overview

LogTree is a single-file, offline-first web application that combines AI character companionship, a social moments feed, and a structured personal life journal. Designed with a warm paper-inspired aesthetic and deep pine accents, its floating bottom dock is ordered by everyday usage frequency: Chat, Moments, Log, and Settings. All stylesheets and geometric SVG icons are inlined with zero external CDN dependencies.

### Core Features

#### 1. 1-on-1 Chat and Multi-Character Group Chat

* Supports both private 1-on-1 conversations and multi-character relationship group rooms.

* Group chats use a single-call multi-character relay prompt so 2 to 3 members interact naturally based on their shared relationship matrix in one API request, plus an autonomous banter trigger.

* Shared group memory automatically carries key events into individual private chats.

* Includes message-level emoji reactions, categorized emoji/kaomoji/text-sticker drawers, and History API back-button navigation on mobile browsers.

#### 2. Moments Feed

* Features a sleek single-row bottom composer matching the card width; double-click the composer (or tap the subtle expand icon) to enter full-screen writing mode, and double-click again to collapse.

* Supports image attachments, local TXT/CSV/MD file reading, news links with optional summaries, emoji reactions, and `@` character mentions so tagged characters prioritize replying.

#### 3. Comprehensive Life Journal

* Mind and Body: Tracks 1-to-5 energy bars, sleep hours, a cup-based water counter with configurable milliliters per cup, expanded mood tags, customizable physical status tags, and a daily reflection line. Period tracking and period-specific tags are off by default and toggleable anytime.

* Calendar and Events: Supports manual scheduling and pure-client `.ics` calendar import; shared events (such as game launches, movie premieres, or appointments) automatically inform character conversations.

* Separate Expense Tracker: Completely decoupled from virtual character gift points; tracks real spending across Daily, Dining, Shopping, Transit, and Entertainment categories with monthly totals and invoice CSV import. Expense discussion with characters is private (off) by default.

* Workouts and Hobbies: Includes customizable one-tap workout presets with per-sport unit chips, alongside dedicated logs for movies, fandom activities, and gaming.

#### 4. Discreet Character Vault and Token-Saving Schedule Engine

* Character card management is tucked cleanly inside Settings to keep the main navigation minimal.

* Supports importing JSON cards, PNG cards with embedded metadata, plain TXT/MD files, and batch multi-character group packs with shared relationship matrices.

* Supports exporting AES-GCM encrypted sealed cards (`.scard.json`) that hide backstage prompts and example dialogues in the UI.

* Character schedules support fixed weekly timetables, rotating shift cycles (N days on / M days off with automatic day calculation), and special period overrides (summer/winter breaks, leave, or travel). Only the active day's schedule is extracted for the AI prompt, significantly reducing token overhead.

### Privacy and Security Architecture

* Zero External CDNs: No external scripts, stylesheets, or font requests are loaded at runtime.

* Local-First Storage: All chats, journal logs, character cards, and API keys remain in local browser storage.

* End-to-End Encrypted Sync: Choose either GitHub Private Gist or Supabase; the full workspace is encrypted client-side with AES-GCM before upload.

* Separate Cloud Drive Backup: Supports Google Drive and Dropbox upload/download via OAuth 2.0 sign-in/sign-out or manual access tokens.

### Quick Start and Deployment

1. Try Online (PWA): Open [https://pd3mnd.github.io/logtree/](https://pd3mnd.github.io/logtree/) directly in your browser and select "Add to Home Screen" or "Install App" for full offline PWA support.

2. Self-Hosting: Download `index.html`, `manifest.json`, and `sw.js` from [https://github.com/pd3mnd/logtree](https://www.google.com/search?q=https://github.com/pd3mnd/logtree) to run locally or host on your own HTTPS static site.

3. Connecting AI Models: Configure a Gemini API key, an OpenAI-compatible endpoint, or wrap `index.html` in an Android WebView APK injecting `window.AndroidAICore` for on-device inference.

## 한국어

### 프로젝트 소개

LogTree는 완전 오프라인으로 동작하는 단일 파일 웹 애플리케이션으로, AI 캐릭터 대화, 일상 피드, 그리고 종합 라이프 저널을 하나로 통합했습니다. 따뜻한 종이 질감의 배경과 딥 파인 컬러를 적용했으며, 하단 내비게이션은 일상 사용 빈도에 따라 '대화', '피드', '기록', '설정' 4개 탭으로 구성되어 있습니다. 모든 스타일과 기하학 SVG 아이콘이 파일 내부에 포함되어 외부 CDN에 전혀 의존하지 않습니다.

### 핵심 기능

#### 1. 1:1 대화 및 다인 관계 그룹 채팅

* 1:1 개인 대화와 여러 멤버가 함께하는 관계 그룹 채팅방을 모두 지원합니다.

* 그룹 채팅은 단일 API 호출로 여러 멤버가 관계망에 따라 이어서 대화하는 릴레이 방식을 채택해 호출 비용을 줄였으며, 멤버끼리 자율적으로 대화를 이어가는 기능도 제공합니다.

* 그룹 공유 메모리를 통해 그룹에서 일어난 주요 사건을 개별 1:1 대화 맥락에도 자연스럽게 반영합니다.

* 메시지별 이모지 리액션, 이모지·이모티콘·텍스트 스티커 패널, 모바일 뒤로가기 버튼 단계별 복귀를 지원합니다.

#### 2. 피드

* 작성창이 화면 하단에 한 줄 형태로 깔끔하게 배치되어 있으며, 작성창을 더블클릭하거나 왼쪽 아이콘을 누르면 전체 화면 편집 모드로 확대되고 다시 더블클릭하면 축소됩니다.

* 이미지 첨부, TXT／CSV／MD 파일 읽기, 뉴스 링크 및 요약 첨부, 특정 캐릭터 `@` 태그 기능을 지원합니다.

#### 3. 종합 라이프 저널

* 컨디션 기록: 5단계 에너지 바, 수면 시간, 1컵당 ml 설정이 가능한 물 섭취 카운터, 다양한 감정 태그, 사용자 정의 가능한 신체 컨디션 태그, 오늘의 한 줄 메모를 제공합니다. 생리 주기 예측과 관련 태그는 기본 비공개(꺼짐) 상태이며 언제든 켜고 끌 수 있습니다.

* 일정 및 캘린더: 수동 일정 등록과 `.ics` 파일 가져오기를 지원하며, 공유가 켜진 일정(게임 출시일, 영화 개봉일, 중요한 약속 등)은 캐릭터가 대화 중 자연스럽게 언급합니다.

* 독립 가계부: 캐릭터 선물용 가상 포인트와 완전히 분리되어 있으며 일상, 식비, 쇼핑, 교통, 여가별 실제 지출 관리와 CSV 가져오기를 지원합니다. 지출 내용의 캐릭터 대화 공유는 기본 비공개입니다.

* 운동 및 취미 기록: 산책, 러닝, 웨이트, 요가 등 자주 하는 운동과 단위 프리셋을 원탭으로 입력할 수 있으며 영화, 덕질, 게임 전용 기록란을 제공합니다.

#### 4. 숨김형 캐릭터 카드 센터 및 토큰 절감 스케줄 엔진

* 캐릭터 관리 메뉴는 '설정' 탭 내부에 배치되어 메인 화면을 간결하게 유지합니다.

* JSON, 메타데이터가 포함된 PNG 캐릭터 카드, TXT／MD 파일 및 여러 멤버와 관계망을 한 번에 불러오는 다인 일괄 가져오기를 지원합니다.

* AES-GCM 암호화 기반의 비공개 봉인 카드(`.scard.json`) 생성 및 가져오기를 지원합니다.

* 캐릭터 스케줄은 '고정 주간 일정', '교대 근무 주기(N일 근무 / M일 휴무 자동 계산)', '방학·휴가·출장 등 특수 기간 덮어쓰기'를 지원하며, 오늘 날짜에 해당하는 일정만 프롬프트에 추출해 토큰 소모를 크게 줄입니다.

### 개인정보 보호 및 보안 구조

* 외부 CDN 제로: 외부 스크립트, 스타일시트, 웹폰트 요청이 전혀 없습니다.

* 로컬 우선 저장: 모든 대화, 라이프 로그, 캐릭터 카드, API 키는 사용자 기기 로컬에 저장됩니다.

* 종단간 암호화 동기화: GitHub Private Gist 또는 Supabase 중 하나를 선택해 브라우저에서 AES-GCM 암호화 후 안전하게 동기화할 수 있습니다.

* 독립 클라우드 백업: Google Drive 및 Dropbox의 OAuth 2.0 계정 로그인／로그아웃과 수동 액세스 토큰 업·다운로드를 지원합니다.

### 빠른 시작 및 배포

1. 온라인 바로 실행 (PWA): 브라우저에서 [https://pd3mnd.github.io/logtree/](https://pd3mnd.github.io/logtree/) 에 접속한 뒤 '홈 화면에 추가' 또는 앱 설치를 선택하면 오프라인 PWA로 사용할 수 있습니다.

2. 로컬 및 자체 배포: [https://github.com/pd3mnd/logtree](https://www.google.com/search?q=https://github.com/pd3mnd/logtree) 에서 `index.html`, `manifest.json`, `sw.js`를 내려받아 로컬에서 열거나 직접 HTTPS 정적 호스팅에 배포할 수 있습니다.

3. 실제 AI 연결: '설정'에서 Gemini API, OpenAI 호환 엔드포인트 또는 Android WebView 브리지(`window.AndroidAICore`)를 연결해 사용할 수 있습니다.