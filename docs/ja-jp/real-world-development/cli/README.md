---
slug: ja-jp/real-world-development/cli
title: "GitHub Copilot CLI"
description: "Copilot CLI のモード、カスタマイズ、MCP ツール、プルリクエストの自動化を学びながら、Tailspin Toys の 2 つの変更を作成、検証、リリースします。"
authors:
  - geektrainer
lastUpdated: 2026-09-18
---

**[GitHub Copilot CLI][about-copilot-cli]** は、ターミナルで使えるエージェント型コーディング アシスタントです。コマンド ラインからコードベースを調べ、コードを生成し、コマンドを実行し、外部ツールに接続できます。グラフィカル エディターに切り替えずに作業を続けられます。

このワークショップでは、Tailspin Toys の開発ワークフローに沿って作業を進めます。

1. GitHub Codespaces でプロジェクトを準備し、Copilot CLI をインストールして、基本を確認します。
2. 星評価の小さな変更を行い、ブラウザーで結果を確認して、最初のプルリクエスト（PR）を手動でマージします。
3. 絞り込み issue から始め、Plan mode で実装方法を決め、Autopilot mode で作成し、Interactive mode でレビューします。
4. リポジトリの instruction を更新し、絞り込み機能の作業に適用します。
5. 既存の `quality-checks` skill をカスタマイズし、プロジェクトのチェックを実行します。
6. Playwright Model Context Protocol (MCP) サーバーを追加し、ブラウザーで絞り込み機能を確認します。
7. 品質保証 (QA) custom agent を作成し、要件、カバレッジ、検証の証拠を確認します。
8. 絞り込み機能の変更全体をレビューし、Agent Merge を使って PR を処理します。
9. コンテキスト、モデル、共有、任意の cloud agent への委任に使う便利なスラッシュ コマンドを確認します。

ワークショップに集中できるよう、2 つの PR を作成します。1 つ目は星評価、2 つ目は instruction の更新、skill の更新、QA プロファイル、テストを含む絞り込み機能です。絞り込みと品質のワークフローには 1 つの会話とブランチを使い、ツールを学ぶ間に作業を引き継いでいきます。

## レッスン

| レッスン | トピック | 説明 |
| ------ | ----- | ----------- |
| [0. 前提条件][ex0] | セットアップ | リポジトリと Codespace を作成する |
| [1. Copilot CLI のインストール][ex1] | インストール | Copilot CLI をインストールして認証し、基本を確認する |
| [2. 星評価を追加する: 小さな改善][ex2] | 最初の変更 | 既存の評価と未評価時の表示を追加し、最初の PR をマージする |
| [3. Agent modes: Plan と Autopilot][ex3] | Agent mode | Issue を基に機能を計画し、Autopilot で実装して Interactive mode でレビューする |
| [4. Custom instructions で Copilot を導く][ex4] | コンテキスト | Instruction を確認、更新し、絞り込み機能に適用する |
| [5. quality-checks skill をカスタマイズして使う][ex5] | 繰り返し実行できるチェック | 既存の skill を確認し、報告形式を変更して実行する |
| [6. Playwright MCP で機能を検証する][ex6] | ブラウザーによる確認 | CLI で MCP を設定し、絞り込みの動作を確認する |
| [7. QA agent を作成して使う][ex7] | 要件とカバレッジ | 専門的なプロファイルを作成して選択し、最終的な検証証拠を集める |
| [8. 機能の PR を作成してマージする][ex8] | レビューとマージ | 変更全体をレビューし、PR を作成して Agent Merge を使う |
| [9. GitHub Copilot CLI のスラッシュ コマンド][ex9] | CLI 機能 | コンテキスト、モデル、共有、cloud agent への任意の委任を確認する |
| [10. まとめと次のステップ][ex10] | まとめ | ワークフロー、再利用可能なカスタマイズ、追加リソースを確認する |
| [任意: Foundry を組み込む][foundry] | ホスト型 agent | モデルを準備し、カタログに基づく agent をデプロイしてサイトに接続する |

## 前提条件

このワークショップに参加する前に、次を準備してください。

- [ ] **Copilot Student、Pro、Pro+、Business、Enterprise** のいずれかの有効なプランがある GitHub アカウント
- [ ] リポジトリと Codespace を作成する権限
- [ ] ターミナルまたはコマンド ラインを使う基本的な知識

> [!TIP]
> 有料プランがありませんか。認証済みの学生は [GitHub Education][student-plan] を通じて GitHub Copilot を無料で利用できます。**Copilot Student** プランには、このワークショップで使う agent、MCP、code review、Copilot CLI の機能が含まれています。

> [!NOTE]
> Copilot Business または Copilot Enterprise を使う場合は、管理者が組織で Copilot CLI を有効にしていることを確認してください。

## はじめる

**[前提条件から始める →][ex0]**

[about-copilot-cli]: https://docs.github.com/copilot/concepts/agents/about-copilot-cli
[student-plan]: https://github.com/education/students
[ex0]: 0-prerequisites/
[ex1]: 1-install-copilot-cli/
[ex2]: 2-add-star-rating/
[ex3]: 3-agent-modes/
[ex4]: 4-custom-instructions/
[ex5]: 5-agent-skills/
[ex6]: 6-mcp-playwright/
[ex7]: 7-qa-agent/
[ex8]: 8-create-pull-request/
[ex9]: 9-cli-power-tools/
[ex10]: 10-review/
[foundry]: 8-foundry-agent/
