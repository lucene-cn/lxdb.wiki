# 搭建好Zookeeper、HDFS、Yarn

#搭建HydrogenSQL
## 需要的配置文件
> slaves<br>
> hbase-site.xml<br>
> spark-defaults.conf<br>
> hydrogen-env.sh<br>


hbase-site.xml
<pre>

<configuration>
<!-- hydrogen HDFS数据存储目录-->
<property>
    <name>hbase.rootdir</name>
    <value>hdfs://hydrogen:9000/Hydrogen-hbase</value>
</property>
<!-- zookeeper ip:port -->
<property>
    <name>hbase.zookeeper.quorum</name>
    <value>hydrogen</value>
</property>
<!-- zookeeper的数据目录-->
<property>
    <name>hbase.zoopkeeper.property.dataDir</name>
    <value>/opt/hbase/zookeeper-3.4.14/dataDir</value>
</property>
<!-- 是否是分布式-->
<property>
    <name>hbase.cluster.distributed</name>
    <value>true</value>
</property>

<!-- 自定义的Region-->
<property>
    <name>hbase.hregion.impl</name>
    <value>org.apache.hadoop.hbase.regionserver.HydrogenRegion</value>
</property>

<!-- 自定义的RegionCoprocessor-->
<property>
    <name>hbase.coprocessor.user.region.classes</name>
    <value>org.apache.hadoop.hbase.coprocessor.HydrogenRegionComprocessor</value>
</property>
</configuration>
</property

spark-defaults.conf
<pre>

spark.serializer                    org.apache.spark.serializer.KryoSerializer  
spark.kryoserializer.buffer          1024k  
# 监测垃圾回收
#spark.executor.extraJavaOptions         -XX:+UseG1GC -XX:G1HeapRegionSize=32m  
#hydrogen.kafka.bootstrap.servers        node2:9092  

hydrogen.hdfs.data.basedir              /Hydrogen  
hydrogen.local.testing                  false  
hydrogen.local.test                     false  
fs.defaultFS                            hdfs://node2:9000  
hive.server2.authentication             NOSASL  
spark.memory.fraction                   0.9  
#hydrogen.kafka.bufferThreshold          500  
##hydrogen.kafka.topics                   default_hydrogen  
#hydrogen.kafka.scheduleDelay            30000  
hydrogen.schedule.refresh.poolSize      10  
hydrogen.schedule.refresh.scheduleDelay 40  





























