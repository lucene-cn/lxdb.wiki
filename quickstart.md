# 快速使用

## 第一步 建表

<pre>
CREATE TABLE IF NOT EXISTS hydrogen_primary_custom2(
id string_is primary key
,name string_is
,score double_is)TBLPROPERTIES(
"regionSplitter"="custom",
"splits"="0,1,2,3,4,5,6,7,8,9,a,b,c,d,e,f"
);

</pre>

## 第二步 入数据
#补充mysql方式入库例子
