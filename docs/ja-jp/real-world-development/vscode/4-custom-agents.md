---
title: "演習 4 - Custom agents"
authors:
  - geektrainer
lastUpdated: 2026-06-30
---

## Custom agents とは

GitHub Copilot の[カスタムエージェント][custom-agents-concept]を使うと、開発ワークフロー内の特定のタスクや分野に合わせた AI アシスタントを作成できます。リポジトリの `.github/agents` フォルダーに Markdown ファイルを置き、焦点を絞った指示、ベスト プラクティス、コーディング パターン、専門知識を定義すると、特定の作業をより効果的に進めるよう Copilot を導けます。たとえば、[WCAG][wcag] 準拠を確認するアクセシビリティ エージェント、安全なコーディングを支援するセキュリティ エージェント、一貫したテスト パターンを守るテスト エージェントなど、チームの専門知識を再利用可能なエージェントとしてまとめられます。

Custom agent は、プロジェクト内の `.github/agents` フォルダー、またはグローバルな `~/.copilot/agents` にある Markdown ファイルで定義します。各ファイルには、少なくとも `name` と `description` を含む YAML frontmatter と、そのエージェントの動作、専門知識、指示を記述する Markdown プロンプトが必要です。

### Custom agent と agent skill の違い

Custom agent と [agent skill][agent-skills-concept]には共通点があります。どちらも主に Markdown ファイルで定義し、AI に作業方法を伝えます。わかりやすく区別するなら、**custom agent は作業者、skill はツール**です。

Custom agent は独自のコンテキスト ウィンドウを持ち、作業を進めるために skill（ほかの agent を含む）を調整します。このラボでは、アクセシビリティの custom agent がガイドラインに沿ってサイトをレビュー、更新します。その作業の一部として、プルリクエストのワークフローを支援する skill や、テストを実行・管理する skill を呼び出すこともできます。

> [!NOTE]
> Custom agent の作成に唯一の正解はありません。ほかの AI の使い方と同様に、作業環境やシナリオに合わせて試し、改善してください。

[custom-agents-concept]: https://docs.github.com/copilot/concepts/agents/cloud-agent/about-custom-agents
[agent-skills-concept]: https://docs.github.com/copilot/concepts/agents/about-agent-skills
[wcag]: https://www.w3.org/WAI/standards-guidelines/wcag/

## シナリオ

Tailspin Toys は、視覚能力や好みにかかわらず、すべてのユーザーがクラウドファンディング プラットフォームを使えるようにしたいと考えています。最近のフィードバックでは、テキストと背景色のコントラストが不十分なため、現在のダーク テーマが読みづらいという意見がありました。このアクセシビリティ上の課題に対応するため、デザイン チームはユーザーが切り替えられるハイ コントラスト モードを求めています。

アクセシビリティは重要なため、できるだけ早く実装したいと考えています。Custom agent を使って機能を生成します。

この演習では、次のことを行います。

- 既存のアクセシビリティ用 custom agent を確認する。
- Copilot Chat でアクセシビリティ agent を使い、ハイ コントラスト モードを実装する。

## アクセシビリティの custom agent を確認する

アクセシビリティ用の custom agent はすでに用意されています。内容を確認して、Copilot をどのように導くか理解しましょう。

演習 3 のフィルタリング PR とは別に作業するため、codespace に戻り、ターミナルを開いて `main` から新しいブランチを作成します。

```bash
git checkout main
git pull
git checkout -b accessibility-vscode
```

1. `.github/agents/accessibility.md` を開きます。
2. `name` と `description` を含む YAML frontmatter を確認します。

> [!CAUTION]
> Custom agent には、`name` と `description` を含む frontmatter が必要です。

3. 続くセクションを確認します。次の内容が含まれています。
   - アクセシブルな Web サイトのコード生成に関する主な責任。
   - アクセシビリティのベスト プラクティス。
   - HTML、CSS、JavaScript のコード例。
   - よくある問題と避けるべきこと。

## Copilot Chat で custom agent を使う

VS Code の Copilot Chat ビュー下部にある agents ドロップダウンには、`.github/agents` 内で定義された custom agent が表示されます。Custom agent を選択すると、その指示とツールに基づいてチャット セッションが進みます。

> [!TIP]
> **Copilot Chat を開く**
>
> 次の演習を始める前に codespace に戻り、Copilot Chat パネルを開き、**New Chat** を選択して新しい会話を始めます。モードとモデルの選択は演習によって異なります。必要な箇所で手順を説明します。

1. Chat ビューの agents ドロップダウンで、**Agent** が選択されていない場合は選択します。

   ![Chat ビューの agent picker のスクリーンショット。](../../../_images/shared-chat-mode-selector.png)

2. Chat ビュー下部の agents ドロップダウンを選択します。現在の agent が表示されています。既定では **default** です。
3. 使用可能な agent の一覧から **Accessibility agent** を選択します。
4. アクセシビリティ agent に次のプロンプトを送信します。

    ```plaintext
    サイトにハイ コントラスト モードを追加してください。ユーザーが設定できる切り替えを用意し、ブラウザーの local storage を使ってページを再読み込みしても設定を保持してください。
    ```

5. Copilot Chat がコードベースを調査し、変更を提案して、プロジェクト ファイルを編集します。編集ごとに、ファイル パスと差分がチャットに表示されます。
6. 編集が追加されると **Files changed** の表示が更新され、この agent セッションで変更されたファイルを確認できます。

> [!NOTE]
> この処理には数分かかります。Copilot はリポジトリに実際の変更を加えます。作業中に Astro コンポーネント、CSS、関連テストなどの既存ファイルを編集します。

次の演習では、この作業の進行状況を確認し、追加の指示を送ります。

## まとめと次のステップ

GitHub Copilot の[custom agent][custom-agents]について学びました。Custom agent は、特定のタスクや分野に対応する専門 AI アシスタントです。チームの知識や標準を再利用可能な形にまとめ、Copilot が作業を効果的に進められるようにします。

次のことを確認しました。

- Custom agent の定義方法。
- Copilot Chat の agent mode で custom agent を使う方法。

次は[agent の作業を監視して案内します][next-lesson]。変更を確認しながら、同じセッションにライト モードの切り替えを追加します。

## リソース

- [Custom agent について][custom-agents]
- [IDE で custom agent を作成する][creating-custom-agents-ide]
- [VS Code の custom agent][custom-agents-vscode]
- [Custom agent の構成][custom-agents-config]
- [awesome-copilot の custom agent][awesome-copilot-agents]

---

| [← 前のレッスン: Playwright MCP サーバーで機能をテストする][previous-lesson] | [次のレッスン: エージェントの監視と管理 →][next-lesson] |
|:--|--:|

[previous-lesson]: ../3-mcp/
[next-lesson]: ../5-managing-agents/
[custom-agents]: https://docs.github.com/copilot/concepts/agents/cloud-agent/about-custom-agents
[creating-custom-agents-ide]: https://docs.github.com/copilot/how-tos/use-copilot-agents/cloud-agent/create-custom-agents-in-your-ide
[custom-agents-vscode]: https://code.visualstudio.com/docs/copilot/customization/custom-agents
[custom-agents-config]: https://docs.github.com/copilot/reference/custom-agents-configuration
[awesome-copilot-agents]: https://github.com/github/awesome-copilot/tree/main/agents
