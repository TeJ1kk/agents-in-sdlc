---
title: "レッスン 5 - quality-checks skill をカスタマイズして使う"
description: "既存の quality-checks skill を確認し、報告形式をカスタマイズして、絞り込み機能を検証します。"
authors:
  - geektrainer
lastUpdated: 2026-09-29
---

コードを書くことだけが開発ではありません。手動でコードが動作することを確認し、instruction file を使って標準に従うようにしました。テストや lint、継続的インテグレーション（CI）のほかの作業はどうでしょうか。

このような作業には **agent skill** が適しています。Skill は、こうした処理を正しく実行する方法を Copilot が理解するのに役立ちます。

このレッスンでは、次のことを行います。

- 既存の `quality-checks` skill を確認する。
- 結果の表示形式をカスタマイズする。
- Skill を再読み込みして実行する。

## シナリオ

Tailspin Toys はユニット テスト、lint、型チェックに `quality-checks` skill を使っています。チームでは、結果を読みやすくするため、報告を改善したいと考えています。

## Instruction、script、resource

Agent skill は、再利用できるタスクの指示、実行可能な script、補助的な resource をまとめたものです。基本的には、skill 名を付けたフォルダーと、その中に置かれた `SKILL.md` で構成されます。Markdown file には skill の内容を定義する `name` と `description` の frontmatter、skill の概要、呼び出すタイミングのガイダンスを記載します。必要に応じて、script やほかの resource を含むサブフォルダーを追加できます。

> [!NOTE]
> Skill に追加のフォルダーやファイルは必須ではありません。Tailspin Toys の `quality-checks` skill は、プロジェクトにある既存のコマンドを使うため、`SKILL.md` のみで構成されています。

Skill は、チームで共有して再利用できるようプロジェクトの `.github/skills` に置くことも、ユーザーの skill フォルダー `~/.copilot/skills` に置くこともできます。

## Skill を確認する

Tailspin Toys チームがユニット テスト、lint、型チェックの実行に用意した `quality-checks` skill を確認しましょう。

1. Codespace に戻ります。Codespaces エディターで `.github/skills/quality-checks/SKILL.md` を開きます。
2. 先頭にある `name` と `description` を読みます。Description を基に、Copilot は skill を呼び出すタイミングを判断します。
3. 指示を読み、Copilot がテストと lint の手順をどのように実行するか確認します。
4. Skill に **Results output formatting** セクションがまだないことを確認します。

## 変更前に skill を実行する

Skill は Copilot CLI から直接呼び出すことも、自然な言葉で依頼することもできます。3 つのチェックを実行するよう Copilot に依頼します。

1. Interactive mode の絞り込み機能の会話に戻ります。
2. 次のプロンプトを送信します。

   ```plaintext
   quality-checks skill を実行して、ユニット テスト、lint、型チェックを行ってください。
   ```

3. 最後に表示される報告を確認します。

## 報告をカスタマイズする

何が実行され、成功したか、ツールが実際に何を報告したかがわかる、より良い報告が必要です。Skill を更新して、その形式で報告するようにします。

1. `.github/skills/quality-checks/SKILL.md` に戻ります。
2. 次のセクションをファイルの末尾に追加します。

   ```markdown
   ## Results output formatting

   実行が完了したら、実行した各コマンドと、その結果が成功、失敗、ブロックのいずれかを報告してください。テスト件数、所要時間、エラー、警告などの指標は、ツールが報告した場合に限り含めてください。失敗やブロックがある場合は、次の対応を明示してください。スキップされたチェックや未完了のチェックを成功として報告しないでください。
   ```

3. ファイルは自動的に保存されます。

## 更新した skill を実行する

変更の効果を確認しましょう。Copilot CLI は会話を再起動せずに、編集した skill を再読み込みできます。

1. 次のコマンドを入力します。

   ```plaintext
   /skills reload
   ```

2. 先ほどと**同じプロンプト**を使います。

   ```plaintext
   quality-checks skill を実行して、ユニット テスト、lint、型チェックを行ってください。
   ```

3. 最後の報告を確認し、最初の結果と比較します。

## まとめと次のステップ

既存の agent skill をカスタマイズして実行しました。このレッスンでは、次のことを行いました。

- ユニット テスト、lint、型チェック用の `quality-checks` skill を確認する。
- 結果の報告形式をカスタマイズする。
- Skill を再読み込みして実行する。

この変更は絞り込み機能の PR に含めます。次は[Playwright MCP サーバーを使って][next-lesson]、Copilot がサイトを直接操作できるようにします。

## Skill の例をさらに確認する

以下のコミュニティの例は参考資料です。追加の作業ではありません。

- [Agent Skills 仕様][skill-spec]
- [コントリビューションのワークフロー: `make-repo-contribution`][contribution-example]
- [要件文書: `prd`][prd-example]
- [図と同梱のエクスポート script: `drawio`][drawio-example]
- [ブラウザー テスト: `webapp-testing`][browser-example]

[previous-lesson]: ../4-custom-instructions/
[next-lesson]: ../6-mcp-playwright/
[skill-spec]: https://agentskills.io/specification
[contribution-example]: https://github.com/github/awesome-copilot/tree/main/skills/make-repo-contribution
[prd-example]: https://github.com/github/awesome-copilot/tree/main/skills/prd
[drawio-example]: https://github.com/github/awesome-copilot/tree/main/skills/drawio
[browser-example]: https://github.com/github/awesome-copilot/tree/main/skills/webapp-testing
