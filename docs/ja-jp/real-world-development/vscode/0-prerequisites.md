---
title: "演習 0: 前提条件"
authors:
  - geektrainer
lastUpdated: 2026-06-30
---

VS Code の演習を始める前に、Tailspin Toys リポジトリの自分用コピーを作成し、作業用の [Codespace][codespaces] を起動します。エディターで GitHub Copilot Chat が使えることも確認します。

## 演習用リポジトリを設定する

1. 新しいブラウザーウィンドウで [Tailspin Toys テンプレート][tailspin-template]を開きます。
2. **Use this template** ボタンを選択し、**Create a new repository** を選択します。

    ![Use this template ボタン。](../../../_images/ex0-use-template.png)

3. GitHub または Microsoft が主催するイベントで参加している場合は、メンターの案内に従います。それ以外の場合は、GitHub Copilot を利用できる組織にリポジトリを作成します。

    ![テンプレートを使ったリポジトリの設定画面。](../../../_images/ex0-repository-settings.png)

4. 作成したリポジトリのパス (**organization-or-user-name/repository-name**) を控えてください。この演習で後ほど参照します。

## Codespace を作成する

[GitHub Codespaces][codespaces] は、ブラウザー上で直接コードを書き、実行し、デバッグできるクラウド開発環境です。

1. 作成したリポジトリに移動します。
2. 緑色の **Code** ボタンを選択します。

    ![Code ボタン。](../../../_images/ex0-code-button.png)

3. **Codespaces** タブを選択し、**+** ボタンを選択して Codespace を作成します。

    ![新しい Codespace を作成する画面。](../../../_images/ex0-create-codespace.png)

作成には数分かかります。完了するまで、GitHub Copilot の機能を確認しておきましょう。

> [!CAUTION]
> 後の演習でこの Codespace に戻ります。今はブラウザーのタブを閉じずに残してください。

> [!NOTE]
> このワークショップは Codespace またはローカルの [dev container][dev-containers] で実行できます。ローカルで作業する場合は、クローンしたリポジトリを VS Code で開き、表示されたら **Reopen in Container** を選択します。

[codespaces]: https://github.com/features/codespaces
[dev-containers]: https://code.visualstudio.com/docs/devcontainers/containers

## GitHub Copilot Chat と agent mode を使う

GitHub Copilot Chat agent mode を使うには、IDE に GitHub Copilot Chat 拡張機能が必要です。Codespace では通常、すでにインストールされています。

> [!TIP]
> 拡張機能がない場合は、[Visual Studio Code Marketplace からインストール][copilot-chat-extension]できます。または、Visual Studio Code の Extensions ビューで **GitHub Copilot Chat** を検索し、**Install** を選択します。

拡張機能のインストール後、GitHub アカウントでの認証が必要になる場合があります。

1. Codespace に戻ります。
2. エディターの右側に Copilot Chat が表示されていない場合は、Codespace の上部にある **Copilot Chat** アイコンを選択します。
3. Copilot Chat に `Hello world` などのメッセージを入力し、Enter を押します。
4. 未認証の場合は、GitHub アカウントへのサインインが求められます。表示される手順に従って認証します。

    ![Copilot Chat の認証プロンプトの例。](../../../_images/ex1-copilot-authentication.png)

5. 認証すると、Copilot Chat が表示されます。

## まとめ

演習用リポジトリを作成し、コード作成に使う Codespace を準備しました。

## 次のステップ

Copilot を使い始めましょう。[演習 1 - カスタム指示][next-lesson]に進み、Copilot にプロジェクトの規約を伝えます。

## リソース

- [GitHub Codespaces の概要][codespaces]
- [テンプレートからリポジトリを作成する][template-repository]
- [Codespaces を始める][codespaces-quickstart]

[tailspin-template]: https://github.com/github-samples/tailspin-toys
[template-repository]: https://docs.github.com/repositories/creating-and-managing-repositories/creating-a-template-repository
[codespaces-quickstart]: https://docs.github.com/codespaces/getting-started/quickstart
[copilot-chat-extension]: https://marketplace.visualstudio.com/items?itemName=GitHub.copilot-chat
[next-lesson]: ../1-custom-instructions/
