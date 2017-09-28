1.查询kafka的offset
- 查询启始位置：bin/kafka-run-class.sh kafka.tools.GetOffsetShell --broker-list 4.9.9.1:21005 -topic test --time -1
- 查询结束位置：bin/kafka-run-class.sh kafka.tools.GetOffsetShell --broker-list 4.9.9.1:21005 -topic test --time -2