---
title: "演習 2 - GitHub Copilot cloud agent"
authors:
  - geektrainer
lastUpdated: 2026-06-30
---

| [← 前のレッスン: カスタム指示][previous-lesson] |
|:--|

技術的負債に悩む組織は少なくありません。未解決のセキュリティ問題、更新が必要なレガシーコード、実装する時間がなくバックログに残った機能要望などがあります。GitHub Copilot cloud agent は、コードの更新や機能追加などを自律的に実行します。作業が終わると、人がレビューできるドラフトのプルリクエスト (PR) を作成します。面倒な作業を任せ、開発者はより大きな課題に集中できます。

Copilot cloud agent を使って、次のことを学びます。

- コード生成環境をカスタマイズする方法
- 操作を安全に行う方法
- 範囲を明確に定めた Issue の重要性
- Issue を Copilot に割り当てる方法

## シナリオ

Tailspin Toys は、最初のサイトを作成した開発者がドキュメントを十分に作成しなかったため、技術的負債を抱えています。最初の作業として、アプリケーションのエクスポート関数に TSDoc コメントを追加します。

また、デザインチームはゲームを見つけやすくしたいと考えています。各ゲームの詳細ページに同じカテゴリーの関連ゲームを表示し、利用者がほかのゲームを見続けられるようにします。洗練された実装ではなく、ユーザー体験の受け入れテストに使える状態を目指します。現在は後回しになっていますが、優先度の高い Issue もあります。

どちらも優先順位が下がりやすいタスクです。Copilot cloud agent に非同期で任せると、自分は別の作業を進め、後から結果をレビューできます。

## GitHub Copilot cloud agent について

[GitHub Copilot cloud agent](https://docs.github.com/copilot/concepts/agents/cloud-agent/about-cloud-agent#overview-of-copilot-cloud-agent-formerly-copilot-coding-agent) は、人の開発者と同様にバックグラウンドで作業できます。[GitHub Issue を Copilot に割り当てる](https://docs.github.com/copilot/how-tos/use-copilot-agents/cloud-agent/start-copilot-sessions)方法などがあります。割り当てると Copilot は進行状況を追跡するドラフト PR を作成し、環境を準備してタスクに取り組みます。作業中も完了後もセッションを確認できます。提案された解決策のレビュー準備ができると、プルリクエストで通知されます。

## 範囲を明確に定めた指示の重要性

GitHub Copilot に魔法はありません。考える工程を省けるわけではありません。一見簡単な操作にも複雑な面があるため、[Copilot cloud agent に依頼するタスクの範囲を慎重に定めてください][cloud-agent-best-practices]。AI ペアプログラマーとして扱い、段階的に作業し、学び、試し、必要に応じて調整します。生成 AI を加えても、ソフトウェア開発の基本は変わりません。

## このリポジトリのカスタム指示

前の演習では、カスタム指示と Copilot への影響を確認しました。まだ `.github/copilot-instructions.md` を見ていない場合は、cloud agent に作業を割り当てる前に、リポジトリに含まれる指示ファイルを読み取り専用で確認してください。

- `.github/copilot-instructions.md`: **Code standards** セクション、特に TypeScript の規約と TSDoc コメントに関する指示を確認します。
- `.github/instructions/unit-tests.instructions.md`: `applyTo` frontmatter が `**/*.test.ts` に指示を適用することを確認します。

次のセクションで `Code lacks documentation` Issue を割り当てると、cloud agent が作成する PR に TSDoc コメント、TypeScript の規約、ファイルヘッダーが反映されます。後の演習で PR をレビューするときに確認します。

## Copilot cloud agent の開発環境を設定する

コードの作成には、環境の準備とセットアップスクリプトが必要です。Copilot にタスクを割り当てる場合も、ソフトウェアエンジニアと同じように準備します。

cloud agent は作業環境として [GitHub Actions][github-actions] を使います。`.github/workflows/copilot-setup-steps.yml` に[セットアップワークフロー][setup-workflow]を作成し、作業開始前に実行することで、開発ツールと依存関係を利用できるようにします。この演習用には、Node.js、プロジェクトの依存関係、エンドツーエンドテスト用ブラウザー、単一 Astro アプリ用にマイグレーションとシードを適用した SQLite データベースを利用できるよう、あらかじめ設定されています。

```yaml
name: "Copilot Setup Steps"

# リポジトリの "Actions" タブからセットアップ手順をテストできます
on: workflow_dispatch

env:
  ASTRO_TELEMETRY_DISABLED: "1"

jobs:
  copilot-setup-steps:
    runs-on: ubuntu-latest
    # *手順*に必要な最小限の権限を設定します。Copilot は操作用の独自トークンを受け取ります。
    permissions:
      # 依存関係のインストールなど、セットアップ手順でリポジトリをクローンする場合は `contents: read` 権限が必要です。ここでクローンしない場合は、手順の完了後に Copilot が自動的にクローンします。
      contents: read
    steps:
      - name: Checkout code
        uses: actions/checkout@v5

      # フロントエンド / アプリのセットアップ - Node.js (現在、アプリ全体は Astro + Drizzle/libSQL で構成されています)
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

      # ビルドとテストでデータを利用できるよう、ローカル SQLite データベースをマイグレーションしてシードします。
      - name: Set up the database
        run: npm run db:setup
```

このファイルは一般的な GitHub ワークフローに似ていますが、次の点に注目してください。

- `copilot-setup-steps` というジョブを1つ含みます。Copilot が PR に取りかかる前に GitHub Actions で実行されます。
- `workflow_dispatch` トリガーがあるため、リポジトリの **Actions** タブから手動で実行できます。Copilot が実行するまで待たずに、ワークフローが成功するか確認できます。

## ドキュメントを追加する

ドキュメントの重要性は広く知られていますが、情報が古かったり不足していたりするプロジェクトは多くあります。生産性を下げ、コードベースの保守や新しい開発者の参加を難しくする技術的負債です。Copilot cloud agent はドキュメントの作成にも役立ちます。まず、必要なドキュメントを作る Issue を割り当てます。後の演習で結果を確認します。

1. 新しいブラウザータブで github.com のリポジトリを開きます。
2. **Issues** タブを選択します。
3. **New issue**、次に **Blank issue** を選択します。
4. **Title** に `Code lacks documentation` と入力します。
5. **Description** に次を入力します。

   ```plaintext
   Our organization has a requirement that functions and methods include TSDoc doc comments where helpful. Unfortunately, recent updates haven't followed this standard. We need to update the existing code to ensure doc comments are included where they clarify behavior.
   ```

6. **Create** を選択して Issue を作成します。
7. 右側の **Assign to Copilot** を選択し、次に **Assign** を選択します。

   ![Copilot を Issue に割り当てる画面。](../../../_images/shared-assign-copilot.png)

8. **Pull Requests** タブで、`[WIP]: Code lacks documentation` のようなタイトルの PR を開きます。表示されない場合は、少し待ってからブラウザーを更新します。
9. 数分後、Copilot が PR に To-do リストを作成します。

> [!NOTE]
> To-do リストが表示されるまで数分かかることがあります。Copilot はワークフローを実行して環境を準備し、プロジェクトを分析して、問題に取り組む方法を判断しています。

10. 実行予定のタスクを確認します。
11. PR のタイムラインを下にスクロールし、Copilot が Issue の作業を開始したことを示す更新を確認します。
12. **View session** を選択します。

   ![Copilot のセッション画面。](../../../_images/ex4-view-session.png)

> [!CAUTION]
> 更新された状態が表示されない場合は、ウィンドウを更新してください。

13. ライブセッションをスクロールして Copilot の作業を確認します。コードを調べて状態を把握し、計画を考えて、コードを作成する様子が表示されます。

この作業には数分かかることがあります。cloud agent の利点は、非同期でタスクを実行する間に、別の作業に取り組めることです。もう1つのタスクを cloud agent に割り当ててから、アプリの機能追加に取り組みます。

## ゲーム詳細ページに関連ゲームを追加する

cloud agent に作業を分けて任せると、自分がほかのタスクに集中できます。デザインチーム向けの関連ゲーム機能も Copilot cloud agent に依頼します。

1. GitHub.com のリポジトリに戻り、**Issues** タブを選択します。
2. **New issue**、次に空のテンプレートを使う **Blank issue** を選択します。
3. **Title** に `Show related games on the game details page` と入力します。
4. **Description** に次の内容を入力します。

   ```markdown
   We want to help people discover more games by showing related games on each game's details page. The design team wants to explore the UX and do some acceptance testing. Our requirements are:

   - Add a data-access helper in `src/lib/` that returns other games in the same category as a given game, excluding that game
   - Show a "Related games" section on the game details page that uses the helper
   - Handle the case where a game has no related games
   - There should be unit tests created for the new helper
   - Before creating the PR, ensure all tests pass
   ```

5. **Create** を選択して Issue を作成します。
6. 右側の **Assign to Copilot** を選択し、次に **Assign** を選択します。

   ![Copilot を Issue に割り当てる画面。](../../../_images/shared-assign-copilot.png)

Issue の最初のコメントに 👀 が表示され、Copilot が作業を開始したことを示します。

![Copilot が Issue の作業中であることを示す目の絵文字。](../../../_images/ex4-issue-eyes-emoji.png)

Copilot が2つ目の依頼に取り組んでいる間、完了を待つ必要はありません。作業が終わったら確認できます。ここでは、カスタムエージェントの作成と使用を続けます。

## まとめと次のステップ

[GitHub Copilot cloud agent][copilot-agents] を使うと、Issue を Copilot に割り当て、非同期で作業を依頼できます。技術的負債の解消、新機能の作成、別のフレームワークへのコード移行などに使えます。

この演習では、次のことを行いました。

- コード生成環境をカスタマイズしました。
- 操作を安全に行う方法を確認しました。
- 範囲を明確に定めた Issue の重要性を確認しました。
- Issue を Copilot に割り当てました。

cloud agent が作業する間に、カスタムエージェントの作成と使用に進みます。[Copilot cloud agent は MCP サーバーも利用でき][cloud-agent-mcp]、前のモジュールで確認したカスタム指示も使えます。

## リソース

- [Copilot cloud agent について][copilot-agents]
- [GitHub Issue を Copilot に割り当てる][assign-issue]
- [Copilot cloud agent のセットアップワークフローに関するベストプラクティス][cloud-agent-best-practices]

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
