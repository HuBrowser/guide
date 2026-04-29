# 🔒 HuBrowser: 唯一のゼロトラッキングブラウザ 🚫👀

- Video: [How Browsers Track You (30s)](https://www.youtube.com/shorts/Kgjhg59UcaM)

> [!TIP] ユーザーの信頼こそ土台です 🤝
> HuBrowser の有料版は、データを一切収集しません。🛡️
>
> 私たちが守りたいのは、AI 時代で最も希少になる私的データです。
>
> AI が発展するほど、あなたの個人データの価値は跳ね上がります 🚀。そして、データ販売に依存する「無料ブラウザ」と HuBrowser の差は、さらに広がっていきます。

> [!WARNING] 補足です ⚠️
> HuBrowser 自体はゼロトラッキングですが、アクセス先の Web サイトがあなたのデータを集める可能性はあります。HuBrowser には基本的な保護がありますが、最終的なやり取りはあなたとサイトの関係に委ねられます。🕵️‍♂️
>
> このゼロトラッキングの約束は、日常利用を対象にしたものです。AI 機能ではデータが扱われる場合があります。

## 技術的な裏付け 🧑‍🔬

ゼロトラッキングという主張の検証はシンプルです。アプリがデータを送信しているか、していないかのどちらかです。専門知識がなくても自分で確かめられますし、他のブラウザがどう追跡しているかも見えてきます 😉

確認方法は、大きく 2 つに分かれます。

### 1. パッケージ解析 📦🔍

> [!TIP]
> ここで挙げるツールはあくまで例です。使いやすく、HuBrowser と利害関係もありません。必要に応じて、他の選択肢も自由に試してください。🧰

| **ツール:** [Warden](https://gitlab.com/AuroraOSS/AppWarden/-/releases) 🕵️‍♀️ | **ツール:** [AppManager](https://github.com/MuntashirAkon/AppManager) 🛠️ |
| :------------------------------------------------------------------------: | :----------------------------------------------------------------------: |
|   **デモ:** [Edge の動画](https://www.youtube.com/shorts/Q8qMtp2Wwek) ▶️   | **デモ:** [Opera の動画](https://www.youtube.com/shorts/uJIJzagV-cs) ▶️  |

HuBrowser がクリーンであることを示すスクリーンショット:

| <img src='./warden.webp' alt='Warden showing HuBrowser is clean' loading='lazy' /> | <img src='./appmanager.webp' alt='AppManager showing HuBrowser is clean' loading='lazy' /> |
| :--------------------------------------------------------------------------------: | :----------------------------------------------------------------------------------------: |

- 上級者向け補足:
- 設定画面には「tracing」機能も公開しています。🧑‍💻
- HuBrowser は「Integrity API」、難読化、暗号化シェルなどをあえて使っていません。そのぶん知的財産保護は弱くなりますが、アプリを高速に保ち ⚡、中身も確認しやすくしています 🔎。これが私たちなりの透明性への姿勢です。🌈

### 2. ネットワーク解析 🌐📡

> [!TIP]
> すべての通信を見える化し、さらに高速化したいなら Middle Monitor を強くおすすめします 🚦 各アプリがオンラインで何をしているかを、リアルタイムでそのまま確認できます。アプリを開くだけで使え、専門知識は不要です。[無料ダウンロード](https://play.google.com/store/apps/details?id=middle.monitor) 📲

- 端末側でも、ネットワークルーター側でも通信を監視できます。🖥️📱
- これらのツールを使うと、どのアプリが、いつ、どれくらいのデータを、どの IP アドレスへ送っているかが分かります。🗺️
- 企業環境では、ネットワーク管理者と連携して確認できます。監査プロセスへの協力も歓迎しています。🏢🤗

## なぜ HuBrowser を信頼できるのか 🤔💡

- **Google Play**
- Google Play で公開するには、悪意ある挙動や誤認を招く挙動がないか Google の審査を受けます。私たちのアプリページを見ると、個人データ収集を禁じる Play Families Policy に準拠している数少ないブラウザの 1 つであることが分かります。✅
- Google はアプリ内部に対する深い知見を持ち、Chrome というブラウザ自体も運営しています。🏢
- **Transparent Team**
- 複数のプラットフォームで継続的に情報発信しているので、誰が作っているのか、どう連絡できるのかを確認できます。🌍
- 創業者はシンガポールのプログラミングチャンピオンで、元 Google エンジニアです。🏆
- **Sustainable Business Model**
- 私たちの有料モデルは、利用者の満足とプライバシー保護に成功条件を直接結びつけています。データ収集で支えられる無料ブラウザとは構造が違います。目指しているのは、データ抽出の最大化ではなく、製品品質の最大化です。💸🚫
- **Verify Our Claims**
- 知識のある友人や専門家にアプリを見てもらい、ゼロトラッキングの約束を確かめてもらうことを歓迎しています。🕵️‍♂️

## 他のブラウザはどうなのか 🤷‍♂️

- 良いブラウザは他にもたくさんあり、複数を入れて使い分けるのも自由です。ただ、他のブラウザは自称するほど「私的」ではないことが多い、という点は伝えておきたいです。🧐
- 多くのブラウザは、スクロール、クリック、各種操作を継続的に記録しています。📝
- 私たちはこれまでに数百のブラウザを検証しており、新しいものも継続的に試しています 😎
- 大半は広告主へのデータ販売で収益を得ています。データを「適切に扱う」と説明していても、利用規約はいつでも変わり得ます。💼
- データ送信を切っていると主張する選択肢（例: ungoogled-chromium、Waterfox、Cromite）もありますが、根本のデータ _記録_ はブラウザエンジン内部で続いています。🏗️
- ブラウザエンジン（Chromium、Gecko など）には、操作をローカル記録する仕組みが組み込まれており、一時ファイルへ保存されることもあります。常にアップロードされるとは限らなくても、記録する行為自体が性能や電池持ちに影響します。🔋
- こうした深く組み込まれた記録機構を外すには、数百万行にまたがる大規模な改修が必要です。HuBrowser は、その難しい作業に本気で取り組み、根本から取り除いた唯一のブラウザです。🧩

- 30 秒動画でも確認できます: [ブラウザはどう追跡するのか](https://www.youtube.com/shorts/Kgjhg59UcaM) 🎥

<img
src='./browser-compare-meme.webp'
alt='Diagram comparing HuBrowser lack of tracking to other browsers'
loading='lazy'
/>
<img
src='./browser-compare-meme2.webp'
alt='Diagram showing HuBrowser privacy advantage'
loading='lazy'
width='600'
/>

### Brave Browser はプライベートブラウザではありません 🦁🚫

- Brave Browser は設計のよい高速ブラウザで、広告ブロックも優秀です。ただし、プライベートブラウザではありません。以下は、そのデータ収集系通信の一部です 👉

* d17ndjuagurpsr.cloudfront.net on TCP port 443
* star-randsrv.bsg.brave.com on TCP port 443
* updates.bravesoftware.com on TCP port 443
* go-updater-1830831421.us-west-2.elb.amazonaws.com on TCP port 443
* dualstack.o.sni.global.fastly.net on TCP port 443
* usage-ping.brave.com on TCP port 443
* go-updater.brave.com on TCP port 443
* d1vbftvkf37ah3.cloudfront.net on TCP port 443
* dualstack.k.sni.global.fastly.net on TCP port 443
* brave-production-proxy-238320562.us-west-2.elb.amazonaws.com on TCP port 443
* c365508cba5e4c13b0de402838df76aa.pacloudflare.com on TCP port 443
* safe-browsing-quorum.wdp-public.brave.com on TCP port 443
* brave-core-ext.s3.brave.com on UDP port 443
* d1bvmdanhrl7qk.cloudfront.net on TCP port 443
* d1gtt36mgrexoi.cloudfront.net on TCP port 443
* redirector.brave.com on UDP port 443
* collector.bsg.brave.com on TCP port 443

### DuckDuckGo Browser はプライベートブラウザではありません 🦆🚫

- DuckDuckGo Browser はプライバシー訴求で知られる新しめのブラウザですが、プライベートブラウザではありません。以下は、そのデータ収集系通信の一部です 👉

* improving.duckduckgo.com on TCP port 443
* duckduckgo.com on TCP port 443
* staticcdn.duckduckgo.com on TCP port 443

### Vivaldi Browser はプライベートブラウザではありません 🎶🚫

- Vivaldi Browser は長い歴史を持つ人気ブラウザですが、プライベートブラウザではありません。以下は、そのデータ収集系通信の一部です 👉

* clients.l.google.com on TCP port 80
* vivaldi.map.fastly.net on TCP port 443
* mimir2.vivaldi.com on TCP port 443
* update.vivaldi.com on TCP port 443
* weather.vivaldi.com on TCP port 443
* downloads.vivaldi.com on TCP port 443
* weather.vivaldi.com on UDP port 443
* vivaldi.com on TCP port 443
* update.googleapis.com on TCP port 443
* vivaldi.com on UDP port 443
* player.vimeo.com.cdn.cloudflare.net on TCP port 443

### Firefox Browser はプライベートブラウザではありません 🦊🚫

- Firefox Browser は長い歴史を持つ人気ブラウザですが、プライベートブラウザではありません。以下は、そのデータ収集系通信の一部です 👉

* prod.classify-client.prod.webservices.mozgcp.net on TCP port 443
* prod.remote-settings.prod.webservices.mozgcp.net on TCP port 443
* mc.prod.ads.prod.webservices.mozgcp.net on TCP port 443
* prod.detectportal.prod.cloudops.mozgcp.net on TCP port 80
* push.services.mozilla.com on TCP port 443
* prod.balrog.prod.cloudops.mozgcp.net on TCP port 443
* telemetry-incoming.r53-2.services.mozilla.com on TCP port 443
* safebrowsing.googleapis.com on TCP port 443
* firefox.settings.services.mozilla.com on TCP port 443
* ads.mozilla.org on TCP port 443
* aus5.mozilla.org on TCP port 443
* services.addons.mozilla.org on TCP port 443
* location.services.mozilla.com on TCP port 443
* a1887.dscq.akamai.net on TCP port 80
* push.services.mozilla.com on UDP port 443
* detectportal.firefox.com on TCP port 80
* incoming.telemetry.mozilla.org on TCP port 443
* r10.o.lencr.org on TCP port 80
* prod.content-signature-chains.prod.webservices.mozgcp.net on TCP port 443
* e3913.cd.akamaiedge.net on TCP port 80
* aus5.mozilla.org on UDP port 443
* content-signature-2.cdn.mozilla.net on TCP port 443
* a19.dscg10.akamai.net on TCP port 80
* edgedl.me.gvt1.com on TCP port 443
* attachments.prod.remote-settings.prod.webservices.mozgcp.net on TCP port 443
* addons.mozilla.org on TCP port 443
* pki-goog.l.google.com on TCP port 80
* edgedl.me.gvt1.com on UDP port 443
* ocsp.digicert.com on TCP port 80

---

**クラッシュレポートについて:** 現在、HuBrowser はクラッシュレポートを収集していません。つまり、あなたの端末でクラッシュしていても、私たちには自動では分かりません 😊。一般的にはデバッグのためにログを取るので珍しいやり方ですが、ゼロトラッキング方針に沿っており、性能面でもわずかな利点があります。将来的に明確な説明と同意ベースで、任意参加のクラッシュ報告を復活させる可能性はあります。もしクラッシュに気づいたら、ぜひ教えてください。🛠️

**私たちが最優先にしているのは、あなたのプライバシーです。HuBrowser で、本当にプライベートな Web を体験してください。🕶️🌐**
