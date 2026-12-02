---
title: "演習 1 - Custom instructions (Cloud agent)"
authors:
  - geektrainer
lastUpdated: 2026-06-30
---

[← 前のレッスン: 前提条件][previous-lesson] · [次のレッスン: Copilot cloud agent →][next-lesson]

生成 AI を使うときは、コンテキストが重要です。特定の方法で作業する必要がある場合や、Copilot に知っておいてほしい背景情報がある場合は、そのコンテキストを参照できるようにします。[Instruction file][instruction-files]を使うと、Copilot は何をするかだけでなく、どのように作業するかも理解できます。

この演習では、次のことを行います。

- リポジトリの custom instructions とパス単位の instruction file を使って、プロジェクト固有のコンテキスト、コーディング ガイドライン、ドキュメント標準を Copilot に伝える方法を確認します。
- `.github/copilot-instructions.md` にリポジトリ全体に適用する標準を追加します。

> [!NOTE]
> VS Code や CLI の演習とは異なり、ここではプロンプトの実行前後を比較しません。Copilot cloud agent は GitHub issue を使って非同期に動作するため、リアルタイムで並べて効果を示すのが難しいからです。後の演習で cloud agent が作成したプルリクエストをレビューするときに、instruction file の影響を確認できます。

## Instruction file

### シナリオ

Tailspin Toys には、開発プラクティスに関するガイドラインと要件があります。たとえば次のとおりです。

- データ レイヤーには、必ずユニット テストを用意します。
- UI はダーク モードで、モダンな印象にします。
- コードのドキュメントには TSDoc の doc comment を使います。
- 各ファイルの先頭に、そのファイルの役割を説明するコメント ブロックを追加します。

Instruction file を使い、これらのプラクティスに沿ってタスクを実行できるよう Copilot に情報を提供します。

### Custom instructions

Custom instructions を使うと、コンテキストや設定を Copilot に伝え、コーディング スタイルや要件を理解しやすくできます。コーディング規約、ライブラリ、含めたいコメントの種類などを指定できます。リポジトリ全体に適用する instruction を作成することも、特定のファイル種別に適用する instruction を作成することもできます。

Instruction file には次の 2 種類があります。

- `.github/copilot-instructions.md` は、リポジトリに対する**すべての**リクエストで Copilot に送られる単一の instruction file です。使用する技術スタック、開発中のプロジェクトの概要、ベスト プラクティスなど、ほとんどのチャットまたは CLI リクエストに関係するプロジェクト全体の情報を記載します。
- `.github/instructions/*.instructions.md` は、特定のタスクやファイル種別向けの instruction file です。TypeScript や Astro などの言語別ガイドラインや、UI コンポーネントやユニット テストの作成など、特定のタスク向けのガイダンスを提供します。

> [!NOTE]
> IDE で作業する場合、instruction file は Copilot Chat のコード生成にのみ使われます。コード補完や next-edit suggestion には使われません。
>
> Copilot Chat、Copilot CLI、Copilot cloud agent は、コード生成時にリポジトリ レベルの instruction と `applyTo` front matter を持つ `*.instructions.md` ファイルの両方を使います。
>
> Copilot は AGENTS.md や CLAUDE.md など、[ほかの標準に基づく instruction file][custom-instructions-support]にも対応しています。

### Instruction file を管理するためのベスト プラクティス

Instruction file の作成について詳しく説明することはこの演習の範囲外ですが、サンプル プロジェクトには代表的な構成例があります。基本的な考え方は次のとおりです。

- `copilot-instructions.md` には、開発中の内容、プロジェクト構成、全体に適用するコーディング標準など、プロジェクト レベルのガイダンスを記載します。
- `*.instructions.md` は、ユニット テスト、Astro コンポーネント、データ レイヤーなどのファイル種別や、特定のタスク向けの指示に使います。
- 自然な言葉で、明確なガイダンスと例を使って説明します。

AI の活用方法に唯一の正解はありません。プロジェクトに合う方法は、試しながら見つけてください。

> [!TIP]
> GitHub Copilot を使うプロジェクトでは、充実した instruction file を用意すると役立ちます。このプロジェクトには、[UI 更新][ui-instructions]や [Astro][astro-instructions]など、さまざまなタスク向けのファイルがあります。
>
> Copilot を使って instruction file を作成することもできます。各環境で手順は異なります（たとえば VS Code の **Configure Chat → Generate Agent Instructions**、Copilot CLI の `/init`）。該当する環境のレッスンで詳しく説明します。
>
> テンプレートや出発点を探している場合は、instruction file、カスタムエージェントなどのリソースを集めた [awesome-copilot][awesome-copilot]を確認してください。

[ui-instructions]: https://github.com/github-samples/tailspin-toys/blob/main/.github/instructions/ui.instructions.md
[astro-instructions]: https://github.com/github-samples/tailspin-toys/blob/main/.github/instructions/astro.instructions.md
[awesome-copilot]: https://github.com/github/awesome-copilot
[custom-instructions-support]: https://docs.github.com/copilot/reference/custom-instructions-support

## このプロジェクトの custom instructions file を確認する

このリポジトリに含まれる instruction file を確認してください。共通の `copilot-instructions.md` と、さまざまなタスク向けの `*.instructions.md` ファイルがあります。エディターまたは GitHub の Web UI で開きます。

1. `.github/copilot-instructions.md` を開きます。
2. プロジェクトの概要と、**Agent notes**、**Code standards**、**Scripts**、**Repository Structure** などのセクションを確認します。これらは Copilot とのすべてのやりとりに適用されます。
3. `.github/instructions` フォルダーを開いて内容を確認します。Astro ファイル、Drizzle データ レイヤー、テストなどに関する instruction があります。
4. `.github/instructions/unit-tests.instructions.md` を開き、先頭の `applyTo` フィールドを確認します。この glob はリポジトリ ルートからの相対パスで、instruction が適用されるファイルを指定します。ここでは、`**/*.test.ts` に一致する TypeScript テスト ファイルが対象です。
5. このプロジェクトでユニット テストを作成する際の指示を確認します。
6. `.github/instructions/drizzle.instructions.md` の末尾までスクロールします。`unit-tests.instructions.md` などの別の instruction file や、プロジェクト内の既存ファイルへのリンクがあります。大きな instruction を小さな再利用可能なファイルに分け、Copilot が参照できる例を示せます。ここにあるパスはリポジトリ ルートではなく、instruction file からの相対パスです。

> [!NOTE]
> `copilot-instructions.md` の **Code formatting requirements** セクションにはプロジェクトのコーディング標準が記載されていますが、コード内のドキュメントに関する要件はまだありません。次の手順で、TSDoc の doc comment とファイル ヘッダーの規則を追加します。

## リポジトリ全体に適用する標準を追加する

ここで行う編集は 1 つです。コード内のドキュメントとして TSDoc の doc comment とファイル レベルのコメント ヘッダーを使う、プロジェクト全体の規則を追加します。この後の演習で issue を割り当てると、cloud agent がこの規則に従います。

編集の前に、作業用のブランチを作成します。cloud agent は issue の対象ブランチから instruction を読み取りますが、変更をきちんと commit するためにもブランチを使います。

1. codespace のターミナルで、次のコマンドを実行してブランチを作成し、切り替えます。

   ```bash
   git checkout -b custom-instructions-cloud
   ```

前の説明のとおり、`.github/copilot-instructions.md` はプロジェクト レベルの情報を Copilot に提供します。コード提案の品質を高めるため、リポジトリのコーディング標準を記載しましょう。

1. `.github/copilot-instructions.md` を開き直します。
2. **Code formatting requirements** セクションを探します。27 行目付近にあります。プロジェクトのコーディング標準が記載されていますが、コード内のドキュメントに関する規則がまだないため、生成された helper に doc comment がありません。
3. 既存の標準の直後に、次の Markdown 行を追加します。これにより、Copilot にファイル ヘッダーと TSDoc の doc comment の追加を指示できます。

   ```markdown
   - エクスポートする関数にはすべて、目的、パラメーター、戻り値を説明する TSDoc コメントを付けます。
   - import 文やコードより前に、ファイルの目的を説明するコメント ブロックを追加します。
   ```

4. `copilot-instructions.md` を保存します。

> [!TIP]
> 前のレッスンで確認したように、instruction file はリポジトリ レベル（`.github/copilot-instructions.md`）に作成して全体に適用することも、特定の言語、ファイル種別、タスク向けに `*.instructions.md` として作成することもできます。今回追加した doc comment の規則のような、プロジェクト全体の標準にはリポジトリ レベルのファイルが適しています。

## Instruction の更新を commit、push、マージする

Cloud agent は、issue の対象ブランチにある instruction file を読み取ります。次の演習で issue を Copilot に割り当てると、Copilot は `main` からブランチを作成します。そのため、cloud agent が新しい instruction を使えるように、変更を `main` に反映してください。

1. ステージングして commit します。

   ```bash
   git add .github/copilot-instructions.md
   git commit -m "Add doc comment and file-header standards to copilot instructions"
   ```

2. ブランチを push します。

   ```bash
   git push -u origin custom-instructions-cloud
   ```

3. github.com で `custom-instructions-cloud` から `main` に向けたプルリクエストを開き、マージします。次の演習で issue に割り当てたとき、cloud agent がこの instruction を読み取れるようになります。

> [!TIP]
> このワークショップで `main` に直接作業したい場合は、ブランチを作成せずに `main` へ commit してもかまいません。ここでは実際のプロジェクトに近い手順を体験するため、ブランチを作成しています。

## まとめと次のステップ

このプロジェクトで Copilot が instruction file からコンテキストを得る方法を確認し、リポジトリ全体に適用する標準を追加しました。残りの演習で cloud agent が作成するプルリクエストに、この標準が反映されます。

次は[最初の issue を Copilot cloud agent に割り当てます][next-lesson]。

## リソース

- [GitHub Copilot の custom instructions file][instruction-files]
- [Custom instructions を作成するためのベスト プラクティス][instructions-best-practices]
- [Copilot の custom instructions をより良く書くための 5 つのヒント][copilot-instructions-five-tips]
- [Awesome Copilot — instruction file などのリソース集][awesome-copilot]

[previous-lesson]: ../0-prerequisites/
[next-lesson]: ../2-cloud-agent/
[instruction-files]: https://docs.github.com/copilot/customizing-copilot/about-customizing-github-copilot-chat-responses
[instructions-best-practices]: https://docs.github.com/enterprise-cloud@latest/copilot/using-github-copilot/coding-agent/best-practices-for-using-copilot-to-work-on-tasks#adding-custom-instructions-to-your-repository
[copilot-instructions-five-tips]: https://github.blog/ai-and-ml/github-copilot/5-tips-for-writing-better-custom-instructions-for-copilot/
