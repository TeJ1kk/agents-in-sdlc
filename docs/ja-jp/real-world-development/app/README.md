---
slug: ja-jp/real-world-development/app
title: "GitHub Copilot app"
authors:
  - geektrainer
lastUpdated: 2026-10-22
---

**[GitHub Copilot app](https://docs.github.com/copilot/concepts/agents/github-copilot-app)** は Copilot CLI を基盤とするデスクトップ アプリケーションで、エージェント主導の開発を 1 つの作業環境にまとめます。複数の agent セッションを並行して実行し、セッション モードを切り替え、共有 Canvas を使い、GitHub issue とプルリクエストをネイティブに管理できます。また、rebase、レビュー フィードバック、継続的インテグレーション (CI) の修正、マージを通じてプルリクエストを進める **Agent Merge** も利用できます。

このワークショップでは、Tailspin Toys の開発ワークフローに沿って作業を進めます。

1. プロジェクトを準備し、アプリをインストールし、リポジトリを接続して、ワークスペースと用意されたバックログを確認します。
2. 星評価の小さな変更を行い、ブラウザーで結果を確認して、最初のプルリクエスト (PR) を手動でマージします。
3. 絞り込み issue から始め、**Plan** モードで実装方法を決め、**Autopilot** モードで作成し、**Interactive** モードでレビューします。
4. リポジトリの instruction を更新し、絞り込み機能の作業に適用します。
5. 既存の `quality-checks` skill をカスタマイズし、プロジェクトのチェックを実行します。
6. Playwright Model Context Protocol (MCP) サーバーを追加し、ブラウザーで絞り込み機能を確認します。
7. 品質保証 (QA) custom agent を作成し、要件、カバレッジ、検証の証拠を確認します。
8. 絞り込み機能の変更全体をレビューし、2 つ目の PR に Agent Merge を使います。
9. Canvas が利用できるか確認してから、Database Explorer を使い、リポジトリに保存するトリアージ Canvas を作成してテストします。必要な機能を利用できない場合は、その制約を記録し、読み取り専用の代替手段を使うか、まとめのレッスンに進みます。

ワークショップに集中できるよう、2 つの PR を作成します。1 つ目は星評価、2 つ目は instruction の更新、skill の更新、QA プロファイル、テストを含む絞り込み機能です。それぞれ更新済みの `main` から開始します。絞り込み機能と品質のワークフローでは 1 つのセッション、worktree、ブランチを共有するため、各ツールを学ぶ間に作業を引き継いでいきます。最後の Canvas 演習では PR ワークフローを繰り返さず、共有サーフェスの作成とテストに集中できるよう、同じセッションを使います。

## レッスン

| レッスン | トピック | 説明 |
|--------|-------|-------------|
| [0. 前提条件][ex0] | セットアップ | Node.js をインストールし、Tailspin Toys プロジェクトの自分用コピーを作成する |
| [1. Copilot app のインストール][ex1] | セットアップ | アプリをインストールしてプロジェクトを接続し、ワークスペースを確認する |
| [2. 星評価を追加する: 小さな改善][ex2] | 最初の変更 | 既存の評価と未評価時の表示を追加し、最初の PR をマージする |
| [3. Agent modes: Plan と Autopilot][ex3] | Agent mode | Issue を基に機能を計画し、Autopilot で実装して Interactive mode でレビューする |
| [4. Custom instructions で Copilot を導く][ex4] | コンテキスト | Instruction を確認、更新し、絞り込み機能に適用する |
| [5. quality-checks skill をカスタマイズして使う][ex5] | 繰り返し実行できるチェック | 既存の skill を確認し、報告形式を変更して実行する |
| [6. Playwright MCP で機能を検証する][ex6] | ブラウザーによる確認 | Customize から MCP を設定し、絞り込みの動作を確認する |
| [7. QA agent を作成して使う][ex7] | 要件とカバレッジ | 専門的なプロファイルを作成して選択し、最終的な検証証拠を集める |
| [8. 機能の PR を作成してマージする][ex8] | レビューとマージ | 絞り込み機能、instruction、skill、QA プロファイル、テストをレビューして、2 つ目の PR に Agent Merge を使う |
| [9. Canvas を確認して作成する][ex9] | コラボレーション | Database Explorer を使い、リポジトリに保存するトリアージ Canvas を作成してテストする |
| [10. まとめと次のステップ][ex10] | まとめ | ワークフロー、成果物、追加リソースを確認する |

## 前提条件

このワークショップに参加する前に、次を準備してください。

- [ ] **Copilot Student、Pro、Pro+、Business、Enterprise** のいずれかの有効なプランがある GitHub アカウント
- [ ] **macOS、Linux、Windows** を実行するコンピューター
- [ ] コンピューターに[インストール済みの Git][install-git]

> [!TIP]
> 有料プランがありませんか。認証済みの学生は [GitHub Education][callout-student-plan-education] を通じて GitHub Copilot を無料で利用できます。**Copilot Student** プランには、このワークショップで使う agent、MCP、コードレビュー、Copilot CLI の機能が含まれています。すべてのハーネスを完了できます。

> [!NOTE]
> Copilot app は codespace ではなく自分のコンピューターで動作します。[前提条件のレッスン][ex0]では、アプリをインストールする前に Node.js をインストールし、プロジェクトの自分用コピーを作成します。

> [!NOTE]
> Copilot Business または Copilot Enterprise を使用している場合、管理者が **GitHub Copilot app** ポリシーを有効にしている必要があります。これは Copilot CLI のポリシーとは別です。

## はじめる

**[前提条件から始める →][ex0]**

[ex0]: 0-prerequisites/
[ex1]: 1-install-copilot-app/
[ex2]: 2-add-star-rating/
[ex3]: 3-agent-modes/
[ex4]: 4-custom-instructions/
[ex5]: 5-agent-skills/
[ex6]: 6-mcp-playwright/
[ex7]: 7-qa-agent/
[ex8]: 8-create-pull-request/
[ex9]: 9-canvases/
[ex10]: 10-review/
[install-git]: https://github.com/git-guides/install-git
[callout-student-plan-education]: https://github.com/education/students
