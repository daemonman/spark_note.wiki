## 背景
使用sparksql中insert overwrite 分区表耗时7小时，使用insert into 只消耗了20分钟。分析日志，发现spark的task在执行完成后，还在不停的扫描文件（日志如下：），导致了几个小时的消耗。

[2018-03-09 17:16:08,327]|INFO|BDI|PI_21980211_H001|18/03/09 17:16:08 DEBUG Client: IPC Client (1293962693) connection to /10.218.59.7:25000 from hwcdm@HADOOP.COM got value #1068822

[2018-03-09 17:16:08,327]|INFO|BDI|PI_21980211_H001|18/03/09 17:16:08 DEBUG ProtobufRpcEngine: Call: **modifyAclEntries** took 5ms

[2018-03-09 17:16:08,327]|INFO|BDI|PI_21980211_H001|18/03/09 17:16:08 DEBUG SaslRpcClient: reading next wrapped RPC packet

[2018-03-09 17:16:08,327]|INFO|BDI|PI_21980211_H001|18/03/09 17:16:08 DEBUG Client: IPC Client (1293962693) connection to /10.218.59.7:25000 from hwcdm@HADOOP.COM sending #1068823

## insert overwrite原理分析
