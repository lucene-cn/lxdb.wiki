# kafka数据导入
## 配置方法
**spark-defaults.conf** <br>
hydrogen.kafka.bootstrap.servers        node1:9092 <br>
hydrogen.kafka.bufferThreshold          500  <br>
hydrogen.kafka.topics                   hydrogen <br>
hydrogen.kafka.scheduleDelay            30000 <br>

##数据例子<br>
`{"data":{"name":"zhangsan","id":"1","age":[1,2]},"operation":"insert","table":"kafka_tb"}`<br>

##发送程序示例
