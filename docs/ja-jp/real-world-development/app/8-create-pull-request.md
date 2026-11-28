---
title: "レッスン 8 - 機能 PR を作成してマージする"
description: "絞り込み、指示、スキルの更新、QA プロファイル、テストをまとめてレビューし、PR を作成して Agent Merge を使います。"
authors:
  - geektrainer
lastUpdated: 2026-10-22
---

絞り込み機能、指示の更新、スキルの更新、品質保証 (QA) プロファイル、テストはすべてひとつのブランチに保存されています。まとめてレビューし、プルリクエストを作成します。星評価のプルリクエスト (PR) は手動でマージしました。今回は **Agent Merge** に処理を任せます。

> [!NOTE]
> 通常は機能、指示の更新、スキルの更新、QA エージェントを複数の PR に分けます。このワークショップでは手順を簡潔にするため、絞り込みと品質のワークフロー全体をひとつのセッションとブランチで進め、1 つの PR にまとめています。

このレッスンでは、次の操作を行います。

- Agent Merge と、マージ ライフサイクルの自動化方法を学びます。
- 機能 PR 全体と検証結果を確認します。
- レビュー後に Agent Merge を許可し、PR がマージされたことを確認します。

## シナリオ

絞り込み機能の開発で、Copilot を使って計画、実装、検証を行いました。Tailspin Toys は、開発者がマージを許可する権限を管理したまま、残りの PR 作業を自動化したいと考えています。

## Agent Merge について

**Agent Merge** は、GitHub Copilot app でプルリクエストを完了するために必要な残りの作業を自動化します。有効にすると、アプリのセッションがプルリクエストを読み込み、ブロック要因（失敗した継続的インテグレーション (CI) チェックの修正、レビュー コメントへの対応、必要な場合の rebase など）に対処し、GitHub が許可するとマージします。バックグラウンドで実行され、アプリを再起動しても継続し、PR がマージされると自動的に停止します。

これまでは **Merge pull request** を自分で選択していました。Agent Merge にその作業を任せることもできますが、コード編集とマージには明示的な許可が必要です。許可する操作と作業内容を確認してからマージ権限を付与してください。

## Agent Merge で PR を管理する

すべてのコードを作成してレビューできました。Agent Merge に PR の処理を任せましょう。

1. エージェント選択メニューで **Default agent** を選びます。
2. **Create PR** の横にあるドロップダウンを選択します。
3. **Agent Merge** を選択します。ボタンが **Agent Merge** に変わります。
4. **Agent Merge** ボタンを選択して処理を開始します。ドロップダウン項目を選ぶだけでは開始されません。

Agent Merge が開始され、次の操作を行います。

- タイトルと説明を付けてプルリクエストを作成します。
- issue からセッションを開始した場合は、関連する issue を PR 本文で参照します。
- target ブランチに rebase するか、マージ競合に対処します。
- CI を監視し、すべてのチェックが成功することを確認します。
- 他の開発者や Copilot コードレビューからのフィードバックを確認し、コメントを解決するために変更を加えます。
- すべて成功した後、PR を自動的にマージすることもできます。

すべての条件が満たされたら、Agent Merge に PR のマージも任せます。

5. マージを許可する前に、PR の差分と検証結果をレビューします。
6. **Agent Merge** の横にあるドロップダウンを選択します。
7. **Merge pull request** にチェックが付いていることを確認します。
8. 次のように明示して、エージェントにマージを依頼します。

    ```plaintext
    Merge the PR once all required checks and approvals pass. Do not bypass repository protections.
    ```

9. 進行状況を確認し、報告されたブロッカーに対処します。続行する前に PR の状態が **Merged** であることを確認してください。マージ権限が有効になったことや、エージェントが実行中であることは、マージ完了の確認にはなりません。

> [!IMPORTANT]
> Agent Merge は、リポジトリ保護や権限不足を回避しません。続行する前にこれらのブロッカーを解決してください。

## まとめと次のステップ

コードの生成、テストと検証、プルリクエストの処理など、開発プロセスの一部を自動化しました。このレッスンでは、次の操作を行いました。

- Agent Merge と、マージ ライフサイクルの自動化方法を学びました。
- 機能 PR 全体と検証結果を確認しました。
- レビュー後に Agent Merge を許可し、PR がマージされたことを確認しました。

次は[既存の Canvas を使い、トリアージ Canvas を作成します][next-lesson]。エージェントと一緒に作業を確認、計画、視覚化する方法を学びます。

## リソース

- [GitHub Copilot app で issue とプルリクエストを管理する][managing-issues-prs]
- [GitHub Copilot app について][about-copilot-app]

[next-lesson]: ../9-canvases/
[managing-issues-prs]: https://docs.github.com/copilot/how-tos/github-copilot-app/managing-issues-and-pull-requests
[about-copilot-app]: https://docs.github.com/copilot/concepts/agents/github-copilot-app
