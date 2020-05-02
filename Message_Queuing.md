# Message Queuing
## 概要
- クライアント同士が「キュー」という入れ物を介して，メッセージをやり取りする仕組み
- 「キュー」は多数のメッセージを貯めておくもの
- 送信側は受信側の負荷や稼働の状態に関係なく，メッセージをキューに送れば，手離れする

## 単語概要
- 「Producer」と「Consumer」という2つのロールがある
- Producer
  - メッセージを送信する．ProducerはメッセージがどのQueueで処理されるかは知らず，Exchangeに対してpublishするのみである．
- Consumer
- Queue
  - メッセージのキュー

## 参考プロダクト
### [RabbitMQ](https://github.com/rabbitmq/rabbitmq-server)

### [apache/activemq](https://github.com/apache/activemq)

### [adjust/emq](https://github.com/adjust/rmq)
# Reference
- [若手が知らない昔の技術MQ、クラウドではホットだ](https://xtech.nikkei.com/it/atcl/watcher/16/110700001/011600017/)
- [RabbitMQとAMQPについての調査・使い方メモ](https://blog.mookjp.io/memo/rabbitmq%E3%81%A8amqp%E3%81%AB%E3%81%A4%E3%81%84%E3%81%A6%E3%81%AE%E8%AA%BF%E6%9F%BB%E4%BD%BF%E3%81%84%E6%96%B9%E3%83%A1%E3%83%A2/#confirmation)