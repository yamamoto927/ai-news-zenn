---
title: "生成AIニュース 2026/12/17 その他まとめ：Gemini Decision 2、Cyeraが10億ドル調達、生成AI大賞"
emoji: "🗞️"
type: "idea"
topics: ["ai", "生成ai", "llm", "news"]
published: false
---

## ニュース一覧

### Google、判断特化モデル「Gemini Decision 2」を公開 — 評価指標が13ポイント向上

Google は12月15日（米国時間）、文章を生成せず、選択肢ごとの確率を1回の処理で返す **判断特化型モデル「Gemini Decision 2」** を公開しました。テキスト・画像・音声・動画・PDF を入力でき、料金は **入力100万トークンあたり0.10ドル**、出力は無料です。Artificial Analysis の Decision Index では79点（13ポイント向上）で首位タイとしています。

**このニュースの影響**：エンジニアは、AI エージェントのツール選択やコンテンツ分類などを、モデル ID を `gemini-decision-2` に変更し、移行ガイドに沿って新モデルへ移行できます。

**なぜ重要か**：文章生成ではなく「判断」に絞ったモデルを低価格で提供し、エージェントの部品として使わせる流れを示しています。

**キーワード**：`Gemini Decision 2` `分類` `AIエージェント` `Google AI Studio`

出典：[Google：Gemini Decision 2: A frontier decision model](https://blog.google/innovation-and-ai/models-and-research/gemini-models/gemini-decision-2/)

### Google、学校や保護者が検索の AI 機能をオフにできる設定を導入へ — FTC と10億ドルで和解

Google は、K-12（小中高）の学校管理者や保護者が、**AI による概要（AI Overviews）や AI モード、Google レンズを除いた検索** を選べるようにすると発表しました。今後数か月で提供します。TechCrunch によると、13歳未満に保護者の同意なく Gemini を提供したとする米連邦取引委員会（FTC）の申し立てについて、Google は **10億ドル** を支払って和解することに合意しており、児童オンラインプライバシー保護法（COPPA）関連で過去最大の和解額です。

**このニュースの影響**：学校や保護者は、子どもが使う検索から AI 機能を外す選択肢を持てるようになります。Google は学校向けに Gemini を既定でオフにするとしています。

**なぜ重要か**：AI と検索を切り離せないとしていた Google が方針を変えた点で、子ども向けの AI 提供のあり方に影響する可能性があります。

**キーワード**：`AI Overviews` `COPPA` `FTC` `教育` `Google`

出典：[Google：Providing schools and parents controls for AI products](https://blog.google/products-and-platforms/products/education/ai-products-controls/)、[TechCrunch：Google will let schools switch off AI in Search after $1B FTC settlement](https://techcrunch.com/2026/12/16/google-will-let-schools-switch-off-ai-in-search-after-1b-ftc-settlement/)

### Anthropic、AI エージェントが物理機器を操作するための規格「MHS」を Arm と拡張

Anthropic は12月16日、AI エージェントが物理的な機器を安全に操作するための仕様 **「Model Hardware Standard（MHS）」** を、**Arm** や HHMI Janelia 研究所と協力して、単体の機器から多数の機器群や、センサーのような低消費電力の機器へと対象を広げたと発表しました。MHS は機器ごとに安全上の制限を設けつつ、ひとつのエージェントから異なる機器を操作できるようにするもので、現在は研究プレビューです。Infineon、NXP、Universal Robots、AWS、Oracle が対応や検討を進めており、今後オープンソース化する準備をしているとしています。

**このニュースの影響**：ロボットや製造装置を扱う企業・開発者は、メーカーの異なる機器をエージェントからまとめて扱える可能性があります。

**なぜ重要か**：AI エージェントの活躍の場をソフトウェアから物理世界に広げるための共通規格づくりの動きです。

**キーワード**：`Model Hardware Standard` `フィジカルAI` `ロボット` `Arm` `Anthropic`

出典：[Anthropic：Model Hardware Standard with Arm](https://www.anthropic.com/news/model-hardware-standard-arm)

### AI エージェントの安全管理を手がける Cyera、10億ドルを調達 — 評価額200億ドル

データセキュリティ企業の Cyera は12月16日、**10億ドル** の資金調達を発表しました。評価額は、2026年6月の120億ドルから **200億ドル** に上がりました。同社の「Omni」は AI エージェントの行動をリアルタイムで監視・承認する機能を持ち、追加機能「Agent Guardian」でエージェントの活動を可視化・制御できます。

**このニュースの影響**：企業が AI エージェントを業務に導入する際、その行動を監視・制御するセキュリティ製品の選択肢が強化されることが考えられます。

**なぜ重要か**：AI エージェントの普及に伴い、その安全管理が大型投資の対象になっていることを示しています。

**キーワード**：`AIエージェント` `セキュリティ` `資金調達` `Cyera`

出典：[TechCrunch：Cyera, a cybersecurity startup focused on agent safety, raises $1B](https://techcrunch.com/2026/12/16/cyera-a-cybersecurity-startup-focused-on-agent-safety-raises-1b/)

### 「Devin」の Cognition、セキュリティ企業 Zellic を買収 — 2か月足らずで2件目

AI コーディングエージェント「Devin」を開発する Cognition は12月16日、主に暗号資産分野で知られるセキュリティ企業 **Zellic** を買収したと発表しました。Zellic から独立した自律型アプリケーションセキュリティエージェント「V12」も含まれます。買収条件は非公表で、AI エージェントが書いたコードを守る Corridor Security に続く、**2か月足らずで2件目** のセキュリティ企業買収です。

**このニュースの影響**：Devin を使う企業にとっては、コード生成と脆弱性検査・修正を同じ事業者のツールでまかなえる方向に進む可能性があります。

**なぜ重要か**：AI コーディング企業がセキュリティ分野を取り込み、開発から防御までを一体で提供しようとする動きです。

**キーワード**：`Devin` `AIコーディング` `セキュリティ` `買収` `Cognition`

出典：[TechCrunch：Cognition acquires Zellic, its second cyber acquisition in as many months](https://techcrunch.com/2026/12/16/cognition-acquires-zellic-its-second-cyber-acquisition-in-as-many-months/)

### Adobe、Photoshop と Lightroom で生成 AI 機能をまとめてオフにする設定を提供

TechCrunch によると、Adobe は Creative Cloud のアプリで **生成 AI 機能をすべてオフにする設定** を提供し始めました。写真家からの不満を受けたものです。Photoshop 28.1、Lightroom Classic 16.1、Lightroom 10.1 以降で使え、オフにすると「生成塗りつぶし」などが無効になりますが、被写体の選択やマスクなど生成ではない AI ツールは使えます。Illustrator と InDesign には1月、Premiere と After Effects には春に対応予定です。

**このニュースの影響**：報道写真など、生成 AI の使用を避けたい利用者が、誤って生成機能を使うリスクを減らせます。

**なぜ重要か**：AI 機能を積極的に組み込んできたクリエイティブツールで、利用者が AI を使わない選択肢を求める声に応えた例です。

**キーワード**：`Photoshop` `Lightroom` `生成塗りつぶし` `Adobe`

出典：[TechCrunch：Adobe will let Photoshop and Lightroom users turn off generative AI](https://techcrunch.com/2026/12/16/adobe-will-let-photoshop-and-lightroom-users-turn-off-generative-ai/)

### Hugging Face、「tokenizers」v1.0.0 を公開 — 0.23比で最大50倍高速

Hugging Face は12月16日、文章をモデル用のトークン（単位）に分割するライブラリ **「tokenizers」の v1.0.0** を公開しました。0.23 に比べて **最大50倍高速** で、出力されるトークン ID は 99.99% のケースで 0.23.3 と同じとしています。一方、学習用 API は未搭載で、transformers ライブラリはまだ 0.23 を使っています。

**このニュースの影響**：エンジニアは、トークン化の高速化やメモリ削減の恩恵を受けられますが、学習用 API などが未移植のため、移行前に対応状況を確認する必要があります。

**なぜ重要か**：LLM の前処理を担う基盤ライブラリの初のメジャーバージョンです。

**キーワード**：`tokenizers` `トークナイザー` `OSS` `Rust` `Hugging Face`

出典：[Hugging Face：tokenizers v1.0.0: Faster. Correct. Everywhere.](https://huggingface.co/blog/tokenizers-v1-release)

### 「生成AI大賞2026」、鳥取市の ONESTRUCTION がグランプリ

一般社団法人 Generative AI Japan と日経ビジネスが主催する **「生成AI大賞2026」** の表彰式が12月16日に東京都内で開かれ、**鳥取市の ONESTRUCTION** がグランプリに選ばれました。同社の応募テーマは「生成AIで建設データをつくり、世界のインフラ開発を変える。」です。ファイナリストには日立製作所グループ、LayerX、フィックスターズなども名を連ねていました。

**このニュースの影響**：国内企業にとって、建設や金融、教育など多様な分野の生成 AI 活用事例を知る手がかりになります。

**なぜ重要か**：国内の生成 AI 活用事例を表彰する取り組みで、地方のスタートアップがグランプリに選ばれました。

**キーワード**：`生成AI大賞` `建設` `インフラ` `ONESTRUCTION` `Generative AI Japan`

出典：[日経ビジネス：生成AI大賞2026、ワンストラクションがグランプリ　8組の事例を表彰](https://business.nikkei.com/atcl/gen/19/00700/121600006/)、[PR TIMES：【生成AI大賞2026】ファイナリスト8組が決定](https://prtimes.jp/main/html/rd/p/000000020.000136396.html)

---

*この記事は Claude により公開情報をもとに自動生成されています。詳細・正確な情報は各出典をご確認ください。*
