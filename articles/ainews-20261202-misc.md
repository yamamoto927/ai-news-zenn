---
title: "生成AIニュース 2026/12/02 その他まとめ：Claudeが顧客DCで稼働へ、AWSがエージェント統制"
emoji: "🗞️"
type: "idea"
topics: ["ai", "生成ai", "llm", "news"]
published: false
---

## ニュース一覧

### AWS、Anthropic の Claude を顧客のデータセンターで動かせるように — 初のオンプレミス提供と報道

AWS と Anthropic は AWS re:Invent 2026 で、企業が **自社のデータセンターで Claude を動かせる** ようにすると発表したと TechCrunch が報じました。AWS が顧客の施設内に専用環境を構築・運用する **「AWS AI Factories」** と Amazon Bedrock を通じて提供され、顧客は場所と電力を用意します。新しいハードウェア「Nitro v7」による分離で、AWS と Anthropic のどちらも顧客のプロンプトや出力にアクセスできないとされています。また「Claude Managed Agents for Amazon Bedrock」も同時に発表されました。

**このニュースの影響**：機密データを共有クラウドに送れない企業にとって、Claude を導入する選択肢が広がる可能性があります。オンプレミス版はまだ一般提供されておらず、料金は個別見積もりとされています。

**なぜ重要か**：初めてオンプレミスで提供されることで、Claude が自前で動かせるオープンウェイトモデルと同じ土俵に立つことになります。

**キーワード**：`Claude` `Anthropic` `AWS AI Factories` `オンプレミス` `Nitro`

出典：[Unite.AI（TechCrunch の報道を引用）](https://www.unite.ai/aws-to-offer-claude-in-customer-data-centers-through-ai-factories/)、[Amazon](https://www.aboutamazon.com/news/aws/aws-re-invent-2026-ai-news-updates)

### AWS、AI エージェントの行動をルールで縛る「AWS Greenlight」をプレビュー公開

AWS は、AI エージェントが決められた範囲を外れないようにする **「AWS Greenlight」** をパブリックプレビューで公開しました。自然言語で書いたルールを、自動推論（数理論理で正しさを確かめる技術）を使って **決定的なルール** に変換し、エージェントがツールを呼び出す段階でルール違反の操作をブロックします。ルールはエージェントの外側にあるオープンソースのサンドボックス「Strands Box」で実行されるため、エージェント自身がルールを書き換えられない設計です。

**このニュースの影響**：開発者は Kiro の拡張や、Claude Code・Codex のプラグインとして試せます。企業は顧客データの露出などを防ぐルールを、エージェントの外側から強制しやすくなります。

**なぜ重要か**：エージェントに任せる業務が増えるなか、プロンプトでの指示ではなく外部から強制する安全策がクラウドの標準機能になりつつあります。

**キーワード**：`AWS Greenlight` `AIエージェント` `自動推論` `ガードレール` `Lean`

出典：[The Register](https://www.theregister.com/ai-and-ml/2026/12/01/aws-presents-a-new-way-to-rein-in-rogue-agents/5313531)

### AWS、推論を高速化する「Trainium3SR」を限定プレビューで提供

AWS は、自社チップ Trainium3 と **新しい SRAM ベースのチップ** を組み合わせた推論システム **「Trainium3SR」** を発表しました。入力を処理する段階を Trainium3、出力トークンを生成する段階を新チップが担当します。Amazon の Ergo モデルは Trainium3 単体で毎秒400トークン超のところ、Trainium3SR との組み合わせで **毎秒最大2,200トークン**になるとしています。

**このニュースの影響**：現在は限定プレビューで、今後数か月で容量を増やし、パートナーのモデルを含む Bedrock の他のモデルにも対応を広げる予定です。応答速度が重要なエージェント用途で、より速いモデル実行を選べるようになる可能性があります。

**なぜ重要か**：AI の利用が推論中心に移るなか、クラウド各社が推論専用のハードウェアで速度を競う流れを示しています。

**キーワード**：`Trainium3SR` `AWS` `推論` `SRAM` `Amazon Bedrock`

出典：[Amazon](https://www.aboutamazon.com/news/aws/aws-trainium3sr-ai-inference-chip)

### Amazon Bedrock、利用者ごとに AI の支出上限を設定できる「Bedrock Gateway」

AWS は **「Amazon Bedrock Gateway」** とスマートルーティングを限定プレビューで発表しました。ユーザー・グループ・IAM ロールごとに **ドル建ての支出上限** を設定でき、上限に達するとリクエストが止まります。スマートルーティングは、難しいタスクを大きなフロンティアモデルに、簡単なタスクを安いモデルに振り分けます。

**このニュースの影響**：企業の管理者は、社内で AI の利用が広がっても部署やユーザーごとにコストを抑えやすくなります。上限の変更は AWS CloudTrail に記録されます。

**なぜ重要か**：エージェントの普及で AI の利用料が膨らみやすくなっており、コスト管理の仕組みが導入判断の重要な要素になっています。

**キーワード**：`Amazon Bedrock` `Bedrock Gateway` `モデルルーティング` `コスト管理` `IAM`

出典：[Amazon](https://www.aboutamazon.com/news/aws/aws-re-invent-2026-ai-news-updates)

### インドの Soket AI、政府主導で2700万ドルを調達 — 自国向けモデル「Eka-1」を公開

インド・ベンガルールの新興企業 Soket AI が、**インド政府が主導する2700万ドルのシード資金** を調達しました。うち約2100万ドルは国の「IndiaAI Mission」からの支援で、主に計算資源とストレージの形で提供されます。同社は **22のインドの言語** などに対応した263億パラメータのモデル「Eka-1」を Apache 2.0 ライセンスで Hugging Face に公開しており、2027年第1四半期に1200億パラメータのモデルを予定しています。

**このニュースの影響**：インドの多言語に対応したオープンモデルを、金融などの用途で試せる選択肢が増えます。

**なぜ重要か**：各国が自国の言語や安全保障のために「ソブリン AI（国産 AI）」を育てる動きが、政府の直接出資という形で進んでいます。

**キーワード**：`Soket AI` `Eka-1` `ソブリンAI` `IndiaAI Mission` `多言語モデル`

出典：[TechCrunch](https://techcrunch.com/2026/12/01/india-leads-sokets-27m-round-after-vcs-doubted-its-ai-model-ambitions/)

---

*この記事は Claude により公開情報をもとに自動生成されています。詳細・正確な情報は各出典をご確認ください。*
