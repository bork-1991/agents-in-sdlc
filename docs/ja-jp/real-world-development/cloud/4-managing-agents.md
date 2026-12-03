---
title: "演習 4 - エージェントの監視と管理"
authors:
  - geektrainer
lastUpdated: 2026-06-30
---

前の2つの演習では、ユーザー エクスペリエンスの改善や機能の追加を目的とする3つのタスクを Copilot cloud agent に依頼しました。cloud agent は非同期かつ自律的に動作しますが、これらのタスクを監視することも重要です。

cloud agent に割り当てたタスクは、さまざまなツールで管理できます。たとえば、GitHub.com の[エージェント ページ][agents-page]を使うと、オープンなプルリクエスト (PR) があるすべてのエージェント タスクを確認できます。実行された操作を調べたり、進行中のセッションに追加の指示を送ったりできます。

このレッスンでは、次のことを行います。

- cloud agent のタスクを監視するために、エージェント ページを確認します。
- 進行中のセッションに追加の機能を依頼します。

## シナリオ

チームはハイコントラスト モードの作成をエージェントに割り当てた後、ライト モードも追加するよい機会だと気付きました。サイトのスタイル更新と切り替え機能の作業がすでに進んでいるため、ライト モードも含めるのが自然です。エージェントに追加で作業を依頼し、ハイコントラストに加えてライト モードも実装してもらいます。

## Copilot cloud agent のタスクを確認する

Copilot cloud agent に割り当てたすべてのタスクの現在の状況を確認します。

1. [Copilot agents ページ](https://github.com/copilot/agents)を開きます。
2. メイン ペインと左側のペインでタスクの一覧を確認します。次のような、Copilot に割り当てたタスクが表示されます。
   - コードのドキュメントを更新する。
   - ゲームを変更する API を生成する。
   - Web サイトにハイコントラスト モードを追加する。
3. 実行中のタスクを1つ選択し、Copilot が実行したタスクを確認します。たとえば、次のような内容があります。
   - リポジトリからコードをチェックアウトする。
   - Copilot が作業する環境を作成する。
   - MCP サーバーを設定する。
   - 割り当てられたタスクを完了するための各手順を実行する。

> [!NOTE]
> 表示される手順は、Copilot の作業状況や進め方によって異なります。

4. 右側に表示されるプルリクエスト (PR) ペインも確認します。PR と変更されたファイルが表示され、さらに状況を監視できます。

## Cloud agent に作業を追加で依頼する

実行中のタスクを確認できました。次は、エージェントがハイコントラスト モードを作成している間に、ライト モードのトグルも追加してもらいます。

1. ハイコントラスト モードの追加に関連するセッションを選択します。セッション名は、Copilot が付けた名前や作業の状況によって異なります。

    ![ミッション コントロールのアクセシビリティ セッション](../../../_images/ex6-accessibility-session.png)

2. セットアップが完了して作業が始まったことを示すメッセージが表示されるまで、数分間セッションを確認します。
3. **Steer active session while Copilot is working** ダイアログに次のプロンプトを入力します。

    ```plaintext
    While we are working on a high contrast mode, let's also add a light mode. There should be a switch for this mode as well where users can select their desired display mode.
    ```

    ![Copilot の作業中にアクティブなセッションを案内するダイアログが強調表示された、エージェント ページのタスク画面](../../../_images/ex6-steer-cloud-agent-task.png)

4. <kbd>Enter</kbd> を押してプロンプトを送信します。
5. Copilot がプロンプトを受け付け、作業に取り込むことを確認します。

## Copilot に作業を続けてもらう

Copilot は更新されたタスクに取りかかります。プロンプトを送信した時点で実行していた手順が終わると、追加の依頼をワークフローに組み込みます。

この作業にも数分かかります。その間に休憩して、ここまでに学んだことを振り返りましょう。

## まとめと次のステップ

このレッスンでは、GitHub Copilot cloud agent のタスクを監視して案内するための中心的な場所である Copilot agents ページを確認しました。ミッション コントロールでは、進行中と完了済みのすべてのタスクを追跡し、作業をレビューし、進行中のタスクの範囲を変更したり、追加の指示を送ったりできます。

次の概念を確認しました。

- cloud agent のタスクを監視するために、ミッション コントロールとエージェント ページを確認しました。
- 進行中のセッションに、追加の機能を依頼しました。

Copilot がアクセシビリティ機能を作成している間に、次は [Copilot が作成したプルリクエストを改善します][next-lesson]。

## リソース

- [Copilot agents ページ][agents-page]
- [カスタムエージェントについて][custom-agents]

---

| [← 前のレッスン: カスタムエージェント][previous-lesson] | [次のレッスン: Copilot の作業を改善する →][next-lesson] |
|:--|--:|

[previous-lesson]: ../3-custom-agents/
[next-lesson]: ../5-iterating/
[agents-page]: https://github.blog/changelog/2025-07-03-agents-page-for-copilot-coding-agent-in-public-preview
[custom-agents]: https://docs.github.com/copilot/concepts/agents/cloud-agent/about-custom-agents
