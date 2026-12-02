---
title: "演習 2 - GitHub Copilot cloud agent"
authors:
  - geektrainer
lastUpdated: 2026-06-30
---

| [← 前のレッスン: Custom instructions][previous-lesson] |
|:--|

技術的負債に悩まされていない組織は、ほとんどないでしょう。未解決のセキュリティ問題、更新が必要なレガシー コード、実装する時間がなくバックログに残った機能リクエストなどがあります。GitHub Copilot cloud agent は、コードの更新や機能の追加などを自律的に実行できます。作業が完了すると、人間がレビューできるドラフト PR を作成します。面倒な作業を任せて開発プロセスを加速し、開発者がより重要な作業に集中できるようにします。

Copilot cloud agent では、次のことを学びます。

- コード生成環境をカスタマイズする。
- 操作を安全に行う。
- Issue の範囲を明確に定めることの重要性。
- Issue を Copilot に割り当てる。

## シナリオ

Tailspin Toys には対処したい技術的負債があります。最初のサイトを作成した委託先がドキュメントを適切に整備しませんでした。実際には、ドキュメントがまったくありません。まず、アプリケーション内のすべての export された関数に TSDoc の doc comment を追加します。

また、デザイン チームはゲームを見つけやすくしたいと考えています。各ゲームの詳細ページに、同じカテゴリに属するほかのゲームを表示し、続けて閲覧できるようにします。まだ完成度の高い実装は必要なく、UX の受け入れテストに使える状態にしたいと考えています。現在は作業の妨げになっていますが、優先度の高い別の issue があります。

これらは、優先順位が下がりやすいタスクの例です。Copilot cloud agent に割り当てれば、開発者がほかの作業を進めている間に非同期で処理できます。後で戻って、Copilot の成果をレビューできます。

## GitHub Copilot cloud agent について

[GitHub Copilot cloud agent](https://docs.github.com/copilot/concepts/agents/cloud-agent/about-cloud-agent#overview-of-copilot-cloud-agent-formerly-copilot-coding-agent) は、人間の開発者と同じようにバックグラウンドで作業を実行できます。人間の開発者と同様に、[GitHub issue を Copilot に割り当てる][start-sessions]方法などがあります。割り当てると Copilot は進行状況を追跡するドラフト プルリクエストを作成し、環境を設定してタスクに取り組みます。作業中でも完了後でも、Copilot のセッションを確認できます。提案された解決策のレビュー準備ができると、プルリクエストで通知されます。

## 範囲を明確に定めた指示の重要性

GitHub Copilot に魔法はありません。考える手間を省けるわけではありません。一見簡単な作業でも、詳しく見ると複雑さがあります。[Copilot cloud agent に依頼するタスクの範囲を明確にしてください][cloud-agent-best-practices]。AI ペア プログラマーとして扱い、段階的に進め、学び、試し、適応させます。生成 AI を導入しても、ソフトウェア開発の基本は変わりません。

## このリポジトリの custom instructions

前の演習では、custom instructions と Copilot への指示方法を学びました。custom instructions の演習をすでに完了していれば、`.github/copilot-instructions.md` が機能することを確認しています。まだの場合は、ここで少し確認しましょう。Copilot cloud agent に作業を割り当てる前に、このリポジトリに含まれる instruction file を読み取り専用で確認し、後でその影響を確認できるようにします。

リポジトリの GitHub Web UI、または codespace を開いて、次のファイルを確認します。

- `.github/copilot-instructions.md` — 特に TypeScript の規約や TSDoc の doc comment に関する **Code standards** セクションを確認します。
- `.github/instructions/unit-tests.instructions.md` — `applyTo` frontmatter を確認します。この instruction は `**/*.test.ts` に適用されます。

次のセクションで `Code lacks documentation` issue を cloud agent に割り当てます。その後、作成されたプルリクエストで、instruction file に基づく TSDoc の doc comment、TypeScript の規約、コメント ヘッダーを確認します。後の演習で PR をレビューするときに、改めて確認します。

## Copilot cloud agent の開発環境を設定する

誰がコードを書く場合も、通常は作業環境やセットアップが必要です。必要なツールと依存関係をインストールし、環境が正しく動作する状態にします。Copilot にタスクを割り当てるときも同様で、Copilot はソフトウェア エンジニアのように作業します。

Cloud agent は作業時の環境として [GitHub Actions][github-actions]を使います。`.github/workflows/copilot-setup-steps.yml` に設定した[専用のセットアップ ワークフロー][setup-workflow]を作成すると、作業開始前に実行できます。これにより、必要な開発ツールと依存関係を使えるようになります。学習をスムーズに進められるよう、このラボ用の設定はすでに済んでいます。Node.js、プロジェクトの依存関係、エンドツーエンド テスト用のブラウザー バイナリ、単一 Astro アプリ用に移行・シード済みの SQLite データベースを Copilot が使えるようにします。

```yaml
name: "Copilot Setup Steps"

# リポジトリの Actions タブからセットアップ手順をテストできます
on: workflow_dispatch

env:
  ASTRO_TELEMETRY_DISABLED: "1"

jobs:
  copilot-setup-steps:
    runs-on: ubuntu-latest
    # 必要な手順に必要な最小限の権限だけを設定します。Copilot の操作には専用のトークンが使われます。
    permissions:
      # セットアップ手順の一部としてリポジトリを clone する場合（依存関係のインストールなど）は、`contents: read` 権限が必要です。clone しない場合、手順の完了後に Copilot が自動で clone します。
      contents: read
    steps:
      - name: Checkout code
        uses: actions/checkout@v5

      # フロントエンド / アプリのセットアップ — Node.js（アプリ全体は Astro + Drizzle/libSQL）
      - name: Set up Node.js
        uses: actions/setup-node@v6
        with:
          node-version: "lts/*"
          cache: "npm"
          cache-dependency-path: "./package-lock.json"

      - name: Install JavaScript dependencies
        run: npm ci

      - name: Install Playwright browsers
        run: npx playwright install --with-deps chromium

      # ビルドとテスト用に、ローカル SQLite データベースを移行してシードします。
      - name: Set up the database
        run: npm run db:setup
```

通常の GitHub ワークフローに似ていますが、いくつか重要な点があります。

- `copilot-setup-steps` という 1 つのジョブがあります。このジョブは Copilot がプルリクエストの作業を始める前に GitHub Actions で実行されます。
- `workflow_dispatch` トリガーがあるため、リポジトリの **Actions** タブからワークフローを手動実行できます。Copilot の開始を待たずに、正常に実行されるかテストできます。

## ドキュメントを追加する

誰もがドキュメントの重要性を理解していますが、情報が古い、またはまったくないプロジェクトは少なくありません。このような技術的負債は放置されやすく、生産性を下げ、コードベースの保守や新しいメンバーの受け入れを難しくします。Copilot はドキュメント作成が得意なので、cloud agent に依頼するのに適した作業です。バックグラウンドで必要なドキュメントを生成します。後の演習で成果をレビューします。

1. 新しいブラウザー タブで github.com のリポジトリに移動します。
2. **Issues** タブを選択します。
3. **New issue** を選択して、新しい issue のダイアログを開きます。
4. **Blank issue** を選択して issue を作成します。
5. **Title** に `Code lacks documentation` と入力します。
6. **Description** に次のテキストを入力します。

    ```plaintext
    組織では、関数やメソッドに必要に応じて TSDoc の doc comment を記載することが求められています。しかし、最近の変更はこの標準に沿っていません。動作の説明に役立つ doc comment が含まれるよう、既存のコードを更新してください。
    ```

7. **Create** を選択して issue を作成します。
8. 右側の **Assign to Copilot** を選択し、割り当てダイアログを開きます。

  ![Issue に Copilot を割り当てる](../../../_images/shared-assign-copilot.png)

9. **Assign** を選択します。
10. **Pull Requests** タブを選択します。
11. 新しく作成されたプルリクエスト（PR）を開きます。タイトルは `[WIP]: Code lacks documentation` のような内容です。一覧に新しい PR がない場合は、少し待ってからブラウザーを更新してください。
12. 数分後、Copilot が ToDo リストを作成します。

> [!NOTE]
> Copilot が PR に ToDo リストを表示するまで、数分かかることがあります。Copilot は以前に説明したワークフローを実行して環境を準備し、プロジェクトを分析して、問題に取り組む方法を検討しています。

13. リストと、Copilot が実行するタスクを確認します。
14. プルリクエストのタイムラインを下にスクロールし、Copilot が issue の作業を開始したことを示す更新を確認します。
15. **View session** ボタンを選択します。

  ![Copilot のセッションを表示する](../../../_images/ex4-view-session.png)

> [!CAUTION]
> 表示が更新されない場合は、ウィンドウを更新してください。

16. 実行中のセッションをスクロールして、Copilot が問題を解決する様子を確認します。コードを調査して状態を把握し、計画を考えるために一時停止し、実際にコードを作成するまでの流れを確認できます。

この作業には数分かかる場合があります。Copilot cloud agent の大きな目的の 1 つは、非同期でタスクを実行して、ほかの作業に集中できるようにすることです。この機能を活用するため、もう 1 つの作業を cloud agent に割り当ててから、アプリへの機能追加に取り組みます。

## ゲーム詳細ページに関連ゲームを追加する

GitHub Copilot cloud agent の利点の 1 つは、作業を分けられることです。デザイン チーム向けに関連ゲームの表示を追加する作業には時間がかからないかもしれませんが、その時間をほかの作業に使えます。Copilot cloud agent に割り当てましょう。

1. github.com のリポジトリに戻ります。
2. **Issues** タブを選択します。
3. **New issue** を選択して、新しい issue のダイアログを開きます。
4. **Blank issue** を選択します。
5. **Title** に `Show related games on the game details page` と入力します。
6. **Description** に次の内容を入力します。

    ```markdown
    各ゲームの詳細ページに関連ゲームを表示し、さらに多くのゲームを見つけられるようにしたいと考えています。デザイン チームは UX を検討し、受け入れテストを行います。要件は次のとおりです。

   - `src/lib/` に、指定したゲームと同じカテゴリに属するほかのゲームを返すデータ アクセス helper を追加する（指定したゲーム自体は除外する）
   - helper を使い、ゲーム詳細ページに "Related games" セクションを表示する
   - 関連ゲームがない場合にも対応する
   - 新しい helper のユニット テストを作成する
   - PR を作成する前に、すべてのテストが成功することを確認する
   ```

7. **Create** を選択して issue を作成します。
8. 右側の **Assign to Copilot** を選択して、割り当てダイアログを開きます。

  ![Issue に Copilot を割り当てる](../../../_images/shared-assign-copilot.png)

9. **Assign** を選択します。

まもなく、issue の最初のコメントに 👀 が表示されます。Copilot が作業を開始したことを示します。

![Copilot が issue に取り組んでいることを示す目の絵文字](../../../_images/ex4-issue-eyes-emoji.png)

Copilot は 2 つ目の依頼にも取り組んでいます。Copilot cloud agent はソフトウェア エンジニアのように作業するため、常に監視する必要はありません。完了後にレビューできます。次は custom agent を作成して使う方法を確認しましょう。

## まとめと次のステップ

[GitHub Copilot cloud agent][copilot-agents]について学びました。Cloud agent に issue を割り当て、非同期で実行させることができます。技術的負債への対応、新機能の作成、別のフレームワークからのコード移行などを依頼できます。

この演習では、次のことを確認しました。

- コード生成環境のカスタマイズ。
- 操作を安全に行う方法。
- Issue の範囲を明確に定めることの重要性。
- Issue を Copilot に割り当てる方法。

Cloud agent がバックグラウンドで作業している間に、次は custom agent を作成して使います。[Copilot cloud agent で MCP サーバーを使う][cloud-agent-mcp]こともできます。また、前の演習で扱った custom instructions にも対応しています。

## リソース

- [Copilot cloud agent について][copilot-agents]
- [GitHub issue を Copilot に割り当てる][assign-issue]
- [Copilot cloud agent のセットアップ ワークフローに関するベスト プラクティス][cloud-agent-best-practices]

| [次のレッスン: Custom agents →][next-lesson] |
|--:|

[previous-lesson]: ../1-custom-instructions/
[next-lesson]: ../3-custom-agents/
[cloud-agent-mcp]: https://docs.github.com/copilot/how-tos/copilot-on-github/customize-copilot/customize-cloud-agent/extend-cloud-agent-with-mcp
[assign-issue]: https://docs.github.com/copilot/how-tos/use-copilot-agents/cloud-agent/start-copilot-sessions
[setup-workflow]: https://docs.github.com/copilot/how-tos/copilot-on-github/customize-copilot/customize-cloud-agent/customize-the-agent-environment
[copilot-agents]: https://docs.github.com/copilot/concepts/agents/cloud-agent/about-cloud-agent
[cloud-agent-best-practices]: https://docs.github.com/copilot/how-tos/copilot-on-github/customize-copilot/customize-cloud-agent/customize-the-agent-environment
[github-actions]: https://docs.github.com/actions
[start-sessions]: https://docs.github.com/copilot/how-tos/use-copilot-agents/cloud-agent/start-copilot-sessions
