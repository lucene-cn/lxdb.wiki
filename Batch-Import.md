## 导入语法
  <p>LOAD {'TEXT'|'TXT'|'JSON'|'CSV'} DATA [LOCAL] INPATH '文件路径' INTO TABLE 表名</p>
## 导入示例
表结构：<br>
<table>
    <tr>
    <th>col_name</th>
    <th>data_type</th>
  </tr>
  <tr>
    <td>id</td>
    <td>int_is</td>
  </tr>
  <tr>
    <td>name</td>
    <td>string_is</td>
  </tr>
  <tr>
    <td>primarykey</td>
    <td>string_is</td>
  </tr>
</table>

### 1.导入文本数据
数据格式：<br>
**<p><font color="#0000FF">说明：文本格式数据导入的字段分隔符默认为“,”，支持在hdfs上的文件导入，不支持本地导入。</font></p>**
<table>
<tr><td>1,jenny</td></tr>
<tr><td>2,liming</td></tr>
<tr><td>3,</td></tr>
<tr><td>4,paul</td></tr>
<tr><td>,marcus</td></tr>
</table>

导入语句：
 LOAD 'TXT' DATA LOCAL INPATH  '/home/test.txt' INTO TABLE test;
导入结果：
```sql
select * from test;
```
<table>
	<tr>
	<th>id</th><th>name</th><th>primarykey</th>
	</tr>
	<tr>
	<td>4</td><td>paul</td><td>9rxBtRhCQoavSaCBKD0DRg</td>
	</tr>	
	<tr>
	<td>1</td><td>jenny</td><td>Po-o-ZHcT7ObjLgtCSqNxA</td>
	</tr>
	<tr>
	<td>3</td><td>NULL</td><td>dcpqnrinSBCncbe0ix3kKw</td>
	</tr>	
	<tr>
	<td>NULL</td><td>marcus</td><td>juZJxVl4Rd2ecpzjmOvbWQ</td>
	</tr>	
	<tr>
	<td>2</td><td>liming</td><td>nXhtHpXpRoSYyKH2Q4jP6A</td>
	</tr>	
</table>

### 2.导入json数据
数据格式：<br>
<table>
<table>
### 3.导入csv数据