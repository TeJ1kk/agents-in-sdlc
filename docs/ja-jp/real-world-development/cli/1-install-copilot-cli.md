---
title: "レッスン 1 - GitHub Copilot CLI をインストールする"
description: "Codespace に Copilot CLI をインストールして認証し、使い方を確認して、登録済みの絞り込み issue を見つけます。"
authors:
  - geektrainer
lastUpdated: 2026-09-18
---

[GitHub Copilot CLI][about-copilot-cli] は、ターミナルで動作する強力なエージェント型コーディング アシスタントです。コードベースを探索し、コードを生成し、コマンドを実行し、外部ツールと連携できます。すべてコマンド ラインから行えるため、作業の流れを保ったままタスクを任せたり、変更を依頼したりできます。最初のステップはツールのインストールです。すでに使い慣れているツールからインストールできます。

このレッスンでは、次のことを行います。

- npm を使って GitHub Copilot CLI をインストールする。
- GitHub アカウントで認証する。
- ワークショップのリポジトリを信頼し、短い会話を試す。
- 組み込みの GitHub MCP サーバーを使って絞り込み issue を見つける。

## シナリオ

チームでは、増え続けるバックログに対応するため AI agent を使い始めています。Copilot CLI は、多くの開発者が日常的に作業するターミナルでその機能を使えるようにします。このレッスンでは、インストールと認証を済ませ、残りのワークショップで利用できる状態にします。

## Copilot CLI をインストールする

Copilot CLI は [npm][install-cli]、WinGet、Homebrew からインストールできます。GitHub Codespaces には Node.js があらかじめインストールされているため、ここでは npm を使います。

1. Codespace に戻り、ターミナルを開きます。
2. Node.js がインストールされており、バージョン要件を満たしていることを確認します。

   ```bash
   node --version
   ```

   バージョン 24 以上が表示されます。

3. Copilot CLI をグローバルにインストールします。

   ```bash
   npm install -g @github/copilot
   ```

4. インストールを確認します。

   ```bash
   copilot --version
   ```

   バージョン番号が表示されます。

## GitHub で認証する

初回起動時に、Copilot CLI は GitHub アカウントでの認証を求めます。

1. Copilot CLI を起動します。

   ```bash
   copilot
   ```

2. 求められた場合は、device code の手順に従って認証し、Copilot CLI を認可します。
3. Copilot CLI に次のプロンプトが表示されます。

   ```plaintext
   Copilot can read files in this folder and, with your permission, edit them or run code and shell commands. It will remember your permissions for the rest of this session.

   Do you trust the files in this folder?
   ```

4. 表示されたパスが Tailspin Toys リポジトリであることを確認してから、**Yes, and remember this folder for future sessions** を選択します。

> [!NOTE]
> Codespace では GitHub セッションを通じてすでに認証されている場合があります。認証のプロンプトが表示されずに Copilot CLI が起動した場合は、そのまま進めてください。

## 基本を確認する

通常のシェル プロンプトでは、コマンドが Codespace で直接実行されます。Copilot CLI を起動すると、自然言語は agent に送信され、スラッシュ コマンドで会話を操作します。

1. `/model` を入力し、矢印キーで **Auto** を選択して <kbd>Enter</kbd> を押し、もう一度 <kbd>Enter</kbd> を押して確定します。
2. `/help` を入力して、インストール済みのバージョンで利用できるコマンドを確認し、<kbd>Esc</kbd> でヘルプ画面を閉じます。
3. 次の質問を Copilot に送り、正しく動作していることを確認します。

   ```plaintext
   このプロジェクトの重要なファイルは何ですか？
   ```

4. Copilot が回答前にリポジトリを調べることを確認します。
5. `/mcp list` を実行し、組み込みの GitHub MCP サーバーが利用できることを確認します。
6. 次のプロンプトで、絞り込み issue を探すよう Copilot に依頼します。

   ```plaintext
   GitHub MCP を使って、このリポジトリ内にある「Allow users to filter games by category and publisher」というタイトルの issue を探してください。URL と簡単な要約を教えてください。何も変更しないでください。
   ```

7. URL を開き、issue の内容を読みます。最初の変更が終わった後に使用します。

> [!TIP]
> 通常の Copilot CLI セッションは、ターミナルでチェックアウトされているブランチを使います。自動的に worktree が作成されるわけではありません。各変更の前に機能ブランチを作成します。

## ワークショップ用のショートカットを使う

Copilot CLI は通常、既存の権限の範囲外でツールを使う前に確認を求めます。このワークショップでは `--yolo` を付けて再起動します。ユーザーが許可したこのショートカットにより Codespace 内で承認プロンプトが省略され、演習に集中できます。

> [!CAUTION]
> `--yolo` は完全な自動権限（`--allow-all-tools`、`--allow-all-paths`、`--allow-all-urls`）を有効にします。Codespace や VM のような分離された環境でのみ使い、日常的な開発の既定値として alias に設定しないでください。詳しくは[ツールの利用を許可または拒否する][allow-all-warning]を参照してください。

後のレッスンで issue やプルリクエストに使う GitHub MCP の読み取り / 書き込みツールを有効にするため、`--enable-all-github-mcp-tools` も指定します。Codespace によってローカル コンピューターへのアクセスは制限されていますが、認証された GitHub リソースは実際のものです。公開やマージの前に変更をレビューしてください。

1. `/exit` で Copilot CLI を終了します。
2. リポジトリのルートから、次のコマンドで再起動します。

   ```bash
   copilot --yolo --enable-all-github-mcp-tools
   ```

3. もう一度、プロジェクトについて簡単な質問をして会話が動作することを確認し、`/exit` で終了します。

Copilot は会話を自動的に保存します。後で instruction を変更したり agent を追加したりした後、`copilot --resume` を使うと、同じ機能の会話とブランチに戻れます。

## まとめと次のステップ

おめでとうございます。このレッスンでは、次のことを行いました。

- npm を使って GitHub Copilot CLI をインストールする。
- GitHub アカウントで認証する。
- ワークショップのリポジトリを信頼し、短い会話を試す。
- 組み込みの GitHub MCP サーバーを使って絞り込み issue を見つける。

次は[最初の小さな変更を始め][next-lesson]、Copilot CLI でゲーム カードに星評価を表示します。

## リソース

- [GitHub Copilot CLI をインストールする][install-cli]
- [GitHub Copilot CLI について][about-copilot-cli]
- [Copilot CLI コマンド リファレンス][cli-reference]

[previous-lesson]: ../0-prerequisites/
[next-lesson]: ../2-add-star-rating/
[install-cli]: https://docs.github.com/copilot/how-tos/copilot-cli/set-up-copilot-cli/install-copilot-cli
[about-copilot-cli]: https://docs.github.com/copilot/concepts/agents/about-copilot-cli
[cli-reference]: https://docs.github.com/copilot/reference/copilot-cli-reference/cli-command-reference
[allow-all-warning]: https://docs.github.com/copilot/concepts/agents/about-copilot-cli#allowing-and-denying-tool-use
