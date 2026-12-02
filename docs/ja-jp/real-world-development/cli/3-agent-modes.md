---
title: "レッスン 3 - Agent modes: Plan と Autopilot"
description: "Plan で進め方を合意し、Autopilot で issue に基づく絞り込み機能を実装し、Interactive mode で結果をレビューします。"
authors:
  - geektrainer
lastUpdated: 2026-09-18
---

プロジェクトに小さな機能を追加しました。より大きな変更には、しっかりしたプロセスが必要です。GitHub Copilot CLI は、組織で使われているワークフローに沿って、適切な方法で必要なものを作るよう設計されています。このレッスンは、agent を活用した一般的な開発プロセスを学ぶ一連のレッスンの最初です。issue から新機能を実装し、コードが正しく、機能が期待どおりに動作することを確かめてから、プロジェクトにマージします。

> [!NOTE]
> 機能の開発中は、同じ会話とブランチを使います。通常はファイル種別などに応じて複数のブランチや PR に分けますが、ここでは主な概念に集中できるよう簡略化しています。

このレッスンでは、次のことを行います。

- GitHub issue から新しい Copilot の会話を始める。
- Plan mode で要件を決める。
- Autopilot mode で新機能を実装する。
- コードをレビューする。
- 転送されたブラウザーで機能を手動検証する。

機能の開発を続ける中で、リポジトリの instruction を更新し、既存の `quality-checks` skill をカスタマイズし、MCP による検証を追加して QA agent を作成し、機能の PR を開きます。

## シナリオ

Tailspin Toys のカタログが増え、訪問者はカテゴリやパブリッシャーでゲームを絞り込む必要があります。バックログの issue には機能が記載されていますが、カテゴリを組み合わせる方法など、コーディング前に合意しておきたい詳細があります。Plan mode で判断を確定してから、Autopilot に範囲を明確にした実装を許可します。

## 背景

AI コーディング agent を開発ワークフローに取り入れても、基本は変わりません。むしろ、より重要になります。多くの開発者は次のような流れで作業します。

1. 実装する内容を説明した issue から始める。
2. 実装方法を計画する。
3. コードを作成してレビューする。
4. テストを実行し、コードを検証する。
5. 新しい機能を手動で検証する。
6. プルリクエスト（PR）を作成する。
7. コードのレビューと継続的インテグレーションが成功したら、コードをマージする。

> [!NOTE]
> 正確な手順はチームや組織によって異なりますが、多くは上記の流れを調整したものです。

この標準的な進め方を守ることで、AI が生成したコードが要件を満たし、手作業で作成したコードと同じレビュー プロセスを経るようにできます。

## 会話モード

**会話モード**は、agent にどれだけの自律性を与えるかを制御します。<kbd>Shift</kbd>+<kbd>Tab</kbd> を押すと、モードを切り替えられます。

- **Interactive**: あなたと agent が協力して作業します。Agent は変更を提案し、次の作業に進む前に入力を待ちます。
- **Plan**: Agent は最初に計画を作成し、プロジェクト ファイルを編集できません。
- **Autopilot**: Agent は自律的にコードを書き、テストを実行し、タスクが完了するまで反復します。

最初に Plan mode で計画をレビューしてから、Autopilot で実装します。

## Issue から始める

絞り込み機能に着手する前に Codespace に戻り、リポジトリとターミナルを準備します。

1. Codespace に戻ります。停止している場合は再起動します。
2. 星評価の PR がマージ済みであることを確認します。
3. ターミナルが開いていない場合は、<kbd>Control</kbd>+<kbd>`</kbd> (Mac) または <kbd>Ctrl</kbd>+<kbd>`</kbd> (Windows/Linux) を押します。
4. `main` を更新してから、絞り込み機能用のブランチを作成します。

   ```bash
   git checkout main
   git pull --ff-only
   git checkout -b game-filters-cli
   ```

5. Copilot CLI を起動します。

   ```bash
   copilot --yolo
   ```

6. <kbd>Tab</kbd> を 2 回押して **Issues** タブを開きます。
7. <kbd>A</kbd> を押して、すべての issue を表示します。
8. 矢印キーを使い、**Allow users to filter games by category and publisher** というタイトルの issue を選択します。
9. <kbd>C</kbd> を押して issue をプロンプトに追加し、**Session** タブに戻ります。

プロンプトの先頭に `#7`（または同様の番号）が表示されます。`#` を使うと、GitHub 上の issue やプルリクエスト（PR）を会話のコンテキストに追加できます。

## 絞り込み機能を計画する

計画を立てると、Copilot に任せる前に機能の実装方法やタスクの進め方を決められます。複雑な作業では、先に時間をかけて計画することをお勧めします。Plan mode に切り替えて、Copilot に計画を作成してもらいましょう。

1. <kbd>Shift</kbd>+<kbd>Tab</kbd> を押して Plan mode に切り替えます。プロンプトの下に **Plan** と表示されていることを確認します。
2. 前の手順で追加した issue の参照の後に、次のプロンプトを入力します。

   ```plaintext
   この機能を実装するための計画を作成してください。
   ```

Copilot はプロジェクトを調査し、最適な方法を検討して計画を作成します。

3. その過程で、絞り込み機能の動作方法について Copilot から質問されることがあります。希望に基づいて回答してください。正解は 1 つではありません。
4. 計画が完成したら、<kbd>Control</kbd>+<kbd>E</kbd> (Mac) または <kbd>Ctrl</kbd>+<kbd>E</kbd> (Windows/Linux) を押して計画を展開します。
5. 計画を上から下まで確認します。
6. 判断した内容と合わない部分があれば、Copilot に修正を依頼します。

## Autopilot を承認する

計画が完成してレビューも済んだので、実装に進みます。Autopilot を使って Copilot に作業を任せます。

Autopilot では、Copilot がタスクを完了したと判断するまで問題に取り組み、変更を繰り返します。

1. **Accept plan and build on autopilot (recommended)**、またはインストール済みのバージョンに表示される同様の項目を選択します。
2. プロンプトの下に **Autopilot** と表示されていることを確認します。
3. Copilot が計画に沿ってコードを生成し、テストを実行していく様子を確認します。

> [!NOTE]
> 承認すると実装がすぐに始まる場合があります。先に計画をレビューしてください。依存関係がない、またはポートが競合していると Copilot が報告した場合は、チェック完了と見なす前にセットアップの問題を解決します。

## 実装をレビューして検証する

ほかのコードと同様に、生成されたコードもマージ前にレビューします。変更内容を確認し、サイトを実行して正しく動作するか確認しましょう。

1. <kbd>Shift</kbd>+<kbd>Tab</kbd> を押して Interactive mode に切り替えます。モード表示に **Plan** や **Autopilot** が表示されていないことを確認します。
2. `/diff` を入力し、絞り込み機能の実装とテストを確認します。
3. 結果を issue と計画中に決めた内容と照らし合わせます。
4. コードをレビューしたら <kbd>Esc</kbd> を押して差分画面を終了します。
5. プロジェクトのチェック結果を確認し、失敗があれば Copilot に修正を依頼します。

## 新しい機能を試す

コードに問題がないようです。次はアプリを起動し、Codespaces で転送されたポートからサイトを開いて動作を確認します。

1. Copilot にアプリの起動を依頼します。

   ```plaintext
   ブラウザーで絞り込み機能を試せるよう、アプリを起動してください。URL を教え、サーバーは実行したままにしてください。
   ```

2. Codespaces からポート `4321` が利用可能になったという通知が表示されたら、**Open in Browser** を選択します。
3. 計画で決めたカテゴリとパブリッシャーによる絞り込み、およびその組み合わせを試します。
4. リセット時と結果が空の場合の動作が、issue と合意した内容に沿っていることを確認します。
5. Codespace に戻り、起動した開発サーバーを停止するよう Copilot に依頼します。

## まとめと次のステップ

異なる会話モードを使って機能を作成し、レビューしました。このレッスンでは、次のことを行いました。

- GitHub issue から新しい Copilot の会話を始める。
- Plan mode で要件を決める。
- Autopilot mode で新機能を実装する。
- コードをレビューする。
- 転送されたブラウザーで機能を手動検証する。

次は[custom instructions を使って][next-lesson]、コードが文書化された規約に沿って生成される方法を詳しく確認します。

## リソース

- [GitHub Copilot CLI の Autopilot][autopilot]
- [Copilot CLI コマンド リファレンス][cli-reference]

[autopilot]: https://docs.github.com/copilot/concepts/agents/copilot-cli/autopilot
[cli-reference]: https://docs.github.com/copilot/reference/copilot-cli-reference/cli-command-reference
[previous-lesson]: ../2-add-star-rating/
[next-lesson]: ../4-custom-instructions/
