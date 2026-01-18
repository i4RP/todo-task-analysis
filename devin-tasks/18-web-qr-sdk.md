# WebでのQR決済SDKの開発

## CVC Format Prompt for Devin

```
Context:
Webサイト/Webアプリに組み込めるQRコード決済SDKを開発したい。ECサイトのチェックアウト画面でQRコードを表示し、顧客がモバイルウォレットで読み取って支払いを完了できる仕組み。暗号資産だけでなく、将来的には他の決済手段にも対応できる設計にする。

Vision:
どんなWebサイトにも簡単に組み込める、ユニバーサルなQR決済SDKを構築する。数行のコードで導入でき、カスタマイズ可能なUIコンポーネントを提供する。

Constraints:
- 技術スタック: TypeScript、Web Components or React
- 決済対応: 暗号資産（BTC、ETH、USDT等）、将来的にPayPay等
- UI: カスタマイズ可能なQRコード表示、決済状況表示
- Webhook: 決済完了通知、ステータス更新
- セキュリティ: HTTPS必須、署名検証、リプレイ攻撃防止
- ドキュメント: npm公開、API仕様書、サンプルコード
- テスト: Sandbox環境、テストモード
```

## 期待される成果物
- npm パッケージ（SDK）
- React/Vue/Vanilla JS コンポーネント
- バックエンドAPI（決済処理）
- Webhook システム
- ドキュメントサイト
- デモサイト
