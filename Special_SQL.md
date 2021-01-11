# 特殊 SQL

## 表状态管理

表的状态理解可对应 HBase，对表进行相应操作需要保证表处于符合条件的状态，否则会抛出异常编码。

- 语法
  
  ```sql
  -- 开启表
  ALTER TABLE <database.><tableName> ENABLED;
     
  -- 禁用表
  ALTER TABLE <database.><tableName> DISABLED;
     
  -- 查看表状态
  SHOW STATUS <database.><tableName>;
  ```

## 快照管理

快照数据可用于数据的备份和迁移。

- 语法

  ```sql
  -- 添加快照
  ALTER TABLE <database.><tableName> ADD SNAPSHOT=<fileName>;

  -- 删除快照
  ALTER TABLE <database.><tableName> delete snapshot=<fileName>;
 
  -- 使用快照恢复表
  ALTER table <database.><tableName> restore snapshot=<fileName>;
 
  -- 查看表对应的快照
  SHOW SNAPSHOTS;
  ```

## 数据生命周期

Time To Live 缩写 TTL，设置了一个基于时间戳的临界值，我们使用此命令来管理表中数据的生命周期，默认值为 Integer.MAX_VALUE，即 2^31-1=2 为 147 483 647 秒，大约68年，可以理解为永久保存。数据生命周期达到 TTL 设置时，数据会先标记为废弃（不可查），在 Major 合并过程中时间戳被判定为超过 TTL 的数据会被自动删除。

- 语法

  ```sql
  ALTER TABLE <database.><tableName> SET TTL = <seconds>;
  ```
  
## 文件合并管理

此操作用于合并文件，并删除过期以及多余版本的数据，以提高读写数据的效率，但是该操作很重，应当在集群闲置时进行。

- 语法 

  ```sql
  MAJOR_COMPACT TABLE <database.><tableName>;
  ```

## 强制刷新操作

在 HydrogenSQL 中，支持单条写入的功能，并提供可配置 reflush 的间隔来达到实时查询的功能，此时数据在操作系统的缓存里，并没有持久化到文件系统中。

当有数据迁移或者强制刷新的请求，我们提供了强制刷新的功能，执行此命令会将数据强制持久化文件系统中。

- 语法

  ```sql
  FLUSH TABLE <database.><tableName>;
  ```