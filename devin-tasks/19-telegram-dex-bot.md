# disco、テレグラムbot (DEX-API)

## CVC Format Prompt for Devin

```
Context:
Discord/TelegramでDEX（分散型取引所）の取引ができるボットを開発したい。ユーザーがチャットコマンドでトークンのスワップ、価格確認、ポートフォリオ管理ができる仕組み。Uniswap、PancakeSwap等のDEXと連携する。

Vision:
暗号資産トレーダーがDiscord/Telegramから離れることなく、リアルタイムで取引できるボットを構築する。価格アラート、自動取引（指値注文）、ポートフォリオトラッキングを実装する。

Constraints:
- 技術スタック: Node.js or Python
- ボット: Discord.js、python-telegram-bot
- DEX連携: Uniswap SDK、1inch API、0x API
- ウォレット: ユーザーごとのウォレット管理（暗号化保存）
- セキュリティ: 秘密鍵の安全な管理、取引確認フロー
- 機能: スワップ、価格確認、残高確認、アラート、履歴
- ガス: ガス代見積もり、ガス価格アラート
```

## 期待される成果物
- Telegram Bot
- Discord Bot
- DEX連携モジュール
- ウォレット管理システム
- 価格アラート機能
- 取引履歴・ポートフォリオ表示
