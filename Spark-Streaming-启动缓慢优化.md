
# Spark Streaming启动缓慢
-  [参考文档](https://github.com/lw-lin/CoolplaySpark/tree/master/Spark%20Streaming%20%E6%BA%90%E7%A0%81%E8%A7%A3%E6%9E%90%E7%B3%BB%E5%88%97)
## 现象
某个streaming应用在启动的时候，处理第一个streaming批次和第二个批次时间很长，后续处理正常毫秒级别。从日志中可以看到在启动的时候会从关系型数据库中加载数据，主要时间消耗在这段。

## 1.疑问
- 如何和kafka的parition对应起来
- 缓存数据是缓存在driver还是executor端，如何实现缓存，流数据如何同缓存数据关联
- 用户采用的createDirectStream，需要分析下这种模式下partition和executor如何关联

## 2.分析
### streaming原理
Spark Streaming划分为四个大的模块：
- DAG静态定义
- Job动态生成
- 数据的产生于导入
- 长时容错
见下图![](https://github.com/lw-lin/CoolplaySpark/raw/master/Spark%20Streaming%20%E6%BA%90%E7%A0%81%E8%A7%A3%E6%9E%90%E7%B3%BB%E5%88%97/0.imgs/040.png)

### 2.1DAG静态定义
DStream 和 DStreamGraph，定义的静态的计算逻辑。
### 2.2Job动态生成
总体负责调度的类是JobScheduler:JobGenerator,ReceiverTracker。
JobGenerator中维护了一个定时器，定期为每个batch生成RDD DAG的实例。
ReveiverTracker 将目前已经收集到的数据进行一次allocate
### 2.3数据的产生与导入
1.Reveiver的指挥ReveiverTracker分发多个job到多个executor上，启动ReceiverSupervisor实例；
2.ReceiverSupervisor启动后马上生成一个用户的receiver实现，通过调用Receiver.onStart();启动后Receiver不断的接受数据给ReceiverSupervisor
3.每次成块的数据在executor存储完成后，ReceiverSupervisor及时上报块数据的meta信息给driver的ReceiverTracker。
4.ReceiverTracker接受到meta信息直接转给自己的成员ReceiverBlockTracker
5.ReceiverinputDStream 在每个batch去检查ReceiverTracker收到块数据的meta信息，界定哪些需要在本batch内处理。

### 2.4长时容错

## 3.改进方案
- executor能不能均匀分配到各个节点
- 数据缓存的级别是到什么级别