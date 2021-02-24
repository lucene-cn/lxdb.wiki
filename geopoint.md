# 基本使用
  geopoint用于地理位置检索，目前支持的存储类型为geopoint_ism（多值列存储）。
## 创建表
````sql
  create table geo_test(id int,point_list geopoint_ism);
````
## 插入数据
````sql
--数据点的顺序为'经度，纬度'
insert into geo_test(id,point_list) values(1,array('23.464,57.4364','45.64,67.989','1.45,2.353'));
insert into geo_test(id,point_list) values(2,array('88.464,88.4364','87.64,87.989','86,86.353'));
insert into geo_test(id,point_list) values(3,array('67.464,867.4364','68.64,68.989'));
````
##查询
插叙可以同通过以下四个函数查询：  
* <i>geo_circle(geopoint,longitude,latitude,radius)</i>：按照圆形范围查找  
  参数说明：  
    geopoint：查询的列  
    longitude：圆形中心点经度  
    latitude：圆形中心点纬度  
    radius：圆形半径  
    示例：    
    ````sql
    select * from geo_test where geo_circle(point_list,"99.71","29.38",1000)
    ````
* <i>geo_box(geopoint,longitude,latitude,radius)</i>：按照四边形范围查找  
  参数说明：  
    geopoint：查询的列  
    longitude：正方形中心点经度  
    latitude：正方形中心点纬度  
    radius：正方形半径  
    示例：    
    ````sql
     select * from geo_test where geo_box(point_list,"99.71","29.38",1000)
    ````
* <i>geo_polygon(geopoint,array('longtitude1,latitude1','longtitude1,latitude1'...))</i>：按照多边形范围查找  
  参数说明：  
    geopoint：查询的列  
    longtitude1,latitude1:多边形顶点的经纬度  
    <b>注:查询语句如下（至少四个点，且多边形要闭合，第一个点和最后一个点要相同)</b>  
    示例：  
    ````sql
      select * from geo_test where geo_polygon(point_list,array("105.39,45.40","99.50,29.20","110.50,29.20","105.39,45.40"))  
    ````
* <i>geo_match(geopoint,track,radius, percent)</i>：相似轨迹匹配
  参数说明：  
    geopoint：查询的列    
    track:需要匹配的轨迹  
    radius：半径   
    percent：相似度  
    ````sql
       select * from geo_test where geo_match(point_list ,array("105.39,45.40","105.39,45.40"),1000,0.5)   
    ````
