---
title: "レッスン 10 - まとめと次のステップ"
description: "Copilot CLI のワークフロー、2 つのプルリクエスト、再利用可能なカスタマイズ、追加リソースを振り返ります。"
authors:
  - geektrainer
lastUpdated: 2026-09-29
---

継続的な Tailspin Toys の開発ワークフローで GitHub Copilot CLI を使いました。次のことを行いました。

- Codespace を準備し、Copilot CLI をインストールし、プロジェクトを確認して、登録済みの絞り込み issue を見つけました。
- 星評価を追加し、転送されたブラウザーで結果を確認して、最初のプルリクエスト（PR）を自分でマージしました。
- 絞り込み issue から始め、Plan mode で実装方法を決め、Autopilot mode で実装し、Interactive mode でレビューしました。
- Custom instructions で agent を導き、既存の `quality-checks` skill をカスタマイズし、それを使ってユニット テスト、lint、型チェックを実行しました。
- Playwright Model Context Protocol (MCP) サーバーを追加し、実際のブラウザーで絞り込み機能を確認しました。
- 品質保証 (QA) custom agent を作成して選択し、要件、カバレッジ、skill の結果、ブラウザーでの検証証拠を評価しました。
- 絞り込み機能の変更全体をレビューし、Agent Merge に PR の処理を許可しました。
- コンテキスト、モデル、共有、任意の cloud agent への委任に使うスラッシュ コマンドを確認しました。

## リリースしたもの

このワークショップでは、更新済みの `main` からそれぞれ別のブランチを作り、2 つの PR を作成しました。

1. **星評価:** 既存の `starRating` と未評価状態をゲーム カードに表示する。
2. **絞り込みと品質ワークフロー:** 絞り込みを実装し、instruction を更新して機能に適用し、`quality-checks` の報告形式をカスタマイズし、QA プロファイルを作成して、関連するテストを追加する。

絞り込み機能の計画から PR 作成まで、同じ会話とブランチを使いました。ワークショップを簡潔にするため、これらの作業を 1 つの PR にまとめました。

## さまざまな検証方法

自動テスト、自分で行うブラウザーの確認、MCP 経由で Copilot が行うブラウザー操作を使ってコードを検証しました。`quality-checks` skill はユニット テスト、lint、型チェックを実行し、新しい形式で報告しました。QA agent は PR の前にその結果を要件やテスト カバレッジの確認とまとめました。

追加したテストで実際の不足を解消できるようにします。QA の実行で新しいテストが不要と判断されることもあります。コードと証拠を確認してからマージを許可し、変更後は影響する証拠を更新してください。

## ベスト プラクティス

Copilot に与えるコンテキストとツールが、作業に影響します。このワークショップでは、instruction の更新、skill のカスタマイズ、QA プロファイルの作成、MCP サーバーの設定を行いました。これらのカスタマイズは会話をまたいで再利用し、チームのニーズに合わせて調整できます。Instruction は標準を設定し、skill は繰り返し実行するタスクを説明し、custom agent は専門家の役割を定義し、MCP サーバーは外部ツールに接続します。Agent の要約だけでなく、実際の変更とツールの結果を確認してください。

タスクに合った**モードとモデル**を選びます。作成前の検討には **Plan**、変更に関与し続けたい場合は **Interactive**、範囲の明確なタスクには **Autopilot** を使います。定型的な編集には高速なモデルを、複雑な作業にはより高性能なモデルを選びます。

インフラストラクチャだけでなく、コンテキストも重要です。何を作るか、なぜ作るか、どのように作るかを明確に説明すると、出力が大きく変わります。

## さらに試す

中心的なワークフローは完了しました。Copilot CLI の機能として、次のコマンドも試せます。

- `/review` で code review agent に変更の分析を依頼する。
- `/rubber-duck` で問題を説明し、別の視点から検討する。
- `/fleet` で独立したサブタスクを並行して調整する。
- `/worktree` で別のタスクを分離する。
- `/delegate` で Copilot cloud agent にタスクを送信する。

## 次のステップ

ツールの使い方を上達させるには、実際に使い続けるのが一番です。本番コード、趣味のコード、長年考えていた小さなアプリなどで活用してください。チームで学んだことを共有し、ほかのメンバーから学びましょう。ドキュメントも引き続き確認してください。

ターミナルから Tailspin Toys をさらに開発する場合は、任意の [Foundry Backer Concierge シリーズ][foundry]に進んでください。別の作業環境を試すには、[VS Code ワークショップ][vscode]、[GitHub Copilot app ワークショップ][app]、または [Copilot cloud agent ワークショップ][cloud]を確認してください。

## リソース

- [GitHub Copilot CLI について][about-cli]
- [Copilot CLI コマンド リファレンス][cli-reference]
- [Copilot CLI をカスタマイズする][customize-cli]
- [Copilot CLI でプルリクエストを管理する][manage-prs]

[previous-lesson]: ../9-cli-power-tools/
[foundry]: ../8-foundry-agent/
[vscode]: ../../vscode/
[app]: ../../app/
[cloud]: ../../cloud/
[about-cli]: https://docs.github.com/copilot/concepts/agents/about-copilot-cli
[cli-reference]: https://docs.github.com/copilot/reference/copilot-cli-reference/cli-command-reference
[customize-cli]: https://docs.github.com/copilot/how-tos/copilot-cli/customize-copilot
[manage-prs]: https://docs.github.com/copilot/how-tos/copilot-cli/use-copilot-cli/manage-pull-requests
