---
title: "レッスン 2 - 星評価を追加する: 小さな改善"
description: "GitHub Copilot app で最初の agent セッションを開始し、ゲーム カードに小さな変更を加えて、最初のプルリクエストとしてマージします。"
authors:
  - geektrainer
lastUpdated: 2026-10-22
---

ワークスペースを確認し、クイックチャットを試しました。次は **agent セッション**を開始し、プロジェクトに最初の変更を加えます。変更は小さくします。ゲームのデータには星評価が含まれていますが、ホーム ページのゲーム カードにはまだ表示されていません。エージェントに評価を表示させ、変更をレビューして、最初のプルリクエストとしてマージします。

このレッスンでは、次のことを行います。

- Agent セッションを始めて、セッションの構成を学ぶ。
- エージェントに小さく焦点を絞った変更を依頼する。
- ワークスペースの差分ビューで変更をレビューする。
- アプリをローカルで実行し、ブラウザーで変更を確認する。
- 最初のプルリクエストを作成してマージする。

## シナリオ

Tailspin Toys の各ゲームには星評価があり、ゲーム詳細ページにはすでに表示されています。しかしホーム ページのゲーム カードには、タイトル、カテゴリ、パブリッシャー、説明しか表示されていません。最初の練習として、各カードに既存の評価を表示するようエージェントに依頼します。小さく自己完結した変更なので、最初のセッションに適しています。

## セッションの構成

**セッション**は、分離された独自のワークスペースで動作する agent との会話です。各セッションには**専用の git worktree とブランチ**が割り当てられます。そのため、あるセッションでは機能追加、別のセッションではバグ修正というように、変更を競合させずに複数のセッションを同時に実行できます。セッションはサイドバーにリポジトリごとにまとめて表示されます。いずれかを選択すると、そのセッションに切り替わります。

セッションには、agent との**会話**、ファイルを調査・編集する際の agent の**ツール操作**、差分付きの**変更ファイル一覧**が表示されます。

## セッションを開始して変更を依頼する

新しいセッションを開始し、プロジェクトを調べて機能を実装します。[アプリのセットアップ][prior-lesson]で、GitHub リポジトリからプロジェクトを追加しました。そのリポジトリに新しいセッションを作成し、変更を依頼します。

1. GitHub Copilot app に戻ります。アプリを閉じている場合は、起動します。
2. サイドバー上部の **+** を選択してセッションを開始します。
3. リポジトリとして `tailspin-toys` を選択します。
4. プロンプト ボックスの下で、新しい working tree と **Interactive** モードを選択します。次のプロンプトを使って変更を依頼します。

    ```plaintext
    ゲーム一覧ページのゲーム カードに、各ゲームの starRating を 5 段階で表示してください。評価が null の場合は "No rating yet" と表示します。カードのレイアウトはそのままにして、テストを追加し、関連するチェックを実行してください。
    ```

5. <kbd>Enter</kbd> を押して、プロンプトを Copilot に送信します。

Copilot app は最初にプロジェクトの分離されたコピーである新しい worktree を作成し、作業を開始します。続いてプロジェクトを調べ、新機能に必要なファイルを見つけてコードを作成します。これで Copilot app を使って機能を追加できました。

## 差分をレビューする

小さな変更でも、AI が生成した変更はマージ前にレビューしてください。Copilot app で変更を確認します。

1. アプリの右上にある **Toggle review panel** を選択します。開いたパネルで **Changes** を選択し、変更ファイルと差分を確認します。

    ![Create PR の右側にある Toggle review panel ボタンを矢印で示した GitHub Copilot app の上部ツールバー](../../../_images/app-2-review-panel.png)

2. ゲームの詳細を表示する中心的なファイル `GameCard.astro` にコードが追加されていることを確認します。評価がある場合は値を表示し、`starRating` が `null` の場合は "No rating yet" と表示する、次のような小さなブロックが追加されています。

   ```astro
   {game.starRating !== null ? (
       <span class="text-xs font-medium px-2.5 py-0.5 rounded bg-amber-900/60 text-amber-300" data-testid="game-rating">
           ★ {game.starRating} / 5
       </span>
   ) : (
       <span class="text-xs font-medium text-slate-500" data-testid="game-rating-empty">
           No rating yet
       </span>
   )}
   ```

> [!NOTE]
> ほかの生成 AI ツールと同様に Copilot は確率的に動作するため、コードの内容は例と異なる場合があります。ただし、比較的似たコードになるはずです。

## 変更を確認する

ブラウザーを開く前に、agent が実行した自動チェックの結果をレビューします。数値の `starRating` と、`null` の場合の代替表示がテストされていることを確認します。前提条件が不足していたり、チェックがスキップされていたりする場合は成功ではありません。インストールの要求は内容を確認してから承認します。

コードを読んだだけで動作すると判断せず、Copilot に Web サイトを起動してもらい、更新した UI を確認します。Web サイトを起動し、ブラウザー キャンバスで開くよう依頼します。

> [!TIP]
> Canvas は Copilot app 内で使えるインタラクティブなウィジェットです。後のレッスンではカスタム Canvas を調べ、自分でも作成します。ここでは組み込みのブラウザー Canvas を使います。

1. 次のプロンプトを使い、アプリを起動してブラウザー Canvas で開くよう Copilot に依頼します。

    ```plaintext
    アプリを起動し、ブラウザー Canvas で開いてください。
    ```

2. 少し待つとアプリが起動し、Copilot app 内にブラウザー ウィンドウが開きます。
3. 評価があるゲーム カードに、5 段階の値が表示されることを確認します。
4. 確認が終わったら、次のプロンプトでこのセッションが起動した開発サーバーを停止するよう Copilot に依頼します。

    ```plaintext
    開発サーバーを停止し、ブラウザー Canvas を閉じてください。
    ```

## 最初のプルリクエストを作成してマージする

機能を作成できました。次は新しいコードを既存のコードベースにマージするため、プルリクエスト (PR) を作成します。

1. 右上隅にある **Create PR** を選択します。
2. 認証を求められた場合は、**Sign in with your browser** を選択し、画面の指示に従います。
3. リポジトリのポリシーにより PR の作成前に関連する issue が必要だと Copilot が説明した場合は、その手順に従うよう確認します。
4. Copilot が PR を作成します。
5. チャットのすぐ上にある **PR** バブルを選択して、レビューペインで PR を開きます。ここで内容をレビューできます。
6. 問題がなければ **Ready to merge** を選択します。
7. 表示されたダイアログで **Merge pull request** を選択し、PR をマージします。

## まとめと次のステップ

GitHub Copilot app を使って最初の変更をリリースしました。具体的には、次のことを行いました。

- Agent セッションを開始し、セッションの構成を学ぶ。
- ゲーム カードに小さく焦点を絞った変更を加えるよう agent に指示する。
- ワークスペースの差分ビューで変更をレビューする。
- アプリをローカルで実行し、ブラウザーで星評価を確認する。
- PR 1 を作成し、チェックをレビューして、明示的にマージする。

次は[絞り込み issue から始め、Plan と Autopilot モードを使って][next-lesson]より大きな機能を作成します。

## リソース

- [GitHub Copilot app で agent セッションを操作する][agent-sessions]
- [GitHub Copilot app について][about-copilot-app]
- [GitHub Copilot app で issue とプルリクエストを管理する][managing-issues-prs]

[prior-lesson]: ../1-install-copilot-app/#github-copilot-app-をインストールして構成する
[next-lesson]: ../3-agent-modes/
[agent-sessions]: https://docs.github.com/copilot/how-tos/github-copilot-app/agent-sessions
[about-copilot-app]: https://docs.github.com/copilot/concepts/agents/github-copilot-app
[managing-issues-prs]: https://docs.github.com/copilot/how-tos/github-copilot-app/managing-issues-and-pull-requests
