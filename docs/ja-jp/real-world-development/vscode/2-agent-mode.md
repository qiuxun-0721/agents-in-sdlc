---
title: "演習 2 - Copilot agent mode で機能を追加する"
authors:
  - geektrainer
lastUpdated: 2026-06-30
---

単純な変更でも、複数のファイルを更新し、テストを実行する必要があることがよくあります。必要なファイルを見つけ、変更し、テストを実行し、不足していたファイルに気付いて再度修正するという手順を繰り返すことになります。

Copilot Agent Mode を使うと、IDE の中でより自律的に作業できます。開発者と同様に、プロジェクトを調べて関連ファイルを見つけ、複数の変更を行い、テストを実行し、見つかった問題を修正します。ここでは Agent Mode を使ってサイトに機能を追加します。

> [!NOTE]
> 名前は似ていますが、agent mode と cloud agent は異なる用途向けです。agent mode は IDE 内で動作し、すばやいフィードバックと対話を可能にします。cloud agent は Issue とプルリクエストを通じてやり取りし、チームの一員のように非同期で作業します。

この演習では、次のことを学びます。

- Copilot Agent Mode がプロジェクトを調べ、関連ファイルを見つけて、複数の変更を行う方法
- UI とデータレイヤーにわたって機能を実装する方法
- Copilot Agent Mode が生成した変更とテストを、マージ前にレビューする方法

## シナリオ

ゲーム一覧が増えてきたため、利用者がカテゴリーと発行元で絞り込めるようにします。前の演習で発行元ヘルパーを追加しました。次は Copilot Agent Mode でデータレイヤー、UI、テストを仕上げます。

## Tailspin Toys の Web サイトを実行する

変更する前に、現在の Web サイトを見て機能を確認します。Tailspin Toys は、開発者向けテーマのボードゲーム・クラウドファンディングサイトです。単一の Astro アプリで、ページはビルド時に静的 HTML として生成されます。ページの frontmatter から Drizzle ORM を使ってローカル SQLite データベースを直接参照し、独立したバックエンド API やクライアント側 UI フレームワークはありません。再利用可能なデータアクセスヘルパーは `src/lib/` に置き、操作性は標準 DOM API を使う小さな Astro `<script>` で追加します。

### Web サイトを起動する

`npm run dev` タスクで Astro 開発サーバーを起動します。

1. 前の演習の続きで Codespace に戻ります。現在のブランチが `main` であることを確認します。
2. Codespace で <kbd>Control</kbd>+<kbd>\`</kbd> (Mac) または <kbd>Ctrl</kbd>+<kbd>\`</kbd> (Windows/Linux) を押してターミナルを開きます。
3. 絞り込み用のブランチを作成します。

   ```bash
   git checkout main
   git pull
   git checkout -b filtering-vscode
   ```

4. 次のコマンドで Web サイトを起動します。

   ```bash
   npm run dev
   ```

   Astro 開発サーバーが起動すると、次のような URL が表示されます。

   ```bash
   🚀 Tailspin Toys is ready!
      Astro server: http://localhost:4321
      Press Ctrl-C to stop.
   ```

5. <kbd>Command</kbd> (Mac) または <kbd>Ctrl</kbd> (Windows/Linux) を押しながら、ターミナル内の Astro サーバーの URL `http://localhost:4321` を選択します。

> [!NOTE]
> Codespace のターミナルで localhost の URL を選択すると、`https://<your-codespace-name>-4321.app.github.dev/` に転送されます。これは Web サーバーをホストしている Codespace へのプライベートなトンネルです。

### Web サイトを確認する

Web サイトが起動したら、次の機能を確認します。

- **ホームページ:** タイトル、画像、説明を含むボードゲームの一覧を表示します。
- **ゲーム詳細ページ:** ゲームを選択すると、そのタイトル、説明、発行元、カテゴリーなどの詳細ページを表示します。

## Copilot でバックログを確認する

> [!TIP]
> **Copilot Chat を開く**
>
> Codespace に戻り、Copilot Chat パネルを開いて **New Chat** を選択し、新しい会話を始めます。モードとモデルの選択は演習によって異なります。

テンプレートからプロジェクトを作成すると、Issue のバックログも用意されています。Copilot に一覧を表示してもらいましょう。

1. Chat ビューのエージェント一覧で **Agent** を選択します。Agent は自律的に計画し、複数ファイルを更新し、ターミナルコマンドを実行してツールを呼び出します。

   ![Chat ビューのエージェント選択メニュー。](../../../_images/shared-chat-mode-selector.png)

2. 利用可能なモデル一覧から **Claude Sonnet 4.5** を選択します。

> [!CAUTION]
> ワークショップの作成者が特定のモデルを推奨するものではありません。手順の作成には Claude Sonnet 4.5 を使いました。LLM は確率的に動作するため、表示されるコード提案は異なる場合があります。これは通常の動作です。

> [!NOTE]
> Copilot が異なる MCP コマンドを使う場合がありますが、タスクは同様に実行できます。

3. 次のプロンプトを送信し、バックログについて Copilot に尋ねます。

   ```plaintext
   Please show me the backlog of items from my GitHub repository. Help me prioritize them based on those which will be most useful to the user.
   ```

4. Issue を一覧表示するコマンドの実行を許可するため、**Continue** を選択します。
5. 生成された Issue の一覧を確認します。

Copilot は利用者にとって有益だと考える順に Issue を並べます。

## 指示ファイルを確認する

コードの生成を依頼する前に、作業のコンテキストを与える指示ファイルを確認します。Web サイトに機能を追加する際の考え方を記した [UI 指示ファイル](https://github.com/github-samples/tailspin-toys/blob/main/.github/instructions/ui.instructions.md)を使います。

1. Codespace で `.github/instructions/ui.instructions.md` を開きます。
2. アーキテクチャの概要、コンポーネントの設計・テスト容易性・アクセシビリティの原則、Astro、Tailwind CSS、Drizzle の指示ファイルへのリンクを確認します。

> [!TIP]
> 指示ファイルから別の指示ファイルやプロジェクト内のファイルを参照できます。パスは指示ファイルからの相対パスです。大きな指示を再利用できる小さな単位に分け、生成コードの参考資料を指定できます。

## 絞り込み機能を実装する

絞り込み機能には、少なくとも次の変更が必要です。

- データレイヤー (`src/lib/`) に絞り込みロジックを追加または調整する
- 絞り込み動作のテストを追加または更新する
- ゲーム一覧ページに絞り込み UI を追加する

マージ前にテストが成功する必要があります。Copilot Agent Mode に依頼しましょう。

1. 現在の会話を続けるか、**New Chat** を選択して新しい会話を開始します。
2. **Add Context**、**Instructions**、**ui** の順に選択します。

   ![UI 指示ファイルを選択する画面。](../../../_images/ex3-select-instructions-file.png)

3. Chat ビューで **Agent** が選択されていることを確認します。

   ![Chat ビューのエージェント選択メニュー。](../../../_images/shared-chat-mode-selector.png)

4. **Claude Sonnet 4.5** が選択されていることを確認します。
5. バックログの関連 Issue に基づいて機能を実装するよう、次のプロンプトを送信します。

   ```plaintext
   Please update the site to include filtering by publisher and category based on the requirements from the related GitHub issue in the backlog. A publishers helper already exists from the previous exercise, so preserve and refine that work as needed while completing the remaining data-layer, UI, and tests. Ensure all tests are passing before completion. The server is already running, so you do not need to start it up.
   ```

6. Copilot がデータレイヤー、UI、テストを探索し、コードを更新してテストを実行する様子を確認します。

   ![Copilot がプロジェクトのファイルを探索する画面。](../../../_images/ex3-agent-mode-explores.png)

> [!NOTE]
> Copilot はプロジェクトの探索、変更、テストを行います。タスクが複雑な場合は数分かかります。作業中、エディターに **Keep** と **Undo** が表示されることがあります。すべての変更がそろうまで選択せずに待つことができます。

7. テストの実行を求められたら、**Continue** を選択します。

   ![Copilot Chat でテスト実行の許可を求める画面。](../../../_images/ex3-agent-mode-run-tests.png)

8. 作業中にテストが一時的に失敗しても問題ありません。Copilot はエラーを検出しなくなるまでコード生成とテストを繰り返します。
9. 生成コードに問題がないか確認します。

> [!CAUTION]
> Copilot を含む AI ツールが生成したコードは、必ずレビューしてください。

10. Web サイトを開いているブラウザーに戻り、新しい機能を試します。
11. 動作とコードを確認したら、Copilot Chat で **Keep** を選択します。

## まとめと次のステップ

GitHub Copilot Agent Mode を使って Tailspin Toys に機能を追加しました。Agent Mode は UI とデータレイヤーに機能を実装し、プロジェクトを調べて関連ファイルを見つけ、複数の変更をまとめて行います。生成した変更とテストはマージ前にレビューします。

次は[Playwright MCP サーバーで機能をテストし][next-lesson]、プルリクエストを作成します。

### 追加の演習 — ページネーションを実装する

ゲーム一覧が増えた場合に備え、Copilot にページネーションの実装を依頼します。既存の指示ファイルを活用し、利用者がページサイズを選べるようにするか固定値にするかを考え、希望する動作をプロンプトで明確に伝えます。必要に応じて Copilot に追加の変更を依頼するのが通常の作業方法です。

## リソース

- [Copilot の ask、edit、agent mode: 機能と使い分け][choose-mode]
- [VS Code の agent mode][vs-code-agent-mode]

[previous-lesson]: ../1-custom-instructions/
[next-lesson]: ../3-mcp/
[choose-mode]: https://github.blog/ai-and-ml/github-copilot/copilot-ask-edit-and-agent-modes-what-they-do-and-when-to-use-them/
[vs-code-agent-mode]: https://code.visualstudio.com/docs/copilot/chat/chat-agent-mode
