---
title: "演習 1 - カスタム指示 (VS Code)"
authors:
  - geektrainer
lastUpdated: 2026-06-30
---

[← 前のレッスン: 前提条件][previous-lesson] · [次のレッスン: Agent mode →][next-lesson]

生成 AI を利用する際は、コンテキストが重要です。特定の方法でタスクを実行する必要がある場合や、Copilot が背景情報を知る必要がある場合は、コンテキストを参照できるようにします。[指示ファイル][instruction-files]を使うと、コード生成の指針を Copilot に伝えられます。

この演習では、次のことを行います。

- リポジトリのカスタム指示とパスを対象とする指示ファイルを使って、プロジェクト固有のコンテキスト、コーディングガイドライン、ドキュメント標準を Copilot に伝える方法を確認します。
- 既存の指示を使って、絞り込み機能の最初のデータ部分 (発行元ヘルパー) を作成します。
- `.github/copilot-instructions.md` にリポジトリ全体の標準を追加します。
- 同じプロンプトを再度実行し、生成コードに標準が反映されることを確認します。
- 次の演習で Copilot が最新の指示を使えるよう、指示と絞り込みの作業を `main` にコミットします。

> [!CAUTION]
> 生成コードが設定した標準から外れる場合があります。Copilot の動作は確率的です。この演習では、出力の一字一句を例と一致させるのではなく、指示の更新後に傾向がどう変わるかを確認します。

## 指示ファイル

### シナリオ

Tailspin Toys には、開発に関するガイドラインがあります。

- データレイヤーには、必ずユニットテストを用意します。
- UI はダークモードで、現代的な見た目にします。
- コードのドキュメントとして TSDoc コメントを追加します。
- 各ファイルの先頭に、ファイルの役割を説明するコメントを追加します。

指示ファイルを使い、Copilot がこれらのプラクティスに沿ってタスクを実行できるようにします。

### カスタム指示

カスタム指示でコンテキストや希望を伝えると、Copilot はコーディングスタイルや要件を理解しやすくなります。リポジトリ全体や、特定のファイル種別に適用する指示を作成できます。

- `.github/copilot-instructions.md` は、リポジトリに対する**すべての**リクエストで Copilot に渡す単一の指示ファイルです。技術スタック、開発中の内容、ベストプラクティス、全般的なガイダンスを記載します。
- `.github/instructions/*.instructions.md` は、TypeScript や Astro などの特定の言語、UI コンポーネントの作成やユニットテストなどのタスクに関する指示を記載します。

> [!NOTE]
> IDE では、指示ファイルは Copilot Chat のコード生成にのみ使われ、コード補完や次の編集候補には使われません。
>
> Copilot Chat、Copilot CLI、Copilot cloud agent は、リポジトリレベルの指示ファイルと `applyTo` frontmatter を持つ `*.instructions.md` ファイルをコード生成に使います。AGENTS.md や CLAUDE.md など、ほかの標準形式の指示ファイルにも対応しています。詳細は[カスタム指示のサポート][custom-instructions-support]を参照してください。

### 指示ファイルを管理するベストプラクティス

- `copilot-instructions.md` には、開発する内容、プロジェクト構成、全般的なコーディング標準など、プロジェクトレベルの指針を記載します。
- `*.instructions.md` には、ユニットテスト、Astro コンポーネント、データレイヤーなどのファイル種別や、特定のタスクの指示を記載します。
- 自然な言葉で、明確なガイダンスとコード例を示します。

指示ファイルの作成方法は1つではありません。実際に試し、プロジェクトに合う方法を見つけてください。

> [!TIP]
> このリポジトリには、[UI 更新][ui-instructions]や [Astro][astro-instructions]など、さまざまなタスク向けの指示があります。Copilot に指示ファイルを生成してもらうこともできます。VS Code では **Configure Chat → Generate Agent Instructions**、Copilot CLI では `/init` など、環境によって方法が異なります。テンプレートや例については、指示ファイルなどを集めた [awesome-copilot][awesome-copilot] を参照してください。

[ui-instructions]: https://github.com/github-samples/tailspin-toys/blob/main/.github/instructions/ui.instructions.md
[astro-instructions]: https://github.com/github-samples/tailspin-toys/blob/main/.github/instructions/astro.instructions.md
[awesome-copilot]: https://github.com/github/awesome-copilot
[custom-instructions-support]: https://docs.github.com/copilot/reference/custom-instructions-support

## このプロジェクトのカスタム指示を確認する

1. `.github/copilot-instructions.md` を開き、プロジェクトの説明と **Agent notes**、**Code standards**、**Scripts**、**Repository Structure** の各セクションを確認します。**Code standards** には **GitHub Actions Workflows** の指示もあります。
2. `.github/instructions` フォルダーを確認します。Astro、Drizzle データレイヤー、テストなどの指示があります。
3. `.github/instructions/unit-tests.instructions.md` を開き、`applyTo` がリポジトリのルートからの glob を指定することを確認します。たとえば `**/*.test.ts` に一致する TypeScript のテストファイルに適用されます。
4. このプロジェクトのユニットテスト作成に関する指示を確認します。
5. `.github/instructions/drizzle.instructions.md` の末尾を開き、ほかの指示ファイルや既存プロジェクトファイルへのリンクを確認します。パスは指示ファイルからの相対パスです。

> [!NOTE]
> `copilot-instructions.md` の **Code formatting requirements** セクションにプロジェクトの標準が記載されていますが、コード内のドキュメントについての指示はありません。次の手順で追加します。

## 変更用のブランチを作成する

1. 前の演習で使った Codespace に戻ります。
2. <kbd>Control</kbd>+<kbd>`</kbd> (Mac) または <kbd>Ctrl</kbd>+<kbd>`</kbd> (Windows/Linux) でターミナルを開きます。
3. ブランチを作成して切り替えます。

   ```bash
   git checkout -b custom-instructions
   ```

## 指示を更新する前に Copilot Chat を使う

> [!TIP]
> **Copilot Chat を開く**
>
> これからの手順を始める前に、Codespace に戻り、Copilot Chat パネルを開いて **New Chat** を選択し、新しい会話を始めます。モードとモデルの選択は演習によって異なります。必要な場合は各手順で説明します。

変更前の指示で Copilot にプロンプトを送り、後で同じプロンプトを再送信して違いを確認します。

1. 前の演習で開いたエディターのタブを閉じます。
2. `src/lib/publishers.ts` を開き、ヘルパーを置くファイルを Copilot に示します。
3. Chat ビューのエージェント一覧で **Agent** を選択します。

   ![Chat ビューのエージェント選択メニュー。](../../../_images/shared-chat-mode-selector.png)

4. 次のプロンプトを送信します。

   ```plaintext
   Create or update src/lib/publishers.ts with a data-access helper that returns a list of all publishers with the name and id for each. Apply the file changes.
   ```

5. Copilot はプロジェクトを調べてコードを更新します。ヘルパーとテストの両方が変更されることがあります。
6. 提案されたヘルパーが、`db` クライアントを最初の引数に取り、発行元の型付き配列を返す関数であることを確認します。これは `src/lib/*.ts` に適用される `.github/instructions/drizzle.instructions.md` のデータレイヤー規約に基づいています。
7. 生成コードに TSDoc コメントとファイルヘッダーコメントが**ない**ことを確認します。

> [!CAUTION]
> Copilot の動作は確率的なので、指示がなくてもドキュメントコメントが追加される場合があります。その場合も、指示の更新後に一貫性が高まることがこの演習の目的です。

## リポジトリ標準を追加する

`.github/copilot-instructions.md` を開きます。27行目付近の **Code formatting requirements** セクションの下に、次の Markdown を追加します。

```markdown
- Every exported function should have a TSDoc comment describing its purpose, parameters, and return value.
- Before imports or any code, add a comment block to the file that explains its purpose.
```

保存したら、指示の更新後に同じプロンプトを実行します。

> [!TIP]
> リポジトリ全体の標準は `.github/copilot-instructions.md` に、言語やファイル種別、タスクに関する指示は `*.instructions.md` に記載します。

## プロンプトを再実行して変化を確認する

1. Copilot Chat に戻り、**New Chat** を選択します。
2. `src/lib/publishers.ts` を開き、対象ファイルを指定します。
3. 先ほどと**同じプロンプト**を送信します。

   ```plaintext
   Create or update src/lib/publishers.ts with a data-access helper that returns a list of all publishers with the name and id for each. Apply the file changes.
   ```

4. 提案されたファイルの先頭に、次のようなコメントブロックがあることを確認します。

   ```typescript
   /**
    * Publisher data-access helpers for the Tailspin Toys Crowd Funding platform.
    * Provides functions to retrieve publisher information from the database.
    */
   ```

5. 関数に次のような TSDoc コメントが含まれることを確認します。

   ```typescript
   /**
    * Returns a list of all publishers with their id and name.
    *
    * @param db - The Drizzle database client.
    * @returns A promise that resolves to an array of publisher objects.
    */
   ```

新しい標準を Copilot に伝え、次の演習で使うコードに適用しました。

## 指示をコミットしてブランチをプッシュする

1. <kbd>Control</kbd>+<kbd>`</kbd> (Mac) または <kbd>Ctrl</kbd>+<kbd>`</kbd> (Windows/Linux) でターミナルを開きます。
2. `git status` を実行し、指示とヘルパーの変更を確認します。
3. 指示ファイルとヘルパーの変更をステージしてコミットします。テストなどの追加変更があれば、それらも追加します。

   ```bash
   git add .github/copilot-instructions.md src/lib/publishers.ts
   # git status にテストなどの追加変更が表示された場合は、それらのファイルも追加します。
   git commit -m "Add doc comment standards and publishers helper foundation"
   ```

4. ブランチをリポジトリにプッシュします。

   ```bash
   git push -u origin custom-instructions
   ```

## プルリクエストを作成してマージする

1. GitHub のツールを使えるように、Codespace の Copilot Chat で **Agent** を選択します。
2. <kbd>Control</kbd>+<kbd>Command</kbd>+<kbd>I</kbd> (Mac) または <kbd>Ctrl</kbd>+<kbd>Alt</kbd>+<kbd>I</kbd> (Windows/Linux) で Chat ビューを開きます。
3. 次のプロンプトで、指示ファイルを更新する Issue を探し、現在のブランチから PR を作成するよう依頼します。

   ```text
   Find the issue related to updating the instructions file. Create a new PR from the current branch, highlight that the PR closes that issue, and include that we also added the publishers helper foundation for the upcoming filtering work.
   ```

4. GitHub 操作の実行を求められたら、コマンドを確認して必要に応じて **Allow** を選択します。
5. PR が作成されたら、次のプロンプトでマージしてローカルの `main` を更新するよう依頼します。

   ```text
   Merge the PR into main. Then return to main locally, and pull the latest code so we are up to date.
   ```

6. GitHub 操作やシェルコマンドの実行を求められたら、内容を確認して必要に応じて **Allow** を選択します。

GitHub Copilot の支援で PR を作成し、マージできました。

## まとめと次のステップ

Copilot が指示ファイルからコンテキストを取得する方法を確認し、VS Code の Copilot Chat で次のことを行いました。

- 既存の指示を使ってコード生成プロンプトを送り、Copilot の出力を確認しました。
- `.github/copilot-instructions.md` にリポジトリ全体の標準を追加しました。
- 同じプロンプトを再度実行し、新しい標準が反映されることを確認しました。
- 次の演習で使えるよう、指示とヘルパーの基盤を `main` にコミットしました。

次は[agent mode][next-lesson]を使い、コードベース全体にわたる新機能を実装します。

## リソース

- [GitHub Copilot のカスタマイズに使う指示ファイル][instruction-files]
- [カスタム指示を作成するためのベストプラクティス][instructions-best-practices]
- [Copilot のカスタム指示を書くための5つのヒント][copilot-instructions-five-tips]
- [GitHub Copilot の個人用カスタム指示][personal-instructions]
- [Awesome Copilot — 指示ファイルなどのリソース集][awesome-copilot]

[previous-lesson]: ../0-prerequisites/
[next-lesson]: ../2-agent-mode/
[instruction-files]: https://code.visualstudio.com/docs/copilot/copilot-customization
[instructions-best-practices]: https://docs.github.com/enterprise-cloud@latest/copilot/using-github-copilot/coding-agent/best-practices-for-using-copilot-to-work-on-tasks#adding-custom-instructions-to-your-repository
[personal-instructions]: https://docs.github.com/copilot/customizing-copilot/adding-personal-custom-instructions-for-github-copilot
[copilot-instructions-five-tips]: https://github.blog/ai-and-ml/github-copilot/5-tips-for-writing-better-custom-instructions-for-copilot/
