---
title: "生成AIニュース 2026/12/29 その他まとめ：AWSがOpenAI向け管理型エージェント解説、CodexでiPhoneアプリ"
emoji: "🗞️"
type: "idea"
topics: ["ai", "生成ai", "llm", "news"]
published: false
---

## ニュース一覧

### AWS、「Amazon Bedrock Managed Agents for OpenAI」（プレビュー）の解説記事を公開

AWS は12月28日、**OpenAI のモデルで長時間動くエージェントを構築・実行できる「Amazon Bedrock Managed Agents for OpenAI（BMA）」** の仕組みと使い方を公式ブログで紹介しました。BMA は OpenAI の Codex 製品で使われるエージェントの実行基盤（ハーネス）を Amazon Bedrock 上でマネージドに動かすもので、推論とセッションの状態は Bedrock 上に、コマンドの実行は利用者が管理する環境に置かれます。API は OpenAI の Agents API に沿っており、認証には API キーの代わりに AWS の IAM を使います。**プレビュー期間中は BMA 自体の追加料金はかからず**、モデルの推論と利用した AWS リソースの通常料金のみが発生します。

**このニュースの影響**：エンジニアは、エージェントのループやセッション保存を自前で作らずに、AWS の IAM による権限管理のなかで OpenAI モデルのエージェントを動かせます。提供はプレビューで一部のリージョンに限られる点に注意が必要です。

**なぜ重要か**：OpenAI のエージェント基盤を AWS 上で企業の既存のセキュリティ管理と組み合わせて使えるようにする取り組みで、クラウド各社のエージェント実行基盤の競争を示しています。

**キーワード**：`Amazon Bedrock` `AWS` `OpenAI` `Codex` `AIエージェント`

出典：[AWS Machine Learning Blog：Introducing Amazon Bedrock Managed Agents for OpenAI (preview)](https://aws.amazon.com/blogs/machine-learning/introducing-amazon-bedrock-managed-agents-for-openai-preview/)、[The Next Web](https://thenextweb.com/news/aws-bedrock-managed-agents-openai-codex-preview)

### OpenAI の Codex Cloud、iPhone・iPad アプリをブラウザでプレビュー可能に — Xcode の準備不要

Digital Trends によると、**OpenAI の Codex Cloud で、iPhone・iPad 向けアプリを作り、ブラウザ上で動かして試せる** ことが紹介されています。OpenAI のヘルプ記事では、クラウドのタスクで Codex にアプリのプレビューを表示させ、操作を試して変更を頼めること、チャット内の専用リンクからスマートフォンでも開けることが説明されています。対象は **ChatGPT Plus・Pro・Business で Codex Cloud を使える利用者** です。ただし、プレビューのリンクを開いてもアプリはインストールされず、実機に入れるには **Xcode を備えた Mac** が引き続き必要です。

**このニュースの影響**：開発者は、Mac や Xcode を用意しなくても、スマートフォンからアプリの試作と動作確認を進められます。Android と Apple Watch のプレビューには対応していません。

**なぜ重要か**：AI コーディングエージェントが、コードを書くだけでなく、モバイルアプリの動作確認まで手元の開発環境なしで行えるようになってきたことを示しています。

**キーワード**：`Codex` `OpenAI` `ChatGPT` `iOSアプリ開発` `Xcode`

出典：[Digital Trends](https://www.digitaltrends.com/computing/openai-codex-build-iphone-apps-on-iphone/)、[OpenAI Help Center：Using Codex Cloud](https://help.openai.com/en/articles/20001545-using-codex-cloud)

### Reflection AI、オープンモデル「Beam 1.0」の推論効率を解説 — 量子化で必要な GPU を8基から4基に

Reflection AI は12月28日、**総パラメータ5,010億（動作時230億）の MoE（混合エキスパート）モデル「Beam 1.0」** を、少ない GPU で動かすための取り組みを公式ブログで紹介しました。元の BF16 形式では100万トークンの文脈を扱うのに NVIDIA B300 が8基必要ですが、FP8 形式と NVFP4 形式（データを小さな数値で表す量子化）では **4基で動作** します。22のベンチマークの中央値で、FP8 は元の **99.93%**、NVFP4 は **98.98%** の性能を保ったとしています。あわせて、1度に7トークンを提案して生成を速める補助モデル「DFlash2」も紹介しています。

**このニュースの影響**：オープンモデルを自社で動かすエンジニアは、必要な GPU を減らして運用コストを下げられる可能性があります。数値はいずれも Reflection AI 自身の測定です。

**なぜ重要か**：大規模なオープンモデルを実用的なコストで動かすうえで、量子化と投機的デコーディングの効果を具体的な数値で示した事例です。

**キーワード**：`Reflection AI` `Beam` `量子化` `NVFP4` `オープンウェイト`

出典：[Reflection AI：Beam inference efficiency](https://reflection.ai/blog/beam-inference-efficiency)、[The Next Web](https://thenextweb.com/news/reflection-ai-beam-inference-four-b300-gpus)

### ドイツの消費者団体、Meta の AI エージェント「Muse」の利用規約に警告書

ドイツ・ニーダーザクセン州の消費者センター（Verbraucherzentrale Niedersachsen）は12月28日、**Meta の AI エージェント「Muse」の利用規約** などについて、Meta Platforms Ireland に警告書（Abmahnung）を送ったと発表しました。問題視したのは、無料体験中を含めていつでも料金を導入できる条項、Meta の裁量でエージェントの動作を監視・中断・変更できる条項、他人のデータを扱う際の同意の取得を利用者に負わせる条項などです。muse.ai のサイトに法律で求められる事業者情報の表示がないことも指摘しています。

**このニュースの影響**：Muse の利用者は、連携するサービスやエージェントがアクセスできるデータを確認しておくことが勧められています。AI エージェントを提供する企業にとっては、利用規約の書き方が欧州で問われる例となります。

**なぜ重要か**：他人のデータも扱う AI エージェントについて、責任の所在を利用規約でどう定めるかが争点になり始めています。

**キーワード**：`Meta` `Muse` `AIエージェント` `利用規約` `消費者保護`

出典：[Verbraucherzentrale Niedersachsen（プレスリリース・ドイツ語）](https://www.verbraucherzentrale-niedersachsen.de/pressemitteilungen/verbraucherzentrale-niedersachsen-mahnt-meta-wegen-kiagent-muse-ab-128272)、[The Next Web](https://thenextweb.com/news/meta-muse-terms-germany-consumer-group-legal-warning)

### マネースクエア、Gemini で相場ニュースを要約する「AIダイジェスト（β版）」を先行提供

**マネースクエア** は12月28日、**生成 AI が通貨ペアごとにその日の相場の動きを短くまとめる「AIダイジェスト（β版）」** を、12月26日から一部の顧客に先行提供していると発表しました。要約には Google の **Gemini** を使い、AlpacaTech と協力して、ミンカブ・ジ・インフォノイドなどのニュース提供元の記事をもとに作成します。運用実績（取引回数や確定損益）は AI を介さずにそのまま表示し、今後の経済指標や中央銀行の会合などの予定もあわせて表示します。

**このニュースの影響**：利用者は、自分の取引に関わる相場ニュースと運用結果を1つの画面で確認できます。同社は、AI の要約に誤りが含まれる可能性があり、投資判断を代行するものではないと注意しています。

**なぜ重要か**：国内の金融サービスで、生成 AI をニュース要約に使い、取引データとは切り分けて表示する慎重な導入例です。

**キーワード**：`マネースクエア` `Gemini` `要約` `金融` `通貨ペア`

出典：[PR TIMES（マネースクエア）](https://prtimes.com/main/html/rd/p/000000089.000010316.html)

---

*この記事は Claude により公開情報をもとに自動生成されています。詳細・正確な情報は各出典をご確認ください。*
