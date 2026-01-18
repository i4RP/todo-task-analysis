# 4つ集める キーを整理する（環境変数整理）

## CVC Format Prompt for Devin

```
Context:
以下の4つのAPIキー/シークレットを整理し、安全に管理するための仕組みを構築したい：
1. SLACK_BOT_TOKEN (xoxb-で始まる)
2. SLACK_SIGNING_SECRET
3. LINE_CHANNEL_ACCESS_TOKEN
4. LINE_CHANNEL_SECRET

これらのキーは複数のプロジェクトで使用されており、現在は各プロジェクトの.envファイルにバラバラに保存されている。

Vision:
シークレット管理のベストプラクティスに従い、これらのキーを一元管理できる仕組みを構築する。開発環境、ステージング環境、本番環境で異なるキーを安全に切り替えられるようにする。

Constraints:
- シークレット管理: AWS Secrets Manager、HashiCorp Vault、または1Password CLI
- ドキュメント: 各キーの取得方法、更新手順、使用プロジェクト一覧
- セキュリティ: キーのローテーション手順、アクセス権限管理
- 自動化: CI/CDパイプラインでのシークレット注入方法
- 監査: キーの使用ログ、アクセス履歴の記録
```

## 期待される成果物
- シークレット管理設計書
- 環境変数テンプレート（.env.example）
- キー取得・更新手順書
- CI/CD設定例（GitHub Actions等）
