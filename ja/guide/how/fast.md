# HuBrowser はどれくらい 🚀 速い？

**関連:** [なぜブラウザにお金を払うのか？](browser-importance) | [機能一覧](https://hubrowser.com/ja/guide/basics/why) | [Dynamic Bookmarks](https://hubrowser.com/ja/guide/features/dynamic-bookmarks)

> [!TIP] ⚡ 速度最優先
> HuBrowser で最も重視しているのは速度です。市場で最速級のブラウザを目指して設計しています。
>
> あらゆる判断を速度基準で行っています。そのため機能やデザインで割り切りもありますが、用途に応じて複数のブラウザを使い分けることはいつでもできます。
>
> 私たちは日々、画面を何度もタップします。HuBrowser は、その 1 回 1 回を ⚡ 速くします。

## 🏗️ 高速な土台

- **🔧 Chromium エンジンを土台にしているため、出発点から高速です**
- Google が長年最適化してきた基盤で、近年は改善幅が小さくなっていても依然として非常に速いです

- **🧹 ブラウザエンジンから肥大化要因を取り除いています**
- 🚫 追跡機能を丁寧に削除:
- 行動追跡、感情分析、購買ログなど
- ✂️ 不要な重さも丁寧に削除:
- 古い端末向けの互換処理
- 企業向け機能の無効化
- **🐛 Removed debugging code**
- クラッシュが自動報告されず、正確な文脈を取りにくくなるため一般的ではない方法ですが、スタックトレース記録を省くことで大きく高速化しています
- 💬 クラッシュに気づいたら、ぜひ知らせてください
- **🛡️ Smart ad blocking**
- サイト破損を避けつつ、全体の速度がきちんと上がるように、強すぎないバランスで設計しています

## 💻 コード面の改善

- **⚡ 純粋な 64-bit ビルド**
- 現代のスマホはすべて 64-bit で動かせます
- **🔄 重要な部品を、より効率の高い言語で書き直しています**
- JavaScript → Java → C++ という流れで性能を磨いています
- **🧠 メモリ・電力・ライフサイクル管理を強化**
- Android ブラウザとしての実運用を前提に最適化しています
- **🎯 全体最適でプロジェクトを管理**
- 大手のようにブラウザを何百もの細かい部品に分割せず、HuBrowser は一体として改善しています
- そのため、部品をまたぐ最適化や、全体設計の改善を行いやすくなります

## 🔗 賢いリンク短縮経路

> [!TIP] 💡 実例
> YouTube の投稿内にある [このリンク](https://www.youtube.com/redirect?event=video_description&redir_token=QUFFLUhqazl3S3ppQjNTNDV1d3l3U1dzeWNMb0hncWdvZ3xBQ3Jtc0trTFNwdGFiVElaZ1BkNzRWLTBYanF3QUlOckhWdGE0WEp6ZXdSWThLSjVhVHh0dWVRMlhyR0JaU0c2LXNTMEhmV092eVdreG16cDhQcnZibWJlYzl0WXEySmJfazd4YzFKLUNtd2Y0VmpjNXhiMGdIWQ&q=https%3A%2F%2Fhubrowser.com) を普通に開くと、通常は YouTube の確認ページが出ます。ですが HuBrowser はそのまま目的地へ進みます。余計な確認も待ち時間もありません ⚡

- 🧠 URL、ページ要素、アドレスブック、DNS などを賢く解析し、HuBrowser は対象サーバーへ直接たどり着きます。次のような無駄な中継を飛ばせます。
- ❌ 「このリンクを開きますか？」の確認ページ（滞在時間を増やすために使われがちです）
- ⏸️ サードパーティーリンクでの短い待機（広告計測やデータ収集のため）
- 🔄 ゲートウェイリダイレクト（.com → .cn や www の付け外しなど）
- 🚀 **Preloading と prerendering** により、直接アクセスはさらに速くなります
- 💰 HuBrowser は、**技術面の革新** と **ビジネスモデルの革新** の両方でこれを実現しています。有料ブラウザなので、仲介業者へあなたのデータを売る必要がありません。だから中継も丸ごと省けます。

![Example](./life-of-click.webp)

## 🎯 速さを体感する

- 🤝 **HuBrowser の速さを知るいちばんの方法は、自分で試すことです。** 同じリンクを HuBrowser と他のブラウザで並べて開いてみてください。

- 📱 **QR コード読み取り速度テスト:** QR スキャンでリンクを開く速さを見比べてみてください（HuBrowser は 3 秒、Chrome / QQ Browser は 5 秒）。

- Video: [HuBrowser QR Scan Speed Demo](https://www.youtube.com/watch?v=OQa_tjWef8M)

- 🗣️ **音声検索デモ:** 実際の音声検索を見て、同じ検索を自分でも試して差を感じてみてください。

- Video: [HuBrowser Voice Search Demo](https://www.youtube.com/watch?v=YQmFzAOCuzo)

## 🎉 この速さを試してみる

> [!TIP] 🚀 まずは使ってみてください
> 速さは読むより触ったほうが早いです。[HuBrowser をダウンロード](https://play.google.com/store/apps/details?id=com.hubrowser) して、クリック、検索、ページ表示の違いをその手で確かめてください。
>
