---
title: "演習 2 - GitHub Copilot cloud agent"
authors:
  - geektrainer
lastUpdated: 2026-06-30
---

| [← 前のレッスン: カスタム指示][previous-lesson] |
|:--|

技術的負債に悩んでいない組織は、ほとんどないでしょう。未解決のセキュリティ問題、更新が必要なレガシー コード、実装する時間がなくバックログに残った機能リクエストなどがあります。GitHub Copilot の cloud agent は、コードの更新や機能の追加などのタスクを自律的に実行できます。エージェントは作業を終えると、人間の開発者がレビューできるドラフト PR を作成します。面倒な作業を任せて開発プロセスを速めることで、開発者はより重要な作業に集中できます。

Copilot cloud agent を使って、次のことを確認します。

- コード生成に使う環境のカスタマイズ。
- 操作を安全に実行する方法。
- Issue の範囲を明確にする重要性。
- Issue を Copilot に割り当てる方法。

## シナリオ

Tailspin Toys には対処したい技術的負債があります。サイトの最初のバージョンを作成した委託先がドキュメントを整備しておらず、ほとんど存在しない状態です。まずは、アプリケーションのエクスポート関数すべてに TSDoc のドキュメント コメントを追加したいと考えています。

また、デザイン チームはゲームを見つけやすくしたいと考えています。各ゲームの詳細ページに、同じカテゴリーの他のタイトルなど、関連ゲームを表示し、利用者が引き続きゲームを探せるようにします。まだ完成度の高い実装は必要ありませんが、UX の受け入れテストに使える状態にしたいと考えています。現在は作業を妨げているものの、さらに優先度の高い Issue がほかにあります。

どちらも、優先度が下がりやすいタスクです。Copilot cloud agent に割り当てれば、非同期で作業を進めてもらい、開発者は他のタスクに集中できます。その後、戻って成果をレビューし、期待どおりであることを確認できます。

## GitHub Copilot cloud agent について

[GitHub Copilot cloud agent](https://docs.github.com/copilot/concepts/agents/cloud-agent/about-cloud-agent#overview-of-copilot-cloud-agent-formerly-copilot-coding-agent) は、人間の開発者と同様に、バックグラウンドでタスクを実行できます。[GitHub Issue を Copilot に割り当てる](https://docs.github.com/copilot/how-tos/use-copilot-agents/cloud-agent/start-copilot-sessions)方法などがあります。割り当てると、Copilot は進捗を追跡するドラフト プルリクエストを作成して環境を準備し、タスクに取りかかります。セッションの進行中でも完了後でも内容を確認できます。提案された解決策のレビュー準備ができると、プルリクエストで通知されます。

## 範囲を明確にした指示の重要性

GitHub Copilot に魔法はありません。考える作業を省略できるわけではありません。一見簡単そうな操作にも、細部を確認すると複雑さがあります。[Copilot cloud agent に依頼するタスクの範囲][cloud-agent-best-practices]を慎重に決めてください。AI ペアプログラマーとして扱い、段階的に作業し、学び、試し、必要に応じて調整します。生成 AI を導入しても、ソフトウェア開発の基本は変わりません。

## このリポジトリのカスタム指示

前の演習では、カスタム指示と Copilot のガイドに使う方法を紹介しました。カスタム指示の演習をすでに行っていれば、`.github/copilot-instructions.md` が機能することを確認できたはずです。まだの場合は、この機会に簡単に見てみましょう。Copilot cloud agent に作業を割り当てる前に、このリポジトリに含まれる指示ファイルを読み取り専用で確認し、後でその効果を見つけられるようにします。

リポジトリの GitHub Web UI、または起動済みの Codespace で、次のファイルを開きます。

- `.github/copilot-instructions.md`: **Code standards** セクション、特に TypeScript の規約と TSDoc のドキュメント コメントに関する要件を確認します。
- `.github/instructions/unit-tests.instructions.md`: `applyTo` フロントマターが `**/*.test.ts` ファイルに指示を適用することを確認します。

次のセクションで `Code lacks documentation` Issue を cloud agent に割り当てるときに、結果のプルリクエストで TSDoc のドキュメント コメント、TypeScript の規約、コメント ヘッダーを確認してください。これらの指示は指示ファイルから適用されます。後の演習でも、PR のレビュー時に取り上げます。

## Copilot cloud agent 用の開発環境をセットアップする

誰が作業する場合でも、コードを作成する際は通常、特定の環境や、状態を整えるためのセットアップ スクリプトが必要です。同様の方法で作業する Copilot にタスクを割り当てる場合も同じです。

Cloud agent は、作業環境として [GitHub Actions][github-actions] を使います。`.github/workflows/copilot-setup-steps.yml` に設定した[専用のセットアップ ワークフロー][setup-workflow]を作成すると、作業を始める前に実行する開発ツールや依存関係をカスタマイズできます。学習の流れを円滑に進められるよう、ワークショップ用に事前設定されています。単一の Astro アプリのために、Node.js、プロジェクトの依存関係、エンドツーエンド テスト用のブラウザー バイナリ、移行と初期データ投入が済んだ SQLite データベースを Copilot が利用できます。

```yaml
name: "Copilot Setup Steps"

# リポジトリの Actions タブからセットアップ手順をテストできます
on: workflow_dispatch

env:
  ASTRO_TELEMETRY_DISABLED: "1"

jobs:
  copilot-setup-steps:
    runs-on: ubuntu-latest
    # 必要な手順に対して、可能な限り低い権限を設定します。Copilot は操作用の独自トークンを受け取ります。
    permissions:
      # セットアップ手順の一部としてリポジトリをクローンする場合 (たとえば依存関係のインストール)、`contents: read` 権限が必要です。セットアップ手順でクローンしない場合は、手順の完了後に Copilot が自動でクローンします。
      contents: read
    steps:
      - name: Checkout code
        uses: actions/checkout@v5

      # フロントエンド / アプリのセットアップ - Node.js (アプリ全体は Astro + Drizzle/libSQL)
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

      # ローカルの SQLite データベースを移行して初期データを投入し、ビルドとテストでデータを使えるようにします。
      - name: Set up the database
        run: npm run db:setup
```

一般的な GitHub ワークフロー ファイルと似ていますが、重要な点がいくつかあります。

- `copilot-setup-steps` という単一のジョブがあります。このジョブは、Copilot がプルリクエストの作業を始める前に GitHub Actions で実行されます。
- `workflow_dispatch` トリガーが設定されています。これにより、Copilot が実行するのを待たずに、リポジトリの **Actions** タブから手動でワークフローを実行できます。ワークフローが正常に実行されるかを確認する際に便利です。

## ドキュメントを追加する

ドキュメントの重要性は広く認識されていますが、多くのプロジェクトで情報が古かったり、そもそも存在しなかったりします。この種の技術的負債は対処されないことが多く、生産性を下げ、コードベースの保守や新しい開発者の参加を難しくします。Copilot はドキュメントの作成を得意としているため、cloud agent に割り当てるのに適した Issue です。バックグラウンドで必要なドキュメントを作成してもらい、後の演習で成果をレビューします。

1. 新しいブラウザー タブで github.com のリポジトリを開きます。
2. **Issues** タブを選択します。
3. **New issue** を選択して、新しい Issue のダイアログを開きます。
4. **Blank issue** を選択して、新しい Issue を作成します。
5. **Title** に `Code lacks documentation` と入力します。
6. **Description** に次の内容を入力します。

    ```plaintext
    Our organization has a requirement that functions and methods include TSDoc doc comments where helpful. Unfortunately, recent updates haven't followed this standard. We need to update the existing code to ensure doc comments are included where they clarify behavior.
    ```

7. **Create** を選択して Issue を作成します。
8. 右側にある **Assign to Copilot** を選択し、割り当てダイアログを開きます。

  ![Copilot を Issue に割り当てる](../../../_images/shared-assign-copilot.png)

9. **Assign** を選択します。

  ![Copilot の割り当て詳細](../../../_images/ex4-assign-copilot-details.png)

10. **Pull Requests** タブを選択します。
11. 新しく作成されたプルリクエスト (PR) を開きます。タイトルは `[WIP]: Code lacks documentation` のような内容です。一覧に新しい PR が表示されない場合は、しばらく待ってからブラウザーを更新してください。
12. 数分後、Copilot が TODO リストを作成します。

> [!NOTE]
> Copilot が PR に TODO リストを作成するまで数分かかることがあります。Copilot は環境を準備し (先ほど説明したワークフローを実行)、プロジェクトを分析して、問題に取り組む最善の方法を検討しています。

13. リストと、これから実行されるタスクを確認します。
14. プルリクエストのタイムラインを下にスクロールし、Copilot が Issue の作業を始めたことを示す更新を確認します。
15. **View session** ボタンを選択します。

  ![Copilot のセッション表示](../../../_images/ex4-view-session.png)

> [!CAUTION]
> 更新されたインジケーターを表示するには、ブラウザーを更新する必要がある場合があります。

16. ライブ セッションをスクロールして、Copilot の作業内容を確認します。コードを調査して状態を把握し、計画を考えて決定し、コードを作成する様子を確認できます。

作業には数分かかります。Copilot cloud agent の主な目的の1つは、非同期でタスクを実行し、他の作業に集中できるようにすることです。この機能を活用するため、もう1つのタスクを Copilot cloud agent に割り当ててから、アプリケーションに機能を追加するコードの作成に取りかかります。

## ゲームの詳細ページに関連ゲームのセクションを追加する

GitHub Copilot cloud agent の大きな利点の1つは、作業を分けられることです。デザイン チーム向けに関連ゲームのセクションを追加する作業はそれほど時間がかからないかもしれませんが、その時間をほかの作業に使えます。Copilot cloud agent に割り当てましょう。

1. github.com のリポジトリに戻ります。
2. **Issues** タブを選択します。
3. **New issue** を選択して、新しい Issue のダイアログを開きます。
4. **Blank issue** を選択して、空のテンプレートを使います。
5. **Title** に `Show related games on the game details page` と入力します。
6. **Description** に次の内容を入力します。

    ```markdown
    We want to help people discover more games by showing related games on each game's details page. The design team wants to explore the UX and do some acceptance testing. Our requirements are:

   - Add a data-access helper in `src/lib/` that returns other games in the same category as a given game, excluding that game
   - Show a "Related games" section on the game details page that uses the helper
   - Handle the case where a game has no related games
   - There should be unit tests created for the new helper
   - Before creating the PR, ensure all tests pass
   ```

7. **Create** を選択して Issue を作成します。
8. 右側にある **Assign to Copilot** を選択し、割り当てダイアログを開きます。

  ![Copilot を Issue に割り当てる](../../../_images/shared-assign-copilot.png)

9. **Assign** を選択します。

まもなく、Issue の最初のコメントに 👀 が表示されます。Copilot が作業を始めたことを示します。

![目の絵文字で Copilot が Issue の作業中であることを示している](../../../_images/ex4-issue-eyes-emoji.png)

Copilot は2つ目の依頼に取りかかっています。Copilot cloud agent はソフトウェア エンジニアのように作業するため、常に監視する必要はありません。完了後に結果をレビューします。次は、カスタムエージェントの作成と使用を確認しましょう。

## まとめと次のステップ

このレッスンでは、[GitHub Copilot cloud agent][copilot-agents]について学びました。cloud agent に Issue を割り当て、非同期で作業させることができます。技術的負債の解消、新機能の作成、他のフレームワークへのコード移行などを Copilot に依頼できます。

次の概念を確認しました。

- コード生成に使う環境のカスタマイズ。
- 操作を安全に実行する方法。
- Issue の範囲を明確にする重要性。
- Issue を Copilot に割り当てる方法。

cloud agent がバックグラウンドで作業している間に、次はカスタムエージェントの作成と使用を確認します。[Copilot cloud agent は MCP サーバーも使用でき][cloud-agent-mcp]、前のモジュールで確認したカスタム指示も利用できます。

## リソース

- [Copilot cloud agent について][copilot-agents]
- [GitHub Issue を Copilot に割り当てる][assign-issue]
- [Copilot cloud agent のセットアップ ワークフローに関するベスト プラクティス][cloud-agent-best-practices]

| [次のレッスン: カスタムエージェント →][next-lesson] |
|--:|

[previous-lesson]: ../1-custom-instructions/
[next-lesson]: ../3-custom-agents/
[cloud-agent-mcp]: https://docs.github.com/copilot/how-tos/copilot-on-github/customize-copilot/customize-cloud-agent/extend-cloud-agent-with-mcp
[assign-issue]: https://docs.github.com/copilot/how-tos/use-copilot-agents/cloud-agent/start-copilot-sessions
[setup-workflow]: https://docs.github.com/copilot/how-tos/copilot-on-github/customize-copilot/customize-cloud-agent/customize-the-agent-environment
[copilot-agents]: https://docs.github.com/copilot/concepts/agents/cloud-agent/about-cloud-agent
[cloud-agent-best-practices]: https://docs.github.com/copilot/how-tos/copilot-on-github/customize-copilot/customize-cloud-agent/customize-the-agent-environment
[github-actions]: https://docs.github.com/actions
