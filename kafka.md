# kafka数据导入
## 配置方法
**spark-defaults.conf** <br>
spark.hydrogen.kafka.bootstrap.servers test1:9092 <br>
spark.hydrogen.kafka.bufferThreshold 500 <br>
spark.hydrogen.kafka.topics hydrogen <br>
spark.hydrogen.kafka.scheduleDelay 30000 <br>

##数据例子<br>
`{"data":{"name":"zhangsan","id":"1","age":[1,2]},"operation":"insert","table":"kafka_tb"}`<br>

##发送程序示例
