---
title: "演習 4 - エージェントの監視と管理"
authors:
  - geektrainer
lastUpdated: 2026-06-30
---

前の演習では、Copilot cloud agent にユーザー体験の改善と機能追加に関する 3 つのタスクを依頼しました。cloud agent は非同期かつ自律的に作業しますが、タスクを監視することも大切です。

cloud agent に割り当てたタスクを管理する方法はいくつかあります。[GitHub.com のエージェント ページ][agents-page]では、オープンなプルリクエスト（PR）があるタスクを一覧できます。実行内容を確認したり、進行中のセッションに追加の指示を送ったりできます。

このレッスンでは、次の操作を行います。

- エージェント ページで cloud agent のタスクを監視します。
- 進行中のセッションに指示を送り、機能を追加します。

## シナリオ

エージェントにハイコントラスト モードを作成させた後、チームはライトモードも追加したいと考えました。サイトのスタイルと切り替え機能をすでに更新しているため、両方を実装するのが自然です。エージェントに作業を案内し、ハイコントラストとライトモードを追加させます。

## Copilot cloud agent のタスクを確認する

Copilot cloud agent に割り当てたすべてのタスクの現在の状態を確認します。

1. [Copilot エージェント ページ](https://github.com/copilot/agents)に移動します。
2. メイン ペインと左ペインのタスク一覧を確認します。Copilot に割り当てたタスクとして、次の項目が表示されます。
   - コードベースのドキュメント更新。
   - ゲームを変更する API の生成。
   - Web サイトへのハイコントラスト モード追加。
3. 実行中のタスクをひとつ選択し、Copilot が実行した操作を確認します。次のような操作が含まれます。
   - リポジトリのチェックアウト。
   - Copilot の作業環境の作成。
   - MCP サーバーの設定。
   - 割り当てられたタスクを完了するための各種作業。

> [!NOTE]
> 表示される手順は、Copilot の作業状況や採用した方法によって異なります。

4. 右側に表示されるプルリクエスト（PR）ペインも確認します。ここでは、PR と変更されたファイルを確認できます。

## Cloud agent に指示を追加する

実行中のタスクを確認したら、ハイコントラスト モードの作業中にライトモードの切り替えも追加するよう Copilot に依頼します。

1. ハイコントラスト モード追加のセッションを選択します。タイトルは Copilot が付けた名前や作業状況によって異なります。

    ![ミッション コントロールのアクセシビリティ セッション](../../../_images/ex6-accessibility-session.png)

2. セットアップが完了して作業が始まったことを示すメッセージが表示されるまで、数分待ちます。
3. **Steer active session while Copilot is working** ダイアログに次のプロンプトを入力します。

    ```plaintext
    While we are working on a high contrast mode, let's also add a light mode. There should be a switch for this mode as well where users can select their desired display mode.
    ```

    ![エージェント ページで、作業中の cloud agent に指示するダイアログを示した画面](../../../_images/ex6-steer-cloud-agent-task.png)

4. <kbd>Enter</kbd> を押してプロンプトを送信します。
5. Copilot がプロンプトを受け取り、作業に取り込むことを確認します。

## Copilot の作業を待つ

Copilot は更新されたタスクに取り組みます。送信時に進めていた手順が終わると、新しい要求を作業に反映します。

前回と同様に数分かかります。これまでに学んだことを振り返りましょう。

## まとめと次のステップ

Copilot エージェント ページを使って、GitHub Copilot cloud agent のタスクを監視し、案内する方法を学びました。このミッション コントロールでは、進行中や完了したタスクの追跡、実行中の作業のレビュー、進行中のタスクの方向修正ができます。

このレッスンでは、次の操作を行いました。

- ミッション コントロールとエージェント ページで cloud agent のタスクを監視しました。
- 進行中のセッションに機能追加を依頼しました。

Copilot がアクセシビリティ機能を実装している間に、Copilot が作成したプルリクエストを[反復的に改善します][next-lesson]。

## リソース

- [Copilot エージェント ページ][agents-page]
- [カスタムエージェントについて][custom-agents]

---

| [← 前のレッスン: カスタムエージェント][previous-lesson] | [次のレッスン: Copilot の作業を反復的に改善する →][next-lesson] |
|:--|--:|

[previous-lesson]: ../3-custom-agents/
[next-lesson]: ../5-iterating/
[agents-page]: https://github.blog/changelog/2025-07-03-agents-page-for-copilot-coding-agent-in-public-preview
[custom-agents]: https://docs.github.com/copilot/concepts/agents/cloud-agent/about-custom-agents
