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
**<p><font color="#0000FF">说明：文本格式数据导入的字段分隔符默认为“,”，只支持在hdfs上的文件导入，不支持本地导入。</font></p>**
<table>
<tr><td>1,jenny</td></tr>
<tr><td>2,liming</td></tr>
<tr><td>3,</td></tr>
<tr><td>4,paul</td></tr>
<tr><td>,marcus</td></tr>
</table>

导入语句：LOAD 'TXT' DATA INPATH  '/home/test.txt' INTO TABLE test;<br>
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
**说明：json数据的字段名必须大写**
<table>
<tr><td>{"ID":11,"NAME":"jack"}</td></tr>
<tr><td>{"ID":12,"NAME":"mark"}</td></tr>
<tr><td>{"ID":13,"NAME":"book"}</td></tr>
<tr><td>{"ID"16:,"NAME":"rivers"}</td></tr>
<tr><td>{"ID":14,"NAME":"jamdees"}</td></tr>
<tr><td>{"ID":15,"NAME":"huris"}</td></tr>
</table>
导入语句：LOAD 'JSON' DATA  INPATH  '/home/test.json' INTO TABLE test;<br>
导入结果：<br>

```sql
select * from test;
```
<table>
<tr><th>id</th><th>name</th><th>primarykey</th></tr>
<tr><td>11</td><td>jack  </td><td>-9K4b0grTaSlkD-zOa-scg</td></tr>
<tr><td>14</td><td>james </td><td>NB2ta13eRMiGKZAaqDp-1A</td></tr>
<tr><td>13</td><td>book  </td><td>YburV4MXQIKk-pzqs8JE3A</td></tr>
<tr><td>12</td><td>mark  </td><td>jWfFdFnYRJ65Rd6zf4R36Q</td></tr>
<tr><td>16</td><td>rivers</td><td>kQdisOKRRPawjwj0giFEwg</td></tr>
<tr><td>15</td><td>huris </td><td>xIWwiUzSTFGeQPeA0ohIkg</td></tr>
</table>

### 3.导入csv数据