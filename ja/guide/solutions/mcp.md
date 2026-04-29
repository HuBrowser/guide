# HuBrowser MCP Serverで実現するクロスプラットフォーム自動化

👉 [MCPプロトコルとは？](./what_is_mcp)

HuBrowser MCP Server は、デスクトップとモバイルで使える企業向けの堅牢なブラウザ自動化基盤です。

## 主な特長

- **高速で軽量**: アクセシビリティツリーを使うため、効率よく安定して自動化できます
- **LLMと相性が良い**: 構造化データにアクセスでき、vision モデルやピクセル解析に頼りません
- **決定的な操作**: スクリーンショット頼みの手法に比べて曖昧さを減らせます
- **柔軟なモード**: 既定の accessibility snapshot モードと、必要に応じた vision モードを切り替えられます
- **企業向け設計**: 詳細設定、永続 / 分離プロファイル、堅牢なセッション管理に対応します

## HuBrowser MCP Serverを選ぶ理由

HuBrowser MCP Server は、MCP エコシステムの最新動向を踏まえつつ、実運用向けにブラウザ自動化を強化しています。

- **本当にローカルで動く**: 完全に手元の環境で実行でき、データを外へ出さずに済みます
- **既存ブラウザ環境と自然に統合**: ログイン状態、ブックマーク、設定を引き継げるため、別ブラウザを立ち上げ直す必要がありません
- **AIによるコンテンツ解析**: セマンティック検索や知的なテキスト抽出で、LLM やエージェントがページ内容を文脈付きで扱えます
- **タブ横断コンテキスト**: 複数タブをまたぐ複雑なワークフローも組めます
- **Streamable HTTP**: ブラウザと AI アシスタント間でリアルタイム通信を行えます
- **SIMD 加速AI**: ベクトル処理を最大 8 倍高速化し、意味検索や内容照合を高速化します
- **20種類以上の自動化ツール**: スクリーンショット、ネットワーク監視、ブックマーク管理、履歴解析など幅広く対応します
- **Chrome APIへ広くアクセス**: 一般的な自動化の枠を超えたネイティブ API 利用が可能です

## 他の選択肢との違い

| 項目                        | 一般的なツール   | HuBrowser MCP Server                                       |
| --------------------------- | ---------------- | ---------------------------------------------------------- |
| ブラウザ統合                | 別プロセスで動作 | 既存ブラウザをそのまま利用                                 |
| ログイン状態                | 再ログインが必要 | 既存セッションを再利用                                     |
| プライバシー                | クラウド利用あり | 100% ローカル実行                                          |
| APIアクセス                 | 限定的           | Chrome API + Extension API + HuBrowser 独自 API を利用可能 |
| 起動速度                    | 遅い             | すぐ使える                                                 |
| セマンティック検索          | なし             | あり                                                       |
| コンテンツ解析              | 基本機能のみ     | AI 支援あり                                                |
| タブ / ウィンドウ横断自動化 | 制限が多い       | 対応                                                       |

## 高度なユースケース

- **AI 要約と描画支援**: Web ページを要約させたり、Excalidraw のような描画ツールを操作させたりできます
- **スタイル / スクリプト注入の自動化**: ページの見た目変更やスクリプト注入をすばやく実行できます
- **ネットワークリクエスト取得**: デバッグやデータ抽出向けにトラフィックを監視できます
- **閲覧履歴の分析**: 履歴を AI で要約・整理できます
- **ブックマーク管理**: ブックマークの検索、追加、削除をプログラムで扱えます
- **Webページとの自然言語対話**: 翻訳、要約、内容理解を自然言語で実行できます

## 将来性と拡張性

HuBrowser MCP Server は継続的に進化しており、認証、ワークフロー自動化、記録 / 再生、対応ブラウザ拡張なども強化予定です。ブラウザ自動化の次の標準づくりに参加してください。

## ユーザープロファイル

- **Persistent**: ログイン状態やセッション情報を保持する既定モード
- **Isolated**: セッションごとに状態を持たず、利用後にデータを消すテスト向けモード

## 対応アクション

- Server に管理権限を与えると、MCP 経由でローカル操作に近い形でブラウザを制御できます。
- ほぼすべての [Chrome Extension APIs](https://developer.chrome.com/docs/extensions/reference/api) に対応しており、`chrome.tabs.create` を `hubrowser.tabs.create` に置き換える感覚で使えます。

### HTML tree モード（既定）

- ブラウザコンソールのように HTML ツリーへアクセスできます。`window.document` を `hubrowser.document` に置き換えて使います。

### Vision Mode

- スクリーンショットを使った視覚ベース操作を行います。座標ベースで操作するモデルに向いています。

### 📊 ブラウザ管理

- `navigate`: Navigate to URLs and control viewport
- `back`: Browser navigation control
- `forward`: Browser navigation control
- `get_windows`: List all browser windows
- `get_tabs`: List all browser tabs
- `close_windows`: Close specific windows
- `close_tabs`: Close specific tabs

### 📸 スクリーンショットと視覚操作

### 🌐 ネットワーク監視

- `net_capture_start/stop`: webRequest API network capture
- `net_debugger_start/stop`: Debugger API with response bodies
- `net_request`: Send custom HTTP requests
- `net_requests`: Monitor network activity

### 🔍 コンテンツ取得

- Semantic search と知的なテキスト抽出（詳細はツールドキュメントを参照）
- `get_screenshot`: スクリーンショット取得（snapshot / vision mode）。要素指定、フルページ、カスタムサイズに対応

### 🎯 操作系

- `click_element`: Click elements using CSS selectors
- `fill_or_select`: Fill forms and select options
- `keyboard`: Simulate keyboard input and shortcuts
- `click`, `drag`, `hover`, `type`, `select_option`, `press_key`: Element-level actions

### 📚 データ管理

- `history`: Search browser history with time filters
- `bookmark_search`: Find bookmarks by keywords
- `bookmark_add`: Add new bookmarks with folder support
- `bookmark_delete`: Delete bookmarks

### その他のユーティリティ

- `file_upload`, `handle_dialog`, `pdf_save`, `console_messages`, `install`, `close`, `resize`
- `screen_capture`, `screen_move_mouse`, `screen_click`, `screen_drag`, `screen_type`: Vision mode actions

### スケジュールとワークフロー

- `wait_for`: Wait for elements or events

これらのアクションは、アクセシビリティベースと vision ベースの両方を支える、企業向けの堅牢な自動化を前提に設計されています。

HuBrowser MCP は、堅牢で拡張性があり、LLM と相性の良いブラウザ自動化で企業機能を支えます。

---

**HuBrowser MCP を実際に試したいですか？**

実運用のブラウザ制御とデータ取得に使える強力なツール群を用意しています。最新の完全な一覧についてはお問い合わせください。

デモのご相談: [hi@selfreason.com](mailto:hi@selfreason.com)
