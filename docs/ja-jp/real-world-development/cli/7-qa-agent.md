---
title: "レッスン 7 - QA agent を作成して使う"
description: "Issue の要件、quality-checks skill、Playwright MCP を組み合わせた QA custom agent を作成します。"
authors:
  - geektrainer
lastUpdated: 2026-09-18
---

`quality-checks` skill で自動チェックを実行し、Playwright MCP でブラウザーから絞り込み機能を確認しました。次はこれらの機能を明確な QA プロセスを持つ custom agent にまとめます。

このレッスンでは、次のことを行います。

- Custom agent と instruction、skill、MCP ツールの連携方法を確認する。
- 再利用可能な品質保証用の設定を作成し、内容を確認する。
- QA agent を選択し、絞り込み issue に照らして報告をレビューする。

## シナリオ

Tailspin Toys は、プルリクエスト（PR）を開く前に、要件、コード品質、自動チェック、テスト カバレッジ、ブラウザーでの動作を一貫して確認したいと考えています。Custom agent が QA プロセスを調整し、再利用できるレポートを作成します。

## Custom agent とは

Custom agent は、Markdown のプロファイルで定義する、Copilot の特化したバージョンです。プロファイルには、agent の目的、指示、利用できるツールを記述します。このワークショップでは `.github/agents/qa.agent.md` に QA の役割を定義し、Copilot CLI で選択します。

これまでに使ったカスタマイズには、それぞれ異なる役割があります。リポジトリの instruction はチームの標準を説明し、`quality-checks` skill は繰り返し実行できるチェックをまとめます。Playwright MCP はブラウザー ツールを提供します。QA プロファイルは、要件を評価して結果を報告するために Copilot がそれらの機能をどう使うかを説明します。既存の機能を置き換えるものではなく、別の会話も必要ありません。

## QA プロファイルを作成する

機能の PR を開く前に、再利用可能な QA プロファイルを Copilot に作成してもらいます。プロファイルには、QA が実行するチェックと、作業上の制約を定義します。

1. Codespace に戻り、絞り込み機能の会話が Interactive mode であることを確認します。
2. 既定の agent に、新しい custom agent を作成するよう依頼します。

   ```plaintext
   .github/agents/qa.agent.md に QA という名前の custom agent を作成してください。機能を関連する issue と合意済みの要件に照らして確認し、リポジトリの instruction に従い、quality-checks skill を実行し、Playwright MCP で動作を検証してください。テスト カバレッジが不足している場合はテストを追加してください。

   各要件について、裏付けとなる証拠とともに pass、fail、blocked のいずれかを報告してください。実装コードを変更する前に確認を求め、変更を commit したりプルリクエストを開いたりしてはいけません。

   まずプロファイルだけを作成してください。レビューしたいので、ほかの作業はしないでください。
   ```

## プロファイルを確認する

新しい agent を使う前に、意図した QA ワークフローと制約が含まれていることを確認します。これにより、検証だけを依頼したのに不完全な agent や広範な権限の agent が機能を変更するのを防げます。

1. `/diff` を入力し、`.github/agents/qa.agent.md` を開きます。
2. frontmatter を確認します。`description` は必須です。`name` は省略できますが、設定すると agent の表示名がわかりやすくなります。
3. プロファイルの指示を確認します。QA が要件を起点にし、リポジトリの instruction に従い、`quality-checks` skill を実行し、Playwright MCP を使うことを確認します。
4. QA が証拠を示して報告し、実装コードを変更する前に確認を求め、変更を commit したりプルリクエストを開いたりしないことを確認します。
5. これらの責任や制約が欠けている場合は、続行する前に既定の agent に修正を依頼します。

## Issue を基に QA を実行する

Copilot CLI は会話の開始時にプロジェクトの agent を読み込みます。プロファイルを作成した後、同じ絞り込み機能の会話を再開して QA を選ぶと、会話にある issue と計画を利用できます。

1. 次のプロンプトで agent を有効にします。

   ```plaintext
   /agent QA
   ```

> [!NOTE]
> Agent を作成した直後は、利用可能な agent の一覧に表示されない場合があります。上記のコマンドを実行すると有効になります。

2. 次のプロンプトで QA agent に機能のレビューを依頼します。

   ```plaintext
   issue と計画で決めた内容に照らして絞り込み機能をレビューしてください。PR を作成できる状態ですか？
   ```

3. QA agent が作業を開始します。
4. 完了したら、作成された報告をすべて確認します。

## まとめと次のステップ

ワークフローに再利用可能な専門的役割を追加し、その成果をレビューしました。このレッスンでは、次のことを行いました。

- Custom agent と instruction、skill、MCP ツールの連携方法を確認する。
- 再利用可能な品質保証用プロファイルを作成して確認する。
- QA agent を選択し、絞り込み issue に照らして報告をレビューする。

実装、skill の更新、QA プロファイル、テスト、検証レポートの準備ができました。次は[これらを機能の PR にまとめ、Agent Merge を使います][next-lesson]。

## リソース

- [Copilot CLI 用 custom agent を作成する][create-agents]
- [Custom agent の構成][agent-config]

[previous-lesson]: ../6-mcp-playwright/
[next-lesson]: ../8-create-pull-request/
[create-agents]: https://docs.github.com/copilot/how-tos/copilot-cli/customize-copilot/create-custom-agents-for-cli
[agent-config]: https://docs.github.com/copilot/reference/custom-agents-configuration
