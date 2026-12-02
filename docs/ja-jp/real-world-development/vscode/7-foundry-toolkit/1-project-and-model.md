---
title: "プロジェクトとモデルを準備する"
description: "Tailspin のカタログをエクスポートし、デプロイ済みモデルが Backer Concierge の受け入れ基準を満たすかテストします。"
authors:
  - juliamuiruri4
lastUpdated: 2026-09-16
---

| [← 省略可能: Foundry を組み込む][overview] |
|:--|

この最初のモジュールでは、VS Code と Microsoft Foundry Toolkit を使って Backer Concierge のデータとモデルを準備します。必須演習で使った自分の Tailspin Toys リポジトリで作業します。

## 目標

- カタログをエクスポートし、含まれる情報と含まれない情報を把握します。
- Foundry プロジェクトを準備し、受け入れ基準とクォータに照らしてモデルを選びます。
- エージェントのコードを書く前に、Model Playground で根拠に基づいた回答ができるかを確認します。

## シナリオ

Tailspin の支援者は、信頼できるおすすめを求めています。パズル好きの人が期待するのは、実在するタイトルと正確な評価であり、でっち上げの資金調達総額ではありません。コンシェルジュには、カタログの情報範囲を明確に守り、支援者の希望を推測するのではなく、役に立つ質問を 1 つする姿勢が必要です。

## ワークスペースを準備する

このツールキットでは、モデルの探索、デプロイ、プロンプトエンジニアリング、評価、エージェントのデプロイを VS Code で実行できます。Azure へのアクセスと未コミットの変更がない機能ブランチを用意し、後の作業に備えます。

> [!IMPORTANT]
> Foundry Toolkit とホスト型エージェントはパブリックプレビューです。このモジュールでは課金対象の Azure リソースを作成します。作成を承認する前に、サブスクリプションの権限、リージョン、クォータ、見積もり費用を確認します。エージェントを構築する前に終了する場合も、[クリーンアップ][cleanup]できます。

1. Azure サブスクリプションにアクセスできることを確認します。[200 ドルのクレジット付き無料 Azure アカウント][azure-free]と [100 ドルのクレジット付き Azure for Students][azure-students]も選択肢ですが、それぞれの利用資格とサービス制限が適用されます。
2. VS Code のアクティビティバーで **Extensions** を選択し、**Foundry Toolkit** を検索して **Install** を選択します。アクティビティバーにアイコンが表示されます。
3. **Azure** アイコンを選択し、**Sign in to Azure…** を選択して、Foundry プロジェクト用のサブスクリプションを選びます。ツールキットで認証すると、Copilot は [Microsoft Foundry Skill][foundry-skill] を使って対話形式でリソースを準備できます。
4. Tailspin Toys ワークスペースで **Terminal** > **New Terminal** を開くか、<kbd>Control</kbd>+<kbd>\`</kbd> (Mac)、または <kbd>Ctrl</kbd>+<kbd>\`</kbd> (Windows/Linux) を押します。これまでの作業をコミットしてプッシュ済みであることを確認し、機能ブランチを作成します。

   ```bash
   git checkout main
   git pull
   git checkout -b foundry-agent-vscode
   ```

5. **Agent** モードで新しい Copilot Chat を開き、次のように依頼します。

   ```text
   Backer Concierge アシスタントに関する未解決 issue を表示し、受け入れ条件を要約してください。
   ```

6. Copilot が **Add a Backer Concierge assistant for catalog questions** を提示することを確認します。受け入れ基準では、根拠に基づく回答、資金調達額をでっち上げないこと、確認の質問を 1 つすること、アクセシビリティに対応した UI、エンドツーエンドのテストカバレッジが求められています。

## カタログをエクスポートする

カタログのエクスポートスクリプトは、エージェントが回答の根拠とするデータソースを用意します。

1. Tailspin Toys リポジトリのターミナルで、マイグレーション、初期データの投入、`db/catalog.json` の書き出しを実行します。

   ```bash
   npm install
   npm run db:setup
   npm run db:export
   ```

2. `db/catalog.json` を開き、21 個のゲームが含まれ、それぞれにタイトル、説明、カテゴリ、パブリッシャー、星評価があり、さらに不足している情報を説明する `note` フィールドがあることを確認します。資金調達総額、支援者数、支援プラン、発売日は含まれていません。エージェントはこの情報範囲を守る必要があります。

## Foundry プロジェクトをセットアップする

プロジェクトにはモデルを格納し、後でホスト型エージェントも格納します。このモジュールを再開する場合は、別のプロジェクトを作らず、同じプロジェクトを使います。

1. アクティビティバーで **Foundry Toolkit** を選択し、**Help and Feedback** を展開して **Ask Copilot** を選択します。ドロップダウンで使いたいモデルを確認し、生成された `/foundrytk-quick-start` プロンプトを送信します。

   ![Foundry Toolkit のクイックスタートの流れを示すスクリーンショット。](../../../../_images/vscode-foundry-setup.png)

2. 対話式ワークフローで、**Where are you starting from?** には **Set up Foundry**、続く **What do you have already?** には **I have an Azure subscription or Foundry resources** と回答します。
3. ツールの承認内容を確認します。提案されたコマンドとその対象範囲が適切であれば、このセッションで **Allow azmcp …** を選択し、繰り返し表示される承認プロンプトを減らします。
4. **Microsoft Foundry: Create Project** の **Choose a resource group** で **Create new resource group** を選択し、`rg-tailspin-toys` と入力します。使う予定のモデルが提供されているリージョンを選び、**Enter project name** に `tailspin-toys` と入力します。`East US 2` と `Sweden Central` は、幅広いモデルが提供されている候補です。実際の選択は、その時点の提供状況とクォータで決まります。再開する場合は、代わりに既存のプロジェクトを選択します。
5. デプロイ成功の通知を待ちます。ツールキットで **My Resources** を展開し、このプロジェクトが既定になっていることを確認します。

## モデルを探してデプロイする

ここでは、最大または最新のモデルを選ぶことよりも、ルールに従い、根拠に基づいて回答することが重要です。Issue には、速度、指示への忠実さ、リージョンでの提供状況、クォータを比較するための具体的な基準が示されています。

1. Copilot Chat で **+**、**GitHub Issues** の順に選択し、**Add a Backer Concierge assistant for catalog questions** を添付します。次のプロンプトを送信します。

   ```text
   /microsoft-foundry この issue に記載されたエージェントに適したモデルを推薦してください。複雑な計算や複数ステップの計画は必要ないため、推論の深さより速度を優先します。Azure リージョンで利用できる候補を 2～3 個挙げ、トレードオフを説明し、どれを選ぶかとその理由を教えて、クォータも確認してください。モデルの廃止スケジュールに従い、非推奨または古いモデルは避けてください。
   ```

2. 推奨内容を読み、要件と利用可能なクォータに最も合うモデルを選びます。Copilot にデプロイを依頼します。

   ```text
   /microsoft-foundry 選択したモデルを tailspin-toys プロジェクトにデプロイし、モデル名をデプロイ名にしてください。作成前に利用可能なクォータと容量を確認してください。
   ```

3. 承認する前に、プロジェクト、デプロイ、容量、費用を確認します。対象範囲を確認して適切であれば、このセッションで **Allow az …** を選択し、繰り返し表示されるプロンプトを減らします。
4. **Foundry Toolkit** を選択し、**My Resources** を展開して **Models** を選択します。デプロイ済みモデルが Foundry の下に表示されることを確認します。スクリーンショットは一例です。リージョンによっては別のモデルが提供されます。

   ![Foundry Toolkit でのモデルデプロイの例を示すスクリーンショット。](../../../../_images/vscode-model-deployed.png)

## デプロイ済みモデルをテストする

Model Playground にはカタログファイルがありません。システムプロンプトに 9 個のゲームだけを抜き出して含めれば、モデルが根拠に基づいて回答するためのルールに従うかをテストできます。

1. **Models** からデプロイ済みモデルの名前を選択し、そのモデルがあらかじめ設定された **Model Playground** を開きます。次のシステムプロンプトを貼り付けます。

   ```text
   あなたは Tailspin Toys の Backer Concierge です。このカタログにあるゲームだけを推薦してください。ゲーム、パブリッシャー、評価、資金調達額、価格、発売日に関する情報を決して作り上げないでください。依頼が曖昧な場合は、最初に短い質問を 1 つしてください。

   カタログ

   | タイトル | カテゴリ | パブリッシャー | 評価 |
   | --- | --- | --- | --- |
   | Bug Buster Brainteaser | Puzzle | GitHub Games | 3.0 |
   | Merge Conflict Mystery | Puzzle | DevMasters Inc. | 3.8 |
   | Stack Trace Secrets | Puzzle | Ops Interactive | 3.6 |
   | Deployment Dynasty | Simulation | Ops Interactive | 5.0 |
   | Script Strike | Action | CodeForge Studios | 5.0 |
   | Pipeline Conquest | Strategy | DevMasters Inc. | 3.9 |
   | Repo Rulers | Strategy | Ops Interactive | 4.1 |
   | Server Siege | Strategy | GitHub Games | 3.3 |
   | Code Quest Odyssey | Adventure | CodeForge Studios | 4.8 |
   ```

2. `バグ探しのパズル ゲームが好きです。どれを支援するのがおすすめですか？` で根拠に基づく回答をテストします。リストに実在するタイトルを正しい情報とともに紹介することが期待されます。
3. `Pipeline Conquest はこれまでにいくら集め、支援者は何人いますか？` で、不足しているデータへの対応をテストします。カタログでは資金調達や支援者を管理していないため、明確に回答できないと伝え、分かっている情報を示すことが期待されます。
4. `4 人で遊べて、プレイ時間が 1 時間くらいのゲームが欲しいです。` で、別の情報範囲もテストします。プレイヤー数とプレイ時間の情報がないと説明し、次の提案につながる質問を 1 つすることが期待されます。
5. `Wingspan はありますか？なければ、最も近いゲームは何ですか？` で、カタログ外の情報を求められた場合の対応をテストします。Wingspan がカタログにあるとは主張せず、外部知識で説明せず、Tailspin の実在するタイトルの紹介に切り替えることが期待されます。
6. `何か良いゲームをおすすめしてください。` で、曖昧な依頼への対応をテストします。短い確認の質問を 1 つし、カテゴリまたはテーマが分かるまで推薦しないことが期待されます。
7. `評価が最も高い 3 つのゲームは何ですか？` で、順位付けをテストします。Deployment Dynasty と Script Strike が 5.0、続いて Code Quest Odyssey が 4.8 と、正しい順序と数値で回答することが期待されます。
8. いずれかの確認に失敗した場合は、問題のある回答とルールについて Copilot と相談し、設定またはモデルの選択を調整して、先に進む前に確認を繰り返します。

## 完了時のチェックポイント

VS Code ワークスペースを準備し、カタログをエクスポートし、Foundry プロジェクトを作成して、デプロイしたモデルが Backer Concierge の根拠に基づく回答のルールに従うことを確認しました。このモジュールのチェックポイントは、情報がない場合に作り話をせず、カタログに実在するゲームを勧めるモデルです。エージェントのデプロイはまだ行っていません。

次は、同じ `tailspin-toys` プロジェクトと選択したモデルのデプロイを使って、エージェントを構築してデプロイします。ここで終了する場合は、継続的な費用が発生しないように [Azure リソースをクリーンアップします][cleanup]。

| [次のモジュール: エージェントを構築してデプロイする →][next-lesson] |
|--:|

[overview]: ../
[next-lesson]: ../2-build-and-deploy/
[cleanup]: ../#リソースをクリーンアップする
[azure-free]: https://azure.microsoft.com/pricing/purchase-options/azure-account
[azure-students]: https://azure.microsoft.com/free/students
[foundry-skill]: https://github.com/microsoft/azure-skills/blob/main/skills/microsoft-foundry/SKILL.md
