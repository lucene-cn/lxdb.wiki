# 数据定义语言（DDL）

## DATABASE

### CREATE

- 语法
  
  ```sql
  CREATE (DATABASE) [IF NOT EXISTS] <db_name> ①
  [COMMENT '<comment_text>'] ②
  [WITH DBPROPERTIES ('<key>'='<val>', ...)]; ③
  ```
  
  ① 创建一个数据库。如果已经存在同名的数据库，则会引发异常（加上 IF NOT EXISTS 以避免此报错）。  
  ② 可选项，用 COMMENT 为数据库加注释，注释要放在单（双）引号中。  
  ③ 可选项，用于添加一些键值对形式的数据库属性。  

- 样例

  ```sql
  CREATE DATABASE IF NOT EXISTS school COMMENT 'CREATE IN 2020/03/06 BY RovisuK For student';
  ```

  ```shell
  +----------------------------+----------------------------------------------+--+
  | database_description_item  |          database_description_value          |
  +----------------------------+----------------------------------------------+--+
  | Database Name              | school                                       |
  | Description                | CREATE IN 2020/03/06 BY RovisuK For student  |
  | Location                   | /                                            |
  +----------------------------+----------------------------------------------+--+
  ```

- 预分区<br/>
UniformSplit分区策略<br/>
  
```sql
 CREATE TABLE test(id int_is,name string_is)TBLPROPERTIES(
"regionSplitter"="UniformSplit",
"numRegions"="5"
);
  ```
   HexStringSplit分区策略<br/>
  
```sql
 CREATE TABLE test(id int_is,name string_is)TBLPROPERTIES(
"regionSplitter"="HexStringSplit",
"numRegions"="5"
);
  ```
   自定义分区策略<br/>
  
```sql
 CREATE TABLE test(id int_is,name string_is)TBLPROPERTIES(
"regionSplitter"="custom",
"splits"="1,2,3,4,5,6,7,8,9,10"
);
  ```


### USE

- 语法

  ```sql
  USE <db_name>; ①
  ```
  
  ① 指定当前使用的数据库，使得指定数据库中的表可以直接使用。

### DROP

- 语法

  ```sql
  DROP (DATABASE) [IF EXISTS] <db_name>; ①
  ```

  ① 删除给定名字的数据库。如果指定的数据库不存在，执行删除操作时会引发异常（加上 IF EXISTS 以避免此报错）。

### 

- 语法

  ```sql
  SELECT CURRENT_DATABASE();
  ```

  ① 查看当前使用的数据库。
  
- 样例

  ```shell
  +---------------------+--+
  | current_database()  |
  +---------------------+--+
  | default             |
  +---------------------+--+
  ```

## TABLE

### CREATE

- 语法

  ```sql
  CREATE TABLE [IF NOT EXISTS] [db_name.]<table_name> ①
      [(col_name1 col_type1 [PRIMARY KEY] ④ [COMMENT '<col_comment1>'], ...)] ②
      [CONSTRAINT col_name PRIMARY KEY (col_name,col_name))] ④ USING hydrogen 
      [COMMENT '<table_comment>'] ②
      [TBLPROPERTIES ('<key1>'='<val1>', '<key2>'='<val2>', ...)]; ③
  ```
  
  ① 加上 [db_name.] 则将表创建在指定的数据库中。  
  ② 可以用 COMMENT 为列、表加注释（注释存于元数据库中，当前未在查询中给予反馈），注释要放在单引号中。注意：不允许创建空字段表。  
  ③ 可选项，用于添加一些键值对形式的表属性。  
  ④ 可选项（可选含义为是否需要指定），主键功能，详见主键语法说明部分。

  **表名、字段可以是字母、下划线、数字的组合，不支持特殊字符**
- 样例

  ```sql
  CREATE TABLE IF NOT EXISTS default.student(
      id int_is
      ,name string_is
      ,score double_is) USING hydrogen
      COMMENT 'CREATE IN 2020/03/06 BY RovisuK';
  ```

  ```shell
  +-----------+------------+----------+--+
  | col_name  | data_type  | comment  |
  +-----------+------------+----------+--+
  | id        | int_is     | NULL     |
  | name      | string_is  | NULL     |
  | score     | double_is  | NULL     |
  +-----------+------------+----------+--+
  ```

- 主键语法说明，目前支持三种类型的主键，且默认展示主键列：
    - 默认主键，用户无需指定，由系统自动生成，列名为primaryKey，类型为String，可通过desc指令查看标识，标识为：random
    - 用户显示指定某一列为主键，基于用户该列实际数据生成，类型由用户决定，不能为null或""，可通过desc指令查看标识，标识为：unique
    - 用户显示指定某几列捆绑为主键，基于用户指定的几列捆绑值实际数据生成，类型为String，不能为null或""，可通过desc指令查看标识，标识为：union
    - **注意** ：目前主键类型请使用 String 类型进行创建，否则会导致索引数据不一致的问题，后续待定位解决

- 样例

  ```sql
  -- random
  CREATE TABLE IF NOT EXISTS hydrogen_simple(
  id int_is
  ,name string_is
  ,score double_is) USING hydrogen;
  
  -- unique
  CREATE TABLE IF NOT EXISTS hydrogen_primary(
  id int_is primary key
  ,name string_is
  ,score double_is) USING hydrogen;
  
  -- union
  CREATE TABLE IF NOT EXISTS hydrogen_constraint(
  id int_is
  ,name string_is
  ,score double_is
  ,constraint uuid primary key (id,name)) USING hydrogen;
  ```

### STATUS

- 语法

  ```sql
  SHOW STATUS <table_name>; ①
  ALTER TABLE <table_name> DISABLED; ②
  ALTER TABLE <table_name> ENABLED; ③
  ```

  ① 查看表状态  
  ② 禁用表  
  ③ 启用表

### TRUNCATE

- 语法

  ```sql
  TRUNCATE TABLE <table_name>; ①
  ```
  
  ① 清空表中数据，但不删除表的元数据。说明：清空表需要用户先手动禁用表，见 STATUS 部分。

### DROP

- 语法

  ```sql
  DROP TABLE [IF EXISTS] <table_name>; ①
  ```
  
  ① 清空表的元数据，同时删除表。说明：删除表需要用户先手动禁用表，见 STATUS 部分。

## SHOW

### DATABASES

- 语法

  ```sql
  SHOW DATABASES [LIKE 'pattern']; ①
  ```

  ① 查询当前所有的数据库，加上 LIKE 可依据正则表达式匹配过滤。

- 样例

  ```sql
  show databases like 'd*';
  ```

  ```shell
  +---------------+--+
  | databaseName  |
  +---------------+--+
  | default       |
  +---------------+--+
  ```

### TABLES

- 语法

  ```sql
  SHOW TABLES [(FROM | IN) <db_name>] ① [LIKE 'pattern']; ②
  ```
  
  ① 查询当前库中所有表，也可以通过FROM，IN 关键字查看某一数据库中的所有表。  
  ② 可根据正则表达式匹配过滤表名。

### TABLE PROPERTIES

- 语法

  ```sql
  SHOW TBLPROPERTIES [db_name.]<table_name>; ①
  ```

  ① 查看某张表的表属性信息。

- 样例

  ```sql
  SHOW TBLPROPERTIES student;
  ```

  ```shell
  +-------------------------------------------------+--+
  |                 TableProperties                 |
  +-------------------------------------------------+--+
  | TBLPROPERTIES (
  |  'enableSplit' = 'enabled'
  | )
  |
  +-------------------------------------------------+--+
  ```

### TABLE STRUCTURE

- 语法

  ```sql
  SHOW CREATE TABLE ([<db_name>.]<table_name>); ①
  ```

  ① 查看指定表的建表语句

### COLUMNS

- 语法

  ```sql
  SHOW COLUMNS FROM|IN <table_name> [FROM|IN <database_name>]; ①
  ```

  ① 列出所有指定表中的列

## DESCRIBE

DESCRIBE （可简写为 DESC ）用于查看数据库、表、列和函数的属性。可选项，加上 DESCRIBE EXTENDED 和 DESCRIBE FORMATTED 会输出一些额外信息。

### DATABASE

- 语法

  ```sql
  DESCRIBE|DESC DATABASE [EXTENDED] <db_name>;
  ```

- 样例

  ```
  DESC DATABASE EXTENDED DEFAULT;
  ```

  ```shell
  +----------------------------+-----------------------------+--+
  | database_description_item  | database_description_value  |
  +----------------------------+-----------------------------+--+
  | Database Name              | default                     |
  | Description                | default database            |
  | Location                   | /                           |
  | Properties                 |                             |
  +----------------------------+-----------------------------+--+
  ```

### TABLE

- 语法

  ```sql
  DESCRIBE|DESC [EXTENDED|FORMATTED] [<db_name>.]<table_name>;
  ```

- 样例

  ```sql
  DESC DEFAULT.STUDENT;
  ```
  
  ```shell
  +-------------+------------+-----------+----------+--+
  |  col_name   | data_type  | col_type  | comment  |
  +-------------+------------+-----------+----------+--+
  | id          | int_is     | NULL      | NULL     |
  | name        | string_is  | NULL      | NULL     |
  | score       | double_is  | NULL      | NULL     |
  | primarykey  | string_is  | random    | NULL     |
  +-------------+------------+-----------+----------+--+
  ```

### FUNCTION

- 语法

  ```sql
  DESCRIBE|DESC FUNCTION [EXTENDED] <function_name>;
  ```
  
- 样例

  ```sql
  DESC FUNCTION MAX;
  ```
  
  ```shell
  +-----------------------------------------------------------------+--+
  |                          function_desc                          |
  +-----------------------------------------------------------------+--+
  | Function: max                                                   |
  | Class: org.apache.spark.sql.catalyst.expressions.aggregate.Max  |
  | Usage: max(expr) - Returns the maximum value of `expr`.         |
  +-----------------------------------------------------------------+--+
  ```