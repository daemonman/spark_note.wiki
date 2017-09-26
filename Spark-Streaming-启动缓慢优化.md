
# Spark Streaming启动缓慢
-  [参考文档](https://github.com/lw-lin/CoolplaySpark/tree/master/Spark%20Streaming%20%E6%BA%90%E7%A0%81%E8%A7%A3%E6%9E%90%E7%B3%BB%E5%88%97)
## 现象
某个streaming应用在启动的时候，处理第一个streaming批次和第二个批次时间很长，后续处理正常毫秒级别。从日志中可以看到在启动的时候会从关系型数据库中加载数据，主要时间消耗在这段。

## 疑问
- 如何和kafka的parition对应起来
- 缓存数据是缓存在driver还是executor端，如何实现缓存，流数据如何同缓存数据关联
- 用户采用的createDirectStream，需要分析下这种模式下partition和executor如何关联

## 分析
- 内存

## 改进方案
- executor能不能均匀分配到各个节点
- 数据缓存的级别是到什么级别