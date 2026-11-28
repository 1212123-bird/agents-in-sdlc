---
title: "レッスン 2 - 星評価を追加する: 小さな改善"
description: "GitHub Copilot app で最初のエージェント セッションを始め、ゲーム カードに小さな変更を加え、最初のプルリクエストとしてマージします。"
authors:
  - geektrainer
lastUpdated: 2026-10-22
---

ワークスペースを確認して quick chat を試しました。次は**エージェント セッション**を開始し、プロジェクトに最初の変更を加えます。小さな変更から始めましょう。ゲームのデータには星評価がありますが、ホーム ページのゲーム カードには表示されていません。エージェントに表示を依頼し、変更をレビューして、最初のプルリクエストとしてマージします。

このレッスンでは、次の操作を行います。

- エージェント セッションを開始し、セッションの構成を学びます。
- 小さく範囲を絞った変更を依頼します。
- ワークスペースの差分ビューで変更をレビューします。
- アプリをローカルで実行し、ブラウザーで変更を確認します。
- 最初のプルリクエストを作成してマージします。

## シナリオ

Tailspin Toys の各ゲームには星評価があり、ゲーム詳細ページには表示されています。一方、ホーム ページのゲーム カードには、タイトル、カテゴリー、出版社、説明しか表示されていません。最初のセッションにぴったりな、小さく独立した変更として、既存の評価をカードに表示させます。

## セッションの構成

**セッション**は、専用の分離されたワークスペースで動くエージェントとの会話です。セッションごとに**専用の Git worktree とブランチ**が割り当てられます。そのため、機能を追加するセッションとバグを修正するセッションを同時に実行しても、変更が競合しません。サイドバーでは、セッションがリポジトリごとにまとめられています。任意のセッションを選択して切り替えます。

セッション内では、エージェントとの**会話**、ファイルを調査・編集する**ツールの操作**、変更ファイルとその差分を確認できます。

## セッションを開始して変更を依頼する

新しいセッションを開始し、プロジェクトを確認して機能を実装します。[アプリのセットアップ][prior-lesson]で、GitHub リポジトリからプロジェクトを追加しました。そのリポジトリ用のセッションを作成して変更を依頼します。

1. GitHub Copilot app に戻るか、アプリを開きます。
2. サイドバー上部の **+** を選択してセッションを開始します。
3. リポジトリとして `tailspin-toys` を選択します。
4. プロンプト欄の下で **new working tree** と **Interactive** モードを選び、次のプロンプトを送信します。

    ```plaintext
    Show each game's starRating out of 5 in the game cards on the list page. If the rating is null, show "No rating yet". Keep the card layout as it is, add tests, and run the relevant checks.
    ```

5. <kbd>Enter</kbd> を押して、Copilot にプロンプトを送ります。

Copilot app は最初に新しい worktree（プロジェクトの分離されたコピー）を作成します。その後、プロジェクトを調べ、新機能に必要なファイルを探してコードを作成します。Copilot app で新機能を追加できました。

## 差分をレビューする

小さな変更でも、AI が生成した変更はすべてマージ前にレビューします。Copilot app 内で変更を確認しましょう。

1. アプリの右上にある **Toggle review panel** を選択します。開いたパネルで **Changes** を選び、変更されたファイルと差分を確認します。

    ![Create PR ボタンの右側にある Toggle review panel ボタンを示す GitHub Copilot app の上部ツールバー](../../../_images/app-2-review-panel.png)

2. ゲームの表示に使う主要ファイル `GameCard.astro` に、コードが追加されていることを確認します。評価があれば表示し、`starRating` が `null` の場合は `No rating yet` を表示する、次のような小さなブロックです。

   ```astro
   {game.starRating !== null ? (
       <span class="text-xs font-medium px-2.5 py-0.5 rounded bg-amber-900/60 text-amber-300" data-testid="game-rating">
           ★ {game.starRating} / 5
       </span>
   ) : (
       <span class="text-xs font-medium text-slate-500" data-testid="game-rating-empty">
           No rating yet
       </span>
   )}
   ```

> [!NOTE]
> Copilot を含む生成 AI ツールは確率的に動作するため、コードが例と異なる場合があります。大まかに同じ動作になっていれば問題ありません。

## 変更を確認する

ブラウザーを開く前に、エージェントが実行した自動チェックの結果を確認します。数値の `starRating` と `null` の場合の表示をテストで確認します。前提条件が不足していたり、チェックが省略されていたりする場合は、成功したと見なさず、インストール要求の内容を確認してから承認します。

コードを読むだけで動作すると決めつけず、Copilot に Web サイトを起動させ、ブラウザー Canvas で更新した UI を確認します。

> [!TIP]
> Canvas は Copilot app 内で使えるインタラクティブなウィジェットです。後でカスタム Canvas を試し、自分で作成します。ここでは組み込みのブラウザー Canvas を使います。

1. 次のプロンプトを使い、アプリを起動してブラウザー Canvas に開くよう Copilot に依頼します。

    ```plaintext
    Start the app and open it in the browser canvas.
    ```

2. 数分後、アプリが起動し、Copilot app 内にブラウザー ウィンドウが表示されます。
3. 評価があるゲーム カードに 5 段階評価が表示されることを確認します。
4. 終わったら、次のプロンプトでこのセッション用に起動した開発サーバーを停止させます。

    ```plaintext
    Stop the dev server and close the browser canvas.
    ```

## 最初のプルリクエストを作成してマージする

機能を作成できました。新しいコードを既存のコードベースにマージするため、プルリクエスト (PR) を作成します。

1. 右上の **Create PR** を選択します。
2. サインインを求められた場合は、**Sign in with your browser** を選択して認証します。
3. リポジトリのポリシーにより、PR 作成前に関連する issue が必要だと Copilot が説明した場合は、その手順に従うよう確認します。
4. Copilot が PR を作成します。
5. チャットのすぐ上にある **PR** バブルを選択し、レビュー パネルで PR を開きます。ここで内容を確認できます。
6. 問題がなければ **Ready to merge** を選択します。
7. 表示されたダイアログで **Merge pull request** を選択し、PR をマージします。

## まとめと次のステップ

GitHub Copilot app を使って、最初の変更をリリースできました。このレッスンでは、次の操作を行いました。

- エージェント セッションを開始し、セッションの構成を学びました。
- ゲーム カードに小さく範囲を絞った変更を依頼しました。
- ワークスペースの差分ビューで変更をレビューしました。
- アプリをローカルで実行し、ブラウザーで星評価を確認しました。
- PR 1 を作成し、チェックをレビューして、明示的にマージしました。

次は[絞り込み issue から始め、Plan と Autopilot モードを使って][next-lesson]、より大きな機能を作成します。

## リソース

- [GitHub Copilot app でエージェント セッションを使う][agent-sessions]
- [GitHub Copilot app について][about-copilot-app]
- [GitHub Copilot app で issue とプルリクエストを管理する][managing-issues-prs]

[prior-lesson]: ../1-install-copilot-app/#github-copilot-app-をインストールして構成する
[next-lesson]: ../3-agent-modes/
[agent-sessions]: https://docs.github.com/copilot/how-tos/github-copilot-app/agent-sessions
[about-copilot-app]: https://docs.github.com/copilot/concepts/agents/github-copilot-app
[managing-issues-prs]: https://docs.github.com/copilot/how-tos/github-copilot-app/managing-issues-and-pull-requests
