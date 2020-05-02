# AWS Lambda
## 概要
<div align="center">
<img src="./img/lambda_simple_architecture.png">
</div>

- 関数に基づいたサーバレスコンピューティング
- あるイベントをトリガーとし，Lambda関数を発火させることができる
> ≒ リアクティブ（受動的）なイベント駆動型システムの構築を可能にする
- 個々のリクエスト単位でスケールするため，インスタンスのアイドル（起動中）時間が極めて低い
  - 利用者のコスト削減
- Lambda = FaaS (Function-as-a-Service)

# FaaS (Functional as a Service)
## 概要
- マイクロサービス等のサービス単位よりもさらに小さい「関数・機能」単位で処理を実行させるアーキテクチャ
- スケールする単位を最小限に抑えられる
- FaaSとPaaSの違い
  - ビジネスロジックのみを記述するだけでよい(≒ Webサーバの実装コスト0)

# Reference
- [serverless-architectures-with-aws-lambda](https://d1.awsstatic.com/International/ja_JP/Whitepapers/serverless-architectures-with-aws-lambda_JA.pdf)