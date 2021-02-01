# HydrogenSQL Configutation

本章节为 HydrogenSQL 部署指南，主要分为**环境需求**、**配置文件**以及**快速上手**三大部分，查阅本章节以进行集群化部署，HydrogenSQL 在支持用户对本系统的参数设置时也保留了对 HBase 和 Spark 的参数配置，更多参数请参考 [HBase](https://hbase.apache.org/book.html#configuration) 和 [Spark](http://spark.apache.org/docs/latest/configuration.html) 的官方文档，此处不再赘述。

## Environment Requirements

HydrogenSQL 作为一款分布式 NewSQL 数据库，支持绝大多数的主流硬件网络以及主流的 Linux 操作系统环境等。

> 此处仅罗列本次部署测试所用的硬件环境以及相关服务依赖的版本作为参考。

| 软件 | 版本 |
| :-: | :-: |
| CentOS | 7.7.1908 |
| JDK | 1.8.0_251 |
| Hadoop | 2.8.5 |
| Zookeeper | 3.4.10 |

## Configuration Files

目前我们有三个部分的配置文件，分别为 HBase、Spark、HydrogenSQL，后期可能会考虑减少配置文件的数量。其中 HBase 和 Spark 的更多参数请参考官方文档，这也意味着可以通过它们的参数配置对 HydrogenSQL 产生同样的调优效果。

### HBase Files

1. `hbase-env.sh` - HBase 环境变量，包含额外的 Java 选项等
2. `hbase-site.xml` - HBase 主要的配置文件，此文件指定覆盖 HBase 默认配置项
3. `log4j.properties` - 通过 log4j 记录 HBase 日志的配置文件

### Spark Files

1. `spark-env.sh` - Spark 环境变量，包含额外的 Java 选项等
2. `spark-defaults.conf` - Spark 主要的配置文件，此文件指定覆盖 Spark 默认配置项
3. `log4j-driver.properties` - 通过 log4j 记录 Spark Driver 日志的配置文件
4. `log4j-executor.properties` - 通过 log4j 记录 Spark Executor 日志的配置文件

### HydrogenSQL Files

`hydrogen-env.sh` - HydrogenSQL 环境变量，包含额外的 Java 选项

## Get Started with HydrogenSQL

HydrogenSQL 需要依赖 Hadoop on YARN 的环境，此处假定用户已经有一个正在运行的 Hadoop 环境，HydrogenSQL 支持嵌入式启动 Zookeeper 以及外置的集群版 Zookeeper，更推荐用户配置集群版的 Zookeeper，嵌入式只能单机启动且由 HydrogenSQL 进行控制不太稳定，更适合测试体验环境。

编译打包后得到 HydrogenSQL-0.0.1.tgz 的压缩包，解压后会生成一个 HydrogenSQL-0.0.1 的目录，所有的配置文件均位于 HydrogenSQL-0.0.1/conf。那么下面就正式开始我们的参数配置，以单台名为 **node2** 的节点为例，仅展示最基础的配置参数，调优项需要根据暂不说明。

### Config

#### hydrogen-env.sh

```shell
#HOME_DIR
HOME_DIR=$(cd $(dirname $0);cd ../;pwd)
#jdk安装路径
export JAVA_HOME=/opt/jdk/jdk1.8.0_251
#hadoop安装路径
export HADOOP_HOME=/opt/hadoop-2.8.5
export HADOOP_CONF_DIR=${HADOOP_HOME}/etc/hadoop
export YARN_CONF_DIR=${HADOOP_HOME}/etc/hadoop
#spark额外java配置项
export SPARK_DRIVER_JAVA_EXTRA_OPTS="-Ddriver.log.dir=${HOME_DIR}/logs -Dlog4j.configuration=log4j-driver.properties"
export SPARK_EXECUTOR_JAVA_EXTRA_OPTS="-Dlog4j.configuration=log4j-executor.properties"
# Spark 进程号文件存储路径
export SPARK_PID_DIR=${HOME_DIR}/pids
# Spark Driver 内存
export SPARK_DRIVER_MEMORY=8G
# Spark Executor 内存
export SPARK_EXECUTOR_MEMORY=8G
# Spark Executor 总数量
export SPARK_EXECUTOR_COUNT=3
# 每个 Spark Executor 的核数
export SPARK_EXECUTOR_CORES=10
```

#### hbase-site.xml

```shell
<configuration>
    <!-- RegionServers 共享目录，也是 HBase 持久化存储的目录，支持 HDFS 的存储。默认情况下写到 ${hbase.tmp.dir}/hbase 目录，所以最好更改此目录，否则机器重新启动后，所有的数据将丢失。 -->
    <property>
        <name>hbase.rootdir</name>
        <value>hdfs://node2:9000/Hydrogen</value>
    </property>
    <!-- Zookeeper 服务器列表，以逗号分隔，默认是 127.0.0.1。如果在 hbase-env.sh 中配置了export HBASE_MANAGES_ZK=true，那么该 Zookeeper服务将由 HBase 进行管理，作为 HBase 启动/停止的一部分，最好是部署独立的 Zookeeper 集群。 -->
    <property>
        <name>hbase.zookeeper.quorum</name>
        <value>node2</value>
    </property>
    <!-- 本地文件系统上的临时目录，默认为 /tmp/hbase-${user.name}，最好更改此路径为一个更稳定的，否则数据容易丢失。 -->
    <property>
        <name>hbase.tmp.dir</name>
        <value>/opt/HydrogenSQL-0.0.1/data</value>
    </property>
    <!-- Zookeeper 配置文件 zoo.cfg 中的属性，也是快照存储的目录，只有在使用外置的 Zookeeper 集群服务时有效。 -->
    <property>
        <name>hbase.zoopkeeper.property.dataDir</name>
        <value>/opt/zookeeper-3.4.10/data</value>
    </property>
    <!-- 集群启动模式，单机模式为 false（默认值），集群模式为 true。如果为 false，将在同一个 JVM 中运行 HBase 以及 Zookeeper 的进程。 -->
    <property>
        <name>hbase.cluster.distributed</name>
        <value>true</value>
    </property>
    <!-- HydrogenSQL 自定义的 HydrogenRegion -->
    <property>
        <name>hbase.hregion.impl</name>
        <value>org.apache.hadoop.hbase.regionserver.HydrogenRegion</value>
    </property>
    <!-- HydrogenSQL 自定义的协处理器 -->
    <property>
        <name>hbase.coprocessor.user.region.classes</name>
        <value>org.apache.hadoop.hbase.coprocessor.HydrogenRegionComprocessor</value>
    </property>
</configuration>
```


#### spark-defaults.conf

```shell
# Spark 序列化器
spark.serializer                        org.apache.spark.serializer.KryoSerializer
# Spark SQL 中对于 SQL 解析部分的优化设置
spark.sql.constraintPropagation.enabled  false
# 序列化的缓冲内存大小
spark.kryoserializer.buffer             1024k


# 二级索引刷新的线程池中设定的最大线程数
spark.hydrogen.schedule.refresh.poolSize      1
# 二级索引可查的时间间隔
spark.hydrogen.schedule.refresh.scheduleDelay 5
#kafka消费配置，如果需要，请打开配置
# Kafka 服务器 IP 及端口号
# spark.hydrogen.kafka.bootstrap.servers   node3:9092
# Kafka 队列中批次数据落盘的阈值数，可与轮询时间结合使用，需要注意 hbase-site.xml 中的 hbase.region.store.parallel.put.limit 该值与之保持一致，默认为 10 条/批
# spark.hydrogen.kafka.bufferThreshold     500
# 接收 Kafka 消息队列配置的 topic
# spark.hydrogen.kafka.topics              test
# Kafka 队列中消息落盘轮询时间，单位 ms，默认为 10000 ms 即 10s
# spark.hydrogen.kafka.scheduleDelay       30000

```

### Start/Stop

集群操作脚本均位于 ${HYDROGEN_HOME}/sbin 目录下，执行时需要保证整个 HydrogenSQL-0.0.1 目录下的文件拥有可执行权限。

- `start-all.sh` - 集群启动脚本
- `stop-all.sh` - 集群关闭脚本

完全启动后，通过 jps 指令可查看对应以下进程，也可通过 Web UI 界面 node2:16010（HMaster）、node2:9088（YARN）等进行监控，此处的 node2 为节点名称。

1. Hadoop

    - ResourceManager

    - NodeManager

    - NameNode

    - SecondaryNameNode

    - DataNode

2. HydrogenSQL

    - HydrogenThriftServer

    - HydrogenExecutorLauncher

    - HydrogenExecutor

    - HydrogenExecutor

    - HydrogenExecutor

3. Zookeeper

    - HQuorumPeer（单机）/QuorumPeerMain（外置）


### Execute SQL

HydrogenSQL 支持 JDBC 以及 Beeline 命令行的形式执行 SQL，beeline 位于 ${HYDROGEN_HOME}/bin 目录下，执行前确保相应的执行权限。

```
# 参数已经配置为无需权限认证即可登陆执行任务
./${HYDROGEN_HOME}/bin/beeline -n userName
```