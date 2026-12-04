---
title: "演習 4 - エージェントを監視して管理する"
authors:
  - geektrainer
lastUpdated: 2026-06-30
---

これまでの演習では、Copilot cloud agent にユーザー体験の改善と機能追加を目的とする3つのタスクを依頼しました。cloud agent は非同期かつ自律的に作業しますが、タスクを監視することも重要です。

GitHub.com の[agents ページ][agents-page]など、cloud agent に割り当てたタスクを管理するツールがあります。ここでは、オープンなプルリクエスト (PR) があるエージェントタスクを一覧表示し、実行した操作を確認したり、進行中のセッションに追加のガイダンスを伝えたりできます。

このレッスンでは、次のことを行います。

- agents ページで cloud agent のタスクを監視します。
- 進行中のセッションに追加機能を依頼します。

## シナリオ

ハイコントラストモードの作業を依頼した後、チームはライトモードも追加することにしました。サイトのスタイル更新と切り替え機能を実装中のため、ライトモードも作業に含めるのが合理的です。エージェントに作業の方向を伝え、ハイコントラストに加えてライトモードも追加するよう依頼します。

## Copilot cloud agent のタスクを確認する

Copilot cloud agent に割り当てたタスクの現在の状態を確認します。

1. [Copilot agents ページ](https://github.com/copilot/agents)に移動します。
2. メインペインと左ペインのタスクリストを確認します。次のようなタスクが表示されます。
   - コードベースのドキュメントを更新する
   - ゲーム変更用の API を生成する
   - Web サイトにハイコントラストモードを追加する
3. 実行中のタスクを選択し、Copilot が行った操作を確認します。次のような作業が表示されます。
   - リポジトリからコードをチェックアウトする
   - 作業環境を準備する
   - MCP サーバーを設定する
   - タスクを完了するための操作を実行する

> [!NOTE]
> 表示される手順は、作業の状態やエージェントが選択したアプローチによって異なります。

4. 右側に表示されるプルリクエスト (PR) ペインも確認します。PR と変更されたファイルを監視できます。

## cloud agent に追加の指示を伝える

進行中のタスクを確認したら、ハイコントラストモードを作成中の Copilot にライトモードの切り替えも追加するよう依頼します。

1. ハイコントラストモードのセッションを選択します。正確なタイトルは Copilot が付けた名前や作業の状態によって異なります。

    ![Mission control にあるアクセシビリティのセッション。](../../../_images/ex6-accessibility-session.png)

2. セットアップが終わり、作業が始まったことを示すメッセージが表示されるまで、数分間セッションを確認します。
3. **Steer active session while Copilot is working** ダイアログで、次のプロンプトを追加します。

    ```plaintext
    While we are working on a high contrast mode, let's also add a light mode. There should be a switch for this mode as well where users can select their desired display mode.
    ```

    ![agents ページの Copilot タスクで、作業中のセッションに指示するダイアログが強調表示されています。](../../../_images/ex6-steer-cloud-agent-task.png)

4. <kbd>Enter</kbd> を押してプロンプトを送信します。
5. Copilot が依頼を認識し、作業に含めることを確認します。

## Copilot に作業を任せる

Copilot は更新されたタスクに取り組みます。メッセージを送信した時点で作業していた手順が終わると、新しい依頼を作業に取り込みます。

完了まで数分かかります。その間に、ここまでに学んだことを振り返りましょう。

## まとめと次のステップ

このレッスンでは、GitHub Copilot cloud agent のタスクを監視し、案内する中心的な場所である Copilot agents ページを学びました。ここで、進行中と完了済みのタスクを追跡し、実行内容を確認し、範囲の変更やガイダンスの追加を依頼できます。

次の内容を確認しました。

- Mission control と agents ページで cloud agent のタスクを監視する
- 進行中のセッションに新機能を依頼する

Copilot がアクセシビリティ機能を実装している間に、[Copilot が作成したプルリクエストを改善します][next-lesson]。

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
