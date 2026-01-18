# 自律分散型データベース

## CVC Format Prompt for Devin

```
Context:
Video、Image、Music、Textなど様々な種類のデータを保存できる自律分散型データベースを開発したい。中央サーバーに依存せず、P2Pネットワークでデータを分散保存し、耐障害性と検閲耐性を実現する。IPFS、Filecoin、Arweaveなどの既存技術を参考にする。

Vision:
ユーザーが自分のデータを完全にコントロールでき、永続的に保存できる分散型ストレージシステムを構築する。メタデータの検索、アクセス制御、暗号化を実装し、Web3アプリケーションのバックエンドとして利用できるようにする。

Constraints:
- 技術スタック: Rust or Go（コア）、TypeScript（SDK）
- 分散技術: libp2p、IPFS、または独自P2Pプロトコル
- ストレージ: コンテンツアドレッシング（CID）、チャンク分割
- 暗号化: AES-256（データ）、ECDSA（署名）
- インセンティブ: トークンエコノミクス設計（オプション）
- API: RESTful API + GraphQL
- SDK: JavaScript/TypeScript、Python、Go
```

## 期待される成果物
- P2Pノード実装
- データ保存・取得API
- メタデータ検索機能
- アクセス制御システム
- クライアントSDK
- ドキュメント
