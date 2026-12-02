---
title: "レッスン 7 - Issue の計画と実装"
description: "GitHub のツールを使って Copilot Chat から Issue を作成し、新しいチャットセッションで 1 つ実装します。"
authors:
  - jamesmontemagno
lastUpdated: 2026-09-28
---

GitHub MCP を有効にすると、Copilot はチャットから直接 Issue を作成し、読むことができます。

このレッスンでは、次の内容を学習します。

- Copilot Chat から、範囲を絞った GitHub Issue を 3 つ作成する。
- 1 つの Issue 用に新しいチャットセッションを開始する。
- Issue を実装して確認する。

## Issue を作成する

次のプロンプトを送信します。

```plaintext
宇宙クイズをレビューし、焦点の絞られた機能案を 3 つ提案してください。GitHub ツールを使って、各案について明確なタイトル、ユーザー視点の説明、受け入れ条件を含む issue を個別に作成してください。まだ実装しないでください。
```

## 1 つの Issue を実装する

1. アクティビティバーの **GitHub** ビューを開き、新しい Issue を確認します。
2. Issue を 1 つ選び、Copilot Chat の **+** ボタンを選択して、その Issue 用の新しいセッションを開始します。
3. Agent モードで Issue を実装します。元のセッションは比較用に残しておきます。
4. プルリクエストを作成する前に、[レッスン 3][lesson-3] の統合ブラウザーでのスモークテストを実行します。

## まとめと次のステップ

Issue を作成し、専用のセッションで 1 つ実装しました。[レッスン 8: レビューとマージ][next-lesson]に進みます。

[lesson-3]: ../3-inspect-and-test/
[next-lesson]: ../8-review-and-merge/
