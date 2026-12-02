---
title: "演習 4 - エージェントの監視と管理"
authors:
  - geektrainer
lastUpdated: 2026-06-30
---

これまでの演習では、Copilot cloud agent にユーザー エクスペリエンスの改善や機能追加など、3 つのタスクを依頼しました。Cloud agent は非同期かつ自律的に動作しますが、タスクの進行状況を監視することも重要です。

Cloud agent に割り当てたタスクは、GitHub.com の[エージェント ページ][agents-page]など、さまざまな方法で管理できます。この mission control では、オープンなプルリクエストがあるエージェント タスクを一覧で確認できます。実行内容を調べたり、進行中のセッションに追加の指示を送ったりできます。

このレッスンでは、次のことを行います。

- エージェント ページで cloud agent のタスクを監視します。
- 実行中のセッションに追加機能を依頼します。

## シナリオ

ハイ コントラスト モードの作成を agent に依頼した後、チームはライト モードも追加するとよいと気づきました。サイトのスタイル更新と切り替え機能に着手しているため、これも一緒に実装するのが適切です。ハイ コントラストに加えてライト モードも作成するよう、エージェントの作業を案内します。

## Copilot cloud agent のタスクを確認する

Copilot cloud agent に割り当てたすべてのタスクの現在の状況を確認します。

1. [Copilot agents ページ](https://github.com/copilot/agents)に移動します。
2. メイン ペインと左側のペインにあるタスク一覧を確認します。割り当てた次のタスクが表示されます。
    - コードベースのドキュメントを更新する。
    - ゲームを変更する API を生成する。
    - Web サイトにハイ コントラスト モードを追加する。
3. 実行中のタスクを 1 つ選択し、Copilot が実行した作業を確認します。次のような内容があります。
    - リポジトリのチェックアウト。
    - Copilot が作業する環境の作成。
    - MCP サーバーの設定。
    - タスクを完了するための各種操作。

> [!NOTE]
> 表示される手順は、Copilot の作業状況や採用した方法によって異なります。

4. 右側に表示されるプルリクエスト（PR）ペインも確認してください。PR と変更されたファイルを確認し、作業をさらに詳しく監視できます。

## Cloud agent に追加の指示を送る

現在実行中のタスクを確認できました。次に、ハイ コントラスト モードの作業中にライト モードの切り替えも追加するよう Copilot に依頼します。

1. ハイ コントラスト モードを追加するセッションを選択します。表示されるタイトルは Copilot が付けた名前や作業状況によって異なります。

    ![Mission control に表示されたアクセシビリティのセッション](../../../_images/ex6-accessibility-session.png)

2. セットアップが完了し、作業が始まったことを示すメッセージが表示されるまで、数分間セッションを確認します。
3. **Steer active session while Copilot is working** ダイアログに次のプロンプトを入力します。

    ```plaintext
    ハイ コントラスト モードと一緒に、ライト モードも追加してください。ユーザーが表示モードを選べるように、ライト モード用の切り替えも用意してください。
    ```

    ![Copilot agents ページで、作業中のセッションを案内するダイアログが強調表示された画面](../../../_images/ex6-steer-cloud-agent-task.png)

4. <kbd>Enter</kbd> を押してプロンプトを送信します。
5. Copilot がプロンプトを受け取り、作業に追加することを確認します。

## Copilot に作業を続けてもらう

Copilot は更新されたタスクに取り組みます。メッセージを送信した時点で作業中の手順が終わると、新しい依頼を作業に取り込みます。

この処理には数分かかります。その間に、これまでに学んだことを振り返ってみましょう。

## まとめと次のステップ

このレッスンでは、Copilot agents ページを使って GitHub Copilot cloud agent のタスクを監視し、案内する方法を確認しました。この mission control では、実行中および完了したタスクの追跡、作業内容のレビュー、実行中のタスクへの追加指示ができます。

次のことを学びました。

- Mission control とエージェント ページで cloud agent のタスクを監視する。
- 実行中のセッションに新しい機能を依頼する。

Copilot がアクセシビリティ機能を実装している間に、次は[プルリクエストを反復的にレビューします][next-lesson]。

## リソース

- [Copilot agents ページ][agents-page]
- [Custom agents について][custom-agents]

---

| [← 前のレッスン: Custom agents][previous-lesson] | [次のレッスン: Copilot の作業を反復して改善する →][next-lesson] |
|:--|--:|

[previous-lesson]: ../3-custom-agents/
[next-lesson]: ../5-iterating/
[agents-page]: https://github.blog/changelog/2025-07-03-agents-page-for-copilot-coding-agent-in-public-preview
[custom-agents]: https://docs.github.com/copilot/concepts/agents/cloud-agent/about-custom-agents
