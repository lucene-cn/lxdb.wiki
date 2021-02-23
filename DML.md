# 数据操作语言（DML）

## INSERT

- 语法

  ```sql
  INSERT INTO <db_name>.<table_name> (<col_name1>, <col_name2>, ...) VALUES (<col_val1>, <col_val2>,...); ①
  ```
  
  ① 单条插入，其中String类型的数据值需要加单引号或者双引号如：'<col_val1>' OR "<col_val1>"。  
  ② 说明：无论是何种数据类型，均支持插入 null 值；主键类型为random时也可以在insert语句中指定主键值。<br>
  ③ 对于‘insert’语句，最好指定数据类型，以免导致数据转换出错。可以根据后缀来指定数据类型，如下:
     * double添加‘D’后缀，如:388.7D、388D
     * smallint添加‘S’后缀，如:28S
     * tinyint添加‘Y’后缀，如:8Y
     * bigint添加‘L’后缀，如:9875337333L
     * integer无需添加后缀
     * bigdecimal添加‘BD’后缀，如:769347503BD

- 样例

  ```sql
  -- 建表
  CREATE TABLE lsql_test(id y_int_is, name y_string_is, score y_double_is, consume y_float_is, weight y_long_is);
  -- 插入
  INSERT INTO lsql_test (id, name, score, consume, weight) VALUES (1, "zhangsan", 94.5, 3000.23, 80);
  INSERT INTO lsql_test (id, name, score, consume, weight) VALUES (2, "David", 89.2, 3200.8, 60);
  INSERT INTO lsql_test (id, name, score, consume, weight) VALUES (3, "Jay", 93.5, 1000.29, 74);
  INSERT INTO lsql_test (id, name, score, consume, weight) VALUES (4, "lisi", 94.3, 1003.90, 87);
  INSERT INTO lsql_test (id, name, score, consume, weight) VALUES (5, "Lily", 65.4, 400.22, 82);
  INSERT INTO lsql_test (id, name, score, consume, weight) VALUES (-1, "Adam", 30.4, 1080.23, 52);
  INSERT INTO lsql_test (id, name, score, consume, weight) VALUES (-2, "Alexander", 94.5, 900.10, 70);
  INSERT INTO lsql_test (id, name, score, consume, weight) VALUES (-3, "Bob", 84.93, 2000.29,68);
  INSERT INTO lsql_test (id, name, score, consume, weight) VALUES (5, "Bill", 94.53, 1000.83, 89);
  INSERT INTO lsql_test (id, name, score, consume, weight) VALUES (6, "wangwu", 99.5, 7000.23, 67);
  ```
  
## APPEND

- 语法

  ```sql
  APPEND INTO <db_name>.<table_name> (<primarykey_name>, <multi_value_col_name1>, ...) VALUES (<primarykey_name_val1>, <multi_value_col_name1>,...); ①
  ```
  
  ① append 多值列追加必须携带主键。单条追加数据类型要求，同 insert。

- 样例

  ```sql
  -- 建表(默认主键)
  create table test_iil(
    mid int_id,
    name int_id,
    geo geopoint_ism
  );
  -- 插入
  insert into test_iil(mid,name,geo) values(2,2,array('12.2,23.4','23.12,34.23','23.12,21.34','23.12,34.23','23.12,34.23'));
  -- append
  append into test_iil(primarykey,geo) values('61549ed8177fc996a79718f6b1bcdca4',array('12.222222,23.422222','23.1222223,34.2322223'));
     
     
  -- 建表(自定义主键)
  create table test_iil(
    mid int_id primary key,
    name int_id,
    geo geopoint_ism
  );
  -- 插入
  insert into test_iil(mid,name,geo) values(2,2,array('12.2,23.4','23.12,34.23','23.12,21.34','23.12,34.23','23.12,34.23'));
  -- append
  append into test_iil(mid,geo) values(2,array('12.222222,23.422222','23.1222223,34.2322223'));
     
  -- 建表(union类型主键)
  create table test_oloo_union(
    mid int_id ,
    num int_ids,
    cur string_ism,
    constraint uuid primary key (mid,num)
  );
  --插入(uuid，string类型，值为 mid+num的字符拼接)
  insert into test_oloo_union(mid,num,cur) values(2,1,array('sd'));
  --追加
  append into test_oloo_union(uuid,cur) values('21',array('apple'));
  ```

## DELETE

- 语法

  ```sql
  DELETE FROM TABLE? <db_name>.<table_name> WHERE <primaryKey_name1>=<col_val1> OR <primaryKey_name2>=<col_val2>;
  DELETE FROM TABLE? <db_name>.<table_name> WHERE <primaryKey_name> IN (<col_val1>, <col_val2>);
  ```

- 样例

  ```sql
  delete from table hydrogen_left where id=1;
  delete from table hydrogen_left where id=1 or id=2;
  delete from table hydrogen_left where id in (1,2,3);
  ```

- 说明
  
  目前删除只支持基于主键的全删除（所有列，所有版本），连接符支持 or 和 in，其中 in 可输入多个值，效率稍低。

## UPDATE

- 语法

  ```sql
  UPDATE <db_name>.<table_name SET field1=new-value1, field2=new-value2... WHERE <primaryKey_name>=<column_value1> OR <primaryKey_name>=<column_value2> OR  <primaryKey_name> IN (col_value1,colvalue2....);
  ```

- 样例

  ```sql
  update table test set id =1, name ="zhangsan" where primaryKey = 1;
  update table test set id =1, name ="zhangsan" where primaryKey = 1 or primaryKey =2;
  update table test set id =1, name ="zhangsan" where primaryKey = 1 or primaryKey =2 or primaryKey in (1,2,3);
  ```

- 说明

  - 任何类型的主键都不能为null;
  - 更新的列可以为null；
  - 更新的列不能为主键（联合主键的每一列都不能作为更新的列）
  - 更新语法支持 in、or，and目前不支持，且where条件只支持主键查询更新。

## SELECT

- 语法

  ```sql
  SELECT [ALL|DISTINCT] named_expression[, named_expression, ...]
      FROM relation[, relation, ...]
      [WHERE boolean_expression] ③
      [aggregation [HAVING boolean_expression]] ④
      [ORDER BY sort_expressions]
      [LIMIT num_rows] ⑥
 
  named_expression: ①
      : expression [AS alias]
 
  relation: ②
      | join_relation
      | (table_name|query|relation) [sample] [AS alias]
      : VALUES (expressions)[, (expressions), ...]
            [AS (column_name[, column_name, ...])]
 
  expressions:
      : expression[, expression, ...]
 
  sort_expressions: ⑤
      : expression [ASC|DESC][, expression [ASC|DESC], ...]
  ```

  ① 函数表达式或者需要查询的列等。  
  ② 根据两个或多个表中的列之间的关系，从这些表中查询数据。  
  ③ SQL查询表达式，常见使用多种表达式进行组合式查询，如 AND、OR。  
  ④ 使用一个或多个聚合函数按一组表达式分组，常见的内置聚合函数包括 COUNT、AVG、MIN、MAX和SUM。  
  ⑤ 对一组表达式执行总排序，默认为升序。  
  ⑥ 控制返回的数据行数。  

### 通用查询

```sql
SELECT * FROM lsql_test;
SELECT * FROM lsql_test ORDER BY id;
SELECT id,name,score FROM lsql_test;
```

### 多值列查询

定义 array_contains 查询方式。

```sql
SELECT * from lsql_test where array_contains(name, "a");
```

### 等值查询

支持所有类型，包括等值查询和非等值查询。

```sql
SELECT * FROM lsql_test WHERE id!=1;
SELECT * FROM lsql_test WHERE name='David';
SELECT * FROM lsql_test WHERE name!='David';
SELECT * FROM lsql_test WHERE score=93.5;
SELECT * FROM lsql_test WHERE score!=93.5;
SELECT * FROM lsql_test WHERE consume=1003.90;
SELECT * FROM lsql_test WHERE consume!=1003.90;
SELECT * FROM lsql_test WHERE weight=82;
SELECT * FROM lsql_test WHERE weight!=82;
```

### 前缀查询

仅支持String类型，%等同于*，查询以某个字符串为前缀的匹配项，此处匹配以A开头的字符串。

```sql
SELECT * FROM person WHERE name LIKE("A%");
SELECT * FROM person WHERE name LIKE "A%";
 
SELECT * FROM person WHERE name LIKE("A*");
SELECT * FROM person WHERE name LIKE "A*";
```

### 范围查询

支持所有类型，包含 >、>=、<、<=，支持使用 AND 或 OR 进行连接使用，此处以 Integer 类型的 id 列为例。

```sql
SELECT * FROM lsql_test WHERE id>2;
SELECT * FROM lsql_test WHERE id>=2;
SELECT * FROM lsql_test WHERE id<4;
SELECT * FROM lsql_test WHERE id<=4;
SELECT * FROM lsql_test WHERE id>=2 AND id<=4;
SELECT * FROM lsql_test WHERE id>2 AND id<4;
SELECT * FROM lsql_test WHERE id>=4 OR id<=2;
SELECT * FROM lsql_test WHERE id>4 OR id<2;
```

### 通配符查询

仅支持 String 类型，%等同于*，可代表任意多个字符，?代表该位置上的任意一个字符。

```sql
SELECT * FROM person WHERE name LIKE "%y";
SELECT * FROM person WHERE name LIKE "A%m";
SELECT * FROM person WHERE name LIKE "%da%";
 
SELECT * FROM person WHERE name LIKE "*y";
SELECT * FROM person WHERE name LIKE "A*m";
SELECT * FROM person WHERE name LIKE "*da*";
SELECT * FROM person WHERE name LIKE "Ad?m";
```

###  统计查询

目前 Join 支持常用的统计查询。