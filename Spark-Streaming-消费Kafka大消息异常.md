# 背景
Spark Streaming应用在消费Kafka消息的时候出现异常。Kafka消息内容是图片，消息体比较大。用户每个图片大小在5M以内。异常信息如下
`Ran out of messages before reaching ending offset 197 for topic x_topic_3 partition 24 start 196. This should not happen, and indicates that messages may have been lost`

# 分析
1.抛出异常的类在KafkaRDD中KafkaRDDIterator调用getNext（）的时候，可能抛出这个异常。
`override def getNext(): R = {
      if (iter == null || !iter.hasNext) {
        iter = fetchBatch
      }
      if (!iter.hasNext) {
        if (requestOffset != part.untilOffset) {
          throw new SparkException(s"SparkDirectKafkaIgnoreException: ${errRanOutBeforeEnd(part)}")
        }
        finished = true
        null.asInstanceOf[R]
      } else {...`