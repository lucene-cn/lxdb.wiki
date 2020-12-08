索引分裂与合并的使用与测试 <br>

1.索引分裂

<语法>：<br> 
SPLIT TABLE tableIdentifier rowKey=valueExpression <br>
<测试用例>： <br>
如 split table student f13c7bac388784376678dd333da77582 <br>
<解释说明>:<br>
rowKey: 指的是Region手动分裂点，假如一个Region的区间是 [a,d),指定分裂点rowKey是c，则会新增两个Region，[a,c)、[c,d)<br>

2.索引合并

<语法>: <br>
MERGE REGION firstRegion=STRING secondRegion=STRING isForce=valueExpression<br>
<测试用例>: <br>
merge region "e245kkwt93245m234523632453" "25434634yg3e56erteywret" true <br>
<解释说明>: <br>
firstRegion: Region的编码<br>
secondRegion: Region的编码<br>
isForce： 默认情况下 merge region 命令只能合并两个相邻的Region，非相邻的Region无法合并。如果isForce是true，可以强制让两个不相邻的Region合并，但是此参数风险较大，不建议生产线上使用。<br>