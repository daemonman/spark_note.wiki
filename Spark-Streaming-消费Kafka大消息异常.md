## 背景
Spark Streaming应用在消费Kafka消息的时候出现异常。Kafka消息内容是图片，消息体比较大。用户每个图片大小在5M以内。异常信息如下
`Ran out of messages before reaching ending offset 197 for topic x_topic_3 partition 24 start 196. This should not happen, and indicates that messages may have been lost`

## 分析
- 1.抛出异常的类在KafkaRDD中KafkaRDDIterator调用getNext（）的时候，可能抛出这个异常。
- 2.getNext的时候会先调用fetchBatch，在判断结果是否有hasNext，如果没有并且requestOffset!=part.untilOffset可能会出现异常。

## 怀疑点
- 1.结合以上分析猜测可能由于Kafka发生了偏移，导致无法获取导数据；
- 2.由于fetch.message.max.bytes读取数据太小。

## 验证
- 1.已经让用户更改了消费者fetch.message.max.bytes大小，该异常依然存在。
- 2.通过获取kafka的偏移起始位置：bin/kafka-run-class.sh kafka.tools.GetOffsetShell --broker-list 4.9.9.1:21005 -topic test --time -1 为188；获取偏移量结束位置：bin/kafka-run-class.sh kafka.tools.GetOffsetShell --broker-list 4.9.9.1:21005 -topic test --time -2 为233。 对比我们要获取的偏移量196-197。应该不存在获取不到消息的问题。  所以应该要么是fetch.message.max.bytes没有生效，要么是消息体已经超过fetch.message.max.bytes
- 3.继续验证，让用户获取从196-197的消息体大小。 还应该继续分析下kafka的日志。

