# 监控与运维操作

# WebUI

可供查看的 Web 页面主要有两部分，对应 YARN 和 HBase。

## YARN

一般为 {nodeName}:9088，对应 yarn 的配置文件中的参数，点开名为 `Hydrogen Thrift Server(uses HydrogenSQL)` 的 Application，即可跳转至 Spark 的 4040 页面，包含 Jobs、Stages、Executor 及 SQL 等。

## HBase

Master 页面默认为 {nodeName}:16010，对应 hbase-site.xml 中的参数，RegionServer 页面可从此处点击以进行跳转。

# 终端日志

HydrogenSQL 的日志目录为 ${HydrogenSQL_HOME}/log 下，通常包含以下几部分日志：
```shell
# HydrogenMaster 日志，进程为 HydrogenMaster
hbase-{userPid}-master-{nodeName}.log
# 由 HydrogenSQL 自身管理的 Zookeeper 日志，进程为 QuorumPeerMain
hbase-{userPid}-zookeeper-{nodeName}.log
# Driver 日志，进程为 HydrogenThriftServer
thriftserver.log
```

其中 Executor 由于是 YARN 分配资源的，所以需要根据进程号得到对应的目录再进行访问，示例：
```shell
# 1. 获取 Executor 进程号 - jps
15045 HydrogenExecutor

# 2. 根据进程号获取目录
ps -ef | grep 15045 | awk '{for(i=1;i<=NF;i++) if($i~/spark.yarn.app.container.log.dir/)print $(i)}' | awk -F = '{print $2}'

# 3. 进入相应目录查看 Executor 日志，其中会相应输出 RegionServer 以及 Kafka 的相关日志
executor.log
```