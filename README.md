# Antigravity CLI 用の汎用ハーネス
このリポジトリ（`fundational-harness-agycli`）は、一般ビジネスユーザー（ナレッジワーカー）が日常業務でAIエージェント（[Antigravity CLI](https://antigravity.google/product/antigravity-cli)）を安全かつ効率的に活用するための「汎用的なルール・スキル・サブエージェント」のファイルセット（ハーネス）です。  
`fundational-harness`という名前の通り、**化粧のファンデーション（下地）と同じように「当リポジトリを下地にして各組織（企業）や各人用にカスタマイズ」してもらう想定**です。ナレッジワーカー層（非エンジニア）がステップバイステップでAI慣れしていく副次効果を期待しているので「原則、HITL（人間の都度確認と承認）のフェイルセーフ寄りの設計」になっています。

---

- [Antigravity CLI 公式ドキュメント](https://antigravity.google/docs/cli/overview)
  - [Antigravity CLI ダウンロードページ](https://antigravity.google/download#antigravity-cli)（未インストールの場合はこちらからインストール）
- ※[VS Code](https://code.visualstudio.com/): IDEは任意。必要に応じて

---

## クイックスタート（初回セットアップ）
本ハーネス（リポジトリ）を初めて利用する際は、事前に [Antigravity CLI ダウンロードページ](https://antigravity.google/download#antigravity-cli) から CLI をインストールした上で、以下の**1行をコピーしてチャット欄に送信**してください。  
AIが [`refer-doc/init-setup-guide.md`](./refer-doc/init-setup-guide.md) の手順を読み取り、環境診断から初期設定の手順案内・設定用コードの生成までを対話形式でナビゲートします（※セキュリティ仕様上、ホスト設定ファイルの保存やCLI再起動などはAIの案内に沿ってユーザー自身が実施します。手動での設定方法や各設定値の詳細も同ガイドを参照してください）。

> [!NOTE]
> - **AIへの送信テキスト（コピーしてチャット欄に貼り付けてください）:**  
> チャット欄（ターミナル画面）の表示及び Antigravity CLI の起動方法 -> `Com/Ctrl + J`でチャット欄を開いて`agy`と入力（※事前に [Antigravity CLI のインストール](https://antigravity.google/download#antigravity-cli)が必要です）
> ```text
> ./refer-doc/init-setup-guide.md の「初回セットアップ手順（AI向けタスクフロー）」を読んで初期設定を実行して
> ```

## 法人向けプラン（Google Workspace: 組織アカウント経由のGemini）と違って、個人の有料アカウント（Google AI Pro など）ではオプトアウトしても学習利用（情報漏えい）のリスクがある
仕事用・学校用のGoogleアカウント（Workspace）経由で使う場合は個人向けとは別の規約が適用され、法人向けプランはデフォルトで入力データが外部の生成AIモデル学習に使われない（オプトアウト設定）運用になっており、人間のレビュアーによる監視も行われません。  
しかし、個人向けプランは有料であっても**初期設定では学習利用の対象になります**。これを止めたい場合は、アクティビティ設定などから明示的にオプトアウト（学習させない設定）する必要があります。基本的には`/config`コマンドまたは設定から「**Enable Telemetry（テレメトリを有効にする）**」をオフ（無効）にすることでオプトアウトとなりますが、Googleはこのオプトアウト（テレメトリのオフ設定）によって**100%学習に使われないとは保証・明言していない**という事実を知っておいてください。

## ハーネス（AI利活用環境ファイル）について
本リポジトリでは「ハーネス（AI利活用環境ファイル）」を、以下のファイルセットから構成される仕組み（AI利用時の安全なガードレール）と定義しています。

### システムプロンプト・憲法（`GEMINI.md`）: 
AIの行動規範となる最優先ルールファイル。内容は**200行未満に収める**ことが推奨されている。

> [!NOTE]
> Antigravity CLI では`GEMINI.md`と`AGENTS.md`の両方が読み込まれ、見つかったものはすべて足し合わされます（どちらかが優先されるわけではありません）。

### サブエージェント（`.agents/agents`）: 
タスクを並列処理する専門アシスタント。作業を分担することでメインエージェントの記憶容量（コンテキスト）の圧迫を防ぎ、回答精度を保ちます。

### ルール（`.agents/rules`）: 
タスク実行時や特定フェーズ（対話、レビュー、安全確認など）における具体的な運用ルール。

### スキル（`.agents/skills`）: 
定型業務や特定作業をAIに実行（作業代行）してもらうための標準手順書（マニュアル）ファイル。内容は**500行未満に収める**ことが推奨されている。
- AIを用いた業務効率化スキルの作成を検討する際の参照記事（[Microsoft 謹製 デスクトップアプリ「Skill Recorder」で業務効率化スキル（SKILL.md）の作成が捗る？](https://zenn.dev/benjuwan/articles/c2ba48e7662f92)）

#### サードパーティ（第三者作成）スキル
- [`.agents/skills/grill-with-docs`](https://github.com/mattpocock/skills)   
`grill-with-docs`は、計画や設計についてAIが人間に質問をしてくれるスキル。内部的には質問攻めを担当する[`grilling`](.agents/skills/grilling)と、用語や ADR（Architecture Decision Record: アーキテクチャに関する重要な意思決定の記録文書） の文書化を担当する[`domain-modeling`](.agents/skills/domain-modeling)の2つのスキルを同時に起動する（両スキルとも同じサードパーティ元）。  
一気に大量の質問をしてくるのではなく、論点を1つ1つ質問してきて、推奨の回答も用意してくれるので答えやすい。成果物として`CONTEXT.md`に対象ドメインの用語を残してくれたり、ADR用のドキュメントを残してくれたりする。  
grill（厳しく尋問するという意味らしい）という名前のとおり、曖昧な部分が残っている限り質問が止まらず、すべての論点に答え終わってはじめて完了となる。対話が終わる頃には詳細な実装計画が作成できるだけの情報が整う。

### フック（`.agents/hooks`）: 
特定フェーズ時に発動するシステム制約。これにより自動的に発動する機能を付与したり、AI制御を実現できたりする。  
※同梱のフック（`.agents/hooks`）は `.agents/hooks.json` で登録済みです。自作のフックを追加する場合は [`hook-setup-guide.md`](./refer-doc/hook-setup-guide.md) を参照してください。
- フックが正しく登録されているかは `/hooks` コマンドで確認できます。
- Claude Code 版にある、日本語の説明がないコマンド実行をブロックするフック（`PreToolUse`）はありません。

> [!CAUTION]
> 各種フックはPythonスクリプトなので[Download Python | Python.org](https://www.python.org/downloads/)からPythonをインストールしてください。
> - `.agents/hooks.json` の実行コマンドは Mac / Linux 用の `python3` です。**Windows OS では `python` に書き換えて**ください（例：`"command": "python ./hooks/pre-invocation-inject.py"`）。
> - Antigravity CLI では、`~/.gemini/antigravity-cli/settings.json` に書いたフックは読み込まれません。フックは `.agents/hooks.json`（ワークスペース）か `~/.gemini/config/hooks.json`（グローバル）に書きます。

### MCP（`.agents/mcp_config.json`）: 
AIと外部サービスをつないで、AIの対応範囲を拡張するための規格（仕組み）。

## プロジェクト構成とプラグイン構成の違い
Antigravity CLI では、カスタムルール・スキル・サブエージェントを読み込む仕組みとして、**「プロジェクトローカル構成（.agents/）」** と **「公式プラグイン構成（plugins/）」** の2種類のディレクトリ構造をサポートしています。  
Antigravity CLI の内部ロジックにおいて両方の自動検出・ロードに対応しているため、**どちらの構造で配置しても機能上の違いはなく、ルールやスキルは同等に正常動作**します。利用用途や運用スタイルに合わせて選択してください。

### 1. プロジェクトローカル構成（本リポジトリの標準構造）
プロジェクトのルートディレクトリに `.agents/` フォルダを配置する構造です（`.agents/rules/`, `.agents/skills/`, `.agents/agents/` など）。

- **適用場所**: プロジェクト内（リポジトリ内）のみ
- **メリット**:
  - Git などでコードと一緒に管理できるため、**チームメンバー全員でまったく同じルールやスキルを共有・強制しやすい**。
  - プロジェクト固有の制約（社内用語、指定のコード規約など）に合わせた細かなカスタマイズが容易。
- **デメリット**:
  - 他のプロジェクトや別ディレクトリで作業する際には設定が引き継がれない。

### 2. 公式プラグイン構成（公式ドキュメント `features` 記載の構造）
公式ドキュメント（[Features: Plugins](https://antigravity.google/docs/cli/features#plugins)）で解説されている構造です。`~/.gemini/antigravity-cli/plugins/<plugin_name>/` 配下（OSホスト環境）にマーカーファイル（`plugin.json`）とともに配置します。

- **適用場所**: PC（マシン）全域のすべての作業ディレクトリ
- **メリット**:
  - どのプロジェクトやディレクトリで CLI を起動しても、**常に同じルール・スキル・品質で AI を活用できる**。
  - 共通の汎用ハーネス（リサーチ、資料作成、文書レビューなど）として組織内へ一括配布しやすい。
- **デメリット**:
  - プロジェクトごとの特殊な個別ルールや限定的な制約に対応させづらい。
