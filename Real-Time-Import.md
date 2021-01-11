# 实时导入

## 配置

实时导入数据需要依赖 Kafka，用户需要在 spark-defaults.conf 中添加如下配置项

```shell
# Kafka 服务器 IP 及端口号
spark.hydrogen.kafka.bootstrap.servers   {nodeName}:9092
# Kafka 队列中批次数据落盘的阈值数，可与轮询时间结合使用，需要注意 hbase-site.xml 中的 hbase.region.store.parallel.put.limit 该值与之保持一致，默认为 10 条/批
spark.hydrogen.kafka.bufferThreshold     500
# 接收 Kafka 消息队列配置的 topic
spark.hydrogen.kafka.topics              hydrogen
# Kafka 队列中消息落盘轮询时间，单位 ms，默认为 10000 ms 即 10s
spark.hydrogen.kafka.scheduleDelay       30000
```

## 数据格式

发往 Kafka 中的数据需要以 JSON 形式组织，示例：

```json
{
    "table":"kafka_tb",
    "data":
    {
        "name":"zhangsan",
        "id":"1",
        "age": 18
    }
}
```

注意事项：
1. 接受数据的表需要首先在 HydrogenSQL 中创建好，否则该数据会被识别为脏数据后过滤。
2. table 标识的是表名，data 标识的是实际数据，name、id、age 等为列名，标识大小区分大小写，需要注意，此外列名需要保持小写。
3. 发往 Kafka 中的数据会按照批次进行写入，有两个规则：一是批次数量的阈值，二是轮询时间。这两个规则都有相应的参数以供调整。
4. 当数据写入时，会在对应 Executor 的日志中输出相应信息。