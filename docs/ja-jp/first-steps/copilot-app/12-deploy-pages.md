---
title: "レッスン 12 - GitHub Pages でサイトをデプロイする"
description: "GitHub Copilot app を使って Pages ワークフローを構成し、プルリクエストをレビューして、公開された Space Quiz を確認します。"
authors:
  - jamesmontemagno
lastUpdated: 2026-10-12
---

GitHub Pages を使って Space Quiz に公開用のサイトを用意します。Copilot はワークフローを準備し、デプロイを案内できますが、変更内容のレビューとサイトが公開されていることの確認はユーザーの責任です。

このレッスンでは、次の作業を行います。

- Copilot に GitHub Pages のデプロイを構成するよう依頼します。
- マージ前にワークフローとプルリクエストをレビューします。
- デプロイを確認し、公開されたサイトを検証します。

## シナリオ

Space Quiz はすでに GitHub リポジトリにありますが、人々が簡単に試せる公開方法が必要です。GitHub Pages を使って単一ファイルのサイトを公開すると、サーバーやランタイム依存関係を追加せずに公開 URL で利用できます。

## デプロイを準備するよう Copilot に依頼する

> [!WARNING]
> プルリクエストを作成すると、コードがコミットおよびプッシュされる場合があります。プロンプトを送信する前に、承認設定と宛先リポジトリを確認してください。**Approve all** を使用している場合、個別の確認プロンプトは表示されない可能性があります。

`space-quiz` の Copilot app セッションで、次のプロンプトを送信します。

```plaintext
Prepare a GitHub Pages deployment for this repository. Create a GitHub Actions workflow that builds the website if needed and deploys it to GitHub Pages after changes reach the default branch. Add a README describing the app and how to run it locally if one does not already exist. Create a pull request with these changes and report its link and any required Pages settings or permissions. Do not merge, enable auto-merge, change Pages settings, or deploy. Stop and wait for my review.
```

## ワークフローとプルリクエストをレビューする

1. リポジトリに README がない場合にのみ README が追加されることを確認します。
2. ビルドとデプロイの手順、トリガー、権限など、プルリクエストの変更をレビューします。
3. ワークフローがマージされていないプルリクエストではなく、デフォルトブランチからデプロイすることを確認します。
4. 修正を依頼して更新された diff をレビューし、必須のプルリクエストチェックがすべて成功するまでマージを承認しません。

## マージとデプロイを承認する

> [!WARNING]
> 次のプロンプトは、エージェントにレビュー済みのプルリクエストのマージ、リポジトリの Pages 設定変更、サイトの公開を承認します。レビューを完了し、リポジトリとプルリクエストを確認した後にのみ送信してください。承認設定によっては追加の確認プロンプトなしでこれらの操作が行われる場合があります。

`<PR_NUMBER>` をレビューしたプルリクエストの番号に置き換えて、次の個別のプロンプトを送信します。

```plaintext
I have reviewed pull request <PR_NUMBER> in this repository and authorize its merge and deployment. Enable GitHub Pages using GitHub Actions, merge that pull request only after required checks pass, and monitor the deployment until it succeeds. Report the final URL of the live website. If you lack permission to enable Pages or merge, tell me exactly what I need to approve or do; do not report success until the site is live.
```

![マージされた Space Quiz のプルリクエスト、Build website、Upload artifact、Deploy to Pages の各ステップが成功した GitHub Actions の Deploy website 実行、公開された Space Quiz を示す 3 構成のダイアグラム](../../../_images/first-steps-app-pages-deploy.svg)

## デプロイを確認する

1. GitHub Actions のデプロイ実行が成功するまで確認します。
2. 報告された URL を開き、Space Quiz が読み込まれることを確認します。

エージェントが Pages を有効化またはプルリクエストをマージできない場合は、エージェントの指示に従ってください。デプロイが成功し、公開されたサイトが読み込まれるまで完了として扱わないでください。

## 要約と次のステップ

Space Quiz は公開サイトとして利用可能になりました。エージェントの報告だけに頼らず、デプロイを確認しました。[レッスン 13: レビューと次のステップ][next-lesson]へ進みます。

[next-lesson]: ../13-review/
