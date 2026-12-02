---
title: "レッスン 4 - Custom instructions で Copilot を導く"
description: "リポジトリの instruction を確認し、ドキュメント標準を追加して、絞り込み機能のコードに適用します。"
authors:
  - geektrainer
lastUpdated: 2026-09-18
---

生成 AI を使うときは、コンテキストが重要です。タスクを特定の方法で進めたい場合は、そのガイダンスを Copilot が参照できるようにします。[Instruction file][instruction-files]には、求めるコードの内容だけでなく、コードの構成方法も記述します。絞り込み機能を作成したので、Copilot が使った instruction を確認し、ドキュメント標準を追加してコードに適用します。

このレッスンでは、次のことを行います。

- リポジトリの instruction とパス単位の instruction file が agent に伝わる方法を確認する。
- コーディング標準に従うよう instruction file を更新する。
- Instruction file がコードに与える影響を確認する。

## シナリオ

Tailspin Toys には開発プラクティスに関するガイドラインと要件があります。たとえば次のとおりです。

- コメントではコードを言い換えるのではなく、意図や自明でない判断を説明する。
- `db/` と `src/lib/` の export された関数には、目的、パラメーター、戻り値を記載する TSDoc/JSDoc を付ける。`db` 引数を注入できる場合は、その内容も記載する。
- 再利用可能な Astro コンポーネントには `Props` の契約を記載し、関連コードが変更されたらコメントも最新に保つ。
- 既存のフォーマットと lint のガイダンスを維持する。

Instruction file を使い、これらのプラクティスに沿ってタスクを実行できるよう Copilot に情報を提供します。

## Instruction file

Custom instructions を使うと、コンテキストや設定を Copilot に伝え、コーディング スタイルや要件を理解しやすくできます。コーディング規約、ライブラリ、含めたいコメントの種類などを指定できます。リポジトリ全体に適用する instruction を作成することも、特定のファイル種別に適用する instruction を作成することもできます。

Instruction file には次の 2 種類があります。

- `.github/copilot-instructions.md` は、リポジトリに対する**すべての**リクエストで Copilot に送られる単一の instruction file です。ほとんどのリクエストに関係するプロジェクト全体の情報を記載します。
- `.github/instructions/*.instructions.md` は、特定の言語、ファイル種別、タスク向けのガイドラインを提供します。

> [!NOTE]
> ほかの instruction 形式の対応状況は環境によって異なります。特定の形式を使う前に、[custom instructions の対応状況][custom-instructions-support]を確認してください。

## このプロジェクトの custom instructions file を確認する

このプロジェクトには、作業を始めやすいよう instruction file がすでに用意されています。変更を加えて効果を確認する前に、既存の設定を調べます。

1. Codespace に戻ります。
2. ターミナルではなく Codespaces エディターで `.github/copilot-instructions.md` を開きます。
3. プロジェクトの概要とコーディング ガイダンスを確認します。この指示は、このリポジトリでの Copilot とのすべてのやりとりに適用されます。
4. `.github/instructions` フォルダーを開いてファイルを確認します。Astro ファイル、Drizzle データ レイヤー、テストなどの instruction があります。
5. `.github/instructions/unit-tests.instructions.md` を開き、先頭の `applyTo` フィールドを確認します。この glob で、instruction が適用されるファイルを指定しています。
6. `.github/instructions/drizzle.instructions.md` を開き、ほかの instruction file やプロジェクト内の既存ファイルへのリンクを確認します。大きな instruction を小さな再利用可能なファイルに分け、Copilot が参照できる例を示せます。

## チームのガイダンスに合わせて instruction file を更新する

すでにある file はよい出発点ですが、まだ不足があります。中心となる `copilot-instructions.md` file を変更し、新しく生成される TypeScript に TSDoc comment が含まれるようにします。

1. `.github/copilot-instructions.md` で、**Code formatting guidance** というセクションを探します。35 行目付近にあります。
2. 最後の箇条書きとして、次の内容を追加します。

   ```markdown
   - 新しい TypeScript には、ドキュメントのために TSDoc comment を必ず含めてください。
   ```

ファイルは自動的に保存されます。

## 更新したガイダンスを使う

Copilot CLI は会話の開始時にリポジトリの instruction を読み込みます。更新した instruction を使いながら機能のコンテキストを保つため、絞り込み機能の会話を終了して再開します。

1. 絞り込み機能の会話がまだ開いている場合は `/exit` を入力して閉じます。Copilot CLI は会話を自動的に保存します。
2. `game-filters-cli` ブランチにあるリポジトリのルートから、保存した会話を再開します。

   ```bash
   copilot --resume
   ```

   選択を求められた場合は、絞り込み機能の会話を選び、`game-filters-cli` ブランチがチェックアウトされていることを確認します。
3. 更新したガイダンスを適用するよう Copilot に依頼します。

   ```plaintext
   先ほど instruction とコードのガイダンスを更新しました。生成したコードをそのガイダンスに合わせて更新してください。
   ```

4. `/diff` を入力し、変更された TypeScript file を確認します。新しい TSDoc comment が生成され、コードを正確に説明していることを確認します。

## まとめと次のステップ

Copilot CLI が instruction file からコンテキストを得る方法を確認し、新しい標準を機能に適用しました。具体的には、次のことを行いました。

- リポジトリの instruction とパス単位の instruction file が agent に伝わる方法を確認する。
- コーディング標準に従うよう instruction file を更新する。
- Instruction file がコードに与える影響を確認する。

次は再利用可能な `quality-checks` skill を[カスタマイズして実行し][next-lesson]、lint とテストが一貫して実行されるようにします。

## リソース

- [Copilot CLI に custom instructions を追加する][instruction-files]
- [Custom instructions の対応状況][custom-instructions-support]
- [Custom instructions を作成するためのベスト プラクティス][instructions-best-practices]
- [Awesome Copilot — instruction file などのリソース集][awesome-copilot]

[instruction-files]: https://docs.github.com/copilot/how-tos/copilot-cli/customize-copilot/add-custom-instructions
[instructions-best-practices]: https://docs.github.com/copilot/concepts/prompting/response-customization#writing-effective-custom-instructions
[awesome-copilot]: https://awesome-copilot.github.com/
[custom-instructions-support]: https://docs.github.com/copilot/reference/custom-instructions-support
[previous-lesson]: ../3-agent-modes/
[next-lesson]: ../5-agent-skills/
