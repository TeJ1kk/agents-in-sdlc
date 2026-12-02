---
title: "レッスン 8 - 機能の PR を作成してマージする"
description: "絞り込み機能、instruction、skill の更新、QA プロファイル、テストをまとめてレビューし、PR を作成して Agent Merge を使います。"
authors:
  - geektrainer
lastUpdated: 2026-10-22
---

絞り込み機能の実装、instruction の更新、skill の更新、品質保証 (QA) プロファイル、テストを 1 つのブランチに保存しました。これらをまとめてレビューし、プルリクエストを作成します。星評価のプルリクエスト (PR) は自分でマージしました。今回は **Agent Merge** にマージの作業を任せます。

> [!NOTE]
> 通常は機能、instruction の更新、skill の更新、QA agent をいくつかの PR に分けます。ワークショップを簡潔に進めるため、絞り込み機能と品質のワークフロー全体を 1 つのセッションとブランチにまとめ、すべての作業をこの PR に含めています。

このレッスンでは、次のことを行います。

- Agent Merge とは何か、マージのライフサイクルを自動化する方法を学ぶ。
- 機能の PR 全体と検証の証拠を確認する。
- レビュー後にのみ Agent Merge を許可し、PR がマージされたことを確認する。

## シナリオ

絞り込み機能のワークフローでは、Copilot を使って機能を計画、実装、検証しました。Tailspin Toys は、マージの承認権限を開発者が保持したまま、残りの PR 作業を自動化したいと考えています。

## Agent Merge について

**Agent Merge** は、GitHub Copilot app でプルリクエストをマージするために必要な残りの作業を自動化します。有効にすると、アプリのセッションがプルリクエストを読み取り、CI チェックの失敗の修正、レビュー コメントへの対応、必要な場合の rebase など、マージを妨げている問題に取り組みます。GitHub が許可するとマージを実行します。バックグラウンドで動作し、アプリを再起動しても継続し、PR がマージされると自動的に停止します。

これまでは自分で **Merge pull request** を選択していました。Agent Merge にその作業を任せることもできますが、コードの編集やマージには、引き続き明示的な許可が必要です。マージ権限を与える前に、許可する操作と作業内容をレビューしてください。

## Agent Merge で PR を管理する

コードの作成とレビューが終わったら、Agent Merge に PR の残りの作業を管理させます。

1. Agent picker で **Default agent** を選択します。
2. **Create PR** の横にあるドロップダウンを選択します。
3. **Agent Merge** を選択します。ボタンが **Agent Merge** に変わります。
4. **Agent Merge** ボタンを選択して処理を開始します。ドロップダウンの項目を選択しただけでは、処理は始まりません。

Agent Merge が開始され、次の作業を行います。

- タイトルと説明を含むプルリクエストを作成する。
- Issue からセッションを開始した場合、説明の本文で関連する issue を参照する。
- rebase を行い、ターゲット ブランチとのマージ競合に対処する。
- CI を監視し、すべてのチェックが成功することを確認する。
- 他の開発者や Copilot code review からのフィードバックを確認し、コメントを解決するために変更する。
- すべて成功した後、必要に応じて PR を自動的にマージする。

すべてのチェックが成功したら、Agent Merge に PR をマージさせます。

5. マージを許可する前に、PR の差分と検証の証拠をレビューします。
6. **Agent Merge** の横にあるドロップダウンを選択します。
7. **Merge pull request** の横にチェックが付いていることを確認します。
8. 次のプロンプトで agent にマージを明示的に依頼します。

    ```plaintext
    必要なチェックと承認がすべて完了したら PR をマージしてください。リポジトリの保護設定は回避しないでください。
    ```

9. 進行状況を確認し、報告された阻害要因に対処します。続行前に、agent が実行中またはマージ権限が有効になったという表示だけでなく、PR の状態が **Merged** になっていることを確認します。

> [!IMPORTANT]
> Agent Merge は、リポジトリの保護設定や権限不足を回避しません。続行する前に、阻害要因を解決してください。

## まとめと次のステップ

コード生成、テストと検証、プルリクエストの作成など、開発プロセスの一部を自動化しました。このレッスンでは、次のことを行いました。

- Agent Merge と、マージのライフサイクルを自動化する方法を学ぶ。
- 機能の PR 全体と検証の証拠を確認する。
- レビュー後にのみ Agent Merge を許可し、PR がマージされたことを確認する。

次は[既存の Canvas を使い、トリアージ Canvas を作成します][next-lesson]。Agent と作業を確認、計画、視覚化する方法を学びます。

## リソース

- [GitHub Copilot app で issue とプルリクエストを管理する][managing-issues-prs]
- [GitHub Copilot app について][about-copilot-app]

[next-lesson]: ../9-canvases/
[managing-issues-prs]: https://docs.github.com/copilot/how-tos/github-copilot-app/managing-issues-and-pull-requests
[about-copilot-app]: https://docs.github.com/copilot/concepts/agents/github-copilot-app
