---
title: "実世界の開発"
slug: ja-jp/real-world-development
authors:
  - geektrainer
lastUpdated: 2026-09-16
---

現実的なシナリオ、完成されたアプリケーション、共有バックログを使い、ソフトウェア開発ライフサイクル全体で GitHub Copilot を確認します。変更の計画、コードの作成、動作のテスト、プルリクエストのレビュー、エージェントを使った作業管理を反復的に行います。

## シナリオ

ボードゲームのクラウドファンディングを開発者向けテーマで提供する架空の企業、Tailspin Toys の新しい開発者になったものとして作業します。チームのバックログはすでに GitHub Issue として登録されており、フィルターやページネーションなどの機能改善に加えて、アクセシビリティやコーディング標準などの品質改善を選択できます。

## 作業環境を選択する

GitHub Copilot は作業場所を問いません。作り方に合った環境を選択してください。各ワークショップは独自のセットアップから始まり、共有の Tailspin Toys シナリオを使用します。

### [GitHub Copilot CLI][cli]

ターミナルでエージェント型アシスタントを使用します。Plan モード、Autopilot モード、instructions、skills、カスタムエージェント、Playwright MCP、Agent Merge、実用的なスラッシュコマンドを活用します。

### [GitHub Copilot app][app]

並行エージェントセッションを実行し、セッションモードを切り替え、キャンバスで共同作業し、デスクトップアプリから GitHub Issue とプルリクエストを管理します。

### [GitHub Copilot cloud agent][cloud]

GitHub Issue を非同期エージェントに割り当て、作業をガイドし、進捗を監視し、エージェントが作成するプルリクエストをレビューします。

### [Visual Studio Code][vscode]

Visual Studio Code と GitHub Codespaces で GitHub Copilot を使用します。エディターを離れることなく、Copilot Chat のエージェントモード、MCP サーバー、カスタムエージェントを活用します。

[cli]: cli/
[app]: app/
[cloud]: cloud/
[vscode]: vscode/
