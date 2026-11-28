---
title: "レッスン 0 - 前提条件"
description: "GitHub Copilot app のレッスンに備えて、Tailspin Toys プロジェクト用に Node.js をインストールし、テンプレートからリポジトリのコピーを作成します。"
authors:
  - geektrainer
lastUpdated: 2026-10-22
---

GitHub Copilot app は Copilot と GitHub の中心的な操作場所となるデスクトップ アプリです。issue やプルリクエストにすばやくアクセスし、GitHub Copilot で開発できます。このワークショップでは、GitHub Copilot app を使ってローカルで Astro 製の Tailspin Toys アプリを更新します。始める前に Node.js をローカルにインストールし、Copilot app を準備します。

このレッスンでは、次の操作を行います。

- Tailspin Toys のテストを自分のマシンで実行できるように Node.js をインストールします。
- テンプレートから Tailspin Toys プロジェクトの自分用コピーを作成します。

## Node.js をインストールする

いくつかのレッスンでは、エージェントに機能を実装させ、Tailspin Toys のテスト スイートをローカルで実行します。そのためにプロジェクトが必要とする唯一のランタイムである **[Node.js][nodejs]** をインストールします。現在の **LTS** リリースを使ってください。

すべてのプラットフォームで簡単に使える方法は、公式インストーラーを利用することです。

1. Windows Terminal、macOS のターミナルなど、普段使っているターミナルを開きます。
2. 次のコマンドを実行し、インストール済み Node.js のバージョンを確認します。

    ```shell
    node --version
    npm --version
    ```

3. 両方のコマンドが成功し、Node.js がプロジェクトの README と `package.json` に記載された要件を満たしている場合は、次のセクションに進みます。

> [!TIP]
> Node.js が未インストールの場合、または更新が必要な場合にだけ、次の手順を実施してください。

4. [Node.js のダウンロード ページ][node-download]を開きます。
5. 使用しているオペレーティング システム向けの **LTS** ビルドをダウンロードします。
6. インストーラーを実行し、既定の設定を使います。Windows では **Add to PATH** を選択したままにします。
7. インストール後、新しいターミナルを開きます。
8. 新しいターミナルで次を実行し、インストールを確認します。

    ```bash
    node --version
    npm --version
    ```

9. インストールされた Node.js と npm のバージョンが表示されます。

> [!IMPORTANT]
> Copilot app のエージェントも `node --version` と `npm --version` を実行できる必要があります。普段使うターミナルで成功しても、アプリから使えるとは限りません。Node.js のインストールや PATH の変更後は、アプリを完全に終了して再起動してください。セッションでどちらかのコマンドが失敗する場合は、続行する前に[セッション環境のトラブルシューティング手順][session-environment]を確認します。

> [!IMPORTANT]
> E2E チェックには、各 worktree にプロジェクトの依存関係と Playwright Chromium も必要です。worktree を準備する際は Tailspin Toys リポジトリの README に従い、インストール要求を承認する前に内容を確認してください。

## ラボ用リポジトリを設定する

自分用の Tailspin Toys プロジェクトを使います。[テンプレート リポジトリ][template-repository]からコピーを作成してください。新しいリポジトリにはラボに必要なファイルがすべて含まれます。アプリのインストール時に接続します。

1. 新しいブラウザー ウィンドウで、ラボの GitHub リポジトリ `https://github.com/github-samples/tailspin-toys` に移動します。
2. ラボ リポジトリのページで **Use this template** ボタンを選択し、**Create a new repository** を選択してコピーを作成します。

    ![ドロップダウンから Create a new repository を選択した Use this template ボタン](../../../_images/app-0-use-template.png)

3. GitHub または Microsoft が主催するイベントで参加している場合は、メンターの案内に従います。それ以外の場合は、GitHub Copilot にアクセスできる組織にリポジトリを作成できます。

    ![github-samples/tailspin-toys をテンプレートに指定し、リポジトリ名を入力した新規リポジトリ作成フォーム](../../../_images/app-0-create-repository.png)

4. 作成したリポジトリのパス（**organization-or-user-name/repository-name**）を控えてください。このラボの後半で使います。

> [!NOTE]
> テンプレートからリポジトリを作成すると、GitHub issue のバックログも自動的に作成されます。ワークショップではこの issue を使うため、自分で作成する必要はありません。

ワークショップ テンプレートの新しいコピーを使ってください。リポジトリには、指示、アプリケーション コード、テスト、`quality-checks` スキル、既存の Canvas 拡張機能が含まれています。ワークショップではスキルをカスタマイズし、QA エージェントを作成します。古いコピーを使用している場合は、必要なファイルが含まれていることを講師に確認してください。

## まとめと次のステップ

準備ができました。このレッスンでは、次の操作を行いました。

- プロジェクトを自分のマシンでビルドおよびテストできるよう、Node.js をインストールしました。
- テンプレートから Tailspin Toys リポジトリの自分用コピーを作成しました。

次は[GitHub Copilot app をインストール][next-lesson]し、作成したリポジトリを接続して、ワークスペースの使い方を確認します。

## リソース

- [Node.js をダウンロードする][node-download]
- [テンプレートからリポジトリを作成する][template-repository]
- [GitHub Copilot app について][about-copilot-app]

[next-lesson]: ../1-install-copilot-app/
[nodejs]: https://nodejs.org/
[node-download]: https://nodejs.org/en/download
[template-repository]: https://docs.github.com/repositories/creating-and-managing-repositories/creating-a-template-repository
[about-copilot-app]: https://docs.github.com/copilot/concepts/agents/github-copilot-app
[session-environment]: ../3-agent-modes/#issue-からセッションを始める
