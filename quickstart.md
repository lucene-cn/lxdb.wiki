# 快速使用

## 建表
  ```sql
 CREATE TABLE IF NOT EXISTS stu(
id int_ids
,name string_ids
,score double_ids
,consume float_ids
, weight long_ids)
USING hydrogen
TBLPROPERTIES(
"regionSplitter"="custom",
"splits"="1,2,3,4,5,6,7,8,9,a,b,c,d,e,f"
);
  ```

## 入数据
### 单条写入
  ```sql
  INSERT INTO stu (primarykey, id, name, score, consume, weight) VALUES ("a", 1, "zhangsan", 94.5, 3000.23, 80);
  INSERT INTO stu (primarykey, id, name, score, consume, weight) VALUES ("b", 2, "David", 89.2, 3200.8, 60);
  INSERT INTO stu (primarykey, id, name, score, consume, weight) VALUES ("c", 3, "Jay", 93.5, 1000.29, 74);
  INSERT INTO stu (primarykey, id, name, score, consume, weight) VALUES ("d", 4, "lisi", 94.3, 1003.90, 87);
  INSERT INTO stu (primarykey, id, name, score, consume, weight) VALUES ("e", 5, "Lily", 65.4, 400.22, 82);
  INSERT INTO stu (primarykey, id, name, score, consume, weight) VALUES ("f", -1, "Adam", 30.4, 1080.23, 52);
  INSERT INTO stu (primarykey, id, name, score, consume, weight) VALUES ("1", -2, "Alexander", 94.5, 900.10, 70);
  INSERT INTO stu (primarykey, id, name, score, consume, weight) VALUES ("2", -3, "Bob", 84.93, 2000.29,68);
  INSERT INTO stu (primarykey, id, name, score, consume, weight)   VALUES ("3", 5, "Bill", 94.53, 1000.83, 89);
  INSERT INTO stu (primarykey, id, name, score, consume, weight) VALUES ("4", 6, "wangwu", 99.5, 7000.23, 67);
  ```
### 补充 JDBC的方式写入
### 补充Kafka的方式写入(以超链接的方式)


## DELETE
  ```sql
  delete from table stu where primarykey= "a";
  delete from table stu where primarykey= "a" or primarykey= "c";
  delete from table stu where primarykey in ("a","1","c");
  ```

## UPDATE

  ```sql
  update table test set id =1, name ="zhangsan" where primaryKey = "1";
  update table test set id =1, name ="zhangsan" where primaryKey = "1" or primaryKey ="2";
  update table test set id =1, name ="zhangsan" where primaryKey = "1" or primaryKey ="2" or primaryKey in ("a","b","c");
  ```

## 简单查询
### 1.范围查询
 ```sql
SELECT * FROM stu WHERE id>2;
SELECT * FROM stu WHERE id>=2;
SELECT * FROM stu WHERE id<4;
SELECT * FROM stu WHERE id<=4;
SELECT * FROM stu WHERE id>=2 AND id<=4;
SELECT * FROM stu WHERE id>2 AND id<4;
SELECT * FROM stu WHERE id>=4 OR id<=2;
SELECT * FROM stu WHERE id>4 OR id<2;
```
### 2.等值查询
  ```sql
SELECT * FROM stu WHERE id!=1;
SELECT * FROM stu WHERE name='David';
SELECT * FROM stu WHERE name!='David';
SELECT * FROM stu WHERE score=93.5;
SELECT * FROM stu WHERE score!=93.5;
SELECT * FROM stu WHERE consume=1003.90;
SELECT * FROM stu WHERE consume!=1003.90;
SELECT * FROM stu WHERE weight=82;
SELECT * FROM stu WHERE weight!=82;
  ```
### 3.前缀查询
仅支持字符串类型, % 和 * 都可以匹配
  ```sql
SELECT * FROM stu WHERE name LIKE "A%";
SELECT * FROM stu WHERE name LIKE "A*";
  ```
### 4.通配符查询

仅支持字符串类型，%等同于*，可代表任意多个字符，?代表该位置上的任意一个字符。

```sql
SELECT * FROM stu WHERE name LIKE "%y";
SELECT * FROM stu WHERE name LIKE "A%m";
SELECT * FROM stu WHERE name LIKE "%da%";
 
SELECT * FROM stu WHERE name LIKE "*y";
SELECT * FROM stu WHERE name LIKE "A*m";
SELECT * FROM stu WHERE name LIKE "*da*";
SELECT * FROM stu WHERE name LIKE "Ad?m";
```

## 统计

### 1.统计行数
```sql
SELECT count(*) FROM stu;
```
### 2.带条件统计
```sql
SELECT count(*) FROM stu WHERE name LIKE "%y";
```

### 3.分组统计
```sql
SELECT name,count(*) FROM stu group by name;
```

### 4.分组统计求最大值,最小值,平均值,总数
```sql
SELECT name,max(score),min(score),avg(score),sum(score) FROM stu group by name;
```






