---
title: "演習 5: GitHub Copilot の作業を改善する"
authors:
  - geektrainer
lastUpdated: 2026-06-30
---

| [← 前のレッスン: エージェントの管理][previous-lesson] |
|:--|

## 作業をレビューする

このワークショップでは、GitHub Copilot にユーザー体験の改善と機能追加を依頼しました。コードにドキュメントを追加し、関連ゲーム機能を実装し、ハイコントラストとライトモードの切り替えを含むアクセシビリティ機能を作成しました。変更を確認し、必要に応じて Copilot にフィードバックを伝え、改善します。

### シナリオ

生成 AI を利用しても、ソフトウェア設計や DevOps の基本は変わりません。生成コードをレビューし、通常の DevOps プロセスに沿って作業します。チームメンバーがレビューを始める前に、Copilot が作成したドキュメント、関連ゲーム機能、アクセシビリティ機能のプルリクエストを確認します。

## GitHub Copilot cloud agent のセキュリティ

Copilot cloud agent は非同期かつ監督なしでタスクを実行するため、安全性を保つための制約があります。

- Copilot はリポジトリへの読み取りアクセスを持ち、コードを変更するために使うブランチに限って書き込みアクセスを持ちます。
- cloud agent は GitHub Actions 上で、作業用の独立した一時環境を作成して実行されます。
- GitHub Actions ワークフローを実行するには、人による承認が必要です。
- MCP サーバーを含む[外部リソースへのアクセスは、既定では制限されています](https://docs.github.com/copilot/how-tos/copilot-on-github/customize-copilot/customize-cloud-agent/customize-the-agent-firewall)。

## 生成されたドキュメントをレビューする

まず、Copilot cloud agent が作成した最初のプルリクエスト (PR) を確認します。GitHub.com の標準的な PR 画面を使います。

> [!NOTE]
> PR に、GitHub Copilot がファイアウォールでブロックされたという警告が表示されることがあります。Copilot は MCP サーバーへの外部呼び出しなど、外部リソースへのアクセスが既定で制限されているため、これは想定された動作です。必要であれば、[Copilot cloud agent のファイアウォール][agent-firewall]を設定または無効化できます。

1. GitHub.com でリポジトリに戻ります。
2. **Pull Requests** を選択して PR の一覧を開きます。
3. **Add missing documentation** などのタイトルの PR を開きます。

> [!NOTE]
> Copilot がまだ作業中の場合、PR のタイトルに **[WIP]** が含まれます。その場合は完了まで待ちます。数分かかることがあります。

4. 準備ができたら **Files changed** タブを選び、変更を確認します。

   ![Files changed タブ。](../../../_images/shared-pr-files-changed.png)

5. 新たに追加された TSDoc コメントや、その他のドキュメントを確認します。具体的な変更内容は異なる場合があります。演習 2 で確認した指示ファイルによって追加された TSDoc コメント、TypeScript の規約、ファイルヘッダーに注目します。
6. 問題がなければ **Conversation** タブに戻り、下にスクロールします。
7. ワークフローが承認待ちになっていることを示す通知を確認します。
8. ワークフローが承認待ちの場合は、**Approve and run workflows** を選択します。

   ![Approve and run workflows ボタン。](../../../_images/shared-approve-workflows.png)

9. PR のチェック欄にワークフローが登録されます。問題がなければ、単一の Astro アプリのプロジェクトチェックが成功します。完了まで数分かかる場合があります。

## GitHub Copilot に変更を依頼する

プルリクエストで Copilot と共同作業できます。チームメンバーと同様に、PR またはコードのインラインコメントで Copilot にメンションすると、コメントを受けて別のセッションが始まり、修正が依頼されます。結果は確率的に変わるため、指定の文面はありません。次のような変更を依頼できます。

- 各コードファイルの先頭に、内容を簡潔に説明するコメントを追加する。
- TypeScript と Astro ファイルに TSDoc コメントを追加する。
- Astro アプリの構成を説明する README を作成する。

1. 上のいずれか、または追加したいドキュメントについて、**@copilot** をメンションしたコメントを投稿します。
2. **View Session** を選択して Copilot の作業を確認します。更新用の新しいセッションが始まります。
3. **Back to pull request** を選択すると PR に戻れます。

   ![Back to pull request ボタン。](../../../_images/ex7-back-to-pr.png)

4. Copilot の作業が完了すると、新しいコミットが PR に追加されます。
5. **Files changed** タブを開いて変更をレビューします。納得できるまで反復します。準備ができたら、PR をドラフトからレビュー可能に変更して `main` にマージできます。

![PR をレビュー可能な状態に変更するボタン。](../../../_images/ex7-ready-for-review.png)

## 関連ゲーム機能をレビューする

ゲーム詳細ページに関連ゲームを表示する Issue を解決するため、Copilot が作成した PR を確認します。

1. GitHub.com のリポジトリに戻ります。
2. **Pull Requests** タブを選択します。
3. **Show related games on the game details page** などのタイトルの PR を選択します。
4. **Files changed** タブで生成コードを確認します。
5. 問題がなければ **Conversation** タブに戻り、下にスクロールします。
6. ワークフローが承認待ちになっている通知を確認します。
7. 必要に応じて **Approve and run workflows** を選択します。

   ![Approve and run workflows ボタン。](../../../_images/shared-approve-workflows.png)

8. PR のチェック欄でワークフローが実行され、単一の Astro アプリのプロジェクトチェックが成功することを確認します。
9. **オプション:** Codespace でこのブランチに切り替えて、関連ゲーム機能を手動でテストできます。ターミナルを開き、Copilot が作成したブランチ名 (例: **copilot/fix-8**) に置き換えて、次のコマンドを実行します。

   ```bash
   git fetch origin
   git checkout <branch-name>
   ```

変更を依頼する場合は、PR の **Conversation** タブにコメントを追加します。表示する関連ゲームの数の変更や、指示の更新より前に割り当てたタスクに、ファイルヘッダーと TSDoc コメントを追加するよう頼むこともできます。Copilot はコメントを確認して、新しいセッションを開始します。

## アクセシビリティ機能をレビューする

最後に、アクセシビリティ用のカスタムエージェントが実装した機能を確認します。この PR には、演習 3 で依頼したハイコントラストモードと、演習 4 で追加を依頼したライトモードが含まれます。

1. GitHub.com のリポジトリに戻ります。
2. **Pull Requests** タブを選択します。
3. **Add high contrast mode to website** などのタイトルの PR を選択します。

> [!NOTE]
> Copilot がまだ作業中の場合、PR のタイトルに **[WIP]** が含まれます。その場合は完了まで待ちます。

4. **Files changed** タブを選択し、生成コードを確認します。
5. 次の点に注意して実装をレビューします。
   - モード切り替え用の UI コンポーネント
   - 利用者の設定を保持する local storage の使用
   - ハイコントラストモードとライトモードの CSS またはスタイル
   - アクセシビリティ属性 (ARIA ラベル、キーボード操作など)
   - モード切り替えを管理する JavaScript/TypeScript コード
6. 問題がなければ **Conversation** タブに戻り、下にスクロールします。
7. ワークフローが承認待ちになっている通知を確認します。
8. 必要に応じて **Approve and run workflows** を選択します。

   ![Approve and run workflows ボタン。](../../../_images/shared-approve-workflows.png)

9. PR のチェック欄でワークフローが実行され、単一の Astro アプリのプロジェクトチェックが成功することを確認します。
10. **オプション:** Codespace で Copilot が作成したブランチに切り替えて、アクセシビリティ機能を手動でテストできます。

   ```bash
   git fetch origin
   git checkout <branch-name>
   ```

   アプリを起動し、ハイコントラストとライトモードの切り替えをブラウザーで試します。ページを再読み込みしても設定が保持されることを確認してください。

アクセシビリティエージェントは、アクセシビリティのベストプラクティスに沿うよう Copilot をガイドしました。改善点があれば、ほかの PR と同様にコメントで **@copilot** に更新を依頼できます。

## オプションの演習 — 委任を続ける

cloud agent は、実際のバックログ作業を任せて自分が別の作業に取り組めるときに役立ちます。リポジトリに Issue を追加し、Copilot に割り当ててみてください。

- ゲーム詳細ページに支援者向けの関心フォームを作成する。
- ゲーム一覧ページにページネーションを実装する。
- データアクセスヘルパーに入力検証とエラー処理を追加する。

## まとめ

Cloud agent ワークショップを完了しました。演習を通じて、次のことを行いました。

- このリポジトリに含まれるカスタム指示を確認し、cloud agent の出力への影響を確認しました。
- Issue を Copilot cloud agent に割り当て、環境の準備、計画、非同期の実行を確認しました。
- アクセシビリティ向けのカスタムエージェントを作成して使い、ハイコントラストとライトモードの切り替えを追加しました。
- Copilot agents ページを Mission control として使い、進行中のアクセシビリティセッションを監視して方向付けました。
- cloud agent のプルリクエストをレビューして反復し、**@copilot** に修正を依頼して、ワークフローを承認しました。

## レビューと次のステップ

Cloud agent ワークショップは完了です。ほかのワークショップでは、ここで学んだ内容を別の環境で応用できます。

- 🖥️ **[VS Code ワークショップ](../../vscode/)** — IDE から Copilot Chat の agent mode と MCP 統合を試します。
- 💻 **[CLI ワークショップ](../../cli/)** — Plan と Autopilot、エージェントスキル、QA カスタムエージェント、Playwright MCP、Agent Merge、オプションの `/delegate` による cloud agent への連携を使い、ターミナルからレビュー済みの変更を2つ作成します。

自分のリポジトリでは、次の作業を試してみてください。

- リファクタリングやテストカバレッジの Issue を cloud agent に割り当てます。
- 別の分野を担当するカスタムエージェントを作成します。
- 別の技術スタック向けに `copilot-setup-steps.yml` を設定します。

## リソース

- [GitHub Copilot][github-copilot]
- [Copilot agents について][copilot-agents]
- [GitHub Issue を Copilot に割り当てる][assign-issue]
- [Copilot cloud agent のセットアップワークフローに関するベストプラクティス][cloud-agent-best-practices]
- [Copilot cloud agent のファイアウォールを設定する][agent-firewall]

---

| [← 前のレッスン: エージェントの管理][previous-lesson] |
|:--|

[github-copilot]: https://github.com/features/copilot
[cloud-agent-overview]: https://docs.github.com/copilot/concepts/agents/cloud-agent/about-cloud-agent
[assign-issue]: https://docs.github.com/copilot/how-tos/use-copilot-agents/cloud-agent/start-copilot-sessions
[setup-workflow]: https://docs.github.com/copilot/how-tos/copilot-on-github/customize-copilot/customize-cloud-agent/customize-the-agent-environment
[copilot-agents]: https://docs.github.com/copilot/concepts/agents/cloud-agent/about-cloud-agent
[cloud-agent-best-practices]: https://docs.github.com/copilot/how-tos/copilot-on-github/customize-copilot/customize-cloud-agent/customize-the-agent-environment
[agent-firewall]: https://docs.github.com/copilot/how-tos/copilot-on-github/customize-copilot/customize-cloud-agent/customize-the-agent-firewall
[previous-lesson]: ../4-managing-agents/
