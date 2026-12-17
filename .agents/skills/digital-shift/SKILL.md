---
name: digital-shift
description: 手書きのメモ・資料・契約書・議事録・アンケートなどアナログ紙媒体PDF/画像を、原本に極めて忠実な生文字起こし（P1）および体系的な構造化Markdown（P2）へ変換し、二重の第三者検証（機械的監査＋検証サブエージェント qa-auditorによる視覚突合監査）を徹底するスキル。「/digital-shift」コマンドや「手書き資料のデジタル化」「〇〇の文字起こし」などの指示で呼び出されます。
---

# 手書き資料のマークダウン変換「デジタルシフト」スキル
手書きのメモ・資料・契約書・議事録・アンケートなどアナログ紙媒体PDF/画像を、原本に極めて忠実な生文字起こし（P1）および体系的な構造化Markdown（P2）へ変換し、二重の第三者検証（機械的監査＋検証サブエージェント qa-auditorによる視覚突合監査）を徹底するスキルです。

## ルールと制約（絶対遵守）

- **事前承認（HITL）の必須化**: 各フェーズの開始前、コマンド実行前、およびサブエージェント起動前には、必ずユーザーへ作業内容と対象ファイルを提示し、「y（はい）」の承認を得てから実行すること。
- **作業ディレクトリの分離**: 作業ファイルは `tasks/digital-shift/` 配下で管理する。存在しない場合はユーザー承認を得て作成し、対象PDFの配置を依頼すること。
- **素材ごとの出力分離**: 出力パスには素材ラベル（対象PDFごとの識別名）を挟み、複数素材を処理する際のファイル名衝突を防ぐ。以下のパス表記中の `<label>` は素材ラベルに置き換えること。
- **仮想環境の完全分離**: 画像変換（`pdf2image`）等で非標準ライブラリを使用する際は、必ず `tasks/digital-shift/.venv` 内で完結させ、ホスト環境を汚染しないこと。
- **実行環境（OS）への適応**: コマンド実行例は macOS/Linux 向けに記載されています。Windows 環境で実行する場合は、`python3` を `python`、仮想環境パスの `.venv/bin/` を `.venv/Scripts/` に読み替えて実行すること。
- **原本準拠の原則（推測・要約・編纂の完全禁止）**: 不鮮明な文字や略字をAIの自己判断で勝手に補完・創作することは厳禁。
- **判読不能マーキング規約の統一**:
  - 完全判読不能: `[判読不能]`
  - 推測可能だが確証なし: `[要確認: 〇〇？]`
  - 取り消し線・抹消: `[抹消線: 〇〇]`
  - 欄外追記・メモ: `[欄外追記: 〇〇]`
  - 図・イラスト・矢印、および他の4種に当てはまらない非手書き要素・イレギュラー要素（印刷物のロゴ・製品名・既製の罫線など）: `[図/イラスト: 概要説明]`
  - **書式は全マーカー共通で `[種別]` または `[種別: 補足]` の2形式を許容する**。`[判読不能]` も補足が必要な場合は `[判読不能: 〇〇]`（例: `[判読不能: 赤インクの掠れにより字形の特定不可]`）と記載してよい。ただし補足は必ずマーカー内に収め、マーカー外に地の文を書かないこと。また補足欄であっても、判読できない文字を推測で補完することは原本準拠の原則により禁止する（記載できるのは位置・インク色・状態などの客観的事実のみ）。
- **自己検証の禁止と独立第三者検証の徹底**: メインエージェント単独での完了判定を禁止し、必ず検証サブエージェント（`qa-auditor`）による画像突き合わせ監査とPASS判定を得ること。`qa-auditor` の起動時は、メインエージェントが検証単位ごとに QAブリーフ（`.agents/rules/workflow.md` §2・§4）を作成してそのパスを渡すこと（QAブリーフ必須。監査対象のパスや判定基準をプロンプトで直接渡さない）。

## ワークフロー
```mermaid
flowchart TD
    A["入力: 対象PDF資料"] --> B["フェーズ1: 規模判定 & 高解像度画像化<br/>(references/convert_pdf_to_images.py / DPI 300)"]
    B --> C["フェーズ2: P1 生文字起こし<br/>(handwritten-doc-extractor: mode=raw)"]
    C --> D["フェーズ3: 中間機械的スクリーニング<br/>(references/audit_handwritten.py --mode raw)"]
    D --> E["フェーズ4: V1 生文字起こし第三者視覚監査<br/>(qa-auditor: 原本画像とMarkdownを突合)"]
    E --> F["フェーズ5: P2 構造化・Markdown成形<br/>(handwritten-doc-extractor: mode=structure)"]
    F --> G["フェーズ6: V2 構造化Markdown最終第三者監査<br/>(qa-auditor: 意味変質・構文・可読性検証)"]
    G --> H["フェーズ7: 成果物提示 & クリーンアップ<br/>(ユーザー承認後に一時ファイル削除)"]
```

### フェーズ 1: 前提確認・規模判定と素材の画像化

1. **前提確認と規模判定**:
   - `tasks/digital-shift/` 内の対象PDFを確認し、総ページ数を判定する。
     - **小規模（5ページ未満 / 3,000〜5,000文字未満）**: Google AI Studio等の利用を案内。
     - **中規模（5〜20ページ）**: 本スキルの通常パイプラインで順次処理。
     - **大規模（20ページ超）**: コンテキスト圧迫防止のため、10〜12ページ単位のバッチに分割して実行。
   - ユーザーへ「手書き資料のデジタルシフト作業（全〇ページ）を開始します。よろしいですか？ (y/n)」と確認する。

2. **仮想環境の準備とPDF高解像度画像化**:
   - 承認後、`tasks/digital-shift/.venv` が未構築の場合は作成し、依存ライブラリをインストールする。
     ```bash
     python3 -m venv tasks/digital-shift/.venv
     tasks/digital-shift/.venv/bin/pip install -r .agents/skills/digital-shift/references/requirements.txt
     ```
   - 準備された画像化スクリプトを実行し、PDF各ページを高解像度画像（PNG、DPI 300）に一括変換する。
     ```bash
     tasks/digital-shift/.venv/bin/python3 .agents/skills/digital-shift/references/convert_pdf_to_images.py \
       --pdf "tasks/digital-shift/対象ファイル.pdf" \
       --output-dir "tasks/digital-shift/tmp/images/<label>" \
       --dpi 300 --format png
     ```
   - 出力される画像のファイル名は `page_001.png` 形式（3桁ゼロ埋め）となる。後続フェーズで生成するファイル名もこの桁数に合わせること。
   - ページサイズが大きい素材ではDPIが自動的に引き下げられ、`[WARN]` が出力される。

### フェーズ 2: P1 生文字起こし (Raw Transcript)
1. ユーザーに「特化型サブエージェント（`handwritten-doc-extractor`）による生文字起こしを開始します。よろしいですか？ (y/n)」と確認する。
2. 承認後、画像ごとに特化型カスタムサブエージェント（`handwritten-doc-extractor`）を呼び出し、原本忠実な生文字起こしを実行させる。
   - **サブエージェントへの指示内容**:
     - `image_path`: `tasks/digital-shift/tmp/images/<label>/page_001.png`
     - `output_path`: `tasks/digital-shift/tmp/raw/<label>/raw_page_001.md`
     - `mode`: `"raw"`
     - `document_type`: 文書種別（手書きメモ、契約書等）
     - 判読が難しい箇所は `tasks/digital-shift/.venv` の Pillow で該当領域を切り出して拡大し、確認すること（画像は読み込み時に長辺2000pxへ縮小される）。
3. 全ページの生文字起こしファイルが出力されたことを確認する。

### フェーズ 3: 中間スクリーニング（機械的自動検査）
1. 用意された機械的監査スクリプトを実行し、文字数・未解決タグ・フォーマット異常を一次検査する。
   ```bash
   python3 .agents/skills/digital-shift/references/audit_handwritten.py \
     "tasks/digital-shift/tmp/raw" \
     --mode raw \
     --output-report "tasks/digital-shift/tmp/audit_raw_report.md"
   ```
2. エラー（閉じられていないタグや極端な空ファイル等）が検知された場合は、対象ファイルを `handwritten-doc-extractor` で再修正する。

### フェーズ 4: V1 生文字起こしの第三者視覚監査 (qa-auditor)
1. **QAブリーフの作成（V1）**: `qa-auditor` の起動前に、メインエージェントが本フェーズを検証単位とする QAブリーフ（`tasks/qa/[CurrentSessionName]_qa_brief_<label>_v1.md`。`.agents/rules/workflow.md` §2・§4、雛形は `refer-doc/qa/qa-brief-template.md`）を作成する。大規模素材をバッチに分割した場合は、バッチごとに検証単位を分けて作成する（例: `tasks/qa/[CurrentSessionName]_qa_brief_<label>_v1_batch01.md`）。
   - **監査対象**: 原本画像（`tasks/digital-shift/tmp/images/<label>/page_001.png` 等）と生文字起こし（`tasks/digital-shift/tmp/raw/<label>/raw_page_001.md` 等）は git 管理外のため、監査するページ分をすべて個別に列挙する。
   - **合格条件**: 以下の本スキル固定の判定基準を転記する（スキル自体がユーザー承認済みの基準のため、追加の内容承認は不要）。
     - 画像上の手書き文字と生文字起こしのテキストを照合し、「誤読」「欠落」「勝手な補完（ハルシネーション）」がないこと。
2. ユーザーに「検証サブエージェント（`qa-auditor`）による生文字起こしの原本突き合わせ監査を開始します。よろしいですか？ (y/n)」と確認する。
3. 承認後、検証専用サブエージェント（`qa-auditor`）を直接起動（標準のサブエージェント起動ツールを利用）し、手順1の QAブリーフのパスを渡して視覚的突合監査を行わせる。
4. `FAIL` の指摘があった場合は、`handwritten-doc-extractor` に修正指示を出して再監査を行い、`PASS` を取得するまで繰り返す。再監査には同じ QAブリーフを使う（合格条件は凍結のまま。変更が必要な場合は凍結範囲の変更として、ユーザーの再承認を得て改訂する）。

### フェーズ 5: P2 構造化・Markdown成形 (Structured Markdown)
1. ユーザーに「生文字起こしのPASSを確認しました。構造化Markdownへの成形を開始します。よろしいですか？ (y/n)」と確認する。
2. 承認後、特化型カスタムサブエージェント（`handwritten-doc-extractor`）を呼び出し、体系的なMarkdownへ成形させる。
   - **サブエージェントへの指示内容**:
     - `image_path`: `tasks/digital-shift/tmp/images/<label>/page_001.png`
     - `output_path`: `tasks/digital-shift/markdown/<label>/structured_page_001.md`
     - `mode`: `"structure"`
     - 生文字起こしファイル（`raw_page_001.md`）を参照し、見出し・表・箇条書き・メタデータを付与して成形。
3. 複数ページを結合して1つのMarkdownにする場合は、`tasks/digital-shift/markdown/<label>/output_full.md` に集約する。

### フェーズ 6: V2 構造化Markdownの最終第三者監査 (qa-auditor)
1. **QAブリーフの作成（V2）**: `qa-auditor` の起動前に、メインエージェントが本フェーズを検証単位とする QAブリーフ（`tasks/qa/[CurrentSessionName]_qa_brief_<label>_v2.md`）を、フェーズ4と同じ規定で作成する（大規模素材のバッチ分割時は例: `_v2_batch01.md`）。
   - **監査対象**: 原本画像、生文字起こし、構造化Markdown（`tasks/digital-shift/markdown/<label>/structured_page_001.md` 等。集約した場合は `output_full.md` も）は git 管理外のため、すべて個別に列挙する。
   - **合格条件**: 以下の本スキル固定の判定基準を転記する（追加の内容承認は不要）。
     - 原本の持つ文意・数値が歪められていないこと。
     - 見出し階層（H1〜H3）、表組み（GFM Table）、箇条書き構文が正しくレンダリング可能であること。
     - 判読不能マーキングが正しく引き継がれていること。
     - 原本に存在しない情報の創作が含まれていないこと。
2. ユーザーに「検証サブエージェント（`qa-auditor`）による構造化Markdownの最終監査を開始します。よろしいですか？ (y/n)」と確認する。
3. 承認後、検証専用サブエージェント（`qa-auditor`）を直接起動（標準のサブエージェント起動ツールを利用）し、手順1の QAブリーフのパスを渡して構造化Markdownの品質を最終監査させる。
4. `FAIL` の指摘があった場合は、`handwritten-doc-extractor` に修正指示を出し、同じ QAブリーフ（合格条件は凍結のまま）で再監査する。`PASS` 判定を取得した時点で、最終成果物を確定する。

### フェーズ 7: 成果物提示とクリーンアップ
1. ユーザーへ最終出力された構造化Markdownファイル（`tasks/digital-shift/markdown/`）を提示・報告する。
2. `tasks/digital-shift/tmp/` 配下に作成された一時画像ファイル、中間生データ、監査レポート、および QAブリーフ（`tasks/qa/` 配下。既定で削除し、保管したい場合はユーザーが選択）などの削除対象リストをユーザーへ提示し、「一時ファイルをクリーンアップしてよろしいですか？ (y/n)」と確認する。
3. ユーザー承認後、安全にクリーンアップを実行してタスク完了とする。
