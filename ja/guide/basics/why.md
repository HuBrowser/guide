# 📋 製品ラインアップとコアバリュー

## 🚀 コアバリュー

各製品にまたがる独自の強みを、要点を絞って紹介します。

- **🌐 Browser**
- **👤 一般ユーザー**: 一度の支払いで、より速く、より私的なブラウジングを長く使えます。AI 時代は個人データの価値がさらに高まり、AI 搭載の広告ブロックでページはより見やすく、集中しやすくなります。
- **⚙️ パワーユーザー**: プラグイン対応とマルチウィンドウで、スマホやタブレットの生産性が大きく向上します。AI 自動入力、スマート Q&A、音量ブースト、動画速度調整などで日常作業を速く、楽にします。
- **🔒 プライバシー重視の組織**: P2P チャットで安全に通信できます。HuBrowser は長年かけてブラウザエンジン内の追跡コードを徹底的に取り除いてきました。真にゼロトラッキング接続を実現しているのは、現時点でこの系統だけです。
- **⚡ Web 自動化ユーザー**: HuBrowser はブラウザカーネルから直接ネイティブ自動化を制御します。他の解決策は、10 年以上前に Google がテスト用途で作った CDP プロトコルに依存しており、機能が限られ、検出・遮断されやすく、速度や安定性でも不利です。
- **📱 Android 自動化ユーザー**: HuBrowser はブラウザと Android のシステムレベル API を巧みに接続し、唯一の汎用モバイル自動化ソリューションになっています。他の方法は ADB 依存で、複雑な設定、専用ハードウェア、開発者権限が必要です。
- **👨‍💻 開発者**: AI のおかげで誰でもアプリを作りやすくなりましたが、モバイル配信は審査も制約も多く、手数料もかかります。HuBrowser はモバイルで Web アプリと拡張機能をネイティブにサポートしているので、特別な対応なしで世界中のユーザーへすぐ配布できます。
- **🔩 ハードウェア利用者**: 完全な OS として、スマホ、タブレット、デスクトップ、テレビ、おもちゃなどへ展開でき、統一した体験を実現します。プラグインと Web アプリをネイティブにサポートし、Android・Linux アプリには間接対応、Windows・Mac アプリもスクリプト経由で扱えます。
- **💡 SelfReason Offline AI**:
- Android で初めてオフラインのマルチモーダル AI をサポートしたアプリ
- 今後はクレジットカードのような機微データに強くなり、クラウドモデルを補完
- プライバシー重視の組織が、自動化ワークフローを完全オフラインで完結できるようにします
- **🛡️ Middle Monitor**:
- ワンタップで導入でき、Android 端末上の各アプリがどのサーバーへデータを送っているかをリアルタイムで確認できます
- スマートブロックでモバイルアプリ内の広告を大きく減らせます
- 企業にも個人にも、モバイル端末とデータの安全管理をしやすくします

> 上の機能について気になることがあれば、いつでも質問してください。

## 🏗️ 製品全体像

製品ブロックをクリックすると、それぞれの紹介ページへ移動できます。

```mermaid
flowchart TB
%% Top layer - AI Services
SRAI["🧠 SelfReason Cloud"]
AWS["☁️ AWS"]

%% Inside AWS
Bedrock["Amazon Bedrock<br/>AgentCore"]
Nova["Amazon Bedrock<br/>Nova"]

AWS --> Bedrock
AWS --> Nova

%% Middle layer - Load Balancer
LB["⚖️ Load Balancer"]

LB --> SRAI
LB --> AWS

%% Web-based Applications
HBExt["🧩 HuBrowser Extension"]
HBDesktop["💻 HuBrowser Desktop<br/>(Coming Soon)"]
SRWeb["🌐 SelfReason Web App"]
SRDesktop["💻 SelfReason Desktop"]
SRBot["🤖 SelfReason Telegram Bot"]

HBExt --> LB
HBDesktop -.-> LB
SRWeb --> SRAI
SRDesktop --> SRAI
SRBot --> SRAI

%% Clickable links for web apps
click HBExt "/guide/ecosystem/hubrowser-extension" "HuBrowser Extension"
click SRWeb "/guide/ecosystem/selfreason/webapp" "SelfReason Web App"
click SRDesktop "/guide/ecosystem/selfreason/desktop" "SelfReason Desktop"
click SRBot "/guide/ecosystem/selfreason/telegram" "SelfReason Telegram Bot"

%% Android Apps Ecosystem in a grid layout
subgraph AndroidApps["📱 Android App Ecosystem (Interconnected)"]
direction TB
subgraph Row1[" "]
direction LR
HBAndroid["HuBrowser"]
SRAndroid["SelfReason Edge AI"]
MM["Middle Monitor"]
end
subgraph Row2[" "]
direction LR
Lucky["Lucky Launcher"]
Space["Space Manager"]
Parrot["Parrot Assistant"]
end
subgraph Row3[" "]
direction LR
Fantasy["Fantasy Player"]
Money["Money Downloader"]
end
end

HBAndroid --> LB
HBAndroid --> SRAndroid
SRAndroid --> SRAI

%% Clickable links for Android apps
click HBAndroid "/guide/basics" "HuBrowser"
click SRAndroid "/guide/ecosystem/selfreason/android" "SelfReason Android"
click MM "/guide/ecosystem/middle-monitor" "Middle Monitor"
click Lucky "/guide/ecosystem/lucky-launcher" "Lucky Launcher"
click Space "/guide/ecosystem/space-manager" "Space Manager"
click Parrot "/guide/features/parrot-assistant" "Parrot Assistant"
click Fantasy "/guide/ecosystem/fantasy-player" "Fantasy Player"
click Money "/guide/ecosystem/money-downloader" "Money Downloader"

%% Legend
subgraph Legend["Legend"]
direction LR
L1["🟣 Cross-platform/Desktop Apps"]
L2["🟢 Android Apps"]
end

%% Styling
classDef webApp fill:#7A56D6,stroke:#5a3ca6,color:#fff
classDef webAppComing fill:#7A56D6,stroke:#5a3ca6,color:#fff,stroke-dasharray: 5 5
classDef middleware fill:#4A90E2,stroke:#2a70c2,color:#fff
classDef ai fill:#ffffff,stroke:#000000,color:#000000
classDef cloud fill:#FF9500,stroke:#df7500,color:#fff
classDef androidApp fill:#3DDC84,stroke:#2db56e,color:#000
classDef androidAppsBox fill:#f0f0f0,stroke:#3DDC84,stroke-width:3px,color:#000
classDef legendBox fill:#f9f9f9,stroke:#ccc,color:#666
classDef invisible fill:none,stroke:none

class HBExt,SRWeb,SRDesktop,SRBot webApp
class HBDesktop webAppComing
class HBAndroid,SRAndroid,MM,Lucky,Space,Parrot,Fantasy,Money androidApp
class AndroidApps androidAppsBox
class LB middleware
class SRAI ai
class AWS,Bedrock,Nova cloud
class L1,L2 legendBox
class Row1,Row2,Row3 invisible
```

## さらに詳しく

- [🌟 機能を詳しく見る](https://hubrowser.com/ja/guide/features)
- [🔖 Dynamic Bookmarks](https://hubrowser.com/ja/guide/features/dynamic-bookmarks)
- [💡 オフライン AI（SelfReason）](https://hubrowser.com/ja/guide/ecosystem/selfreason)
- [🤖 AI Agent 自動化](https://hubrowser.com/ja/guide/features/parrot-assistant/agent)
- [❓ なぜブラウザが重要なのか？](https://hubrowser.com/ja/guide/how/browser-importance)
- [⚡ HuBrowser はどれくらい速い？](https://hubrowser.com/ja/guide/how/fast)
- [👑 Pro になる](./membership)
