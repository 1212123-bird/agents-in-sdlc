---
title: "レッスン 1 - GitHub Copilot app をインストールする"
description: "GitHub Copilot app をインストールし、テンプレートから作成したリポジトリを接続して、ワークスペースの使い方を確認し、簡単なチャットを試します。"
authors:
  - geektrainer
lastUpdated: 2026-10-22
---

**[GitHub Copilot app][about-copilot-app]** は、エージェント型開発のためのデスクトップ アプリです。GitHub Copilot CLI を基盤として GitHub とネイティブに連携するため、リポジトリ、ブランチ、CI パイプラインをすぐに利用できます。作業をすべて自分で行うのではなく、複数のエージェントを個別の分離されたワークスペースで並行して動かし、作業を案内して繰り返し作業を自動化するワークフロー向けに設計されています。Node.js のインストールとプロジェクトの準備ができたら、アプリをインストールしてリポジトリを接続します。

このレッスンでは、次の操作を行います。

- GitHub Copilot app をインストールしてサインインします。
- GitHub リポジトリからプロジェクトをアプリに追加します。
- テンプレートに用意されたバックログなど、ワークスペースの使い方を確認します。
- 簡単なチャットを試して、アプリについて学びます。

## シナリオ

チームは増え続けるバックログに取り組むため、AI エージェントを導入しています。Copilot app を使うと、issue の選択、エージェントの実行、変更のレビュー、プルリクエストのマージなどをひとつの場所で行えます。このレッスンではアプリをインストールして接続し、プロジェクトについての会話を始める方法を学びます。

> [!NOTE]
> 対象の Copilot プランが必要です。Copilot Free、Copilot Student、または有料プラン (Pro、Pro+、Business、Enterprise) を利用できます。Copilot Business または Copilot Enterprise では、管理者が **GitHub Copilot app** ポリシーを有効にしておく必要があります。

## GitHub Copilot app をインストールして構成する

GitHub Copilot app を使うには、まずアプリをインストールします。Windows、macOS、Linux 版が利用できます。アプリをインストールして認証し、Tailspin Toys リポジトリを追加しましょう。

1. ブラウザーで [GitHub Copilot app のランディング ページ][download-app]を開きます。
2. 使用するプラットフォーム向けのアプリをダウンロードし、ページの手順に従ってインストールします。
3. インストール後、アプリを開きます。
4. **Sign in to GitHub** を選択し、GitHub.com または GHE.com アカウントでサインインします。データ所在地を指定した GitHub Enterprise Cloud を使う場合は、**GitHub Enterprise Cloud** を選択し、求められたら `*.ghe.com` ホスト名を入力します。

   GitHub Enterprise Server を使う場合は、先にクラウド アカウントでオンボーディングを完了します。その後、**Settings** を開き、**Accounts**、**Add account**、**GitHub Enterprise Server** の順に選択します。[Enterprise Server のサインイン ガイド][ghes-sign-in]に従い、ブラウザーでアプリを承認します。

5. オンボーディングでリポジトリを選択できる場合は、テンプレートから作成した Tailspin Toys リポジトリを選択します。選択を省略して、オンボーディング後にプロジェクトを追加することもできます。
6. テーマを求められたら選択し、オンボーディングを完了します。
7. サイドバーの **Sessions** にリポジトリが表示されているか確認します。すでに表示されている場合は、再度追加する必要はありません。
8. リポジトリがまだ接続されていない場合は、**Sessions** の横にある **+** を選択して新しいセッションを作成し、**Add GitHub repository** を選択します。前提条件のレッスンで控えた所有者名とリポジトリ名を指定します。
9. サイドバーにリポジトリが表示されることを確認します。このレイアウトでは `tailspin-toys` のようなリポジトリ フォルダーが **Sessions** の下にまとまり、その中に個別のセッションが表示されます。

## ワークスペースの使い方を確認する

プロジェクトを接続したら、アプリの使い方を確認しましょう。サイドバーには次の領域があります。

- **New** — Copilot との新しいチャット セッションを始めます。
- **Pull requests** — アプリの GitHub ネイティブ連携からプルリクエストにアクセスします。一覧表示やフィルター、CI 状態の確認、レビューをアプリ内で行えます。
- **Issues** — GitHub issue を一覧表示してフィルターし、issue からセッションを開始します。
- **Automations** — スケジュールまたはオンデマンドで実行する保存済みエージェント タスクです。ToDo リスト、定期的な保守など、手間のかかる作業を任せるのに便利です。ワークショップの演習ではなく、まとめで次のステップとして紹介します。
- **Customize** — MCP サーバー、プラグイン、スキルなどを追加して Copilot app を拡張します。ここで Playwright MCP を構成します。
- **Chats** — ブランチや専用ワークスペースを必要としない質問やブレインストーミング向けの軽い会話です。最初のチャットを始めると表示されます。表示されていない場合は **Sessions** の横にある **+** を選択して最初のチャットを開始します。
- **Sessions** — リポジトリ フォルダーとエージェント セッションをまとめます。リポジトリ名（例: `tailspin-toys`）を選択してリポジトリ表示を開くか、その下にあるセッションを選択して会話に戻ります。セッションごとに分離されたワークスペースを使うため、複数のセッションを同時に実行しても変更が競合しません。星評価を追加するため、最初のセッションを開始します。

ワークショップを進めながら、ワークスペースの使い方を確認します。

> [!TIP]
> 操作方法が分からない場合や、何かできるか確認したい場合は Copilot に質問してください。方法を案内してくれます。

### 用意されたバックログを探す

バックログのないプロジェクトはほとんどありません。Tailspin Toys も同様です。テンプレート作成時に用意されたバックログを確認しましょう。

1. サイドバーの **Sessions** で、Tailspin Toys のリポジトリ フォルダーを選択します。配下の個別セッションではありません。次に、リポジトリの上部ナビゲーションで **Issues** を選択します。
2. issue 番号を決めつけず、タイトルで次の issue を探します。

   - Allow users to filter games by category and publisher
   - Update our repository coding standards

3. issue を選択して詳細を読みます。各 issue からエージェント セッションを開始できます。最初の変更が終わったら、絞り込み issue から作業を始めます。

> [!NOTE]
> **Issues** と **Pull requests** の一覧には、Copilot app に追加したリポジトリの項目だけが表示されます。他のリポジトリの作業も確認する場合は、そのリポジトリをアプリに追加してください。

## 簡単なチャットを試す

アプリの使い方を覚えるには、アプリ自身について質問してみましょう。**quick chat** を使うと、ブランチや worktree を作らずに質問したりアイデアを考えたりできます。セッションを作るほどではない、簡単な質問に適しています。

1. サイドバーの **Chats** の横にある **+** を選択して新しいチャットを開きます。**Chats** がまだ表示されていない場合は、**Sessions** の横の **+** を選択して最初のチャットを始めます。開始後に **Chats** が表示されます。
2. アプリ自身のセッションについて質問します。

   ```plaintext
   How does the GitHub Copilot app use worktrees?
   ```

3. 会話ビューで回答を読みます。各セッションが専用の Git worktree で実行されるため、複数のエージェントを並行して動かしても変更が競合しないことが分かります。会話はいつでも続けたり、新しいチャットを始めたりできます。

## まとめと次のステップ

GitHub Copilot app をインストールしてプロジェクトを接続し、ワークスペースの使い方を確認しました。次の操作を学びました。

- アプリをインストールして GitHub にサインインしました。
- GitHub リポジトリからプロジェクトを追加しました。
- ワークスペースの使い方を確認し、**Issues** で用意されたバックログを見つけました。
- quick chat を使って簡単な質問をしました。

次は[最初のエージェント セッションを開始][next-lesson]し、ゲーム カードに星評価を表示します。

## リソース

- [GitHub Copilot app でエージェント セッションを使う][agent-sessions]
- [GitHub Copilot app について][about-copilot-app]
- [GitHub Copilot app で issue とプルリクエストを管理する][managing-issues-prs]

[next-lesson]: ../2-add-star-rating/
[about-copilot-app]: https://docs.github.com/copilot/concepts/agents/github-copilot-app
[getting-started]: https://docs.github.com/copilot/how-tos/github-copilot-app/getting-started
[agent-sessions]: https://docs.github.com/copilot/how-tos/github-copilot-app/agent-sessions
[managing-issues-prs]: https://docs.github.com/copilot/how-tos/github-copilot-app/managing-issues-and-pull-requests
[download-app]: https://gh.io/app
[ghes-sign-in]: https://docs.github.com/enterprise-server@3.22/copilot/copilot-on-ghes/sign-in-on-copilot-app
