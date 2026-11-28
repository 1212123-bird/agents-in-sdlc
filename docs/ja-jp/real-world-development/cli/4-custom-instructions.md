---
title: "レッスン 4 - カスタム指示で Copilot を導く"
description: "リポジトリの指示を確認し、ドキュメント標準を追加して、絞り込み機能のコードに適用します。"
authors:
  - geektrainer
lastUpdated: 2026-09-18
---

生成 AI を使うときは、コンテキストが重要です。作業方法に決まりがある場合は、Copilot がそのガイダンスを参照できるようにしましょう。[指示ファイル][instruction-files]を使うと、作成するコードの内容だけでなく、構成方法も伝えられます。絞り込み機能を実装できたので、Copilot が利用した指示を確認し、ドキュメント標準を追加してコードに適用します。

このレッスンでは、次の操作を行います。

- リポジトリの指示とパス指定の指示ファイルがエージェントに適用される方法を確認します。
- コーディング標準に従うよう、指示ファイルを更新します。
- 指示ファイルがコードに与える影響を確認します。

## シナリオ

Tailspin Toys には開発手法に関するガイドラインと要件があります。

- コメントでは、コードの繰り返しではなく、意図と明白でない判断を説明します。
- `db/` と `src/lib/` のエクスポート関数には、目的、パラメーター、戻り値を説明する TSDoc/JSDoc を記述します。`db` 引数を注入する場合はその引数も含めます。
- 再利用可能な Astro コンポーネントには `Props` の契約を説明します。関連コードを変更したときはコメントも更新します。
- 既存のフォーマットと lint のガイダンスを維持します。

指示ファイルにこの情報を記載し、Copilot が開発慣行に沿ってタスクを実行できるようにします。

## 指示ファイル

カスタム指示は、コーディング スタイルや要件などのコンテキストを Copilot に与え、より適切な提案やコード スニペットを生成できるようにします。リポジトリ全体、または特定の種類のファイルに対する指示を作成できます。

指示ファイルには次の 2 種類があります。

- `.github/copilot-instructions.md` は、リポジトリに対する**すべての**要求で Copilot に渡される単一の指示ファイルです。ほとんどの要求に関係するプロジェクト全体の情報を記載します。
- `.github/instructions/*.instructions.md` は、言語、ファイル形式、作業に関するガイダンスを記載します。

> [!NOTE]
> 指示ファイルの対応状況は環境によって異なります。形式に依存する前に、[カスタム指示の対応状況に関するリファレンス][custom-instructions-support]を確認してください。

## このプロジェクトのカスタム指示ファイルを確認する

スターター プロジェクトにはすでに指示ファイルが用意されています。変更を加える前に、既存のファイルを調べて、その効果を確認します。

1. Codespace に戻ります。
2. Codespaces エディターで（ターミナルではなく）`.github/copilot-instructions.md` を開きます。
3. プロジェクトの説明とコーディング ガイダンスを確認します。これらの指示は、このリポジトリでの Copilot とのすべてのやり取りに適用されます。
4. `.github/instructions` フォルダーを開きます。Astro ファイル、Drizzle データ層、テストなどの指示を確認します。
5. `.github/instructions/unit-tests.instructions.md` を開き、先頭の `applyTo` フィールドが指示を適用するファイルを決める glob を指定していることを確認します。
6. `.github/instructions/drizzle.instructions.md` のリンクから、ほかの指示ファイルや既存プロジェクト ファイルを確認します。これにより大きな指示を小さな再利用可能な単位に分け、Copilot が参考にできる例を提示できます。

## チームの方針に合わせて指示ファイルを更新する

既存のファイルは有用ですが、TypeScript に新しく追加するコードに TSDoc コメントを含めるルールがありません。中心となる `copilot-instructions.md` を更新します。

1. `.github/copilot-instructions.md` の **Code formatting guidance** セクション（35 行目前後）を探します。
2. 最後の箇条書きとして、次を追加します。

   ```markdown
   - All new TypeScript should contain TSDocs comments for documentation purposes.
   ```

変更は自動的に保存されます。

## 更新したガイダンスを使う

Copilot CLI は会話開始時にリポジトリの指示を読み込みます。フィルター機能のコンテキストを保ったまま新しい指示を読み込むため、会話を終了して再開します。

1. 絞り込み作業の会話が開いている場合は `/exit` で終了します。Copilot CLI は会話を自動的に保存します。
2. `game-filters-cli` ブランチのリポジトリ ルートから、保存済みの会話を再開します。

   ```bash
   copilot --resume
   ```

   必要に応じて絞り込みの会話を選び、`game-filters-cli` ブランチがチェックアウトされていることを確認します。

3. 次のプロンプトを送り、更新したガイダンスをコードに適用します。

   ```plaintext
   We just updated our instructions and code guidance. Can you please update the code you generated to match that guidance?
   ```

4. `/diff` を入力して変更された TypeScript ファイルを確認し、新しい TSDoc コメントがコードを正確に説明していることを確認します。

## まとめと次のステップ

Copilot がこのプロジェクトの指示ファイルからコンテキストを取り込む方法を確認し、新しい標準を機能に適用しました。このレッスンでは、次の操作を行いました。

- リポジトリの指示とパス指定の指示ファイルがエージェントに適用される方法を確認しました。
- 指示ファイルを更新し、コーディング標準に従うようにしました。
- 指示ファイルがコードに与える影響を確認しました。

次は[再利用可能な quality-checks スキルをカスタマイズして実行し][next-lesson]、lint とテストが一貫して実行されるようにします。

## リソース

- [Copilot CLI にカスタム指示を追加する][instruction-files]
- [カスタム指示を作成するためのベスト プラクティス][instructions-best-practices]
- [Awesome Copilot — 指示ファイルなどのリソース集][awesome-copilot]

[instruction-files]: https://docs.github.com/copilot/how-tos/copilot-cli/customize-copilot/add-custom-instructions
[instructions-best-practices]: https://docs.github.com/copilot/concepts/prompting/response-customization#writing-effective-custom-instructions
[awesome-copilot]: https://awesome-copilot.github.com/
[custom-instructions-support]: https://docs.github.com/copilot/reference/custom-instructions-support
[previous-lesson]: ../3-agent-modes/
[next-lesson]: ../5-agent-skills/
