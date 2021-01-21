## 导入语法
  LOAD {'TEXT'|'TXT'|'JSON'|'CSV'} DATA [LOCAL] INPATH '文件路径' INTO TABLE 表名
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
<table>
<td></td>
<td></td>
<td></td>
<td></td>
</table>
1,jenny<br>
2,liming<br>
3,<br>
4,paul<br>
,marcus<br>
### 2.导入json数据

### 3.导入csv数据