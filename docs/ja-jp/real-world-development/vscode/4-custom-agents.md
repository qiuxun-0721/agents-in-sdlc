---
title: "演習 4 - カスタムエージェント"
authors:
  - geektrainer
lastUpdated: 2026-06-30
---

## カスタムエージェントとは

GitHub Copilot の[カスタムエージェント][custom-agents-concept]を使うと、開発ワークフローにおける特定のタスクや分野に合わせて、専門的な AI アシスタントを作成できます。リポジトリの `.github/agents` フォルダーに Markdown ファイルを置き、指示、ベストプラクティス、コーディングパターン、専門知識を指定します。たとえば、[WCAG][wcag] に沿うアクセシビリティエージェント、安全なコーディングのセキュリティエージェント、一貫したテストパターンを守るテストエージェントを作成できます。

カスタムエージェントは、プロジェクト内の `.github/agents`、または `~/.copilot/agents` にある Markdown ファイルで定義します。各ファイルには `name` と `description` を含む YAML frontmatter と、エージェントの動作や指示を記述する Markdown プロンプトが必要です。

### カスタムエージェントとエージェントスキルの違い

カスタムエージェントと[エージェントスキル][agent-skills-concept]はどちらも、AI に作業の方法を伝える Markdown ファイルです。簡潔に言うと、**カスタムエージェントは作業者、スキルはツール**です。カスタムエージェントには独自のコンテキストウィンドウがあり、スキルやほかのエージェントを調整できます。この演習ではアクセシビリティエージェントがサイトを確認して更新し、必要に応じてテストを実行するスキルなどを呼び出します。

> [!NOTE]
> カスタムエージェントの作成方法に唯一の正解はありません。自分の環境やシナリオに合わせて試し、改善してください。

[custom-agents-concept]: https://docs.github.com/copilot/concepts/agents/cloud-agent/about-custom-agents
[agent-skills-concept]: https://docs.github.com/copilot/concepts/agents/about-agent-skills
[wcag]: https://www.w3.org/WAI/standards-guidelines/wcag/

## シナリオ

Tailspin Toys は、視覚能力や好みにかかわらず、すべての利用者がクラウドファンディングプラットフォームを使えるように取り組んでいます。現在のダークテーマは文字と背景のコントラストが不十分で読みにくいというフィードバックを受け、デザインチームは切り替え可能なハイコントラストモードを依頼しました。アクセシビリティエージェントを使って機能を実装します。

この演習では、既存のアクセシビリティエージェントを確認し、Copilot Chat で使ってハイコントラストモードを実装します。

## アクセシビリティエージェントを確認する

Codespace に戻り、アクセシビリティ作業用に `main` からブランチを作成します。演習 3 の絞り込み PR とは分けて管理します。

```bash
git checkout main
git pull
git checkout -b accessibility-vscode
```

1. `.github/agents/accessibility.md` を開きます。
2. `name` と `description` フィールドを含む YAML frontmatter を確認します。

> [!CAUTION]
> カスタムエージェントには `name` と `description` を含む frontmatter が必要です。

3. 続くセクションを読み、アクセシブルな Web サイトのコード生成に関する責任、アクセシビリティのベストプラクティス、HTML/CSS/JavaScript のコード例、よくある問題を確認します。

## Copilot Chat でカスタムエージェントを使う

VS Code では、`.github/agents` に定義したカスタムエージェントが Copilot Chat ビュー下部のエージェント一覧に表示されます。エージェントを選択すると、その指示とツールに沿ったチャットセッションになります。

> [!TIP]
> **Copilot Chat を開く**
>
> 次の手順を始める前に Codespace に戻り、Copilot Chat パネルを開いて **New Chat** を選択します。モードとモデルの選択は演習によって異なります。必要な場合は手順で説明します。

1. Chat ビューのエージェント一覧で、まだ選ばれていなければ **Agent** を選択します。

   ![Chat ビューのエージェント選択メニュー。](../../../_images/shared-chat-mode-selector.png)

2. Chat ビュー下部にあるエージェント一覧 (既定では **default**) を開きます。
3. 利用可能なエージェントから **Accessibility agent** を選択します。
4. 次のプロンプトを送信します。

   ```plaintext
   Add a high-contrast mode to the site. There should be a toggle for high contrast which the user can set, and the setting should persist across page reloads using local storage on the browser.
   ```

5. Copilot Chat がコードベースを調べ、変更を提案してプロジェクトファイルに適用します。編集はファイルパスと差分とともにチャット内に表示されます。
6. エージェントが変更した作業セットに合わせて、**Files changed** の表示が更新されます。

> [!NOTE]
> 実際のファイル変更を伴うため、完了まで数分かかることがあります。Astro コンポーネント、CSS、関連テストなどが編集されます。

次の演習では、作業中のセッションを確認して方向付けます。

## まとめと次のステップ

このレッスンでは、特定のタスクや分野に合わせた GitHub Copilot の[カスタムエージェント][custom-agents]を学びました。チームの知識や標準を再利用できるエージェントにまとめられます。

- カスタムエージェントの定義方法
- Copilot Chat の agent mode でカスタムエージェントを使う方法

次は[エージェントの作業を監視して方向付け][next-lesson]、変更を確認しながら、同じセッションにライトモードの切り替えを追加します。

## リソース

- [カスタムエージェントについて][custom-agents]
- [IDE でカスタムエージェントを作成する][creating-custom-agents-ide]
- [VS Code のカスタムエージェント][custom-agents-vscode]
- [カスタムエージェントの設定][custom-agents-config]
- [awesome-copilot のカスタムエージェント][awesome-copilot-agents]

---

| [← 前のレッスン: Playwright MCP で機能をテストする][previous-lesson] | [次のレッスン: エージェントの監視と管理 →][next-lesson] |
|:--|--:|

[previous-lesson]: ../3-mcp/
[next-lesson]: ../5-managing-agents/
[custom-agents]: https://docs.github.com/copilot/concepts/agents/cloud-agent/about-custom-agents
[creating-custom-agents-ide]: https://docs.github.com/copilot/how-tos/use-copilot-agents/cloud-agent/create-custom-agents-in-your-ide
[custom-agents-vscode]: https://code.visualstudio.com/docs/copilot/customization/custom-agents
[custom-agents-config]: https://docs.github.com/copilot/reference/custom-agents-configuration
[awesome-copilot-agents]: https://github.com/github/awesome-copilot/tree/main/agents
