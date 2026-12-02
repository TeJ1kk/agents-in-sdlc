---
title: "演習 1 - Custom instructions (VS Code)"
authors:
  - geektrainer
lastUpdated: 2026-06-30
---

[← 前のレッスン: 前提条件][previous-lesson] · [次のレッスン: Agent mode →][next-lesson]

生成 AI を使うときは、コンテキストが重要です。特定の方法で作業する必要がある場合や、Copilot に知っておいてほしい背景情報がある場合は、そのコンテキストを参照できるようにします。Copilot に特定のコンテキストを伝える方法はいくつかあります。主な方法の 1 つが、コード生成の指針を伝える[Instruction file][instruction-files]です。

この演習では、次のことを行います。

- リポジトリの custom instructions とパス単位の instruction file を使って、プロジェクト固有のコンテキスト、コーディング ガイドライン、ドキュメント標準を Copilot に伝える方法を確認します。
- *現在の* instruction のまま、フィルタリング用の最初のデータ スライス（publishers helper）を生成します。
- `.github/copilot-instructions.md` にリポジトリ全体に適用する標準を追加します。
- 同じプロンプトをもう一度実行し、生成されたコードが新しい標準を取り入れる様子を確認します。
- instruction の更新とフィルタリングのデータ スライスを `main` に commit し、次の演習で Copilot が更新済みのガイダンスを使えるようにします。

> [!CAUTION]
> 生成されたコードは、設定した標準から外れることがあります。Copilot は非決定的です。この演習の目的は、instruction を更新した後に動作がどのように変わるかを確認することであり、出力を 1 文字単位で一致させることではありません。

## Instruction file

### シナリオ

優れた開発チームと同様に、Tailspin Toys にも開発プラクティスに関するガイドラインと要件があります。たとえば次のとおりです。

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
> Copilot Chat、Copilot CLI、Copilot cloud agent は、コード生成時にリポジトリ レベルの instruction と `applyTo` frontmatter を持つ `*.instructions.md` ファイルの両方を使います。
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

## 変更用のブランチを作成する

ここではベスト プラクティスに従い、作業用のブランチを作成します。

1. 前の演習で使用した codespace に戻ります。
2. <kbd>Control</kbd>+<kbd>`</kbd> (Mac) または <kbd>Ctrl</kbd>+<kbd>`</kbd> (Windows/Linux) を押して、新しいターミナルを開きます。
3. 次のコマンドを実行してブランチを作成し、切り替えます。

   ```bash
   git checkout -b custom-instructions
   ```

## Instruction を更新する**前**に Copilot Chat を使う

> [!TIP]
> **Copilot Chat を開く**
>
> 次の演習を始める前に codespace に戻り、Copilot Chat パネルを開き、**New Chat** を選択して新しい会話を始めます。モードとモデルの選択は演習によって異なります。必要な箇所で手順を説明します。

Custom instructions の効果を確認するため、まず現在の instruction file を使ってプロンプトを送信します。その後 file を更新し、同じプロンプトをもう一度送って違いを確認します。

1. Copilot が必要なコンテキストだけを使うよう、前の演習で開いたエディター タブを閉じます。
2. `src/lib/publishers.ts` を開き、helper を配置する場所を Copilot に示します。
3. Chat ビューの agent dropdown で **Agent** を選び、Copilot がファイルを変更できるようにします。

   ![Chat ビューの agent picker のスクリーンショット。](../../../_images/shared-chat-mode-selector.png)

4. 次のプロンプトを送信します。

   ```plaintext
   src/lib/publishers.ts に、各パブリッシャーの名前と ID を含む一覧を返すデータ アクセス helper を作成または更新してください。ファイルの変更を適用してください。
   ```

5. Copilot はプロジェクトを調べ、コードを更新します。Helper file とテストなど、複数のファイルが変更されることがあります。
6. 提案された helper が型付けされた関数であり、最初の引数に `db` client を受け取り、型付けされたパブリッシャーの配列を返すことを確認します。これは `src/lib/*.ts` に適用される `.github/instructions/drizzle.instructions.md` のデータ レイヤー規約に基づいています。
7. 提案されたコードに TSDoc の doc comment とファイル レベルのコメント ヘッダーが**ない**ことを確認します。

> [!CAUTION]
> Copilot は確率的に動作するため、明示されていなくても doc comment を追加することがあります。その場合も問題ありません。Instruction の更新後に、より一貫して規則に従うようになることが重要です。

## リポジトリ全体に適用する標準を追加する

前に説明したとおり、`.github/copilot-instructions.md` はプロジェクト レベルの情報を Copilot に提供します。コード提案を改善するために、リポジトリのコーディング標準を記載しましょう。

1. `.github/copilot-instructions.md` を開き直します。
2. **Code formatting requirements** セクションを探します。27 行目付近にあります。プロジェクトのコーディング標準が記載されていますが、コード内のドキュメントに関する規則がまだないため、生成された helper に doc comment がありません。
3. 既存の標準の直後に、次の Markdown 行を追加します。これにより、Copilot にファイル ヘッダーと TSDoc の doc comment の追加を指示できます。

   ```markdown
   - export された関数には、目的、パラメーター、戻り値を説明する TSDoc comment を必ず付けてください。
   - import 文やコードの前に、ファイルの目的を説明するコメント ブロックを追加してください。
   ```

4. `copilot-instructions.md` を保存します。

> [!TIP]
> 前のレッスンで確認したように、instruction file はリポジトリ レベル（`.github/copilot-instructions.md`）に作成して全体に適用することも、特定の言語、ファイル種別、タスク向けに `*.instructions.md` として作成することもできます。今回追加した doc comment の規則のような、プロジェクト全体の標準にはリポジトリ レベルのファイルが適しています。

## プロンプトをもう一度実行して違いを確認する

1. Copilot Chat に戻り、**New Chat** を選択してコンテキストをクリアします。
2. `src/lib/publishers.ts` をもう一度選択し、Copilot が適切なファイルに注目するようにします。
3. 前と**同じプロンプト**を送信します。

   ```plaintext
   src/lib/publishers.ts に、各パブリッシャーの名前と ID を含む一覧を返すデータ アクセス helper を作成または更新してください。ファイルの変更を適用してください。
   ```

4. 提案されたファイルの先頭に、次のようなコメント ブロックが追加されていることを確認します。

   ```typescript
   /**
    * Tailspin Toys クラウドファンディング プラットフォームのパブリッシャー データ アクセス helper です。
    * データベースからパブリッシャーの情報を取得する関数を提供します。
    */
   ```

5. 提案された関数に、次のような TSDoc comment が含まれていることを確認します。

   ```typescript
   /**
    * ID と名前を含むすべてのパブリッシャーの一覧を返します。
    *
    * @param db - Drizzle データベース クライアント。
    * @returns パブリッシャー オブジェクトの配列に解決される Promise。
    */
   ```

Copilot に新しいプロジェクト標準を伝え、次の演習で使う実際のコードに適用できました。

## Instruction を commit してブランチを push する

Instruction file もリポジトリのほかのファイルと同じように、ソース管理で管理します。更新した instruction とブランチを commit して、リポジトリに push しましょう。

1. <kbd>Control</kbd>+<kbd>`</kbd> (Mac) または <kbd>Ctrl</kbd>+<kbd>`</kbd> (Windows/Linux) を押して、新しいターミナルを開きます。
2. ターミナルで次のコマンドを実行し、instruction と helper の変更が含まれていることを確認します。

   ```bash
   git status
   ```

3. ターミナルで instruction の更新と、helper の基礎作業のために Copilot が変更したすべてのファイルをステージして commit します。

   ```bash
   git add .github/copilot-instructions.md src/lib/publishers.ts
   # git status にテストなどの追加変更が表示された場合は、それらのファイルも追加します。
   git commit -m "Add doc comment standards and publishers helper foundation"
   ```

4. 次のコマンドでブランチをリポジトリに push します。

   ```bash
   git push -u origin custom-instructions
   ```

## プルリクエストを作成してマージする

ブランチを push したら、バックログにあるドキュメント標準の issue に関連付けてプルリクエストを作成します。手動で作成することもできますが、接続済みの GitHub ツールを使って Copilot に依頼しましょう。Copilot に issue を検索し、issue をクローズする PR を作成させてから、マージします。

> [!NOTE]
> この演習では初めて Copilot に GitHub 上の操作を依頼します。プロジェクト テンプレートでは、GitHub ツールがすでにワークスペースに接続されています。初回に Copilot がツールを使うと、VS Code から GitHub へのサインインを求められることがあります。表示される指示に従ってください。次の演習で、この接続に使われる Model Context Protocol について説明します。

1. codespace で Copilot Chat を開きます。
2. <kbd>Control</kbd>+<kbd>Command</kbd>+<kbd>I</kbd> (Mac) または <kbd>Ctrl</kbd>+<kbd>Alt</kbd>+<kbd>I</kbd> (Windows/Linux) を押して Copilot Chat ビューを開き、agent picker で **Agent** が選択されていることを確認します。
3. instruction file の更新に関する issue を検索し、現在のブランチから PR を作成するよう Copilot に依頼します。PR には instruction の更新と、今後のフィルタリング作業に向けた publishers helper の基礎作業の両方を記載します。

   ```
   instruction file の更新に関する issue を検索してください。現在のブランチから新しい PR を作成し、その issue をクローズすることを明記してください。また、今後のフィルタリング作業に向けて publishers helper の基礎を追加したことも記載してください。
   ```

4. Copilot が issue の検索と PR の作成を実行します。
5. GitHub の操作を代わりに実行する許可を求められたら、コマンドを確認し、適切な場合に **Allow** を選択します。
6. PR が作成されたら、次のプロンプトでマージし、ローカル ブランチを `main` に戻すよう Copilot に依頼します。

   ```
   PR を main にマージしてください。その後、ローカルで main に戻り、最新のコードを pull して最新の状態にしてください。
   ```

7. GitHub の操作やシェル コマンドを代わりに実行する許可を求められたら、コマンドを確認し、適切な場合に **Allow** を選択します。

GitHub Copilot の支援でプルリクエストを作成し、マージできました。

## まとめと次のステップ

このプロジェクトで Copilot が instruction file からコンテキストを得る方法を確認し、VS Code の Copilot Chat を使って次のことを行いました。

- 既存の instruction でコード生成プロンプトを送信し、Copilot の出力を確認する。
- `.github/copilot-instructions.md` にリポジトリ全体に適用する標準を追加する。
- 同じプロンプトを再実行し、提案されたコードに新しい標準が適用されることを確認する。
- 次の演習で作業を続けられるよう、instruction の更新と helper の基礎作業を `main` に commit する。

次は [agent mode][next-lesson]を使ってコードベース全体に新機能を追加し、これらの instruction を実際に活用します。

## リソース

- [GitHub Copilot の custom instructions file][instruction-files]
- [Custom instructions を作成するためのベスト プラクティス][instructions-best-practices]
- [Copilot の custom instructions をより良く書くための 5 つのヒント][copilot-instructions-five-tips]
- [GitHub Copilot の個人用 custom instructions][personal-instructions]
- [Awesome Copilot — instruction file などのリソース集][awesome-copilot]

[previous-lesson]: ../0-prerequisites/
[next-lesson]: ../2-agent-mode/
[instruction-files]: https://code.visualstudio.com/docs/copilot/copilot-customization
[instructions-best-practices]: https://docs.github.com/enterprise-cloud@latest/copilot/using-github-copilot/coding-agent/best-practices-for-using-copilot-to-work-on-tasks#adding-custom-instructions-to-your-repository
[personal-instructions]: https://docs.github.com/copilot/customizing-copilot/adding-personal-custom-instructions-for-github-copilot
[copilot-instructions-five-tips]: https://github.blog/ai-and-ml/github-copilot/5-tips-for-writing-better-custom-instructions-for-copilot/
