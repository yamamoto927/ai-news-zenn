---
title: "生成AIニュース 2026/12/22 その他まとめ：国産LLM「edama-petit」公開、Notta停止続く"
emoji: "🗞️"
type: "idea"
topics: ["ai", "生成ai", "llm", "news"]
published: false
---

## ニュース一覧

### Third Intelligence、国産フルスクラッチ LLM「edama-petit-0.1」を公開 — 商用利用も可

東京の AI 企業 Third Intelligence が12月21日、日本語と英語を中心に一から学習した言語モデル **「edama-petit-0.1-31b-a3b」** を Hugging Face で公開しました。総パラメータは **約312億**、1トークンあたりに使うのは約32億の MoE（複数の専門部分を切り替えて使う構造）で、ライセンスは商用利用もできる Apache 2.0 です。ITmedia によると、同社は国内のフルスクラッチモデルとして最高水準の総合性能をうたい、3人のチームが約2.8か月で開発したとしています。

**このニュースの影響**：開発者は商用利用可能な国産モデルの選択肢が増えます。ただしモデルカードでは研究プレビューと位置づけられ、本番利用での検証はされていないと明記されています。

**なぜ重要か**：少人数・短期間で作られた国産モデルが、商用利用可能なライセンスで公開された例です。

**キーワード**：`edama-petit` `Third Intelligence` `国産LLM` `MoE` `Apache 2.0`

出典：[ITmedia AI+](https://www.itmedia.co.jp/aiplus/article/2612/21/2000004261/)、[Hugging Face：edama-petit-0.1-31b-a3b](https://huggingface.co/third-intelligence/edama-petit-0.1-31b-a3b)

### AI 文字起こし「Notta」、外部からの攻撃で停止続く — 再開の見通し立たず

AI 文字起こしサービス **「Notta」** が、**外部からの攻撃を検知** したとして12月20日からサービスを止めています。ITmedia によると、Web 版・スマホアプリ・デスクトップアプリがすべて使えず、12月22日以降の再開の見通しも立っていないとのことです。運営会社は影響範囲を調べており、顧客データへの影響や再開時期が分かり次第知らせるとしています。

**このニュースの影響**：会議の記録などに Notta を使う利用者や企業は、当面別の手段を用意する必要があります。連携する AI ボイスレコーダーは端末への録音はできますが、クラウドは使えません。

**なぜ重要か**：会議の音声など機密性の高いデータを扱う AI サービスが攻撃を受けた例で、利用企業のデータ管理にも関わります。

**キーワード**：`Notta` `文字起こし` `サイバー攻撃` `SaaS`

出典：[ITmedia AI+](https://www.itmedia.co.jp/aiplus/article/2612/21/2000004221/)

### Proton、プライバシー重視の翻訳サービス「Proton Translate」を開始

スイスの Proton が12月21日、AI アシスタント「Lumo」を使った翻訳サービス **「Proton Translate」** を始めました。**75言語** に対応し、テキストのほか画像や PDF・Word・PowerPoint などの文書も翻訳できます。TechCrunch によると、リクエストのログをサーバーに残さず、利用者のデータを AI の学習に使わないとしています。

**このニュースの影響**：利用者はアカウントなしでも1回2,000文字まで無料で使えます。開発者向けには API も用意されています。

**なぜ重要か**：プライバシーを売りにした AI 翻訳が、Google 翻訳などの大手サービスに対抗する選択肢として登場しました。

**キーワード**：`Proton Translate` `Lumo` `機械翻訳` `プライバシー`

出典：[TechCrunch](https://techcrunch.com/2026/12/21/proton-takes-on-google-translate-with-a-privacy-focused-translation-service/)

### Earendil、オープンソースの「エージェント OS」Pi Roam を公開 — 2,500万ドルを調達

ウィーンのスタートアップ Earendil が、複数の人が AI エージェントを作って共有・実行できるオープンソース基盤 **「Pi Roam」** を公開しました。TechCrunch によると、同社は USV、Accel、Balderton が主導するシードラウンドで **2,500万ドル** を調達しています。同社の AI ハーネス（モデルを動かすための土台）「Pi」は DeepSeek や Cloudflare、Vercel、Hugging Face などが利用しているとされます。

**このニュースの影響**：開発者は無料のオープンソース基盤でエージェントを動かす選択肢が増えます。有料の推論基盤「Radius」も提供されています。

**なぜ重要か**：エージェントの実行基盤をオープンソースで提供する動きが、大手のツールに対抗する形で広がっています。

**キーワード**：`Pi Roam` `Earendil` `AIエージェント` `オープンソース` `資金調達`

出典：[TechCrunch](https://techcrunch.com/2026/12/21/earendil-releases-pi-roam-an-open-source-agentic-operating-system/)

### Google、「AI 検索でクリックが大きく減った」とするブログ記事を削除し謝罪

Google は、AI 検索の普及で元のサイトへのクリックが **「はるかに少なくなっている」** と書いた Google Cloud のブログ記事を削除し、**「編集上の手落ち」** だったとして謝罪しました。TechCrunch によると、記事は AI クローラー向けに軽いテキスト版のページを配信する Google Cloud CDN を売り込むマーケティング記事でした。Google は、記事の書き方が広すぎ、検索部門の見解を反映していないと説明しています。

**このニュースの影響**：サイト運営者やメディアにとっては、AI 検索による流入減をめぐる Google 社内の見解の食い違いが表に出た形で、議論の材料になる可能性があります。

**なぜ重要か**：Google 検索は AI 回答がトラフィックを減らすという調査に反論してきた経緯があり、その立場との整合性が問われています。

**キーワード**：`Google` `AI検索` `AI Overviews` `Google Cloud CDN` `トラフィック`

出典：[TechCrunch](https://techcrunch.com/2026/12/21/google-blames-editorial-lapse-for-deleted-blog-post-on-ai-search-and-traffic-declines/)

---

*この記事は Claude により公開情報をもとに自動生成されています。詳細・正確な情報は各出典をご確認ください。*
