---
title: "生成AIニュース 2026/12/25 その他まとめ：ルネサスとアトムが協業、ThingsがMCP対応"
emoji: "🗞️"
type: "idea"
topics: ["ai", "生成ai", "llm", "news"]
published: false
---

## ニュース一覧

### ルネサスとアトム、ヒューマノイドロボット向け半導体の開発で協業 — 半導体工場での活用も

**ルネサス エレクトロニクス** と、国産ヒューマノイドロボットを開発するスタートアップの **アトム** は 2026年12月24日、ヒューマノイドロボット向け半導体の開発と製造現場での活用に向けた協業の **基本合意書（MOU）** を締結したと発表しました。AI 推論による機体制御やモーター制御、センサー信号処理、電源管理などに使う半導体をアトムの要求をもとに検討し、アトムは先行ユーザーとして評価結果や要求仕様を提供します。ルネサスの半導体製造拠点では、部材搬送や設備点検などの作業でロボットを試験導入し、効果を検証するとしています。

**このニュースの影響**：フィジカル AI（現実世界で動く AI）を手がける国内の開発者・企業にとって、国内の半導体メーカーとロボット企業が組んだ部品・供給網づくりの動きとなります。製造業では、クリーンルームのような厳しい環境でのヒューマノイド活用の検証結果が、今後の導入判断の参考になる可能性があります。

**なぜ重要か**：日本のサプライチェーンに根差したヒューマノイドロボット産業の育成を掲げた、国内企業同士の協業です。

**キーワード**：`フィジカルAI` `ヒューマノイドロボット` `半導体` `ルネサス` `アトム`

出典：[ルネサス エレクトロニクス：アトムとルネサス、ヒューマノイドロボット向け半導体の開発と、製造現場での活用に向けて協業](https://www.renesas.com/ja/about/newsroom/atom-renesas-collaboration)

### Google、サイバー防御向けモデル「Gemini Helium for cyber」を承認組織に提供

Google は 2026年12月23日（米国時間）、12月18日に公開したモデル「Gemini Helium」をベースにした **サイバー防御向けモデル「Gemini Helium for cyber」** を発表しました。審査済みの防御組織向けプログラム「**Fairwind Program**」で承認されたアカウントが、API から利用できます。脆弱性修正パッチの生成を測るベンチマーク CWE-bench v2 で **70.5%（Pass@1）** を記録し、Google は「Gemini Neon for cyber」（70.7%）にほぼ並ぶ性能を半分のコストで実現したとしています。

**このニュースの影響**：承認を受けたセキュリティチームは、脆弱性の発見やパッチ案の作成といった大量の作業を、より低コストのモデルで並列に処理できるようになる可能性があります。利用には事前の承認が必要で、一般の開発者がすぐに使えるものではありません。

**なぜ重要か**：Google は防御組織向けのモデルとして「Gemini Neon for cyber」や「Gemini Titanium」に続いて Helium for cyber を加え、用途やコストに応じた選択肢を広げています。

**キーワード**：`サイバーセキュリティ` `脆弱性診断` `Gemini Helium` `Fairwind Program` `Google`

出典：[Google：Introducing Gemini Helium](https://blog.google/innovation-and-ai/models-and-research/gemini-models/introducing-gemini-helium/)、[The Decoder](https://the-decoder.com/gemini-helium-for-cyber-is-googles-latest-ai-model-for-cyber-defense/)

### ToDo アプリ「Things」、MCP に対応 — ChatGPT や Claude からタスクを追加・整理

Apple の 2026年 Mac App of the Year に選ばれた ToDo アプリ **「Things」** が、AI アプリと外部ツールをつなぐ標準規格 **MCP（Model Context Protocol）** への対応をパブリックベータとして始めました。Mac 上で動くローカルサーバーは Things のデータを読み書きでき、クラウドサーバーは ChatGPT や Claude などのモバイルアプリからタスクやプロジェクトの作成（書き込みのみ）ができます。利用には **Things 3.26** への更新が必要です。

**このニュースの影響**：利用者は、AI アシスタントとの会話からそのまま ToDo やプロジェクトを作成・整理できるようになります。開発者にとっては、人気の個人向けアプリでも MCP 対応が広がっている例になります。

**なぜ重要か**：Todoist や Notion などに続き、個人向けの生産性アプリでも AI アシスタントとの連携が標準になりつつあります。

**キーワード**：`MCP` `AIエージェント` `生産性アプリ` `Things` `ChatGPT` `Claude`

出典：[TechCrunch：Popular to-do app Things now works with ChatGPT and Claude](https://techcrunch.com/2026/12/24/popular-to-do-app-things-now-works-with-chatgpt-and-claude/)

### Claude Code 開発者のボリス・チェルニー氏、「今の使い方」12項目を紹介

Anthropic で **Claude Code** の開発を担当する **ボリス・チェルニー氏** が、2026年12月23日（米国時間）に X で、自身の現在の使い方を12項目にまとめて紹介しました。作業の約95%を、複数の作業を1つの画面で管理できる「Projects」機能で行い、確認なしで作業を進められる「自動モード」を常に使っているといいます。ほかに、目標ベースで指示を書く、Claude 自身に作業結果を検証させる、コードレビューを CI で自動化する、といった方法を挙げています。

**このニュースの影響**：Claude Code を使う開発者は、作業をより大きな単位で任せる、検証やレビューを自動化するといった運用を見直す参考になります。

**なぜ重要か**：コーディングエージェントの使い方が、1年前の「細かく指示する」形から「大きな目標を任せる」形に変わりつつあることを、開発者本人が示しています。

**キーワード**：`AIコーディング` `コーディングエージェント` `Claude Code` `MCP` `CI`

出典：[ITmedia AI＋：Claude Code開発者「今の私の使い方」12選を紹介](https://www.itmedia.co.jp/aiplus/article/2612/24/2000004363/)、[The Decoder](https://the-decoder.com/how-claude-codes-creator-boris-cherny-changed-the-way-he-works-with-his-own-tool/)

---

*この記事は Claude により公開情報をもとに自動生成されています。詳細・正確な情報は各出典をご確認ください。*
